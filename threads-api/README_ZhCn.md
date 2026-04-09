# 概览

这份作业里，你会在 Linux 上使用一个真实工具来发现多线程代码里的问题。这个工具叫 `helgrind`，它属于 `valgrind` 调试工具套件的一部分。

关于这个工具的详细说明，包括如何下载安装（如果你的 Linux 系统里还没有），可以参考：

`http://valgrind.org/docs/manual/hg-manual.htm`

接下来，你会查看若干个多线程 C 程序，学习如何用这个工具调试有问题的线程代码。

第一步，先把 `valgrind` 和 `helgrind` 安装好。

然后执行：

```sh
make
```

把所有程序编译出来。具体是怎么编的，可以看看 `Makefile`。

你需要关注的几个 C 程序如下：

- `main-race.c`：一个简单的竞态条件示例
- `main-deadlock.c`：一个简单的死锁示例
- `main-deadlock-global.c`：一个解决死锁问题的版本
- `main-signal.c`：一个简单的父子线程/进程信号同步示例
- `main-signal-cv.c`：使用条件变量实现的、更高效的同步方式
- `common_threads.h`：一些包装函数，让代码更易读，同时也能在出错时及时检查

有了这些程序之后，你就可以去回答教材中的问题了。
