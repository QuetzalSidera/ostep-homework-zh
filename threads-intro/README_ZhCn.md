# 概览

欢迎来到这个模拟器。它的目标很直接：帮助你通过“看线程是怎么交错执行的”，来真正理解线程。这个模拟器叫 `x86.py`。

它会模拟多个线程执行一小段汇编代码的过程。注意：操作系统本身为了切换线程而运行的那些代码并不会显示出来，所以你看到的只是用户代码之间的交错执行。

这里使用的是一个“简化版 x86”指令集。它保留了几个核心概念，足够我们做这份作业。

在这个简化版指令集里，有 4 个通用寄存器：

- `%ax`
- `%bx`
- `%cx`
- `%dx`

还有一个程序计数器 `PC`，以及一小组够用的指令。

下面是一个我们可以运行的简单程序：

```sh
.main
mov 2000, %ax   # get the value at the address
add $1, %ax     # increment it
mov %ax, 2000   # store it back
halt
```

这段代码并不难懂。第一条 `mov` 指令会把地址 `2000` 上的值读到寄存器 `%ax` 里。

在这个简化版 x86 中，地址可以写成下面几种形式：

- `2000`：数字本身就是地址
- `(%cx)`：括号里寄存器的内容就是地址
- `1000(%dx)`：数字加上寄存器内容组成地址
- `10(%ax,%bx)`：数字加上两个寄存器的值组成地址

如果要把值存回内存，也还是用 `mov`，只是参数顺序反过来：

```sh
mov %ax, 2000
```

`add` 也很好理解：把立即数 `$1` 加到第二个参数指定的寄存器上，也就是：

`%ax = %ax + 1`

所以整段程序的意思就是：

1. 从地址 2000 取值
2. 加 1
3. 再写回地址 2000

最后那个有点“假装自己很硬核”的 `halt` 指令，就是让当前线程停止。

现在来运行一下。假设上面的代码保存在文件 `simple-race.s` 中：

```sh
prompt> ./x86.py -p simple-race.s -t 1 

       Thread 0
1000 mov 2000, %ax
1001 add $1, %ax
1002 mov %ax, 2000
1003 halt

prompt> 
```

这里的参数含义是：

- `-p`：指定程序文件
- `-t 1`：指定线程数量为 1

还有一个中断间隔参数，它控制调度器多久会被唤醒一次并切到别的线程。不过在这里只有一个线程，所以这个参数不重要。

输出也很好理解：程序打印出每条将要执行的指令以及对应的程序计数器。这里我们假设每条指令只占 1 个字节，这在真实 x86 中并不成立，但为了模拟器简单，这么处理就行。

如果你想更详细地观察“机器状态”是怎么变化的，可以加一些追踪参数：

```sh
prompt> ./x86.py -p simple-race.s -t 1 -M 2000 -R ax,bx

 2000      ax    bx          Thread 0
    ?       ?     ?
    ?       ?     ?   1000 mov 2000, %ax
    ?       ?     ?   1001 add $1, %ax
    ?       ?     ?   1002 mov %ax, 2000
    ?       ?     ?   1003 halt
```

哎呀，这里全是问号。因为你忘了加 `-c`，也就是让程序帮你把答案算出来。

```sh
prompt> ./x86.py -p simple-race.s -t 1 -M 2000 -R ax,bx -c

 2000      ax    bx          Thread 0
    0       0     0
    0       0     0   1000 mov 2000, %ax
    0       1     0   1001 add $1, %ax
    1       1     0   1002 mov %ax, 2000
    1       1     0   1003 halt
```

这里：

- `-M 2000` 表示追踪内存地址 2000
- `-R ax,bx` 表示追踪寄存器 `%ax` 和 `%bx`

左边显示的是“右边那条指令执行之后”的内存/寄存器状态。比如在 `add` 执行后，`%ax` 变成了 1；在第二条 `mov` 执行后，地址 2000 里的值也变成了 1。

接下来还有几条你需要认识的新指令。先看一段循环代码：

```sh
.main
.top
sub  $1,%dx
test $0,%dx     
jgte .top         
halt
```

这里新出现了 `test` 指令。它会比较两个值，并设置一些隐含的“条件码”（可以理解成几个 1 bit 的小标志位），之后的跳转指令会根据这些条件码来决定要不要跳。

这里另一个新指令是 `jump`，比如 `jgte`，意思是“如果大于等于就跳转”。

还有一点别漏了：要让这段代码正常工作，`%dx` 初始值必须至少是 1。

所以运行方式如下：

```sh
prompt> ./x86.py -p loop.s -t 1 -a dx=3 -R dx -C -c
...
```

这里：

- `-a dx=3` 把 `%dx` 初值设为 3
- `-R dx` 追踪 `%dx`
- `-C` 追踪条件码

从输出里你会看到，`sub` 一次次把 `%dx` 减小。前几次 `test` 后，满足 `>=`、`>` 和 `!=`；直到最后 `%dx` 和 0 相等，跳转不再发生，程序最终停下。

现在来看更有意思的情况：多个线程同时运行，出现竞态条件。代码如下：

```sh
.main
.top
# critical section
mov 2000, %ax       # get the value at the address
add $1, %ax         # increment it
mov %ax, 2000       # store it back

# see if we're still looping
sub  $1, %bx
test $0, %bx
jgt .top

halt
```

这段代码的关键区会：

1. 读取地址 2000 的值
2. 加 1
3. 再写回去

后面的代码只是把 `%bx` 当作循环计数器，不断减 1，然后判断是否继续循环。

例如这样运行：

```sh
prompt> ./x86.py -p looping-race-nolock.s -t 2 -a bx=1 -M 2000 -c
...
```

你会看到两个线程各自运行一次，都把共享地址 2000 的值加了 1，所以最后结果是 2。

输出中的 `Halt;Switch` 表示某个线程已经停下，模拟器切换去运行另一个线程。

再来一个更刺激的版本：把中断频率调小，也就是更频繁地打断线程。比如：

```sh
prompt> ./x86.py -p looping-race-nolock.s -t 2 -a bx=1 -M 2000 -i 2
```

这样每个线程每执行 2 条指令就会被中断。于是两个线程可能会在“读出来但还没写回去”的时候互相穿插，竞态条件就更明显了。你可以想一想：这时 `memory[2000]` 最后会是多少？它本来又应该是多少？

这个模拟器支持的寄存器有：

- `%ax`
- `%bx`
- `%cx`
- `%dx`
- `PC`

它不支持栈，也没有函数调用/返回指令。

支持的指令如下：

```sh
mov immediate, register
mov memory, register
mov register, register
mov register, memory
mov immediate, memory

add immediate, register
add register1, register2
sub immediate, register
sub register1, register2

test immediate, register
test register, immediate
test register, register

jne
je
jlt
jlte
jgt
jgte

xchg register, memory

nop
```

说明：

- `immediate` 形如 `$数字`
- `memory` 可以是 `number`、`(reg)`、`number(reg)`、`number(reg,reg)`
- `register` 只能是 `%ax`、`%bx`、`%cx`、`%dx`

完整参数列表可以通过 `-h` 查看：

```sh
Usage: x86.py [options]
...
```

其中比较有用的包括：

- `-r`：让中断间隔随机化，范围在 1 到 `-i` 指定值之间
- `-L`：指定代码加载到地址空间中的哪个位置
- `-m`：指定地址空间大小（KB）
- `-S`：打印额外统计信息
- `-c`：在这个模拟器里主要用于配合追踪显示具体值

现在你已经掌握基本用法了。接下来就去看章节末尾的问题，继续研究竞态条件和相关机制吧。
