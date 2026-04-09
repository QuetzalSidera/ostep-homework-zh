# 概览

现在这一章相关的模拟器有两个。

第一个是 `fork.py`，它是一个很简单的小工具，用来展示当进程被创建和销毁时，进程树会长成什么样。更多说明请看 [README-fork.md](README-fork.md)。

第二个是 `generator.py`。它会生成真正的 C 程序，这些程序会使用 `fork()`、`wait()` 和 `exit()`，从而让你看到 `fork` 在真实运行中的表现。更多说明请看 [README-generator.md](README-generator.md)。
