把耗时操作放进 C++，其他 Python 线程就能继续跑了吗？不一定。Mooncake 的单次内存注册和注销曾经就有这个问题：原生函数在工作，调用它的线程却一直拿着 GIL。

我提交的 [PR #4019](https://github.com/kvcache-ai/Mooncake/pull/4019) 为这两个入口补上了 GIL 释放，于 2026 年 10 月 31 日合入。生产代码只增加两行，验证的重点却不是数它快了多少。

## 进入 C++，锁还在手里

在启用 GIL 的 CPython 中，线程执行 Python 代码需要持有这把锁。经 pybind11 调用 C++ 时，锁不会自动释放；[官方文档](https://pybind11.readthedocs.io/en/stable/advanced/misc.html#global-interpreter-lock-gil)也明确说明了这一点。

Mooncake 的批量注册接口已经处理了 GIL，单次 `register_memory()` 和 `unregister_memory()` 却没有。它们进入原生逻辑后不需要操作 Python 对象，仍然持锁就会让其他 Python 线程继续等待。

## 只在原生调用这段放开锁

[最终补丁](https://github.com/kvcache-ai/Mooncake/commit/c72982f61efb918f038ff397535513e0c2729cc0)在两个 C++ 包装函数内各增加一行 `pybind11::gil_scoped_release release;`。对象离开作用域时会重新取得 GIL，调用边界是：

| 阶段 | GIL 状态 |
|---|---|
| 将 Python 参数转换成地址、长度等 C++ 参数 | 持有 |
| 执行原生注册或注销 | 释放 |
| 将返回值转换回 Python | 已重新取得 |

地址、访问设置和原生返回码都沿用原来的路径。释放期间不能随意访问 Python 对象，也不能把释放 GIL 当成原生代码线程安全的证明。

## 测试要抓住调用期间

如果只在函数返回后检查“另一个线程运行过”，很容易放过问题。[回归测试](https://github.com/kvcache-ai/Mooncake/pull/4019/files)先准备一个等待唤醒的 Python 线程，临时拉长解释器的线程切换间隔，再执行有次数上限的真实 TCP 主机内存注册和注销，分别检查另一线程能否在调用循环中推进。结束后恢复切换间隔并清理资源。

测试还踩到一个环境差异：写了 `protocol="tcp"`，某个 wheel 环境仍自动发现了 RDMA，注册先失败了，根本没测到 GIL。后续用项目支持的 `MC_FORCE_TCP=1` 固定后端，同时保留注册返回值和线程推进的检查。

PR 的历史对照中，原版三次均失败，候选原生模块与新装非 CUDA wheel 各十次通过。这说明目标路径允许其他 Python 线程推进，不说明内存注册本身更快；没有 GPU、RDMA 或整条推理服务的性能结果。本文整理公开记录，没有重跑这些实验。

原有批量接口的处理来自此前的贡献。本次代码审阅、实现和验证使用了 Codex 辅助，PR 由维护者 zxpdemonio 合入。补丁小，但需要把参数转换、原生调用和返回转换这三段分清楚，才知道锁该在哪一段放开。
