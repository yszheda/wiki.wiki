* https://sourceware.org/binutils/docs/gprof/
* https://hpc.llnl.gov/software/development-environment-software/gprof
* https://stackoverflow.com/questions/9608949/gprof-time-spent-in-particular-lines-of-code

* [Linux性能评测工具之一：gprof篇](http://blog.csdn.net/stanjiang2010/article/details/5655143)
* [使用 GNU profiler 来提高代码运行速度](https://www.ibm.com/developerworks/cn/linux/l-gnuprof.html)
* [gprof Quick-Start Guide](http://web.eecs.umich.edu/~sugih/pointers/gprof_quick.html)


* [How exactly does gprof work?](https://stackoverflow.com/questions/4981121/how-exactly-does-gprof-work)

-----
* [Tutorial: Using GNU Profiling (gprof) with ARM Cortex-M](https://mcuoneclipse.com/2015/08/23/tutorial-using-gnu-profiling-gprof-with-arm-cortex-m/)

## gprof: Call Counting and PC Sampling

* **Function Call Counting**: it counts for every instrumented function, how many times the function is called and from where. gcc inserts at the beginning of each instrumented function a call to a special library function to count the calls. This creates ‘Arcs’: information about who is calling what, how many times. Think about directed edges in a graph. Counting is done with _mcount() or in the case of GNU for ARM with __gnu_mcount_nc().
* **Program Counter Sampling**: at a period time, the current PC (Program Counter) gets sampled, creating a histogram of PC over addresses. This is typically done with a profile() function.

![](https://mcuoneclipse.files.wordpress.com/2015/08/calling-_mcount.png)

## Memory Requirements for Arcs and Histogram

![](https://mcuoneclipse.files.wordpress.com/2015/08/data-structure-to-collect-information-for-gprof.png)

## Program Flow

![](https://mcuoneclipse.files.wordpress.com/2015/08/program-flow-to-write-gmon-out.png)

-----


# Trouble-shooting
## no gmon.out
* 链接参数要加`-pg`
* [gmon.out is not written after compiling with gcc -pg -g](https://stackoverflow.com/questions/18939913/gmon-out-is-not-written-after-compiling-with-gcc-pg-g)
* [gprof问题没有生成gmon.out](http://bbs.chinaunix.net/thread-3576998-1-1.html)
* [程序不产生gmon.out的原因](http://blog.csdn.net/xiaowen_10/article/details/61195919)

## wrong function name
* [wrong gprof results with gcc -Ofast -pg](https://stackoverflow.com/questions/38966415/wrong-gprof-results-with-gcc-ofast-pg)