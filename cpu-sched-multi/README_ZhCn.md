# 概览

欢迎来到 `multi.py`，这是一个比较朴素、但挺能折腾的多 CPU 调度模拟器。它有不少参数可以玩，所以最好认真看一看。你当然也可以选择偷懒，但等考试来的时候，调度器可不会替你心软。

运行方式很简单：

```sh
prompt> ./multi.py
```

它会用一些随机任务直接开始模拟。

在进入细节之前，先来看看这个模拟器的基本设定。

默认模式下，系统里会有一个或多个 CPU，数量由 `-n` 指定。比如你想模拟 4 个 CPU：

```sh
prompt> ./multi.py -n 4
```

每个 CPU 都有自己的缓存（cache），里面可以存放正在运行进程的重要数据。每个 CPU 缓存的大小由 `-M` 指定。比如让 4 个 CPU 的缓存大小都设成 100：

```sh
prompt> ./multi.py -n 4 -M 100
```

要进行调度，你还需要一些任务。有两种办法：

- 让系统随机生成任务
- 你自己手动指定任务列表

默认是随机生成的。关于如何控制随机生成任务的特征，后面会讲；手动指定任务的方式也会在后面介绍。

每个任务有两个属性：

- `run time`：它总共要运行多久
- `working set size`：它要想跑得高效，需要多少缓存空间

如果是随机生成任务，你可以用：

- `-R` 控制最大运行时间
- `-W` 控制最大工作集大小

如果你想手动指定任务，就用 `-L`。例如，你想运行两个任务，它们都要跑 100 个时间单位，但工作集大小分别是 50 和 150：

```sh
prompt> ./multi.py -n 4 -M 100 -L 1:100:50,2:100:150
```

这里你还给任务取了名字：第一个叫 `1`，第二个叫 `2`。如果是自动生成任务，名字会自动分配，通常就是数字编号。

一个任务在某个 CPU 上跑得快不快，取决于那个 CPU 的缓存里有没有它的工作集。

如果没有，它就会跑得比较慢。也就是说，每经过一个时钟周期，它的剩余运行时间只减少 1。这就叫缓存对这个任务还是“冷”的（cold）。

但如果这个任务已经在该 CPU 上跑了一段时间，这个 CPU 的缓存就会慢慢“热起来”（warm），任务也就会跑得更快。至于会快多少，由 `-r` 参数决定，这个值叫 `warmup rate`。默认大概是 2 倍速，不过你可以自己改。

那缓存要跑多久才算“热”呢？这由 `-w` 参数决定，也就是 `warmup time`。默认大约是 10 个时间单位。也就是说，一个任务如果在某个 CPU 上连续跑了 10 个时间单位，这个 CPU 的缓存就热了，之后这个任务在该 CPU 上就会提速。

当然，这和真实系统相比是非常粗糙的近似，但模拟器的好处就是：先抓住主要矛盾，别一上来就被现实世界的细节打晕。

现在我们已经有了：

- 多个 CPU
- 每个 CPU 的缓存
- 可以指定的任务

还差什么？当然是调度策略。

第一个、也是默认的策略很简单：使用一个中心化的调度队列，空闲 CPU 按轮转方式从公共队列里拿任务。

第二个策略是“每个 CPU 自己有一个队列”，通过 `-p` 打开。在这种模式下：

- 每个 CPU 有自己的调度队列
- 空闲 CPU 有时会偷看别人的队列，甚至“偷”走一个任务
- 这样做是为了更好地平衡负载

偷看别的队列的频率由 `-P` 指定，也就是所谓的 `peek interval`。

掌握了这些基本概念之后，你就已经能拿这个模拟器做作业、研究不同调度方法了。完整参数列表如下：

```sh
prompt> ./multi.py -h
Usage: multi.py [options]

Options:
Options:
  -h, --help            show this help message and exit
  -s SEED, --seed=SEED  the random seed
  -j JOB_NUM, --job_num=JOB_NUM
                        number of jobs in the system
  -R MAX_RUN, --max_run=MAX_RUN
                        max run time of random-gen jobs
  -W MAX_WSET, --max_wset=MAX_WSET
                        max working set of random-gen jobs
  -L JOB_LIST, --job_list=JOB_LIST
                        provide a comma-separated list of
                        job_name:run_time:working_set_size (e.g.,
                        a:10:100,b:10:50 means 2 jobs with run-times of 10,
                        the first (a) with working set size=100, second (b)
                        with working set size=50)
  -p, --per_cpu_queues  per-CPU scheduling queues (not one)
  -A AFFINITY, --affinity=AFFINITY
                        a list of jobs and which CPUs they can run on (e.g.,
                        a:0.1.2,b:0.1 allows job a to run on CPUs 0,1,2 but b
                        only on CPUs 0 and 1
  -n NUM_CPUS, --num_cpus=NUM_CPUS
                        number of CPUs
  -q TIME_SLICE, --quantum=TIME_SLICE
                        length of time slice
  -P PEEK_INTERVAL, --peek_interval=PEEK_INTERVAL
                        for per-cpu scheduling, how often to peek at other
                        schedule queue; 0 turns this off
  -w WARMUP_TIME, --warmup_time=WARMUP_TIME
                        time it takes to warm cache
  -r WARM_RATE, --warm_rate=WARM_RATE
                        how much faster to run with warm cache
  -M CACHE_SIZE, --cache_size=CACHE_SIZE
                        cache size
  -o, --rand_order      has CPUs get jobs in random order
  -t, --trace           enable basic tracing (show which jobs got scheduled)
  -T, --trace_time_left
                        trace time left for each job
  -C, --trace_cache     trace cache status (warm/cold) too
  -S, --trace_sched     trace scheduler state
  -c, --compute         compute answers for me
```

如果你想更容易看懂调度器到底在忙什么，最值得玩的其实是各种追踪选项，比如：

- `-t`
- `-T`
- `-C`
- `-S`

多试几组参数，你会更直观地看到调度器和系统在背后到底做了哪些事。
