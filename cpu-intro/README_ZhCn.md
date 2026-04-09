# 概览

这个程序叫 `process-run.py`，它可以帮助你观察一个进程在 CPU 上运行时，状态是怎么变化的。正如章节里讲到的，进程通常会处于下面几种状态：

```sh
RUNNING - 进程此刻正在使用 CPU
READY   - 进程本来可以立刻运行
          但很遗憾，CPU 现在被别的进程占着
BLOCKED - 进程正在等待 I/O
          （比如它向磁盘发出了请求）
DONE    - 进程已经执行完毕
```

这份作业的目标，就是通过观察程序运行过程中的状态变化，帮助你更直观地理解这些状态到底在干什么。

要运行程序并查看它支持的选项，可以输入：

```sh
prompt> ./process-run.py -h
```

如果这样不行，就在前面加上 `python`：

```sh
prompt> python process-run.py -h
```

你应该会看到下面这些选项：

```sh
Usage: process-run.py [options]

Options:
  -h, --help            show this help message and exit
  -s SEED, --seed=SEED  the random seed
  -l PROCESS_LIST, --processlist=PROCESS_LIST
                        a comma-separated list of processes to run, in the
                        form X1:Y1,X2:Y2,... where X is the number of
                        instructions that process should run, and Y the
                        chances (from 0 to 100) that an instruction will use
                        the CPU or issue an IO
  -L IO_LENGTH, --iolength=IO_LENGTH
                        how long an IO takes
  -S PROCESS_SWITCH_BEHAVIOR, --switch=PROCESS_SWITCH_BEHAVIOR
                        when to switch between processes: SWITCH_ON_IO,
                        SWITCH_ON_END
  -I IO_DONE_BEHAVIOR, --iodone=IO_DONE_BEHAVIOR
                        type of behavior when IO ends: IO_RUN_LATER,
                        IO_RUN_IMMEDIATE
  -c                    compute answers for me
  -p, --printstats      print statistics at end; only useful with -c flag
                        (otherwise stats are not printed)
```

这里面最重要的选项，是 `PROCESS_LIST`，也就是 `-l` 或 `--processlist`。它用来准确描述每个运行中的程序（也就是“进程”）要做什么。一个进程由很多条指令组成，而每条指令只会做两种事之一：

- 使用 CPU
- 发起一次 I/O，然后等待它完成

如果一个进程只使用 CPU、完全不做 I/O，那么它的状态就会在 `RUNNING` 和 `READY` 之间切换。下面是一个最简单的例子：只有一个程序在运行，而且它只用 CPU，不做 I/O。

```sh
prompt> ./process-run.py -l 5:100 
Produce a trace of what would happen when you run these processes:
Process 0
  cpu
  cpu
  cpu
  cpu
  cpu

Important behaviors:
  System will switch when the current process is FINISHED or ISSUES AN IO
  After IOs, the process issuing the IO will run LATER (when it is its turn)

prompt> 
```

这里的 `5:100` 表示：这个进程总共有 5 条指令，而且每条指令是 CPU 指令的概率为 100%。

如果你想让程序直接把答案算出来，可以加 `-c`：

```sh
prompt> ./process-run.py -l 5:100 -c
Time     PID: 0        CPU        IOs
  1     RUN:cpu          1
  2     RUN:cpu          1
  3     RUN:cpu          1
  4     RUN:cpu          1
  5     RUN:cpu          1
```

这个结果没什么悬念：进程一直处于运行状态，始终在用 CPU，不做任何 I/O，所以 CPU 一直很忙。

我们再稍微加点料，试试两个进程：

```sh
prompt> ./process-run.py -l 5:100,5:100
Produce a trace of what would happen when you run these processes:
Process 0
  cpu
  cpu
  cpu
  cpu
  cpu

Process 1
  cpu
  cpu
  cpu
  cpu
  cpu

Important behaviors:
  Scheduler will switch when the current process is FINISHED or ISSUES AN IO
  After IOs, the process issuing the IO will run LATER (when it is its turn)
```

这次有两个不同的进程，而且它们都只使用 CPU。那么操作系统会怎么安排它们呢？来看结果：

```sh
prompt> ./process-run.py -l 5:100,5:100 -c
Time     PID: 0     PID: 1        CPU        IOs
  1     RUN:cpu      READY          1
  2     RUN:cpu      READY          1
  3     RUN:cpu      READY          1
  4     RUN:cpu      READY          1
  5     RUN:cpu      READY          1
  6        DONE    RUN:cpu          1
  7        DONE    RUN:cpu          1
  8        DONE    RUN:cpu          1
  9        DONE    RUN:cpu          1
 10        DONE    RUN:cpu          1
```

你可以看到，`PID 0` 先运行，而 `PID 1` 只是处于 `READY` 状态，乖乖排队等着。等 0 运行结束后，它进入 `DONE`，然后 1 才开始运行。等 1 也结束，整个执行轨迹就完成了。

再来看一个更有意思的例子：进程只发 I/O 请求。这里我们用 `-L` 指定每个 I/O 需要 5 个时间单位才能完成。

```sh
prompt> ./process-run.py -l 3:0 -L 5
Produce a trace of what would happen when you run these processes:
Process 0
  io
  io_done
  io
  io_done
  io
  io_done

Important behaviors:
  System will switch when the current process is FINISHED or ISSUES AN IO
  After IOs, the process issuing the IO will run LATER (when it is its turn)
```

你可以先猜一下执行轨迹长什么样，再看答案：

```sh
prompt> ./process-run.py -l 3:0 -L 5 -c
Time    PID: 0       CPU       IOs
  1         RUN:io    1
  2        BLOCKED              1
  3        BLOCKED              1
  4        BLOCKED              1
  5        BLOCKED              1
  6        BLOCKED              1
  7*   RUN:io_done    1
  8         RUN:io    1
  9        BLOCKED              1
 10        BLOCKED              1
 11        BLOCKED              1
 12        BLOCKED              1
 13        BLOCKED              1
 14*   RUN:io_done    1
 15         RUN:io    1
 16        BLOCKED              1
 17        BLOCKED              1
 18        BLOCKED              1
 19        BLOCKED              1
 20        BLOCKED              1
 21*   RUN:io_done    1
```

可以看到，这个程序总共发了 3 次 I/O。每次一发起 I/O，进程就进入 `BLOCKED` 状态；而设备忙着处理 I/O 的时候，CPU 反而闲着。

为了处理 I/O 完成这件事，还需要再执行一次 CPU 动作。注意：这里把 I/O 的发起和完成处理都用一条“指令”来表示，其实不算特别真实，但为了简化模型，这样做已经够用了。

如果你加上 `-p` 来看统计信息：

```sh
Stats: Total Time 21
Stats: CPU Busy 6 (28.57%)
Stats: IO Busy  15 (71.43%)
```

你会发现，这次运行一共花了 21 个时钟周期，但 CPU 的忙碌时间不到 30%；反倒是 I/O 设备挺忙。一般来说，我们希望各种设备都尽量别闲着，这样资源利用率才更高。

还有几个重要参数：

```sh
  -s SEED, --seed=SEED  the random seed  
    用来生成不同的随机任务组合

  -L IO_LENGTH, --iolength=IO_LENGTH
    指定 I/O 完成需要多久（默认是 5 个 tick）

  -S PROCESS_SWITCH_BEHAVIOR, --switch=PROCESS_SWITCH_BEHAVIOR
                        when to switch between processes: SWITCH_ON_IO, SWITCH_ON_END
    指定什么时候切换到别的进程：
    - SWITCH_ON_IO：当进程发起 I/O 时切换
    - SWITCH_ON_END：只有当前进程彻底结束时才切换

  -I IO_DONE_BEHAVIOR, --iodone=IO_DONE_BEHAVIOR
                        type of behavior when IO ends: IO_RUN_LATER, IO_RUN_IMMEDIATE
    指定一个进程做完 I/O 之后什么时候重新运行：
    - IO_RUN_IMMEDIATE：立刻切回这个进程
    - IO_RUN_LATER：等时机合适时再切回
```

现在就可以去做章节末尾的题目了。边做边跑这个模拟器，会更容易把这些状态变化真正看懂。
