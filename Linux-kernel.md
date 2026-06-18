# References
* [The Linux Kernel documentation](https://01.org/linuxgraphics/gfx-docs/drm/index.html)

* [The Linux Kernel Module Programming Guide](https://linux.die.net/lkmpg/index.html)

# Interrupt
* https://notes.shichao.io/lkd/ch7/
* https://notes.shichao.io/lkd/ch8/

* **split interrupt handling**


# 启动参数
* [Linux操作系统内核启动参数详细解析](https://yq.aliyun.com/articles/134701)

# vDSO
* http://man7.org/linux/man-pages/man7/vdso.7.html
* http://lwn.net/Articles/446528/
* https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_MRG/1.3/html/Realtime_Reference_Guide/sect-Realtime_Reference_Guide-System_calls-Virtual_dynamic_shared_object.html
* http://www.linuxjournal.com/content/creating-vdso-colonels-other-chicken

# Address Space Layout Randomisation (ASLR)
* https://en.wikipedia.org/wiki/Address_space_layout_randomization
* [How do ASLR and DEP work?](https://security.stackexchange.com/questions/18556/how-do-aslr-and-dep-work)
* [How ASLR protects Linux systems from buffer overflow attacks](https://www.networkworld.com/article/3331199/what-does-aslr-do-for-linux.html)

## Related issues
* https://github.com/presidento/syslog-ng/commit/f7d378830433387a5346c8abe4fbdcd71cbd1304

# zero copy
* [Zero Copy I: User-Mode Perspective](https://www.linuxjournal.com/article/6345?page=0,1)
* [浅谈 Linux下的零拷贝机制](https://www.jianshu.com/p/e76e3580e356)

# IO
## io_uring

* [Magic Buffers and io_uring Registered Buffers](https://www.mindfruit.co.uk/posts/2025/10/magic-buffers-and-io-uring-write-fixed/)

---

### [《操作系统与存储：解析Linux内核全新异步IO引擎——io_uring设计与实现》（一）](https://zhuanlan.zhihu.com/p/334658432)

#### 过往同步IO接口

* `read`/`write`
* `pread`/`pwrite`：保证多线程`lseek`原子性。执行单个`pread`或`pwrite`系统调用的成本要低于执行`lseek`和`read`/`write`两个系统调用（当然，相对地，执行实际IO的开销通常要远大于执行系统调用，系统调用的性能优势作用有限）。
* Scatter-Gather IO：`readv`/`writev`
* `preadv`/`pwritev`
* 带标志位集合的IO：`preadv2`/`pwritev2` 能设置本次IO的标志，比如RWF_DSYNC、RWF_HIPRI、RWF_SYNC、RWF_NOWAIT、RWF_APPEND。

#### 异步IO：AIO

##### AIO的缺陷
* AIO不支持缓存操作 -> 写文件性能差
* 仅支持direct IO。不能借助文件系统缓存来缓存当前的IO请求，还存在size对齐（直接操作磁盘，所有写入内存块数量必须是文件系统块大小的倍数，而且要与内存页大小对齐。）等
* 仍然可能被阻塞。语义不完备。
* 拷贝开销大。
* API不友好。每一个IO至少需要两次系统调用才能完成（submit和wait-for-completion)
* 系统调用开销大。

##### io_uring的设计

###### 解决“拷贝开销大”的问题
kernel space与user space共享ring buffer (producer-consumer)：
* 提交、完成请求时节省应用和内核之间的内存拷贝
* 使用 SQPOLL 高级特性时，应用程序无需调用系统调用
* 无锁操作，用memory ordering实现同步，通过几个简单的头尾指针的移动就可以实现快速交互。

##### io_uring的关键流程

```cpp
#include <linux/io_uring.h>

int io_uring_setup(u32 entries, struct io_uring_params *p);

int io_uring_enter(unsigned int fd, unsigned int to_submit,
                   unsigned int min_complete, unsigned int flags,
                   sigset_t *sig);

int io_uring_register(unsigned int fd, unsigned int opcode,
                      void *arg, unsigned int nr_args);
```

### [《操作系统与存储：解析Linux内核全新异步IO引擎——io_uring设计与实现》（二）](https://zhuanlan.zhihu.com/p/334763504)

#### 高级特性
##### Fixed Files模式
##### Fixed Buffers模式
##### Polled IO模式

---

---

### [From epoll to io_uring’s Multishot Receives — Why 2025 Is the Year We Finally Kill the Event Loop](https://codemia.io/blog/path/From-epoll-to-iourings-Multishot-Receives--Why-2025-Is-the-Year-We-Finally-Kill-the-Event-Loop)

#### A Brief History of Linux Async I/O: From select() to io_uring
##### The Era of `select()` and `poll()`: Early Event Loops

O(n) complexity

##### `epoll`: Solving the c10k Problem with O(1) Scalability

* `epoll`’s wait cost depends mainly on the number of **active** events, not the total number of watched descriptors.
* `epoll` provides flexibility with **edge-triggered** vs **level-triggered** modes and one-shot notifications.
* `epoll` essentially embodies the classic reactor pattern.
* `epoll` still involves syscall overhead for each event notification and subsequent I/O operation (you typically get an epoll event, then must call read()/write()), and it doesn’t natively handle disk I/O or other non-socket sources (those often still needed separate threads or Linux AIO).

##### Linux AIO (posix AIO)

It only worked for direct-access file I/O (O_DIRECT) and had no support for regular buffered I/O or sockets.

#### io_uring: A Modern Async I/O Framework

`io_uring` provides a pair of ring buffers – a Submission Queue (SQ) and Completion Queue (CQ) – shared between user-space and kernel.

* By using shared memory rings, it avoids unnecessary copy and kernel-user transitions for each event.
* `io_uring` improves performance by enabling **fewer syscalls, better batching, zero-copy buffers, and kernel-side polling**.

#### io_uring’s Multishot Receives: How They Work and Why They’re a Game Changer

##### Multishot Accept

`io_uring_prep_multishot_accept()`

##### Multishot Receive

`io_uring_prep_recv_multishot()`

#### Why 2025 Signals the End of the Traditional Event Loop


---

---

### [Zero-Copy I/O: From sendfile to io_uring – Evolution and Impact on Latency in Distributed Logs](https://codemia.io/blog/path/Zero-Copy-IO-From-sendfile-to-iouring--Evolution-and-Impact-on-Latency-in-Distributed-Logs)

---

## `epoll`

* [epoll详解](http://blog.chinaunix.net/uid-20937170-id-4206879.html)
* [Why is epoll faster than select?](https://stackoverflow.com/questions/17355593/why-is-epoll-faster-than-select/17355702#17355702)
* [What's the difference between epoll, poll, threadpool?](https://stackoverflow.com/questions/4093185/whats-the-difference-between-epoll-poll-threadpool)

* [I/O Multiplexing (select vs. poll vs. epoll/kqueue)](https://nima101.github.io/io_multiplexing)

# Memory

---

[A Friendly Tour of Process Memory on Linux](https://www.0xkato.xyz/linux-process-memory/)

## `mmap`, without the fog

* ASLR (Address Space Layout Randomization): places mappings at randomized locations to make exploits harder.

* Anonymous memory is not tied to a file and starts as zeros.
* File mappings mirror file contents.

* `MAP_FIXED` means exactly here and it overwrites anything already mapped at that address.
* `MAP_FIXED_NOREPLACE`: Ask for an exact address and fail if something is already there. Safer than overwriting.

## The first touch

### stack guard

## Copy on write with `fork()` and `MAP_PRIVATE`

Things you will also run into:

* `for`k then `execve`. The child replaces its whole address space soon after. That avoids most CoW work.
* `vfork`. The child runs in the parent’s address space until it calls `exec` or `_exit`. The parent waits. Do not touch memory in the child.
* `clone` with `CLONE_VM`. This makes a thread. One address space. No copy.
* `MAP_SHARED`. Writes go to the shared page and to the file or shmem. No CoW.
* `MADV_DONTFORK`. Leave this mapping out of the child.
* `MADV_WIPEONFORK`. The child sees zeros for this mapping.
* Transparent huge pages. Breaking CoW on a huge page may split it first. Small extra cost.

## Changing rights, and the little pause you feel

* JITs and loaders flip a region from writable to executable after codegen which is W^X.
* W^X: Write xor Execute is a policy. A page is never writable and executable at the same time.

there are two layers of permission checks:
1. Filesystem or mount policy like `noexec`
2. Page permissions like `PROT_EXEC`

## Seeing what’s really mapped

* `/proc/<pid>/maps` shapes: addresses, rights, file names
* `/proc/<pid>/smaps` and `smaps_rollup` add per region accounting like how much is resident which is RSS, private vs shared, and whether huge pages were used like `AnonHugePages` and `FilePmdMapped`
* `/proc/<pid>/pagemap`
* `/proc/kpagecount`
* `/proc/kpageflags`

## When your page suddenly gets bigger

* THP (Transparent Huge Pages) automatically try to use larger pages for performance when safe.

## Dirty‑tracking in userspace, without racing the kernel

* avoids walking every PTE and avoids the classic race where a page is dirtied while you were looking.
* `PAGEMAP_SCAN`: An ioctl that scans a virtual range for pages with properties like written since last protect and can also apply write protect in the same step.

## The TLB, and why `mprotect` costs a little

* `PCID`: Process Context Identifiers tag TLB entries so switching page tables does not flush everything.
* `INVPCID`: Allows targeted invalidation of TLB entries for a given tag without switching to it.
* `INVLPG`: A privileged instruction that invalidates TLB entries for the page containing a given address in the current address space tag.

## Meltdown, and why the kernel sometimes switches maps on entry

Page Table Isolation - PTI: keeps a reduced userspace view without normal kernel data mapped and a full kernel view used while in the kernel.
* Cost: More page table switches, different TLB sharing behavior, and a small memory bump for extra top level tables and the per CPU entry area.

## When things go sideways (and what that usually means)

* `mmap` → `EINVAL` often a misaligned file offset which must be page aligned or an impossible flag combo
* `mmap` → `ENOMEM` you may be out of virtual space or VMA count or you hit strict overcommit
* Store to a file mapping → `SIGBUS` you walked past EOF. The VMA existed, the data did not
* `mprotect(PROT_EXEC)` → `EACCES` could be a noexec mount or a W^X policy
* Big `malloc` creates a new line in maps your allocator used `mmap` for that size
* RSS balloons after `fork()` copy on write did its job and you wrote to lots of shared pages
* Accidentally clobbered a mapping you probably used `MAP_FIXED`. Prefer `MAP_FIXED_NOREPLACE` to fail instead of overwrite

## A small checklist to keep nearby

* Need memory now. `mmap` anonymous with `PROT_READ|PROT_WRITE` and `MAP_PRIVATE|MAP_ANONYMOUS`
* Generating code. Keep W^X. Write bytes then `mprotect(PROT_READ|PROT_EXEC)`
* Mapping a file. offset must be page aligned. Touching beyond real `EOF` is `SIGBUS`
* Lots of major faults. Nudge the kernel with `MADV_WILLNEED` or touch earlier. Watch page cache and storage
* Where did memory go. Start with `/proc/<pid>/smaps_rollup` then `/proc/<pid>/maps`
* Forking big processes. Expect CoW. RSS grows as you write. Consider `exec` in the child for heavy work
* Latency sensitive. Consider THP or mTHP where it helps. `mlock` hot sets. Watch your TLB behavior

---

# `rseq` (Restartable Sequences)

* [Restartable Sequences](https://justine.lol/rseq/)

# System call
## `exec`
* [Please explain exec() function and its family](https://stackoverflow.com/questions/4204915/please-explain-exec-function-and-its-family)
* [source code for execve() and fork() [closed]](https://stackoverflow.com/questions/4689189/source-code-for-execve-and-fork)
* [source code for execve()](https://stackoverflow.com/questions/4689724/source-code-for-execve)

## `brk`
* [[!] What does brk( ) system call do?](https://stackoverflow.com/questions/6988487/what-does-brk-system-call-do)
* [brk() - Unix, Linux System Call](http://www.tutorialspoint.com/unix_system_calls/brk.htm)
* [Linux中brk()系统调用,sbrk(),mmap(),malloc(),calloc()的异同](http://blog.csdn.net/kobbee9/article/details/7397010)


## `mmap` / `mmap2`
* http://man7.org/linux/man-pages/man2/mmap2.2.html
* [Linux mmap内存映射](http://blog.csdn.net/kickxxx/article/details/8754738)

* [The Death of the Page Cache? From mmap() to NVMe-ZNS and User-Space File Systems](https://codemia.io/blog/path/The-Death-of-the-Page-Cache-From-mmap-to-NVMe-ZNS-and-User-Space-File-Systems)

## `madvise`
* https://linux.die.net/man/2/madvise


## `futex`
* http://man7.org/linux/man-pages/man2/futex.2.html
* [A futex overview and update](https://lwn.net/Articles/360699/)

* [Basics of Futexes](https://eli.thegreenplace.net/2018/basics-of-futexes/)

* [Why is a pthread mutex considered “slower” than a futex?](https://stackoverflow.com/questions/6364314/why-is-a-pthread-mutex-considered-slower-than-a-futex)
* [sem_wait not unblocking with EINTR](https://stackoverflow.com/questions/33853901/sem-wait-not-unblocking-with-eintr)
* [High system CPU usage when contending futex](https://stackoverflow.com/questions/13293452/high-system-cpu-usage-when-contending-futex)


## `sched_yield`
* https://linux.die.net/man/2/sched_yield
* [Behavior of sched_yield](https://stackoverflow.com/questions/6357080/behavior-of-sched-yield)
* [What does sched_yield do in this case?](https://stackoverflow.com/questions/16216683/what-does-sched-yield-do-in-this-case)
* [sched_yield()函数 高级进程管理](http://blog.csdn.net/magod/article/details/7265555)
* [hadoop集群System Cpu消耗过高问题分析 by 杂货店店长](http://blogs.360.cn/360xitong/2013/03/26/hadoop%E9%9B%86%E7%BE%A4system-cpu%E6%B6%88%E8%80%97%E8%BF%87%E9%AB%98%E9%97%AE%E9%A2%98%E5%88%86%E6%9E%90-by-%E6%9D%82%E8%B4%A7%E5%BA%97%E5%BA%97%E9%95%BF/)
* [Alternative to sched_yield()](https://bytefreaks.net/programming-2/c-programming-2/alternative-to-sched_yield)

## `sleep`
* https://linux.die.net/man/3/sleep
* [How does sleep system call works?](https://superuser.com/questions/866029/how-does-sleep-system-call-works)

## memory barrier
* [Linux内核同步机制之（三）：memory barrier](http://www.wowotech.net/kernel_synchronization/memory-barrier.html)

* [[技术干货]ARM64内核源码解读](https://zhuanlan.zhihu.com/p/527184125)

# swap

* [Modernizing swapping: introducing the swap table](https://lwn.net/SubscriberLink/1056405/e728d95dd16f5e1b/)

# module
* [TQ2440加载Hello world驱动模块](http://www.cnblogs.com/wanyao/archive/2011/11/21/2257628.html)
* [ubuntu/debian 模块加载方式](http://blog.csdn.net/hunanchenxingyu/article/details/38867931)
* [Howto: Build Linux Kernel Module Against Installed Kernel w/o Full Kernel Source Tree](https://www.cyberciti.biz/tips/build-linux-kernel-module-against-installed-kernel-source-tree.html)
* [Building a Linux kernel module without the exact kernel headers](https://glandium.org/blog/?p=2664)

## Module.symvers
* [What is the purpose of "Module.symvers" in Linux?](https://www.quora.com/What-is-the-purpose-of-Module-symvers-in-Linux)

# __aeabi_unwind_cpp_pr0
* https://stackoverflow.com/questions/9561481/error-linking-to-libgcc-a-when-cross-compiling-for-android-but-symbols-exists


# DRM
* https://en.wikipedia.org/wiki/Direct_Rendering_Manager
* [Linux DRM KMS 驱动简介](https://blog.csdn.net/yangkuanqaz85988/article/details/48689521)
* [Linux DRM Graphic 显示简单介绍](https://blog.csdn.net/yangkuanqaz85988/article/details/48657615)
* [Linux graphic subsytem(1)_概述](http://www.wowotech.net/graphic_subsystem/graphic_subsystem_overview.html)
* [Linux graphic subsystem(2)_DRI介绍](http://www.wowotech.net/linux_kenrel/dri_overview.html)

# realtime
* https://www.litmus-rt.org/
* https://en.wikipedia.org/wiki/Xenomai
* https://en.wikipedia.org/wiki/RTAI

* [Performance Comparison of VxWorks, Linux, RTAI, and Xenomai](https://sites.google.com/site/nylon7wiki/rtai_study/paper/number1)

## PREEMPT_RT
* [[!] A realtime preemption overview](https://lwn.net/Articles/146861/)
* https://rt.wiki.kernel.org/index.php/Frequently_Asked_Questions
* https://rt.wiki.kernel.org/index.php/Publications


# multi-cores
* [Can we run the linux kernel on specific cores in a Multi-core CPU?](https://stackoverflow.com/questions/50313703/can-we-run-the-linux-kernel-on-specific-cores-in-a-multi-core-cpu)



# clean linux kernel
## Ubuntu
* [ubuntu清除多余内核](http://www.cnblogs.com/xiangzi888/archive/2012/03/18/2404926.html)
* [清理Ubuntu系统的缓存、垃圾、多余内核](http://tieba.baidu.com/p/2581554643?traceid=)
* [清理ubuntu多余的内核](http://blackboy51.blog.163.com/blog/static/511359122010923883738/)



# Trouble shooting
## error, forbidden warning
* [关闭error, forbidden warning](http://blog.csdn.net/ppt060984/article/details/17371731)：`kernel/scripts/gcc-wrapper.py`中注释掉`interpret_warning(line)`