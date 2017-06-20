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

# optimization
* [ARM-NEON memory hazards](http://hardwarebug.org/2008/12/31/arm-neon-memory-hazards/)
* [Maximum optimization of element wise multiplication via ARM NEON assembly](https://stackoverflow.com/questions/12777483/maximum-optimization-of-element-wise-multiplication-via-arm-neon-assembly)
* [ARM NEON Optimization no faster than C++ Pointer Implementation](https://stackoverflow.com/questions/37353984/arm-neon-optimization-no-faster-than-c-pointer-implementation)
* [[VIP!] C++ Tips for code optimization on ARM devices](https://stackoverflow.com/questions/10800372/c-tips-for-code-optimization-on-arm-devices)
* [Looking for a low impact c++ profiler](https://stackoverflow.com/questions/10433971/looking-for-a-low-impact-c-profiler)
## dual issue
* [ARM and NEON can work in parallel?](https://stackoverflow.com/questions/12277484/arm-and-neon-can-work-in-parallel/12285295#12285295)

# VFP vs. NEON
* [ARM Cortex-A8: Whats the difference between VFP and NEON](https://stackoverflow.com/questions/4097034/arm-cortex-a8-whats-the-difference-between-vfp-and-neon)

# performance measure
* https://stackoverflow.com/questions/6383826/how-to-measure-arm-performance
* [VIP] https://stackoverflow.com/questions/3247373/how-to-measure-program-execution-time-in-arm-cortex-a8-processor
## timing
* [ARM: 3.4.1. Instruction timing tables](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.ddi0409g/BCGEBCEI.html)
* [Neon instruction timing/latency](https://community.arm.com/tools/f/discussions/757/neon-instruction-timing-latency)
* https://stackoverflow.com/questions/24093457/regarding-arm-instruction-timing
* https://stackoverflow.com/questions/32719767/cycles-per-instruction-in-delay-loop-on-arm/32720724

* get clock cycle:
* * https://stackoverflow.com/questions/44437204/how-to-profile-number-of-cycles-stalled-between-two-instructions-in-arm-neon
* * [[VIP]Compute clock cycle count on ARM Cortex-a8 BeagleBone Black](https://stackoverflow.com/questions/34081183/compute-clock-cycle-count-on-arm-cortex-a8-beaglebone-black/34139020#34139020)
* * [[VIP]How to measure program execution time in ARM Cortex-A8 processor?](https://stackoverflow.com/questions/3247373/how-to-measure-program-execution-time-in-arm-cortex-a8-processor)
* * [[SOLVED] Cortex-A9 cycle counter access](https://archlinuxarm.org/forum/viewtopic.php?f=23&t=3291)
* * https://stackoverflow.com/questions/32374599/mcr-and-mrc-does-not-exist-on-aarch64
* * Build Kernel Module
* * * [How do you create a loadable kernel module for Android?](https://stackoverflow.com/questions/6282669/how-do-you-create-a-loadable-kernel-module-for-android)
* * * [Android-Build-Kernel-Modules-HOWTO.txt](https://github.com/marco-pratesi/android/blob/master/HOWTOs/Android-Build-Kernel-Modules-HOWTO.txt)

# Tools
* http://szeged.github.io/nevada/
* http://pulsar.webshaker.net/ccc/index.php

# OpenCL
* [OpenCL with ARM NEON (without Mali GPU) available?](https://stackoverflow.com/questions/37152212/opencl-with-arm-neon-without-mali-gpu-available)
* [is it possible to execute OpenCL code on ARM CPU (Cortex-a7) using the Mali OpenCL SDK?](https://stackoverflow.com/questions/25263497/is-it-possible-to-execute-opencl-code-on-arm-cpu-cortex-a7-using-the-mali-open)

# References
* https://community.arm.com/tags/neon
* [An Introduction to ARM NEON](http://peterdn.com/post/an-introduction-to-ARM-NEON.aspx)
* https://stackoverflow.com/questions/2851421/is-there-a-good-reference-for-arm-neon-intrinsics
* https://stackoverflow.com/questions/28547697/coding-for-arm-neon-how-to-start

## rgb yuv
### 原理
* https://en.wikipedia.org/wiki/YUV
* [[转载]图像中YUV420格式解析](http://blog.sciencenet.cn/blog-347232-508778.html)
* [Planar YUV420 data layout](https://stackoverflow.com/questions/27822017/planar-yuv420-data-layout)
### Implementation
* http://wss.co.uk/pinknoise/yuv2rgb/
* [Fastest YUV420P to RGBA conversion on iOS using the CPU](https://stackoverflow.com/questions/11267693/fastest-yuv420p-to-rgba-conversion-on-ios-using-the-cpu/11271701#11271701)
* [Github andrechen/yuv2rgb](https://github.com/andrechen/yuv2rgb)
* [YUV转RGB（NV21-ARGB）的Neon优化代码](http://blog.csdn.net/jxt1234and2010/article/details/46620001)
* [neon指令进行yuv420到rgb24转换效率](http://blog.csdn.net/alien75/article/details/7377179)
* [ARM平台YUV转RGB888](http://blog.csdn.net/novawl/article/details/5606777)

* [YUV / RGB 格式及快速转换算法](http://general.blog.51cto.com/927298/294891)
* [[转]RGB与YUV转换](http://www.cppblog.com/shaker/archive/2010/03/26/110607.html)

* https://github.com/opencv/opencv/blob/1304ad1e128ee002b1e158bca0355dea737d1760/3rdparty/libwebp/dsp/yuv.c
* https://github.com/opencv/opencv/blob/1304ad1e128ee002b1e158bca0355dea737d1760/3rdparty/libwebp/dsp/dsp.h
* https://github.com/opencv/opencv/blob/1304ad1e128ee002b1e158bca0355dea737d1760/3rdparty/libwebp/dsp/upsampling_neon.c

* [OpenCV4Android › YUV colorspace conversion using NEON intrinsics](https://groups.google.com/forum/#!msg/android-opencv/SYwlgTfBO0c/iPH7t22OZGEJ)