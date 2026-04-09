这个程序 `mlfq.py` 可以帮助你观察本章介绍的 MLFQ 调度器（多级反馈队列）到底会怎么工作。和前面一样，你既可以用它随机生成题目，自己手算；也可以故意设计一组实验，看看在不同条件下 MLFQ 会表现成什么样。

运行程序的方法：

```sh
prompt> ./mlfq.py
```

用 `-h` 可以查看所有选项：

```sh
Usage: mlfq.py [options]

Options:
  -h, --help            show this help message and exit
  -s SEED, --seed=SEED  the random seed
  -n NUMQUEUES, --numQueues=NUMQUEUES
                        number of queues in MLFQ (if not using -Q)
  -q QUANTUM, --quantum=QUANTUM
                        length of time slice (if not using -Q)
  -a ALLOTMENT, --allotment=ALLOTMENT
                        length of allotment (if not using -A)
  -Q QUANTUMLIST, --quantumList=QUANTUMLIST
                        length of time slice per queue level, specified as
                        x,y,z,... where x is the quantum length for the
                        highest priority queue, y the next highest, and so
                        forth
  -A ALLOTMENTLIST, --allotmentList=ALLOTMENTLIST
                        length of time allotment per queue level, specified as
                        x,y,z,... where x is the # of time slices for the
                        highest priority queue, y the next highest, and so
                        forth
  -j NUMJOBS, --numJobs=NUMJOBS
                        number of jobs in the system
  -m MAXLEN, --maxlen=MAXLEN
                        max run-time of a job (if randomly generating)
  -M MAXIO, --maxio=MAXIO
                        max I/O frequency of a job (if randomly generating)
  -B BOOST, --boost=BOOST
                        how often to boost the priority of all jobs back to
                        high priority
  -i IOTIME, --iotime=IOTIME
                        how long an I/O should last (fixed constant)
  -S, --stay            reset and stay at same priority level when issuing I/O
  -I, --iobump          if specified, jobs that finished I/O move immediately
                        to front of current queue
  -l JLIST, --jlist=JLIST
                        a comma-separated list of jobs to run, in the form
                        x1,y1,z1:x2,y2,z2:... where x is start time, y is run
                        time, and z is how often the job issues an I/O request
  -c                    compute answers for me
```

这个模拟器有好几种用法。最常见的一种，是随机生成一些任务，然后你来推测：在 MLFQ 调度下，它们会如何运行。

比如说，如果你想随机生成 3 个任务，可以这样：

```sh
prompt> ./mlfq.py -j 3
```

你会看到类似这样的题目说明：

```sh
Here is the list of inputs:
OPTIONS jobs 3
OPTIONS queues 3
OPTIONS allotments for queue  2 is   1
OPTIONS quantum length for queue  2 is  10
OPTIONS allotments for queue  1 is   1
OPTIONS quantum length for queue  1 is  10
OPTIONS allotments for queue  0 is   1
OPTIONS quantum length for queue  0 is  10
OPTIONS boost 0
OPTIONS ioTime 5
OPTIONS stayAfterIO False
OPTIONS iobump False


For each job, three defining characteristics are given:
  startTime : at what time does the job enter the system
  runTime   : the total CPU time needed by the job to finish
  ioFreq    : every ioFreq time units, the job issues an I/O
              (the I/O takes ioTime units to complete)

Job List:
  Job  0: startTime   0 - runTime  84 - ioFreq   7
  Job  1: startTime   0 - runTime  42 - ioFreq   3
  Job  2: startTime   0 - runTime  51 - ioFreq   4

Compute the execution trace for the given workloads.
If you would like, also compute the response and turnaround
times for each of the jobs.

Use the -c flag to get the exact results when you are finished.
```

也就是说，程序随机生成了 3 个任务，并使用默认的队列数量和默认参数。每个任务都有 3 个关键信息：

- `startTime`：什么时候进入系统
- `runTime`：总共需要多少 CPU 时间
- `ioFreq`：每运行多少时间就会发一次 I/O

如果你加上 `-c`，在上面的信息后面，还会看到完整执行轨迹和统计结果：

```sh
Execution Trace:

[ time 0 ] JOB BEGINS by JOB 0
[ time 0 ] JOB BEGINS by JOB 1
[ time 0 ] JOB BEGINS by JOB 2
[ time 0 ] Run JOB 0 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 83 (of 84) ]
[ time 1 ] Run JOB 0 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 82 (of 84) ]
[ time 2 ] Run JOB 0 at PRIORITY 2 [ TICKS 7 ALLOT 1 TIME 81 (of 84) ]
[ time 3 ] Run JOB 0 at PRIORITY 2 [ TICKS 6 ALLOT 1 TIME 80 (of 84) ]
[ time 4 ] Run JOB 0 at PRIORITY 2 [ TICKS 5 ALLOT 1 TIME 79 (of 84) ]
[ time 5 ] Run JOB 0 at PRIORITY 2 [ TICKS 4 ALLOT 1 TIME 78 (of 84) ]
[ time 6 ] Run JOB 0 at PRIORITY 2 [ TICKS 3 ALLOT 1 TIME 77 (of 84) ]
[ time 7 ] IO_START by JOB 0
IO DONE
[ time 7 ] Run JOB 1 at PRIORITY 2 [ TICKS 9 ALLOT 1 TIME 41 (of 42) ]
[ time 8 ] Run JOB 1 at PRIORITY 2 [ TICKS 8 ALLOT 1 TIME 40 (of 42) ]
[ time 9 ] Run JOB 1 at PRIORITY 2 [ TICKS 7 ALLOT 1 TIME 39 (of 42) ]
...

Final statistics:
  Job  0: startTime   0 - response   0 - turnaround 175
  Job  1: startTime   0 - response   7 - turnaround 191
  Job  2: startTime   0 - response   9 - turnaround 168

  Avg  2: startTime n/a - response 5.33 - turnaround 178.00
```

这个轨迹会一毫秒一毫秒地告诉你：调度器在每个时刻做了什么。上面的例子中，一开始先运行任务 0，它连续跑了 7ms，然后因为 `ioFreq=7` 发起了一次 I/O，于是调度器切换到任务 1。任务 1 跑了 3ms 就发 I/O，接着再切。程序会用这种方式把整个运行过程打印出来，最后还会计算每个任务的响应时间和周转时间，以及平均值。

你也可以控制模拟器的很多细节。比如：

- 用 `-n` 指定队列数量
- 用 `-q` 指定所有队列统一的时间片长度
- 如果你想更精细地控制每一级队列的时间片，可以用 `-Q`

例如：

```sh
-Q 10,20,30
```

表示有 3 级队列：

- 最高优先级队列时间片是 10ms
- 第二级是 20ms
- 最低级是 30ms

除了时间片，你还可以控制每一层允许任务停留多久，也就是 allotment：

- `-a`：所有队列统一设置
- `-A`：分别为每层单独设置

例如：

```sh
-A 20,40,60
```

表示不同队列的 allotment 分别是 20、40、60。要注意的是，书里通常把 allotment 说成“总时间”，而这个模拟器里，它是按“可用时间片个数”来计的。比如某层时间片是 10ms，而 allotment 是 2，那么任务最多可以在这一层跑 2 个时间片，也就是 20ms，然后再被降级。

如果你是随机生成任务，还可以通过这些参数控制任务特征：

- `-m`：控制任务运行时间上限
- `-M`：控制任务发 I/O 的频率上限

但如果你想彻底掌控任务内容，不想靠随机，那就用 `-l` 或 `--jlist`。格式如下：

`x1,y1,z1:x2,y2,z2:...`

其中：

- `x` 是开始时间
- `y` 是总运行时间
- `z` 是 I/O 频率

如果 `z=0`，表示这个任务完全不发 I/O。

例如，如果你想复现书里图 8.3 的例子，可以这样写：

```sh
prompt> ./mlfq.py --jlist 0,180,0:100,20,0 -q 10
```

这会创建一个 3 级 MLFQ，每级时间片都是 10ms。里面有两个任务：

- 任务 0：0ms 到达，需要 180ms CPU，不发 I/O
- 任务 1：100ms 到达，只需要 20ms CPU，不发 I/O

最后，还有 3 个很值得关注的参数：

1. `-B`

如果设置成非 0，比如：

```sh
prompt> ./mlfq.py -B N
```

表示每隔 N 毫秒，把所有任务都重新提升回最高优先级队列。这就是书里提到的“优先级提升”，用来避免饥饿。默认是关闭的。

2. `-S`

这个选项启用旧版规则 4a 和 4b。也就是说，如果一个任务在时间片没用完之前就发起了 I/O，那么它回来时还停留在原来的优先级，并且 allotment 也恢复完整。这样会让任务有机会“钻调度器空子”。

3. `-i`

用来设置一次 I/O 持续多久。默认这个简化模型里每次 I/O 都固定耗时 5ms，但你可以改。

还有一个 `-I` 也挺有意思：它可以决定那些刚做完 I/O 的任务，是回到当前队列的队头，还是排到后面。自己试一试，很容易看出差别。
