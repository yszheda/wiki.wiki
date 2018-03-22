# References
* https://community.arm.com/tags/neon
* [An Introduction to ARM NEON](http://peterdn.com/post/an-introduction-to-ARM-NEON.aspx)
* https://stackoverflow.com/questions/2851421/is-there-a-good-reference-for-arm-neon-intrinsics
* https://stackoverflow.com/questions/28547697/coding-for-arm-neon-how-to-start
* [关于Android NDK的10个技巧](https://community.arm.com/cn/b/blog/posts/android-ndk-10)
* [ARM NEON编程初探——一个简单的BGR888转YUV444实例详解](http://galoisplusplus.coding.me/blog/2017/06/10/use-arm-neon-to-accelerate-bgr888-to-yuv444/)

# check NEON support
* https://stackoverflow.com/questions/26701262/how-to-check-the-existence-of-neon-on-arm

> * On Android NDK use  #include <cpu-features.h> with (android_getCpuFamily() == ANDROID_CPU_FAMILY_ARM) && (android_getCpuFeatures() & ANDROID_CPU_ARM_FEATURE_NEON). Note this is for 32 bit ARM. ARM 64 bit has different flags but the idea is the same. See the sources/docs.
> * On Linux, if available use #include <sys/auxv.h> and  #include <asm/hwcap.h> with getauxval(AT_HWCAP) & HWCAP_NEON.

# ARM64 ASIMD
* [Getting to know ARM64 NEON](https://neondsp.wordpress.com/2013/12/01/getting-to-know-arm64-neon/)
* [AARCH64 ARMV8 NEON的变动](https://my.oschina.net/rinehart/blog/354523)

# VFP vs. NEON
* [ARM Cortex-A8: Whats the difference between VFP and NEON](https://stackoverflow.com/questions/4097034/arm-cortex-a8-whats-the-difference-between-vfp-and-neon)

# reorder op
* https://stackoverflow.com/questions/2616274/how-do-i-reorder-vector-data-using-arm-neon-intrinsics
* https://community.arm.com/processors/b/blog/posts/coding-for-neon---part-5-rearranging-vectors
* [How to shuffle bits and Check high bit value using Neon Intrinsics?](https://community.arm.com/tools/f/discussions/560/how-to-shuffle-bits-and-check-high-bit-value-using-neon-intrinsics)
* https://stackoverflow.com/questions/37106500/neon-sse-and-interleaving-loads-vs-shuffles

# intrinsics
* [How to use the multiply and accumulate intrinsics in ARM Cortex-a8?](https://stackoverflow.com/questions/3240440/how-to-use-the-multiply-and-accumulate-intrinsics-in-arm-cortex-a8)
* https://stackoverflow.com/questions/5717011/neon-optimization-using-intrinsics

# assembly
* [ARM GCC Inline Assembler Cookbook](http://www.ethernut.de/en/documents/arm-inline-asm.html)
* [gcc: 6.45.2 Extended Asm - Assembler Instructions with C Expression Operands](https://gcc.gnu.org/onlinedocs/gcc/Extended-Asm.html)
* [GCC内嵌汇编](https://dirtysalt.github.io/gcc-asm.html)
* [GCC-Inline-Assembly-HOWTO](https://www.ibiblio.org/gferg/ldp/GCC-Inline-Assembly-HOWTO.html)

## junk at end of line, first unrecognized character is
* [cross compile (arm-none-eabi-as) arm assembly error “junk at end of line /” or undefined symbol](https://stackoverflow.com/questions/3975278/cross-compile-arm-none-eabi-as-arm-assembly-error-junk-at-end-of-line-or-u)
* https://stackoverflow.com/questions/31375991/how-to-address-errors-from-gcc-cross-compiler-for-arm7-target

# debug

* [VIP: Debugging an ARM assembly (Neon extension)](https://stackoverflow.com/questions/29934786/debugging-an-arm-assembly-neon-extension)
* https://stackoverflow.com/questions/9830732/arm-neon-debugging-for-android-ndk

Use `BRK` to set break point in assembly code. See the documents of `BRK`:
* http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0802a/BRK.html
* http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0801c/pge1427897654274.html


# optimization
* [ARM NEON programming quick reference](https://community.arm.com/android-community/b/android/posts/arm-neon-programming-quick-reference)
* [ARM NEON optimization](https://community.arm.com/android-community/b/android/posts/arm-neon-optimization)

* [ARM-NEON memory hazards](http://hardwarebug.org/2008/12/31/arm-neon-memory-hazards/)
* [Maximum optimization of element wise multiplication via ARM NEON assembly](https://stackoverflow.com/questions/12777483/maximum-optimization-of-element-wise-multiplication-via-arm-neon-assembly)
* [ARM NEON Optimization no faster than C++ Pointer Implementation](https://stackoverflow.com/questions/37353984/arm-neon-optimization-no-faster-than-c-pointer-implementation)
* [[VIP!] C++ Tips for code optimization on ARM devices](https://stackoverflow.com/questions/10800372/c-tips-for-code-optimization-on-arm-devices)
* [Looking for a low impact c++ profiler](https://stackoverflow.com/questions/10433971/looking-for-a-low-impact-c-profiler)
* [ARM汇编：绝对值函数：更快两三行？ ](http://codego.net/4961887/)

* [请问在用arm neon指令优化程序时，在一个for循环下，分别用int32x2_t和int32x4_t类型的指令，后者的速度并没有按照理论上的速度更快，反而比前者慢是怎么回事呢？必须要对生成的汇编指令进行优化吗？谢谢指教。](https://community.arm.com/cn/f/discussions/8651/arm-neon-for-int32x2_t-int32x4_t/29206#29206)

## dual issue
* [ARM and NEON can work in parallel?](https://stackoverflow.com/questions/12277484/arm-and-neon-can-work-in-parallel/12285295#12285295)
* [[VIP!] 从一个复数点积算法看NEON的汇编优化](https://community.arm.com/cn/b/blog/posts/neon-assemble-optimization-2013)
* https://stackoverflow.com/questions/31766844/neon-and-arm-assembly-optimization

## pld
* [neon memory copy](http://blog.csdn.net/xiabodan/article/details/40042863)
* [通过PLD指令提升软件性能](http://blog.csdn.net/waverider2012/article/details/8538923)
* [How to use pld instruction in ARM](https://stackoverflow.com/questions/16032202/how-to-use-pld-instruction-in-arm)


# performance measure
* https://stackoverflow.com/questions/6383826/how-to-measure-arm-performance
* [VIP] https://stackoverflow.com/questions/3247373/how-to-measure-program-execution-time-in-arm-cortex-a8-processor

## timing
* [ARM: 3.4.1. Instruction timing tables](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.ddi0409g/BCGEBCEI.html)
* [Neon instruction timing/latency](https://community.arm.com/tools/f/discussions/757/neon-instruction-timing-latency)
* https://stackoverflow.com/questions/24093457/regarding-arm-instruction-timing
* https://stackoverflow.com/questions/32719767/cycles-per-instruction-in-delay-loop-on-arm/32720724
* [cortex-A A8，A9，A15 的Instruction Cycle Timing 是完全相同的吗](https://community.arm.com/cn/f/discussions/5070/cortex-a-a8-a9-a15-instruction-cycle-timing/22802#22802)

* get clock cycle:
* * https://stackoverflow.com/questions/44437204/how-to-profile-number-of-cycles-stalled-between-two-instructions-in-arm-neon
* * [[VIP]Compute clock cycle count on ARM Cortex-a8 BeagleBone Black](https://stackoverflow.com/questions/34081183/compute-clock-cycle-count-on-arm-cortex-a8-beaglebone-black/34139020#34139020)
* * [[VIP]How to measure program execution time in ARM Cortex-A8 processor?](https://stackoverflow.com/questions/3247373/how-to-measure-program-execution-time-in-arm-cortex-a8-processor)
* * [[SOLVED] Cortex-A9 cycle counter access](https://archlinuxarm.org/forum/viewtopic.php?f=23&t=3291)
* * https://stackoverflow.com/questions/32374599/mcr-and-mrc-does-not-exist-on-aarch64
* * [neon指令每条指令花费的时钟周期是多少?有相关的文档吗？](https://community.arm.com/cn/f/discussions/8942/neon)

* * [Arm NEON not able to understand the cycles?](https://community.arm.com/tools/f/discussions/1133/arm-neon-not-able-to-understand-the-cycles)
* * [NEON pipeline stages in instruction timing](https://community.arm.com/tools/f/discussions/1008/neon-pipeline-stages-in-instruction-timing)
* * [ARM Profiler shows SMLAxy consumes 2 cycles in Cortex-A9. It conflicts with the Technical Reference Manual](https://stackoverflow.com/questions/20256585/arm-profiler-shows-smlaxy-consumes-2-cycles-in-cortex-a9-it-conflicts-with-the)
* * https://github.com/projectNe10/Ne10/issues/127

* * Build Kernel Module
* * * [How do you create a loadable kernel module for Android?](https://stackoverflow.com/questions/6282669/how-do-you-create-a-loadable-kernel-module-for-android)
* * * [Android-Build-Kernel-Modules-HOWTO.txt](https://github.com/marco-pratesi/android/blob/master/HOWTOs/Android-Build-Kernel-Modules-HOWTO.txt)

# Tools
* http://szeged.github.io/nevada/
* http://pulsar.webshaker.net/ccc/index.php

# OpenCL
* [OpenCL with ARM NEON (without Mali GPU) available?](https://stackoverflow.com/questions/37152212/opencl-with-arm-neon-without-mali-gpu-available)
* [is it possible to execute OpenCL code on ARM CPU (Cortex-a7) using the Mali OpenCL SDK?](https://stackoverflow.com/questions/25263497/is-it-possible-to-execute-opencl-code-on-arm-cpu-cortex-a7-using-the-mali-open)