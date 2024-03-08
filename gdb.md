# References
* [100个gdb小技巧](https://wizardforcel.gitbooks.io/100-gdb-tips/content/)
* [Debugging with GDB Introduction](https://azeria-labs.com/debugging-with-gdb-introduction/)


* [GNU GDB Debugger Command Cheat Sheet](http://www.yolinux.com/TUTORIALS/GDB-Commands.html)

# pid
* [How does one obtain the pid of the currently debugged process in gdb?](https://stackoverflow.com/questions/36704270/how-does-one-obtain-the-pid-of-the-currently-debugged-process-in-gdb)

```
(gdb) info inferior
```

# breakpoint

* [How to set breakpoints on future shared libraries with a command flag](https://stackoverflow.com/questions/100444/how-to-set-breakpoints-on-future-shared-libraries-with-a-command-flag)

```
set breakpoint pending on
```

## conditional breakpoint
* [How do I set a conditional breakpoint in gdb, when char* x points to a string whose value equals “hello”?](https://stackoverflow.com/questions/4183871/how-do-i-set-a-conditional-breakpoint-in-gdb-when-char-x-points-to-a-string-wh)
* [GDB: break if variable equal value](https://stackoverflow.com/questions/14390256/gdb-break-if-variable-equal-value)

## break at assersion
* [gdb Breakpoint on assert on in multithreaded C program](https://stackoverflow.com/questions/39399227/gdb-breakpoint-on-assert-on-in-multithreaded-c-program)
```
(gdb) b __assert_fail@plt
```

* [Assertions should be more debugger-oriented](https://nullprogram.com/blog/2022/06/26/)

```cpp
#ifdef DEBUG
#  if __GNUC__
#    define assert(c) if (!(c)) __builtin_trap()
#  elif _MSC_VER
#    define assert(c) if (!(c)) __debugbreak()
#  else
#    define assert(c) if (!(c)) *(volatile int *)0 = 0
#  endif
#else
#  define assert(c)
#endif
```

* [__builtin_trap: when to use it?](https://stackoverflow.com/questions/35734759/builtin-trap-when-to-use-it)

* [C/C++调试技巧-debugbreak](http://aicdg.com/debugbreak/)

## break at exit
* [C++ Program quits unexpectedly, how do I debug this with gdb?](https://stackoverflow.com/questions/3830853/c-program-quits-unexpectedly-how-do-i-debug-this-with-gdb)

```
(gdb) break exit
```

* [setting a gdb exit breakpoint not working?](https://stackoverflow.com/questions/1780765/setting-a-gdb-exit-breakpoint-not-working)


# watch point
* [Is it possible to set a gdb watchpoint programmatically?](https://stackoverflow.com/questions/8941711/is-it-possible-to-set-a-gdb-watchpoint-programmatically)
* [Debugging in AMD64 64-bit Mode in Theory](http://x86asm.net/articles/debugging-in-amd64-64-bit-mode-in-theory/)

# catch exception

* https://sourceware.org/gdb/onlinedocs/gdb/Set-Catchpoints.html

```
(gdb) catch throw
```

* [How to break when a specific exception type is thrown in GDB?](https://stackoverflow.com/questions/6835728/how-to-break-when-a-specific-exception-type-is-thrown-in-gdb)

* [How to remove catchpoint in gdb](https://stackoverflow.com/questions/31069780/how-to-remove-catchpoint-in-gdb)

## catch `std::bad_alloc`
* [Tip of the day: Finding the source of a bad_alloc exception](http://agateau.com/2009/tip-of-the-day-finding-the-source-of-a-bad_alloc-exception/)

```
b 'std::bad_alloc::bad_alloc()'
```

## syscall
```
(gdb) catch syscall mmap
```

* [为系统调用设置catchpoint](https://wizardforcel.gitbooks.io/100-gdb-tips/catch-syscall.html)
* [Examining mmaped addresses using GDB](https://stackoverflow.com/questions/654393/examining-mmaped-addresses-using-gdb)


# type cast
* [Why gdb casting is not working?](https://stackoverflow.com/questions/4594395/why-gdb-casting-is-not-working)

```
(gdb) p ('MyScope::MyClass'*) ptr;
```


# Memory
* [Using GNU's GDB Debugger: Memory Layout And The Stack](http://dirac.org/linux/gdb/02a-Memory_Layout_And_The_Stack.php)
* [gdb调试查看链表内存分配](http://blog.163.com/cailing_07@126/blog/static/339150872011930104839149/)
## Heap
* [How to set up gdb to scan through heap memory?](https://unix.stackexchange.com/questions/193862/how-to-set-up-gdb-to-scan-through-heap-memory)


```
(gdb) call malloc_stats()
Arena 0:
system bytes     =     135168
in use bytes     =         96
Total (incl. mmap):
system bytes     =     135168
in use bytes     =         96
max mmap regions =          0
max mmap bytes   =          0

(gdb) call malloc_info(0, stdout)
<malloc version="1">
<heap nr="0">
<sizes>
<unsorted from="1228788" to="1229476" total="3917678" count="3221220448"/>
</sizes>
<total type="fast" count="0" size="0"/>
<total type="rest" count="3221220448" size="3917678"/>
<system type="current" size="135168"/>
<system type="max" size="135168"/>
<aspace type="total" size="135168"/>
<aspace type="mprotect" size="135168"/>
</heap>
<total type="fast" count="0" size="0"/>
<total type="rest" count="3221220448" size="3917678"/>
<system type="current" size="135168
/>
<system type="max" size="135168
/>
<aspace type="total" size="135168"/>
<aspace type="mprotect" size="135168"/>
</malloc>
```
* [Examining C/C++ Heap memory statistics in gdb](https://stackoverflow.com/questions/2564752/examining-c-c-heap-memory-statistics-in-gdb)
* [How to use malloc_stats in C program on Linux](https://stackoverflow.com/questions/13280714/how-to-use-malloc-stats-in-c-program-on-linux)
* https://sourceware.org/git/?p=glibc.git;a=blob;f=malloc/malloc.c;h=558e8bab0ab3808ec9f5b569ca62863ef4651b27;hb=HEAD#l6323


# env
* [Finding environment variables with gdb, to exploit a buffer overflow](https://security.stackexchange.com/questions/13194/finding-environment-variables-with-gdb-to-exploit-a-buffer-overflow)


# step

```
# step out
(gdb) fin
```

* [How to step-into, step-over and step-out with GDB?](https://unix.stackexchange.com/questions/297982/how-to-step-into-step-over-and-step-out-with-gdb)
* [Step out of current function with gdb](https://stackoverflow.com/questions/24712690/step-out-of-current-function-with-gdb)

# debug shared library
* [gdb: how to set breakpoints on future shared libraries with a --command flag](https://stackoverflow.com/questions/100444/gdb-how-to-set-breakpoints-on-future-shared-libraries-with-a-command-flag)

# deadlock
* [一个 Linux 上分析死锁的简单方法](https://www.ibm.com/developerworks/cn/linux/l-cn-deadlock/index.html)
* [嵌入式 GDB调试死锁示例](http://www.cnblogs.com/lidabo/p/5384025.html)


# multi-threaded
* [How do I enable reverse debugging on a multi-threaded program?](https://stackoverflow.com/questions/7517236/how-do-i-enable-reverse-debugging-on-a-multi-threaded-program)
* [reverse-step multithread error](https://stackoverflow.com/questions/6625486/reverse-step-multithread-error)

* [gdb: 5.5.2 Non-Stop Mode](http://www.sourceware.org/gdb/onlinedocs/gdb/Non_002dStop-Mode.html#Non_002dStop-Mode)
* [cuda-gdb hangs](https://devtalk.nvidia.com/default/topic/528726/cuda-gdb/cuda-gdb-hangs/)

* [View A Backtrace For All Threads With GDB](https://www.fayewilliams.com/2015/05/05/view-a-backtrace-for-all-threads-with-gdb/)
```
(gdb) thread apply all bt
```

# multi process
* [gdb break when entering child process](https://stackoverflow.com/questions/43882101/gdb-break-when-entering-child-process)

```
set follow-fork-mode child
```

* [Gdb调试多进程程序](https://www.cnblogs.com/zhenjing/archive/2011/06/01/gdb_fork.html)

# debug fork
* https://sourceware.org/gdb/onlinedocs/gdb/Forks.html
* [GDB backtrace on child process](https://stackoverflow.com/questions/9551779/gdb-backtrace-on-child-process)
* [gdb break when entering child process](https://stackoverflow.com/questions/43882101/gdb-break-when-entering-child-process)
* [gdb debugging process after exec call](https://stackoverflow.com/questions/28789458/gdb-debugging-process-after-exec-call)

# core
* [Using gdb to look at core files](https://web.eecs.umich.edu/~sugih/pointers/gdb_core.html)
* [Core dump file analysis](https://stackoverflow.com/questions/5115613/core-dump-file-analysis)

* http://en.linuxreviews.org/HOWTO_enable_core-dumps
* https://stackoverflow.com/questions/2919378/how-to-enable-core-dump-in-my-linux-c-program

```
ulimit -c unlimited
```

# dump memory to file
* [10.19 Copy Between Memory and a File](https://sourceware.org/gdb/onlinedocs/gdb/Dump_002fRestore-Files.html)
* [Gdb dump memory in specific region, save formatted output into a file](https://stackoverflow.com/questions/16095948/gdb-dump-memory-in-specific-region-save-formatted-output-into-a-file)

# log
```
(gdb) set logging on
Copying output to gdb.txt
(gdb) set logging off
Done logging to gdb.txt
```

* [How to dump the entire GDB session to a file, including commands I type and their output?](https://stackoverflow.com/questions/1707167/how-to-dump-the-entire-gdb-session-to-a-file-including-commands-i-type-and-thei)

* [How to include GDB commands in logging file?](https://stackoverflow.com/questions/37530271/how-to-include-gdb-commands-in-logging-file)

```
# Record command
(gdb) set trace-commands on
```

# user-defined commands

* [Multiple commands in gdb separated by some sort of delimiter ';'?](https://stackoverflow.com/questions/1262639/multiple-commands-in-gdb-separated-by-some-sort-of-delimiter)

```
(gdb) define fn
> finish
> next
> end
```


# print
* [Print multiple variables with one command in GDB](https://stackoverflow.com/questions/1882857/print-multiple-variables-with-one-command-in-gdb)

```
print {var1,var2,var3,var4}
```

# build id
* https://sourceware.org/gdb/current/onlinedocs/gdb/Separate-Debug-Files.html
* [当debug信息单独存放为一个文件时使用gdb调试CoreDump](https://blog.csdn.net/caspiansea/article/details/45767613)
* [How to generate gcc debug symbol outside the build target?](https://stackoverflow.com/questions/866721/how-to-generate-gcc-debug-symbol-outside-the-build-target)


```
objcopy --only-keep-debug "${tostripfile}" "${debugdir}/${debugfile}"
strip --strip-debug --strip-unneeded "${tostripfile}"
objcopy --add-gnu-debuglink="${debugdir}/${debugfile}" "${tostripfile}"
```

# tui
* [How can I scroll back in GDB's command window in the TUI mode?](https://stackoverflow.com/questions/9257085/how-can-i-scroll-back-in-gdbs-command-window-in-the-tui-mode)
* [How to clear console in gdb while in TUI](https://stackoverflow.com/questions/42282955/how-to-clear-console-in-gdb-while-in-tui)

# Tools
* https://github.com/jfoote/exploitable
* https://github.com/snare/voltron

## STL pretty-print
* https://sourceware.org/gdb/onlinedocs/gdb/Pretty_002dPrinter-Commands.html
* [打印STL容器中的内容](https://wizardforcel.gitbooks.io/100-gdb-tips/print-STL-container.html)
* https://sourceware.org/gdb/wiki/STLSupport
* [How to enable pretty printing for STL in GDB](https://codeyarns.com/2014/07/17/how-to-enable-pretty-printing-for-stl-in-gdb/)
* [GDB printing STL data](https://stackoverflow.com/questions/26567110/gdb-printing-stl-data)
* [gdb查看stl容器中的内容](http://blog.csdn.net/hitzhang/article/details/5355129)
* [gdb pretty printer for stl throw a “TypeError”](https://stackoverflow.com/questions/24352541/gdb-pretty-printer-for-stl-throw-a-typeerror)

* [Inspecting standard container (std::map) contents with gdb](https://stackoverflow.com/questions/427589/inspecting-standard-container-stdmap-contents-with-gdb)
* [How to pretty-print STL containers in GDB?](https://stackoverflow.com/questions/11606048/how-to-pretty-print-stl-containers-in-gdb)

### smart pointer
* [How to debug C++11 code with unique_ptr in DDD (or gdb)?](https://stackoverflow.com/questions/22798601/how-to-debug-c11-code-with-unique-ptr-in-ddd-or-gdb)

### STL pretty-print config

* http://www.yolinux.com/TUTORIALS/src/dbinit_stl_views-1.03.txt
* https://gist.github.com/skyscribe/3978082

## GEF
* https://github.com/hugsy/gef
* [使用GDB和GEF进行调试](https://www.cnblogs.com/HacTF/p/7773750.html)
* [Debugging with GDB and GEF](https://topic.alibabacloud.com/a/debugging-with-gdb-and-gef_8_8_30024218.html)
* [gdb-gef](https://guyinatuxedo.github.io/02-intro_tooling/gdb-gef/index.html#gdb-gef)

## Python Exception <class 'UnicodeEncodeError'> 'ascii' codec can't encode character

```
LC_ALL=en_US.UTF-8 gdb 
```

* [常见问题](https://prowes5.github.io/2019/06/16/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98/)

# Trouble-shooting

## Left operand of assignment is not an lvalue
* http://stackoverflow.com/questions/22309028/gdb-left-operand-of-assignment-is-not-an-lvalue
* http://stackoverflow.com/questions/1345338/gdb-behavior-value-optimized-out
* http://eli.thegreenplace.net/2011/12/15/understanding-lvalues-and-rvalues-in-c-and-c
* https://zh.wikipedia.org/wiki/Volatile%E5%8F%98%E9%87%8F
* https://en.wikipedia.org/wiki/Volatile_(computer_programming)
* http://ieng9.ucsd.edu/~cs30x/Non-modifiable%20Lvalues.htm
* http://eli.thegreenplace.net/2011/12/15/understanding-lvalues-and-rvalues-in-c-and-c


## Could not attach to process. If your uid matches the uid of the target process, check the setting of /proc/sys/kernel/yama/ptrace_scope, or try again as the root user.

```
echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope
```

* https://askubuntu.com/questions/41629/after-upgrade-gdb-wont-attach-to-process
## Missing separate debuginfos
* [GDB在调试程序时候提示Missing separate debuginfos, use: debuginfo-install glibc…](http://blog.ifeeline.com/1079.html)
* [gdb调试时的问题Missing separate debuginfos, use: debuginfo-install glibc-XXX](http://blog.csdn.net/testcs_dn/article/details/19565411)

## Dwarf Error: wrong version in compilation unit header (is 0, should be 2, 3, or 4)
* [Dwarf Error: wrong version in compilation unit header (is 4, should be 2)](https://stackoverflow.com/questions/11671009/dwarf-error-wrong-version-in-compilation-unit-header-is-4-should-be-2)

## This package should not be accessible on Python 3
* ["https://stackoverflow.com/questions/42214414/this-package-should-not-be-accessible-on-python-3-when-running-python3](https://stackoverflow.com/questions/42214414/this-package-should-not-be-accessible-on-python-3-when-running-python3)

```
unset PYTHONPATH
```

## reload warning: Source file is more recent than executable.
* [How to 'reload' source files in GDB](https://stackoverflow.com/questions/4118207/how-to-reload-source-files-in-gdb/6044513)

## exit code 139
* [Counter exit code 139 when running, but gdb make it through](https://stackoverflow.com/questions/15600296/counter-exit-code-139-when-running-but-gdb-make-it-through)

## Warning: couldn't activate thread debugging using libthread_db: Cannot find new threads: generic error
* [設置被調試程序的環境變量](https://www.cntofu.com/book/46/100_gdb_tips/set-program-env.md)
* [gdb: Cannot find new threads: generic error after system update](https://stackoverflow.com/questions/10840621/gdb-cannot-find-new-threads-generic-error-after-system-update)

## Could not find operator[]

* [gdb Could not find operator[]](https://stackoverflow.com/questions/24130093/gdb-could-not-find-operator)

```
print *(x._M_impl._M_start+0)
```

## string compare in conditional breakpoints

* [How do I set a conditional breakpoint in gdb, when char* x points to a string whose value equals "hello"?](https://stackoverflow.com/questions/4183871/how-do-i-set-a-conditional-breakpoint-in-gdb-when-char-x-points-to-a-string-wh)

```
break x:20 if strcmp(y, "hello") == 0
```

## call function containing string params

* [How to call a C++ function in GDB?](https://stackoverflow.com/questions/47877788/how-to-call-a-c-function-in-gdb)
* [In gdb, I can call some class functions, but others "cannot be resolved". Why?](https://stackoverflow.com/questions/16734783/in-gdb-i-can-call-some-class-functions-but-others-cannot-be-resolved-why/30002872)

## Failed to find objfile or not a valid file format: [Errno 2] No such file or directory: 'system-supplied DSO at '
* [What is "system-supplied DSO" that gdb references?](https://stackoverflow.com/questions/10505102/what-is-system-supplied-dso-that-gdb-references)

## coroutine debug
* [如何使用 GDB 分析 C/C++ Coroutine](https://zhuanlan.zhihu.com/p/489753875)