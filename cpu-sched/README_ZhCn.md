# 概览

这个程序叫 `scheduler.py`，它可以帮助你观察不同调度器在若干调度指标上的表现，比如：

- 响应时间（response time）
- 周转时间（turnaround time）
- 总等待时间（wait time）

这个程序里实现了三种调度算法：

- FIFO
- SJF
- RR

使用这个程序通常分两步。

第一步，不加 `-c`，这样它只会给你题目，不直接告诉答案。比如，如果你想在 FIFO 策略下，计算 3 个任务的响应时间、周转时间和等待时间，可以这样运行：

```sh
prompt> ./scheduler.py -p FIFO -j 3 -s 100
```

如果这条命令不行，可以试试：

```sh
prompt> python ./scheduler.py -p FIFO -j 3 -s 100
```

这条命令表示：

- 使用 FIFO 调度策略
- 生成 3 个任务
- 随机种子设为 100

这里最关键的是：如果你之后想看同一组题目的答案，就必须再次使用完全一样的随机种子。

运行后，你会看到：

```sh
prompt> ./scheduler.py -p FIFO -j 3 -s 100
ARG policy FIFO
ARG jobs 3
ARG maxlen 10
ARG seed 100

Here is the job list, with the run time of each job: 
  Job 0 (length = 1)
  Job 1 (length = 4)
  Job 2 (length = 7)
```

这时你的任务就是：自己先算出每个任务的周转时间、响应时间和等待时间。等你算完以后，再用同样参数加上 `-c`，让程序给你对答案。

从这个例子可以看出，程序生成了 3 个任务：

- 任务 0 运行时间 1
- 任务 1 运行时间 4
- 任务 2 运行时间 7

接下来你就可以拿它来练手，看自己是不是已经理解这些基础调度指标。

如果你算完了，想验证答案，就加上 `-c`：

```sh
prompt> ./scheduler.py -p FIFO -j 3 -s 100 -c
ARG policy FIFO
ARG jobs 3
ARG maxlen 10
ARG seed 100

Here is the job list, with the run time of each job: 
  Job 0 (length = 1)
  Job 1 (length = 4)
  Job 2 (length = 7)

** Solutions **

Execution trace:
  [time   0] Run job 0 for 1.00 secs (DONE)
  [time   1] Run job 1 for 4.00 secs (DONE)
  [time   5] Run job 2 for 7.00 secs (DONE)

Final statistics:
  Job   0 -- Response: 0.00  Turnaround 1.00  Wait 0.00
  Job   1 -- Response: 1.00  Turnaround 5.00  Wait 1.00
  Job   2 -- Response: 5.00  Turnaround 12.00  Wait 5.00

  Average -- Response: 2.00  Turnaround 6.00  Wait 2.00
```

你可以看到，`-c` 会把发生了什么完整展示出来：

- 任务 0 先运行 1 秒
- 然后任务 1 运行 4 秒
- 最后任务 2 运行 7 秒

毕竟这是 FIFO，顺着排队来，没什么花活。

最后的统计信息也很有用。它会给出：

- `response time`：任务到达后，第一次开始运行前等了多久
- `turnaround time`：从任务到达到完成，总共花了多久
- `wait time`：所有“已经准备好但没在运行”的等待时间总和

这些结果会分别对每个任务列出，也会给一个平均值。当然，理想情况是你先自己算一遍，再看 `-c` 的输出，不然容易变成“我会了，我真的会了，只是手没动”。

如果你想继续练不同题目，可以改任务数量、改随机种子，或者两者都改。不同随机种子基本就等于给你无限套练习题，而 `-c` 则像一个不抱怨的自动阅卷老师。

另一个很实用的参数是 `-l`（小写字母 L），它允许你自己指定任务长度，而不是用随机生成。比如你想看看 SJF 在长度为 5、10、15 的三个任务上会怎么表现：

```sh
prompt> ./scheduler.py -p SJF -l 5,10,15
ARG policy SJF
ARG jlist 5,10,15

Here is the job list, with the run time of each job: 
  Job 0 (length = 5.0)
  Job 1 (length = 10.0)
  Job 2 (length = 15.0)
...
```

然后你依然可以加 `-c` 来求解。

注意：当你自己用 `-l` 指定了任务列表之后，就不需要再提供随机种子或任务数量了，因为任务长度已经直接从这个逗号分隔的列表里读取。

当然，更有意思的情况通常发生在：

- SJF（Shortest Job First）
- RR（Round Robin）

你可以自己多试几组，看看它们和 FIFO 的差异。

另外，你随时可以运行：

```sh
prompt> ./scheduler.py -h
```

来查看所有参数，包括像 RR 时间片这样的设置项。
