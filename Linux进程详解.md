## 进程
程序是指储存在外部存储(如硬盘)的一个可执行文件, 而进程是指处于执行期间的程序, 进程包括 `代码段(text section)` 和 `数据段(data section)`, 除了代码段和数据段外, 进程一般还包含打开的文件, 要处理的信号和CPU上下文等等. 

### 进程描述符
Linux进程使用 `struct task_struct` 来描述(include/linux/sched.h), 如下:
```c
struct task_struct {
	/*
	 * offsets of these are hardcoded elsewhere - touch with care
	 */
	volatile long state;	/* -1 unrunnable, 0 runnable, >0 stopped */
	unsigned long flags;	/* per process flags, defined below */
	int sigpending;
	mm_segment_t addr_limit;	/* thread address space:
					 	0-0xBFFFFFFF for user-thead
						0-0xFFFFFFFF for kernel-thread
					 */
	struct exec_domain *exec_domain;
	volatile long need_resched;
	unsigned long ptrace;

	int lock_depth;		/* Lock depth */

/*
 * offset 32 begins here on 32-bit platforms. We keep
 * all fields in a single cacheline that are needed for
 * the goodness() loop in schedule().
 */
	long counter;
	long nice;
	unsigned long policy;
	struct mm_struct *mm;
	int processor;
	...
}
```
Linux把所有的进程使用双向链表连接起来, 如下图(来源<Linux设计与实现>):
![](https://github.com/liexusong/myblog/blob/master/images/task_list.png)

Linux内核为了加快获取当前进程的的task_struct结构, 使用了一个技巧, 就是把task_struct放置在内核栈的栈底, 这样就可以通过 `esp寄存器` 快速获取到当前运行进程的task_struct结构. 如下图:
![](https://raw.githubusercontent.com/liexusong/myblog/master/images/task_stack.png)

获取当前运行进程的task_struct代码如下:
```c
static inline struct task_struct * get_current(void)
{
	struct task_struct *current;
	__asm__("andl %%esp,%0; ":"=r" (current) : "0" (~8191UL));
	return current;
 }
```

### 进程状态
进程描述符的state字段用于保存进程的当前状态, 进程的状态有以下几种:
* `TASK_RUNNING (运行)` -- 进程处于可执行状态, 在这个状态下的进程要么正在被CPU执行, 要么在等待执行(CPU被其他进程占用的情况下).
* `TASK_INTERRUPTIBLE (可中断等待)` -- 进程处于等待状态, 其在等待某些条件成立或者接收到某些信号, 进程会被唤醒变为运行状态.
* `TASK_UNINTERRUPTIBLE (不可中断等待)` -- 进程处于等待状态, 其在等待某些条件成立, 进程会被唤醒变为运行状态, 但不能被信号唤醒.
* `TASK_TRACED (被追踪)` -- 进程处于被追踪状态, 例如通过ptrace命令对进程进行调试.
* `TASK_STOPPED (停止)` -- 进程处于停止状态, 进程不能被执行. 一般接收到SIGSTOP, SIGTSTP, SIGTTIN, SIGTTOU信号进程会变成TASK_STOPPED状态.

个钟状态间的转换如下图:
![](https://raw.githubusercontent.com/liexusong/myblog/master/images/task_state.png)

### 进程的创建
在Linux系统中，进程的创建使用fork()系统调用，fork()调用会创建一个与父进程一样的子进程，唯一不同就是fork()的返回值，父进程返回的是子进程的进程ID，而子进程返回的是0。

Linux创建子进程时使用了`写时复制（Copy On Write）`，也就是创建子进程时使用的是父进程的内存空间，当子进程或者父进程修改数据时才会复制相应的内存页。

当调用fork()系统调用时会陷入内核空间并且调用sys_fork()函数，sys_fork()函数会调用do_fork()函数，代码如下(arch/i386/kernel/process.c)：
```c
asmlinkage int sys_fork(struct pt_regs regs)
{
	return do_fork(SIGCHLD, regs.esp, &regs, 0);
}
```