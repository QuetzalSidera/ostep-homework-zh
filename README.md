# OSTEP 作业仓库

这是一个 **OSTEP（Operating Systems: Three Easy Pieces）作业代码仓库的中文翻译版本**。

你可以把它理解成一本“操作系统练功房”：

- 原始的作业代码、目录结构和练习内容都保留着
- 各个作业目录下额外补充了中文说明文件 `README_ZhCn.md`
- 这样第一次接触 OSTEP 作业的同学，也能更轻松地看懂“这份作业到底要我干嘛”

简单说一句人话：

这个仓库不是在重写 OSTEP，而是在 **保留原始作业代码的基础上，为作业说明补上中文翻译与中文介绍**，方便中文读者学习和上手。

## 这个仓库是干嘛的

OSTEP 每一章后面通常都会附一些问题和练习，作者把这些练习统一称为 “homeworks”。这些作业的作用，就像打游戏里的训练关：

- 读完章节后，拿它巩固理解
- 通过模拟器亲眼看到操作系统机制如何运行
- 或者自己写一点代码，摸一摸真实系统行为

这里面的很多作业都基于小型模拟器。比如：

- 进程调度模拟器
- 页表与地址转换模拟器
- 文件系统状态变化模拟器
- RAID、SSD、AFS 之类的系统行为模拟器

这些模拟器有一个很贴心的共同特点：

- 你可以让它们随机出题
- 你也可以在自己做完之后，用 `-c` 让程序直接给答案

有点像一位不催作业、但随时愿意对答案的助教。

## 怎么使用这个仓库

最推荐的节奏是：

1. 先读 OSTEP 对应章节
2. 看章节末尾的问题
3. 进入对应作业目录
4. 先看该目录下的 `README.md` 或 `README_ZhCn.md`
5. 再运行模拟器或完成代码练习

例如：

```sh
prompt> git clone https://github.com/remzi-arpacidusseau/ostep-homework/
prompt> cd file-disks
prompt> ./disk.py -h
```

如果你在这个中文版本仓库里学习，那么建议优先看各目录下的 `README_ZhCn.md`。

## 目录说明

仓库大体按 OSTEP 的主题来分，可以粗略理解成这几大块：

- `cpu-*`：进程、调度、CPU 虚拟化
- `vm-*`：地址空间、分页、段式、页表、内存管理
- `threads-*`：线程、锁、条件变量、信号量、并发 Bug
- `file-*`：磁盘、RAID、文件系统、日志、SSD、数据一致性
- `dist-*`：分布式文件系统，如 AFS / NFS

每个目录通常都对应 OSTEP 的某一章或某一组相关章节。

## 这些 README 是怎么组织的

在这个中文翻译版本里：

- 原始英文说明一般仍然保留在 `README.md`
- 对应的中文说明保存在同目录下的 `README_ZhCn.md`

也就是说，你可以：

- 先看中文，快速建立理解
- 再对照英文，熟悉原始术语和表述

这种方式很适合刚入门时“先看明白”，也适合之后再回头做术语对应。

## Introduction

Chapter | What To Do
--------|-----------
[Introduction](http://www.cs.wisc.edu/~remzi/OSTEP/intro.pdf) | 暂无作业

## Virtualization

Chapter | What To Do
--------|-----------
[Abstraction: Processes](http://www.cs.wisc.edu/~remzi/OSTEP/cpu-intro.pdf) | 运行 [process-run.py](cpu-intro)
[Process API](http://www.cs.wisc.edu/~remzi/OSTEP/cpu-api.pdf) | 运行 [fork.py](cpu-api) 并写一些代码
[Direct Execution](http://www.cs.wisc.edu/~remzi/OSTEP/cpu-mechanisms.pdf) | 写一些代码
[Scheduling Basics](http://www.cs.wisc.edu/~remzi/OSTEP/cpu-sched.pdf) | 运行 [scheduler.py](cpu-sched)
[MLFQ Scheduling](http://www.cs.wisc.edu/~remzi/OSTEP/cpu-sched-mlfq.pdf) | 运行 [mlfq.py](cpu-sched-mlfq)
[Lottery Scheduling](http://www.cs.wisc.edu/~remzi/OSTEP/cpu-sched-lottery.pdf) | 运行 [lottery.py](cpu-sched-lottery)
[Multiprocessor Scheduling](http://www.cs.wisc.edu/~remzi/OSTEP/cpu-sched-multi.pdf) | 运行 [multi.py](cpu-sched-multi)
[Abstraction: Address Spaces](http://www.cs.wisc.edu/~remzi/OSTEP/vm-intro.pdf) | 写一些代码
[VM API](http://www.cs.wisc.edu/~remzi/OSTEP/vm-api.pdf) | 写一些代码
[Relocation](http://www.cs.wisc.edu/~remzi/OSTEP/vm-mechanism.pdf) | 运行 [relocation.py](vm-mechanism)
[Segmentation](http://www.cs.wisc.edu/~remzi/OSTEP/vm-segmentation.pdf) | 运行 [segmentation.py](vm-segmentation)
[Free Space](http://www.cs.wisc.edu/~remzi/OSTEP/vm-freespace.pdf) | 运行 [malloc.py](vm-freespace)
[Paging](http://www.cs.wisc.edu/~remzi/OSTEP/vm-paging.pdf) | 运行 [paging-linear-translate.py](vm-paging)
[TLBs](http://www.cs.wisc.edu/~remzi/OSTEP/vm-tlbs.pdf) | 写一些代码
[Multi-level Paging](http://www.cs.wisc.edu/~remzi/OSTEP/vm-smalltables.pdf) | 运行 [paging-multilevel-translate.py](vm-smalltables)
[Paging Mechanism](http://www.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys.pdf) | 运行 [mem.c](vm-beyondphys)
[Paging Policy](http://www.cs.wisc.edu/~remzi/OSTEP/vm-beyondphys-policy.pdf) | 运行 [paging-policy.py](vm-beyondphys-policy)
[Complete VM](http://www.cs.wisc.edu/~remzi/OSTEP/vm-complete.pdf) | 暂无作业

## Concurrency

Chapter | What To Do
--------|-----------
[Threads Intro](http://www.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf) | 运行 [x86.py](threads-intro)
[Thread API](http://www.cs.wisc.edu/~remzi/OSTEP/threads-api.pdf) | 运行 [threads-api](threads-api) 中的 C 代码
[Locks](http://www.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf) | 运行 [x86.py](threads-locks)
[Lock Usage](http://www.cs.wisc.edu/~remzi/OSTEP/threads-locks-usage.pdf) | 写一些代码
[Condition Variables](http://www.cs.wisc.edu/~remzi/OSTEP/threads-cv.pdf) | 运行 [threads-cv](threads-cv) 中的 C 代码
[Semaphores](http://www.cs.wisc.edu/~remzi/OSTEP/threads-sema.pdf) | 阅读并编写 [threads-sema](threads-sema) 中的代码
[Concurrency Bugs](http://www.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf) | 运行 [threads-bugs](threads-bugs) 中的 C 代码
[Event-based Concurrency](http://www.cs.wisc.edu/~remzi/OSTEP/threads-events.pdf) | 写一些代码

## Persistence

Chapter | What To Do
--------|-----------
[I/O Devices](http://www.cs.wisc.edu/~remzi/OSTEP/file-devices.pdf) | 暂无作业
[Hard Disk Drives](http://www.cs.wisc.edu/~remzi/OSTEP/file-disks.pdf) | 运行 [disk.py](file-disks)
[RAID](http://www.cs.wisc.edu/~remzi/OSTEP/file-raid.pdf) | 运行 [raid.py](file-raid)
[FS Intro](http://www.cs.wisc.edu/~remzi/OSTEP/file-intro.pdf) | 写一些代码
[FS Implementation](http://www.cs.wisc.edu/~remzi/OSTEP/file-implementation.pdf) | 运行 [vsfs.py](file-implementation)
[Fast File System](http://www.cs.wisc.edu/~remzi/OSTEP/file-ffs.pdf) | 运行 [ffs.py](file-ffs)
[Crash Consistency and Journaling](http://www.cs.wisc.edu/~remzi/OSTEP/file-journaling.pdf) | 运行 [fsck.py](file-journaling)
[Log-Structured File Systems](http://www.cs.wisc.edu/~remzi/OSTEP/file-lfs.pdf) | 运行 [lfs.py](file-lfs)
[Solid-State Disk Drives](http://www.cs.wisc.edu/~remzi/OSTEP/file-ssd.pdf) | 运行 [ssd.py](file-ssd)
[Data Integrity](http://www.cs.wisc.edu/~remzi/OSTEP/file-integrity.pdf) | 运行 [checksum.py](file-integrity) 并写一些代码
[Distributed Intro](http://www.cs.wisc.edu/~remzi/OSTEP/dist-intro.pdf) | 写一些代码
[NFS](http://www.cs.wisc.edu/~remzi/OSTEP/dist-nfs.pdf) | 写一些分析代码
[AFS](http://www.cs.wisc.edu/~remzi/OSTEP/dist-afs.pdf) | 运行 [afs.py](dist-afs)
