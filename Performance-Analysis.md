* [Thinking Methodically about Performance](https://queue.acm.org/detail.cfm?id=2413037)

* https://danluu.com/perf-tracing/

* [Software optimization resources](https://www.agner.org/optimize/)

# Roofline Performance Model
* https://crd.lbl.gov/departments/computer-science/par/research/roofline/introduction/
* https://github.com/cyanguwa/nersc-roofline

* https://en.wikipedia.org/wiki/Roofline_model
* [Roofline Performance Model](https://crd.lbl.gov/departments/computer-science/PAR/research/roofline)
* [Applying the Roofline Model](http://spiral.net/software/roofline.html)

* https://github.com/GeorgOfenbeck/perfplot

* [让深度学习更高效运行的两个视角 | Paper Reading第二季第一期](https://zhuanlan.zhihu.com/p/33693725)
* [Roofline Model与深度学习模型的性能分析](https://zhuanlan.zhihu.com/p/34204282)

* https://github.com/ARM-software/SCALE-Sim

* https://www.cs.colostate.edu/~cs575dl/Sp2013/schedule.html

* [[一周一paper][ISCA] In-Datacenter Performance Analysis of a Tensor Processing Unit​](https://zhuanlan.zhihu.com/p/26900025)
* [论做AI芯片的正确姿势](https://zhuanlan.zhihu.com/p/150190806)

* [Accelerating HPC Applications with NVIDIA Nsight Compute Roofline Analysis](https://developer.nvidia.com/blog/accelerating-hpc-applications-with-nsight-compute-roofline-analysis/)

* [Understanding Roofline Charts](https://www.telesens.co/2018/07/26/understanding-roofline-charts/)

# Profiling
* https://en.wikipedia.org/wiki/Profiling_(computer_programming)

* [gprof, Valgrind and gperftools - an evaluation of some tools for application level CPU profiling on Linux](http://gernotklingler.com/blog/gprof-valgrind-gperftools-evaluation-tools-application-level-cpu-profiling-linux/)
* https://github.com/sdasgup3/cpuProfilingDemo
* https://www.jetbrains.com/help/profiler/Profiling_Guidelines__Choosing_the_Right_Profiling_Mode.html

* [Analyzing and profiling multi-threaded application](https://stackoverflow.com/questions/9501960/analyzing-and-profiling-multi-threaded-application)

* [How can I profile C++ code running on Linux?](https://stackoverflow.com/questions/375913/how-can-i-profile-c-code-running-on-linux/)
* [How I profile multithreading problems?](https://stackoverflow.com/questions/35106824/how-i-profile-multithreading-problems)

* [How to profile OpenMP bottlenecks](https://stackoverflow.com/questions/7181078/how-to-profile-openmp-bottlenecks)

* https://github.com/Erdk/introtoprofiling

## Profilers

* https://software.intel.com/content/www/us/en/develop/articles/intel-performance-counter-monitor.html

* https://github.com/andikleen/pmu-tools
* [SSE loop to walk likely primes](https://codereview.stackexchange.com/questions/169819/sse-loop-to-walk-likely-primes)

* https://www.vi-hps.org/projects/score-p/
* http://www.cs.uoregon.edu/research/tau/home.php
* https://vampir.eu/

* http://www.bitmover.com/lmbench/

* [profiling 与性能优化总结](https://zhuanlan.zhihu.com/p/362575905)

# Latency
* [Everything You Know About Latency Is Wrong](https://dzone.com/articles/everything-you-know-about-latency-is-wrong-brave-n)
* [Why Averages Suck and Percentiles are Great](https://www.dynatrace.com/news/blog/why-averages-suck-and-percentiles-are-great/)
* [Who moved my 99th percentile latency?](https://engineering.linkedin.com/performance/who-moved-my-99th-percentile-latency)
* https://stackoverflow.com/questions/12808934/what-is-p99-latency

# Clock Cycle
* [How to count clock cycles with RDTSC in GCC x86? [duplicate]](https://stackoverflow.com/questions/9887839/how-to-count-clock-cycles-with-rdtsc-in-gcc-x86)
* [Get CPU cycle count?](https://stackoverflow.com/questions/13772567/get-cpu-cycle-count)

# TMA (Top-down Microarchitecture Analysis) Method

* https://github.com/andikleen/pmu-tools/wiki/toplev-manual
* [pmu-tools, part II: toplev](http://halobates.de/blog/p/262)
* [Understanding How General Exploration Works in Intel® VTune™ Amplifier](https://www.intel.com/content/www/us/en/developer/articles/technical/understanding-how-general-exploration-works-in-intel-vtune-amplifier-xe.html)

* [Intel CPU 上使用 pmu-tools 进行 TopDown 分析](https://oskernellab.com/2021/01/24/2021/0127-0001-Topdown_analysis_as_performed_on_Intel_CPU_using_pmu-tools/)

---

* [Top-Down performance analysis methodology.](https://easyperf.net/blog/2019/02/09/Top-Down-performance-analysis-methodology)

---

* [让CPU黑盒不再黑——【TMA_自顶向下的CPU架构性能瓶颈分析方法】（一）What & Why](https://zhuanlan.zhihu.com/p/60569271)

---

* [让CPU黑盒不再黑——【TMA_自顶向下的CPU架构性能瓶颈分析方法】（二）How](https://zhuanlan.zhihu.com/p/60940902)

* * Pipeline Slots

* * 对于CPU中的前端和后端划分，一般将micro-op Queue往后的部分划分为后端，micro-op Queue模块及其之前的部分为前端。micro-op Queue模块往后的带宽，便是CPU的发射宽度。

* * https://wiki.osdev.org/X86-64_Instruction_Encoding

---

* [让CPU黑盒不再黑——【TMA_自顶向下的CPU架构性能瓶颈分析方法】（三）Frontend](https://zhuanlan.zhihu.com/p/61015720)

* * Frontend Latency
    1. ICache Misses
    2. ITLB Misses
    3. Branch Resteers
    4. DSB Switches
    5. LCP
    6. MS Switches
* * Decoded Stream Buffer (DSB)：存放已经被decode的uops
* * Length Changing Prefixes (LCP)
* * * [Does a Length-Changing Prefix (LCP) incur a stall on a simple x86_64 instruction?](https://stackoverflow.com/questions/65530097/does-a-length-changing-prefix-lcp-incur-a-stall-on-a-simple-x86-64-instruction#:~:text=A%20Length%20Changing%20Prefix%20is,the%20rest%20of%20the%20instruction.)
* * Microcode Sequencer (MS)

* * Frontend Bandwidth
    1. Micro-instruction Translation Engine (MITE)
    2. Decoded Stream Buffer (DSB)
    3. Loop Stream Detector (LSD)

---

* [让CPU黑盒不再黑——【TMA_自顶向下的CPU架构性能瓶颈分析方法】（四）Speculation](https://zhuanlan.zhihu.com/p/64529137)

1. Branch Mispredicts
2. Machine Clears: e.g. memory ordering violations, self-modifying code, load illegal address ranges

---

* [让CPU黑盒不再黑——【TMA_自顶向下的CPU架构性能瓶颈分析方法】（五）Retiring](https://zhuanlan.zhihu.com/p/64576459)

* * [What does Intel mean by "retired"?](https://stackoverflow.com/questions/22368835/what-does-intel-mean-by-retired)

* * 现代x86 CPU内部会将CISC指令转换成RISC指令来执行，变成一条条uops，但是有些复杂的CISC指令，并不会通过Frontend中的Decoder来得到相应的uops，而是通过Microcode Sequencer (MS) unit来生成相应的uops指令。

1. Base
2. Microcode Sequencer：MS用于解析默认decoders不支持的CISC指令，比如对string重复执行move操作的指令，CPUID指令等，这些类型的指令均由MS生成。