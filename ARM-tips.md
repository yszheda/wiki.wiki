# References
* http://www.veryarm.com/
* [22个ARM常用概念](http://www.veryarm.com/475.html)
* [big.LITTLE架构是什么？](http://www.veryarm.com/1057.html)
* https://github.com/ARM-software/optimized-routines

-------

# CPU Comparison
* [ARM内核全解析，从ARM7,ARM9到Cortex-A7,A8,A9,A12,A15到Cortex-A53,A57](http://www.myir-tech.com/resource/448.asp)
* [ARM Cortex-A5 A7 A8 A9 A12 A15 A17内核比较](http://www.veryarm.com/1025.html)
* [ARM Linux BenchMark](http://tonyho.github.io/ARM%20Linux%20BenchMark.html)

# 32-bit / 64-bit
* [How AARCH32 bit applications will be supported on AARCH64 ?](https://community.arm.com/processors/f/discussions/3330/how-aarch32-bit-applications-will-be-supported-on-aarch64)
* [How to determine whether a given Linux is 32 bit or 64 bit?](https://stackoverflow.com/questions/246007/how-to-determine-whether-a-given-linux-is-32-bit-or-64-bit)

```
# Check CPU
cat /proc/cpuinfo
lscpu

# Check Linux kernel
arch
uname -m

# Check OS
getconf LONG_BIT
```

* [is my linux ARM 32 or 64 bit?](https://unix.stackexchange.com/questions/136407/is-my-linux-arm-32-or-64-bit)
* [64-bit kernel, but all 32-bit ELF executable running processes, how is this?](https://unix.stackexchange.com/questions/134391/64-bit-kernel-but-all-32-bit-elf-executable-running-processes-how-is-this/134394#134394)

-------

# Simulator
* https://developer.arm.com/tools-and-software/simulation-models/fixed-virtual-platforms

-------
# Architect
## register
* [What are SP (stack) and LR in ARM?](https://stackoverflow.com/questions/8236959/what-are-sp-stack-and-lr-in-arm)

## GIC (Generic Interrupt Controller)
* [Linux 中断(irq)控制器以及device tree设置](http://www.aichengxu.com/linux/8488943.htm)
* [linux kernel的中断子系统之（七）：GIC代码分析](http://www.wowotech.net/linux_kenrel/gic_driver.html)
* [linux-arm中断系统之GIC](http://blog.csdn.net/velanjun/article/details/8757862)
* [linux kernel 中断子系统之（一）-- ARM GIC 硬件](http://blog.csdn.net/xiafeng1113/article/details/44998179)
* [Linux 内核中断内幕](https://www.ibm.com/developerworks/cn/linux/l-cn-linuxkernelint/index.html)
* [Linux中断（interrupt）子系统](http://www.aichengxu.com/linux/8488942.htm)

## Tightly-coupled memory (TCM)
* [Tightly-coupled memory](https://developer.arm.com/documentation/ddi0338/g/level-one-memory-system/tightly-coupled-memory)
* [what's ARM TCM memory](https://stackoverflow.com/questions/30797106/whats-arm-tcm-memory)
* [What is Data TCM (DTCM) Memory in Arm Cortex-M series?](https://s-o-c.org/what-is-data-tcm-dtcm-memory-in-arm-cortex-m-series/)

-------

# GPU
* [GPU 性能 测试](https://community.arm.com/cn/f/discussions/9451/gpu)

> 关于GPU的性能测试，可以跑一些benchmark的评测程序，比如GfxBench 3.0/3.1等，还有国内的Antutu也有一些测试GPU性能的指标。

-------

# interrupt
* [What is the difference between FIQ and IRQ interrupt system?](https://stackoverflow.com/questions/973933/what-is-the-difference-between-fiq-and-irq-interrupt-system)
* [ARM中断模式（IRQ）和快速中断模式（FIQ）区别比较](http://www.myir-tech.com/resource/503.asp)
* [ARM的异常处理过程分析](http://blog.chinaunix.net/uid-20937170-id-3220124.html)

-------

# cross compile
* https://community.arm.com/cn/f/discussions/5443/eclipse-neon
* http://fedoraforum.org/forum/showthread.php?t=313869
* [Cross compiling for ARM with Ubuntu 16.04 LTS](http://jensd.be/800/linux/cross-compiling-for-arm-with-ubuntu-16-04-lts)
* [[VIP]Want to compile native Android binary I can run in terminal on the phone](https://stackoverflow.com/questions/10798357/want-to-compile-native-android-binary-i-can-run-in-terminal-on-the-phone)

## EABI

* [arm-none-linux-gnueabi交叉工具链安装 ,介绍，区别总结](http://blog.csdn.net/cbbbc/article/details/46708437)
* [arm交叉编译器gnueabi、none-eabi、arm-eabi、gnueabihf、gnueabi区别](http://xilongpei.elastos.org/2014/11/19/arm/)
* [arm交叉编译器gnueabi、none-eabi、arm-eabi、gnueabihf、gnueabi区别](http://www.veryarm.com/296.html)
* [交叉编译器 arm-linux-gnueabi 和 arm-linux-gnueabihf 的区别](http://www.cnblogs.com/xiaotlili/p/3306100.html)
* [armel和armhf区别选择](http://www.veryarm.com/872.html)

```
$NDK_ROOT/build/tools/make-standalone-toolchain.sh --arch=arm --install-dir=/opt/android-toolchain
```

## `ldd`

```
#!/bin/sh
arm-none-linux-gnueabi-readelf -a $1 | grep "Shared library:"
```

* [cross compiler ldd](https://stackoverflow.com/questions/6150000/cross-compiler-ldd)
* [实现了arm-linux-ldd](http://blog.csdn.net/Matrix_Designer/article/details/6063446)

## Assembler Error: register stride must be 1 or 2

## invalid -march= option: `armv7-a'

**Compiler is tooold. Update the compiler.**
* https://answers.launchpad.net/gcc-arm-embedded/+question/221190

## GLIBCXX_3.4.20 not found

**The device uses a older libc. Use an older host cross-compiler instead. 查看设备glibc版本，找到`libstdc++.so`后执行：**
```
strings /usr/lib/arm-linux-gnueabihf/libstdc++.so.6.0.19 | grep GLIBCXX
```

* [解决在Ubuntu上出现GLIBCXX_3.4.20 not found问题](https://zcwlwen.online/2017/02/05/%E8%A7%A3%E5%86%B3%E5%9C%A8Ubuntu%E4%B8%8A%E5%87%BA%E7%8E%B0GLIBCXX-3-4-not-found%E9%97%AE%E9%A2%98/)
* [关于libstdc++.so.6: version `GLIBCXX_3.4.20' not found问题解决](http://www.jianshu.com/p/28a0c98027a8)
* https://github.com/ContinuumIO/anaconda-issues/issues/483

* [version `GLIBCXX_3.4.21' not found](https://askubuntu.com/questions/719028/version-glibcxx-3-4-21-not-found)
* [libstdc++.so.6: version `GLIBCXX_3.4.20' not found](https://developer.ibm.com/answers/questions/184266/libstdcso6-version-glibcxx-3420-not-found.html)
* [/usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.21 not found in amazon linux ami](https://unix.stackexchange.com/questions/378478/usr-lib64-libstdc-so-6-version-glibcxx-3-4-21-not-found-in-amazon-linux-ami)

## libgomp.spec: No such file or directory
* [Bug 33371 - gcc: libgomp.spec: No such file or directory](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=33371)

## glibc
* [Should `arm-none-eabi-gcc` include a `stdio.h`?](https://askubuntu.com/questions/502815/should-arm-none-eabi-gcc-include-a-stdio-h)
* [fedora20 arm-linux-gcc 找不到stdio.h头文件](http://tieba.baidu.com/p/3266476379)
* [如何編譯ARM Cross Compiler ToolChain](https://victoryuembeddedlinux.blogspot.sg/2010/08/arm-cross-compiler-toolchain.html)
* [Cross compiling GLIBC for my ARM SoC](https://unix.stackexchange.com/questions/163765/cross-compiling-glibc-for-my-arm-soc)
* [GLIBC库交叉编译](http://hezhao2000.blog.163.com/blog/static/1224363672012101253110848/)
* [How to build GNU cross-compilers](https://rtime.felk.cvut.cz/hw/index.php/How_to_build_GNU_cross-compilers#Glibc)

## boost
* [移植boost_1_55_0至arm的方法小结](http://www.cnblogs.com/landy-weiai/p/3660224.html)

## No such file or directory

**没有找到interpreter，`exec`系统调用失败。检查方式：**
```
$ readelf -a <executable file> | grep interpreter
      [Requesting program interpreter: /lib/ld-linux-armhf.so.3]
```

* [Please explain exec() function and its family](https://stackoverflow.com/questions/4204915/please-explain-exec-function-and-its-family)
* [source code for execve() and fork() [closed]](https://stackoverflow.com/questions/4689189/source-code-for-execve-and-fork)
* [source code for execve()](https://stackoverflow.com/questions/4689724/source-code-for-execve)

* [“No such file or directory” error when executing a binary](https://stackoverflow.com/questions/2716702/no-such-file-or-directory-error-when-executing-a-binary)
* [Trying to run a cross-compiled executable on target device fails with: No such file or directory](https://stackoverflow.com/questions/31929092/trying-to-run-a-cross-compiled-executable-on-target-device-fails-with-no-such-f)
* [Cross Compile helloworld for ARM](https://stackoverflow.com/questions/16935168/cross-compile-helloworld-for-arm)
* [“No such file or directory” when executing a cross-compiled program on a Raspberry Pi](https://unix.stackexchange.com/questions/101429/no-such-file-or-directory-when-executing-a-cross-compiled-program-on-a-raspber)
* [Topic: Cannot find /lib/ld-linux.so.3 while cross-compiling to ARM](https://forum.lazarus.freepascal.org/index.php?topic=15108.0)
* [Error during Cross-compiling C code with Dynamic libraries](https://stackoverflow.com/questions/14939101/error-during-cross-compiling-c-code-with-dynamic-libraries)
* [gcc arm executable “no such file orr directory”, wrong dynamic lib](https://stackoverflow.com/questions/20717838/gcc-arm-executable-no-such-file-orr-directory-wrong-dynamic-lib)
* [(ARM) File not found when executing assembled program](https://community.arm.com/processors/b/blog/posts/file-not-found-when-executing-assembled-program)
* [“No such file or directory” but it exists](https://stackoverflow.com/questions/3949161/no-such-file-or-directory-but-it-exists)
* [How do you cross compile ELF executables for Android?](https://stackoverflow.com/questions/8610103/how-do-you-cross-compile-elf-executables-for-android)
* [ubuntu解决arm-linux-gcc no such file的问题 （64-bit vs. 32-bit）](http://www.cnblogs.com/jycboy/p/4926538.html)
* [“No such file or directory” as error for wrong architecture [duplicate]](https://unix.stackexchange.com/questions/330356/no-such-file-or-directory-as-error-for-wrong-architecture)
* [“No such file or directory” when running app on linux arm target](https://stackoverflow.com/questions/20500264/no-such-file-or-directory-when-running-app-on-linux-arm-target)
* [problems cross compiling..](https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=98129)
* [進行arm 開發時遇到的各種狀況](http://yodalee.blogspot.sg/2016/10/archlinux-arm.html)
* [Segfault in /system/bin/linker with binary compiled for Android](https://stackoverflow.com/questions/29709338/segfault-in-system-bin-linker-with-binary-compiled-for-android)
* [Android动态连接器linker与静态连接器ld](http://blog.csdn.net/tankai19880619/article/details/8934734)
* [Ubuntu Touch on Nexus 7: Why No ld-linux.so*?](https://askubuntu.com/questions/364188/ubuntu-touch-on-nexus-7-why-no-ld-linux-so)
* [Dynamic Linker 實驗](https://embedded2015.hackpad.com/ep/pad/static/0vf5zEJheJz)
* [what to do with missing libgcc_s.a](https://stackoverflow.com/questions/18803559/what-to-do-with-missing-libgcc-s-a)

## selected processor does not support ARM mode
* https://stackoverflow.com/questions/18216055/error-selected-processor-does-not-support-arm-mode
* [STM32Cube - project does not build (Selected processor does not support Thumb mode)](https://stackoverflow.com/questions/30419416/stm32cube-project-does-not-build-selected-processor-does-not-support-thumb-mo)

## uses VFP register arguments, output does not
**编译单元有的是用hardfp的EABI，有的不是（如soft、softfp），导致传参方式不一致（hardfp使用VFP寄存器传参）。改用同样EABI的交叉编译器和`-mfloat-abi`来编译这些编译单元即可。**

* [libOpenCL.so uses VFP register arguments, output does not](https://stackoverflow.com/questions/22989766/libopencl-so-uses-vfp-register-arguments-output-does-not)

* [ArmHardFloatPort VfpComparison](https://wiki.debian.org/ArmHardFloatPort/VfpComparison)

# ARM version
* https://unix.stackexchange.com/questions/136407/is-my-linux-arm-32-or-64-bit
* https://stackoverflow.com/questions/29166619/differences-between-arm-versions-armv7-only

# Linux kernel
* https://stackoverflow.com/questions/38287313/error-when-compiling-linux-kernel-3-2-for-arm

# debug

## `BKPT`

* [BKPT instruction](https://www.keil.com/support/man/docs/armasm/armasm_dom1361289865326.htm)
* [What is the behavior for a "BKPT" instruction in a HardFault handler](https://community.arm.com/developer/ip-products/processors/f/cortex-m-forum/13615/what-is-the-behavior-for-a-bkpt-instruction-in-a-hardfault-handler)
* [How do I set a software breakpoint on an ARM processor?](https://stackoverflow.com/questions/11345371/how-do-i-set-a-software-breakpoint-on-an-arm-processor)

## gdb

* https://www-zeuthen.desy.de/unix/unixguide/infohtml/gdb/ARM.html

* On device:
```
$ gdbserver localhost:6000 <prog> <arg>
```

* On host:
```
$ adb forward tcp:6000 tcp:6000
$ gdb <prog>
(gdb) target remote :6000
```

* [gdbserver man](https://sourceware.org/gdb/onlinedocs/gdb/gdbserver-man.html)
* [gdbserver-remote-debug-測試](http://kezeodsnx.pixnet.net/blog/post/31901130-gdbserver-remote-debug-%E6%B8%AC%E8%A9%A6)
* [Command Line Programming and Debugging with GDB](https://mcuoneclipse.com/2015/03/25/command-line-programming-and-debugging-with-gdb/)

* [android gdb 调试实例演示(有源代码篇）](http://sunzeduo.blog.51cto.com/2758509/1388555)
* [使用adb+gdb调试android native代码](http://www.jianshu.com/p/fdd538ea2e6b)
* [gdb 远程调试android进程](http://blog.csdn.net/xinfuqizao/article/details/7955346)
* [Android Debug Bridge 技术实现原理](http://www.cnblogs.com/vus520/archive/2012/09/18/2690281.html)
* [Android使用gdb调试native程序](http://blog.csdn.net/oujunli/article/details/9718173)
* [[VIP] Android debugging with remote GDB](https://github.com/mapbox/mapbox-gl-native/wiki/Android-debugging-with-remote-GDB)
* [用android自带的gdb与gdbserver调试native C/C++程序](http://blog.csdn.net/yypony/article/details/17250171)
* [Android gdb调试](http://blog.csdn.net/l460133921/article/details/52931328)

* https://elinux.org/GDB
* [arm-linux-gdb+gdbserver环境搭建以及远程调试](http://www.cnblogs.com/lidabo/p/4497876.html)
* [ARM7TDMI cross development with OpenOCD 0.5.0](http://www.bolatdinc.com/?tag=arm-linux-gdb)

* [[!] DEBUGGING WITH GDB](https://azeria-labs.com/debugging-with-gdb-introduction/)
* [[!] Use GDB on an ARM assembly program](https://jacobmossberg.se/posts/2017/01/17/use-gdb-on-arm-assembly-program.html)

### registers

```
# Display NEON registers also
info all-registers
```
* [How to print register values in gdb?](https://stackoverflow.com/questions/5429137/how-to-print-register-values-in-gdb)
* [Debugging NEON registers](https://groups.google.com/forum/#!topic/beagleboard/Sw6Cvh4QYkI)

## strace
* [android 调试利器之 strace](http://blog.csdn.net/sylin/article/details/8168797)


# profile
* [Profiling on baremetal embedded systems (ARM)](https://stackoverflow.com/questions/8703441/profiling-on-baremetal-embedded-systems-arm)
* https://en.wikipedia.org/wiki/List_of_performance_analysis_tools
* [linux 平台性能分析工具](http://blog.csdn.net/onlyForCloud/article/details/46430667)
* [Measure application performance on ARM development board](https://stackoverflow.com/questions/9299985/measure-application-performance-on-arm-development-board/9300162#9300162)
## DS-5
* [ARM DS-5 Streamline User Guide Version 5.22](https://developer.arm.com/products/software-development-tools/graphics-development-tools/mali-graphics-debugger/docs/dui0482/t/target-setup)
* [[转]设置Android手机以使用ARM Streamline进行性能分析（二）](http://www.cnblogs.com/Lifehacker/p/enable_arm_ds_5_part_two.html)
* [查找性能瓶颈](https://community.arm.com/cn/b/blog/posts/8420)
* [Hunting Down Performance Bottlenecks](https://community.arm.com/groups/tools/blog/2013/10/22/hunting-down-performance-bottlenecks)

* [搭建ARM DS-5 Streamline](http://ju.outofmemory.cn/entry/146312)
* [Code Profiler for ARM](https://stackoverflow.com/questions/1340056/code-profiler-for-arm)
* [Cycle Count Profiling on ARM DS-5 Simulator](https://stackoverflow.com/questions/18728291/cycle-count-profiling-on-arm-ds-5-simulator)
* [ARM DS5仿真器使用记录](http://blog.csdn.net/jijiagang/article/details/11785179)
* [How can I do profiling in DS-5 without hardware](https://community.arm.com/tools/f/discussions/3851/how-can-i-do-profiling-in-ds-5-without-hardware)

### gator
* [What is gator? What is the link between ARM DS-5 streamline and gator?](https://stackoverflow.com/questions/31523927/what-is-gator-what-is-the-link-between-arm-ds-5-streamline-and-gator)
* https://github.com/ARM-software/gator
* [Not able to get GPU counters on Odroid XU3 using ARM Streamline](https://community.arm.com/tools/f/discussions/9289/not-able-to-get-gpu-counters-on-odroid-xu3-using-arm-streamline)


## gprof
* [[!]Tutorial: Using GNU Profiling (gprof) with ARM Cortex-M](https://mcuoneclipse.com/2015/08/23/tutorial-using-gnu-profiling-gprof-with-arm-cortex-m/)
## SystemTap
* [SystemTap for Android](https://sourceware.org/systemtap/wiki/SystemTapOnAndroidARM)
* [移植安装SystemTap到Android的板子上](https://my.oschina.net/mopidick/blog/160787)
* [Profiling Android apps with Flamegraphs](https://blog.rhye.org/post/android-profiling-flamegraphs/)
* [Android Java和Native Memory Flame Graph](http://blog.csdn.net/oujunli/article/details/49340217)
## Perf
* [Using Perf on Android](https://wiki.linaro.org/LMG/Engineering/UsingPerfOnAndroid)
## time measuring
* 不可用`clock()`测量多线程程序时间
* * [C: using clock() to measure time in multi-threaded programs](https://stackoverflow.com/questions/2962785/c-using-clock-to-measure-time-in-multi-threaded-programs)
* [VIP: How to measure program execution time in ARM Cortex-A8 processor?](https://stackoverflow.com/questions/3247373/how-to-measure-program-execution-time-in-arm-cortex-a8-processor)

## clock cycle

* [User-mode performance counters for ARM/Linux](https://neocontra.blogspot.kr/2013/05/user-mode-performance-counters-for.html)
* [perf_event_open 设置性能监视](http://blog.csdn.net/u012884354/article/details/45720737)
* http://www.man7.org/linux/man-pages/man2/perf_event_open.2.html
* [linux perf_event_open() 如何监控多重事件?](https://www.zhihu.com/question/55540487)


* [Measuring CPU(Cortex-A8) clock cycles](https://groups.google.com/forum/#!topic/beagleboard/TRdPAhf0M_Y)
* https://stackoverflow.com/questions/9795132/measure-executing-time-on-arm-cortex-a8-using-hardware-counter
* [Cortex-A7 instruction cycle timings](http://hardwarebug.org/2014/05/15/cortex-a7-instruction-cycle-timings/)
* https://stackoverflow.com/questions/38355831/measuring-clock-cycle-count-on-cortex-m7

### PMU

* [How to Use Performance Monitor Unit(PMU) of 64-bit ARMv8-A in Linux](http://zhiyisun.github.io/2016/03/02/How-to-Use-Performance-Monitor-Unit-(PMU)-of-64-bit-ARMv8-A-in-Linux.html)
* [ARMv8-A PMU Worksheet](https://docs.google.com/spreadsheets/d/1vvCls006UOz_VdgnBP624E_FY63JKwwwdbzLB16a2Bc/edit#gid=0)


# ASIMD
* https://stackoverflow.com/questions/35903370/aarch64-running-arm-and-asimd-instructions-in-parallel