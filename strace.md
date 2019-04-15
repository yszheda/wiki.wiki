* [strace Wow Much Syscall](http://www.brendangregg.com/blog/2014-05-11/strace-wow-much-syscall.html)
* [5 simple ways to troubleshoot using Strace](http://hokstad.com/5-simple-ways-to-troubleshoot-using-strace)
* [手把手教你用Strace诊断问题](https://huoding.com/2015/10/16/474)
* [通过Strace定位故障原因](https://huoding.com/2013/10/06/288)
* [DevOps的三板斧](https://huoding.com/2013/01/26/215)
* [strace cheat sheet](https://blog.packagecloud.io/eng/2015/11/15/strace-cheat-sheet/)
* [Linux strace命令](http://www.cnblogs.com/ggjucheng/archive/2012/01/08/2316692.html)
* [How to Use `strace` to Trace the System Call in Linux](http://blog.csdn.net/wxqee/article/details/7644814)
* [Linux性能测试 strace命令](http://www.cnblogs.com/txw1958/archive/2012/07/26/linux-strace.html)
* [自助Linux之问题诊断工具strace](http://www.cnblogs.com/bangerlee/archive/2012/02/20/2356818.html)

* [5 simple ways to troubleshoot using Strace](http://hokstad.com/5-simple-ways-to-troubleshoot-using-strace)
* [如何使用strace+pstack利器分析程序性能](http://www.cnblogs.com/bangerlee/archive/2012/04/30/2476190.html)

* [Using strace and lsof to debug blocked processes](https://gist.github.com/tonyc/1384523)
* [Debugging utilities for Linux process hang issues?](https://stackoverflow.com/questions/3035134/debugging-utilities-for-linux-process-hang-issues)

* [How to know where a program is stuck in linux?](https://unix.stackexchange.com/questions/166541/how-to-know-where-a-program-is-stuck-in-linux)
```
strace -s 99 -ffp 12345
```

* [Describing `strace` command output](https://serverfault.com/questions/611841/describing-strace-command-output)

# multi-thread
* [Strace Multithreaded Program](https://stackoverflow.com/questions/10655868/strace-multithreaded-program)
* [Stracing to attach to a multi-threaded process](https://stackoverflow.com/questions/14694582/stracing-to-attach-to-a-multi-threaded-process)

# Trouble-shooting
## futex: EAGAIN (Resource temporarily unavailable)
* https://en.wikipedia.org/wiki/Futex
* https://linux.die.net/man/2/futex
* [Resource temporarily unavailable futex while strace'ing sqoop command](https://stackoverflow.com/questions/39920801/resource-temporarily-unavailable-futex-while-straceing-sqoop-command)
* [Debugging connection timeouts using strace?](https://superuser.com/questions/436250/debugging-connection-timeouts-using-strace)