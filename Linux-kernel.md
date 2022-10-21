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
* [《操作系统与存储：解析Linux内核全新异步IO引擎——io_uring设计与实现》（一）](https://zhuanlan.zhihu.com/p/334658432)
* [《操作系统与存储：解析Linux内核全新异步IO引擎——io_uring设计与实现》（二）](https://zhuanlan.zhihu.com/p/334763504)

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


## `madvise`
* https://linux.die.net/man/2/madvise


## `futex`
* http://man7.org/linux/man-pages/man2/futex.2.html
* [A futex overview and update](https://lwn.net/Articles/360699/)

* [Basics of Futexes](https://eli.thegreenplace.net/2018/basics-of-futexes/)

* [Why is a pthread mutex considered “slower” than a futex?](https://stackoverflow.com/questions/6364314/why-is-a-pthread-mutex-considered-slower-than-a-futex)
* [sem_wait not unblocking with EINTR](https://stackoverflow.com/questions/33853901/sem-wait-not-unblocking-with-eintr)
* [High system CPU usage when contending futex](https://stackoverflow.com/questions/13293452/high-system-cpu-usage-when-contending-futex)

## `epoll`
* [epoll详解](http://blog.chinaunix.net/uid-20937170-id-4206879.html)
* [Why is epoll faster than select?](https://stackoverflow.com/questions/17355593/why-is-epoll-faster-than-select/17355702#17355702)
* [What's the difference between epoll, poll, threadpool?](https://stackoverflow.com/questions/4093185/whats-the-difference-between-epoll-poll-threadpool)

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