# 概览

这个目录里包含了一些“骨架代码”，你可以把它们补完整，用来解决各种同步问题。

如果你想找更多练习材料，也可以看看 Allen Downey 的书 *A Little Book of Semaphores*。而且它还是免费的，操作系统这门课在“免费但不省脑子”这方面一直很稳定。

要编译其中任意一个文件，比如 `foo.c`：

```sh
prompt> gcc -o foo foo.c -Wall -pthread
```

然后运行：

```sh
prompt> ./foo
```

有些程序可能还会带一些可选参数。
