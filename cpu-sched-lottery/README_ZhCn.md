# 概览

这个程序叫 `lottery.py`，它可以帮助你理解“彩票调度器”（lottery scheduler）是怎么工作的。和前面的作业一样，运行方式分两步。

第一步，不加 `-c`，它只把题目给你，不直接告诉答案：

```sh
prompt> ./lottery.py -j 2 -s 0
...
Here is the job list, with the run time of each job: 
  Job 0 ( length = 8, tickets = 75 )
  Job 1 ( length = 4, tickets = 25 )

Here is the set of random numbers you will need (at most):
Random 511275
Random 404934
Random 783799
Random 303313
Random 476597
Random 583382
Random 908113
Random 504687
Random 281838
Random 755804
Random 618369
Random 250506
```

运行成这样时，模拟器会先给你随机生成一些任务。上面的例子里，两个任务的运行时间分别是 8 和 4，对应的彩票数分别是 75 和 25。程序还会给你一串随机数，你要用它们来手动判断：每一轮到底是谁中签、谁运行。

这些随机数都很大，所以你需要对“系统中的总票数”取模，也就是用 `%` 运算。中奖号码等于：

随机数 `%` 系统中的总票数

加上 `-c` 之后，程序就会把你应该算出来的过程完整展示出来：

```sh
prompt> ./lottery.py -j 2 -s 0 -c
...
** Solutions **
Random 511275 -> Winning ticket 75 (of 100) -> Run 1
  Jobs:  (  job:0 timeleft:8 tix:75 ) (* job:1 timeleft:4 tix:25 )
Random 404934 -> Winning ticket 34 (of 100) -> Run 0
  Jobs:  (* job:0 timeleft:8 tix:75 ) (  job:1 timeleft:3 tix:25 )
Random 783799 -> Winning ticket 99 (of 100) -> Run 1
  Jobs:  (  job:0 timeleft:7 tix:75 ) (* job:1 timeleft:3 tix:25 )
Random 303313 -> Winning ticket 13 (of 100) -> Run 0
  Jobs:  (* job:0 timeleft:7 tix:75 ) (  job:1 timeleft:2 tix:25 )
Random 476597 -> Winning ticket 97 (of 100) -> Run 1
  Jobs:  (  job:0 timeleft:6 tix:75 ) (* job:1 timeleft:2 tix:25 )
Random 583382 -> Winning ticket 82 (of 100) -> Run 1
  Jobs:  (  job:0 timeleft:6 tix:75 ) (* job:1 timeleft:1 tix:25 )
--> JOB 1 DONE at time 6
Random 908113 -> Winning ticket 13 (of 75) -> Run 0
  Jobs:  (* job:0 timeleft:6 tix:75 ) (  job:1 timeleft:0 tix:--- )
Random 504687 -> Winning ticket 12 (of 75) -> Run 0
  Jobs:  (* job:0 timeleft:5 tix:75 ) (  job:1 timeleft:0 tix:--- )
Random 281838 -> Winning ticket 63 (of 75) -> Run 0
  Jobs:  (* job:0 timeleft:4 tix:75 ) (  job:1 timeleft:0 tix:--- )
Random 755804 -> Winning ticket 29 (of 75) -> Run 0
  Jobs:  (* job:0 timeleft:3 tix:75 ) (  job:1 timeleft:0 tix:--- )
Random 618369 -> Winning ticket 69 (of 75) -> Run 0
  Jobs:  (* job:0 timeleft:2 tix:75 ) (  job:1 timeleft:0 tix:--- )
Random 250506 -> Winning ticket 6 (of 75) -> Run 0
  Jobs:  (* job:0 timeleft:1 tix:75 ) (  job:1 timeleft:0 tix:--- )
--> JOB 0 DONE at time 12
```

从这个执行轨迹里你可以看到，你要做的事情其实很直接：

1. 用随机数算出中奖票号。
2. 根据中奖票号，判断是哪一个任务中奖。
3. 让那个任务运行一个时间片。
4. 重复这个过程，直到所有任务都运行完。

说白了，就是你手动扮演一次彩票调度器。

为了把过程说得更清楚一些，我们来看看上面例子中的第一次调度决策。此时系统里有两个任务：

- 任务 0：运行时间 8，彩票 75 张
- 任务 1：运行时间 4，彩票 25 张

第一组随机数是 `511275`。系统里总票数是 100，所以：

`511275 % 100 = 75`

于是中奖票号就是 75。

接下来你从任务列表头开始数票：

- 任务 0 拥有 75 张票，对应编号 0 到 74，所以它没中。
- 下一张票 75 落在任务 1 身上，所以任务 1 中签。

于是它运行一个时间片。程序输出里就是这样显示的：

```sh
Random 511275 -> Winning ticket 75 (of 100) -> Run 1
  Jobs:  (  job:0 timeleft:8 tix:75 ) (* job:1 timeleft:4 tix:25 )
```

第一行是本轮发生了什么，第二行则把整个任务队列列出来，`*` 表示这一轮被选中的任务。

模拟器还提供了其他一些选项，大多都比较直观。尤其值得一提的是 `-l` 或 `--jlist`，它允许你不使用随机任务，而是自己精确指定任务和彩票数：

```sh
prompt> ./lottery.py -h
Usage: lottery.py [options]

Options:
  -h, --help            
      show this help message and exit
  -s SEED, --seed=SEED  
      the random seed
  -j JOBS, --jobs=JOBS  
      number of jobs in the system
  -l JLIST, --jlist=JLIST
      instead of random jobs, provide a comma-separated list
      of run times and ticket values (e.g., 10:100,20:100
      would have two jobs with run-times of 10 and 20, each
      with 100 tickets)
  -m MAXLEN, --maxlen=MAXLEN
      max length of job
  -T MAXTICKET, --maxtick=MAXTICKET
      maximum ticket value, if randomly assigned
  -q QUANTUM, --quantum=QUANTUM
      length of time slice
  -c, --compute
      compute answers for me
```
