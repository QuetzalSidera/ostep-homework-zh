# 概览

这个程序 `malloc.py` 用来帮助你理解一个简单内存分配器是如何工作的。

它支持的参数如下：

```sh
  -h, --help            show this help message and exit
  -s SEED, --seed=SEED  the random seed
  -S HEAPSIZE, --size=HEAPSIZE
  -b BASEADDR, --baseAddr=BASEADDR
  -H HEADERSIZE, --headerSize=HEADERSIZE
  -a ALIGNMENT, --alignment=ALIGNMENT
  -p POLICY, --policy=POLICY
  -l ORDER, --listOrder=ORDER
  -C, --coalesce
  -n OPSNUM, --numOps=OPSNUM
  -r OPSRANGE, --range=OPSRANGE
  -P OPSPALLOC, --percentAlloc=OPSPALLOC
  -A OPSLIST, --allocList=OPSLIST
  -c, --compute
```

一种典型用法是：让程序随机生成一些 `alloc/free` 操作，然后你来推导空闲链表会变成什么样。

例如：

```sh
prompt> ./malloc.py -S 100 -b 1000 -H 4 -a 4 -l ADDRSORT -p BEST -n 5
```

这表示：

- 堆大小 100 字节
- 起始地址 1000
- 每个分配块有 4 字节头部
- 按 4 字节对齐
- 空闲链表按地址排序
- 使用 `BEST FIT`
- 随机生成 5 个操作

加上 `-c` 后，程序会把每次分配或释放返回什么、空闲链表如何变化都算给你看。

例如第一步：

```sh
ptr[0] = Alloc(3)  returned 1004 (searched 1 elements)
Free List [ Size 1 ]:  [ addr:1008 sz:92 ]
```

意思是申请 3 字节成功，返回的用户地址是 1004（因为前面有 4 字节头部），而且按对齐规则分配后，剩下的空闲块从 1008 开始，大小 92。

如果你释放它，而没有打开合并（coalesce），空闲链表就会分成两段。

但如果加上 `-C`，程序会在释放时尝试把相邻空闲块合并起来。

这个模拟器很适合拿来比较不同策略的区别，比如：

- `-p BEST` / `WORST` / `FIRST`
- `-l ADDRSORT` / `SIZESORT+` / `SIZESORT-` / `INSERT-FRONT` / `INSERT-BACK`

另外，`-A` 很方便，因为它允许你自己指定一串操作，而不是依赖随机生成。例如：

```sh
-A +10,+10,+10,-0,-2
```

表示：

1. 分配 3 次，每次 10 字节
2. 释放第 0 次分配得到的块
3. 再释放第 2 次分配得到的块

然后观察空闲链表最后会长什么样。
