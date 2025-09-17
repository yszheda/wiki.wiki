* [Kernel mode GPGPU usage](https://stackoverflow.com/questions/21852428/kernel-mode-gpgpu-usage)

# Vortex OpenGPU
* https://github.com/vortexgpgpu
* [vortex-gpgpu源代码分析](https://www.zhihu.com/column/c_1869518288956035074)

# GPUDirect
* https://developer.nvidia.com/gpudirect
* [Developing a Linux Kernel Module using GPUDirect RDMA](http://docs.nvidia.com/cuda/gpudirect-rdma/)

# HBM
* https://en.wikipedia.org/wiki/High_Bandwidth_Memory
* [GDDR6 vs DDR4 vs HBM2?为什么CPU还不用GDDR？异构内存的未来在哪里？](https://zhuanlan.zhihu.com/p/83935084)

# Drivers
## DRM
* https://en.wikipedia.org/wiki/Direct_Rendering_Manager


# NVLINK
* https://zh.wikipedia.org/wiki/NVLink
* https://en.wikipedia.org/wiki/NVLink
* [总线间的竞争——NVLINK for NVIDIA](http://bbs.expreview.com/thread-64213-1-1.html)

* [nvlink那些事……](https://zhuanlan.zhihu.com/p/639228770)

# MIG
* [Ride the Fast Lane to AI Productivity with Multi-Instance GPUs](https://blogs.nvidia.com/blog/2020/05/14/multi-instance-gpus/)

# NCCL
* https://developer.nvidia.com/nccl

# MPS
* [CUDA 多进程服务工具MPS为啥这么有用？](https://cloud.tencent.com/developer/article/1531537)
* [找到了救命的东西 NVIDIA MPS (multi-process service)](https://www.cnblogs.com/xingzifei/p/6135472.html)
* [基于Volta MPS执行资源配置下的多容器共享GPU性能测试](https://blog.csdn.net/beckham999221/article/details/86644970)

# Render
* [万字长文，GPU Render Engine 详细介绍](https://zhuanlan.zhihu.com/p/630331896)

# Simulator
* [GPGPU-sim研究](https://www.zhihu.com/column/c_1842139974226567169)

# NV GPU Architecture
* [移动设备GPU架构知识汇总](https://zhuanlan.zhihu.com/p/112120206)
* [Intel核显的一些解析](https://zhuanlan.zhihu.com/p/102049728)
* [NVIDIA GPU的一些解析（一）](https://zhuanlan.zhihu.com/p/258196004)

## Warp Scheduler

* [关于gpu的warp调度问题？](https://www.zhihu.com/question/59257158)
* [Hardware scheduler](https://devtalk.nvidia.com/default/topic/1025994/cuda-programming-and-performance/hardware-scheduler/)

## PTX Cache Operators

* https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators
* [NVIDIA PTX Cache Operators行为探究](https://zhuanlan.zhihu.com/p/683947496)
* [现代GPU体系结构Cache Operators行为研究](https://zhuanlan.zhihu.com/p/691104610)

## Memory Consistency

* [关于现代GPU体系结构内存一致性（Memory Consistency）模型的一些猜想（一）](https://zhuanlan.zhihu.com/p/6842963374)
* [关于现代GPU体系结构内存一致性（Memory Consistency）模型的一些猜想（二）——同步性能](https://zhuanlan.zhihu.com/p/26116356638)

## Volta
* https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf

## Pascal
* https://en.wikipedia.org/wiki/Pascal_(microarchitecture)

-----

* https://images.nvidia.com/content/pdf/tesla/whitepaper/pascal-architecture-whitepaper.pdf

### Pascal Streaming Multiprocessor
> The GP100 SM is partitioned into two processing blocks, each having 32 single-precision CUDA Cores, an instruction buffer, a warp scheduler, and two dispatch units.
>
> threads across the GPU have access to more registers, and GP100 supports more threads, warps, and thread blocks in flight compared to prior GPU generations.

> Each warp scheduler (one per processing block) is capable of dispatching two warp instructions per clock.

### Support for FP16 Arithmetic Speeds Up Deep Learning
> Note: In GP100, two FP16 operations can be performed using a single paired-operation instruction.

### L1/L2 Cache Changes in GP100
> A dedicated shared memory per SM means applications no longer need to select a preference of the L1/shared split for optimal performance– the full 64 KB per SM is always available for shared memory. 

### Compute Preemption
> The new Pascal GP100 Compute Preemption feature allows compute tasks running on the GPU to be interrupted at instruction-level granularity, and their context swapped to GPU DRAM. This permits other applications to be swapped in and run, followed by the original task’s context being swapped back in to continue execution where it left off.

> In contrast, the Kepler GPU architecture only provided coarser-grained preemption at the level of a block of threads in a compute kernel. This blocklevel preemption required that all threads of a thread block complete before the hardware can context switch to a different context.

-----

* [Preemption Improved: Fine-Grained Preemption for Time-Critical Tasks](https://www.anandtech.com/show/10325/the-nvidia-geforce-gtx-1080-and-1070-founders-edition-review/10)

## Maxwell
* https://en.wikipedia.org/wiki/Maxwell_(microarchitecture)
* https://developer.nvidia.com/maxwell-compute-architecture

-----

* [5 Things You Should Know About the New Maxwell GPU Architecture](https://devblogs.nvidia.com/5-things-you-should-know-about-new-maxwell-gpu-architecture/)

> ### 1. The Heart of Maxwell: More Efficient Multiprocessors
> #### Improved Instruction Scheduling
> As with SMX, each SMM has four warp schedulers, but unlike SMX, all core SMM functional units are assigned to a particular scheduler, with no shared units.
> #### Increased Occupancy for Existing Code
> The register file size and the maximum number of concurrent warps in SMM are the same as in SMX (64k 32-bit registers and 64 warps, respectively), as is the maximum number of registers per thread (255).
>
> However the maximum number of active thread blocks per multiprocessor has been doubled over SMX to 32, which should result in an automatic occupancy improvement for kernels that use small thread blocks of 64 or fewer threads (assuming available registers and shared memory are not the occupancy limiter).
> #### Reduced Arithmetic Instruction Latency

> ### 2. Larger, Dedicated Shared Memory
> A significant improvement in SMM is that it provides 64KB of dedicated shared memory per SM—unlike Fermi and Kepler, which partitioned the 64KB of memory between L1 cache and shared memory. 

> ### 3. Fast Shared Memory Atomics
> Maxwell provides native shared memory atomic operations for 32-bit integers and native shared memory 32-bit and 64-bit compare-and-swap (CAS), which can be used to implement other atomic functions.

> ### 4. Support for Dynamic Parallelism


-----

* [Maxwell: The Most Advanced CUDA GPU Ever Made](https://devblogs.nvidia.com/maxwell-most-advanced-cuda-gpu-ever-made/)

> ### SMM: The Maxwell Multiprocessor
> SMM uses a quadrant-based design with four 32-core processing blocks each with a dedicated warp scheduler capable of dispatching two instructions per clock. Each SMM provides eight texture units, one polymorph engine (geometry processing for graphics), and dedicated register file and shared memory.

> there are now specialized integer instructions that can accelerate pointer arithmetic. These instructions are most efficient when data structures are a power of two in size, and here’s a tip provided by the Maxwell Tuning Guide:
> > Note: As was already the recommended best practice, signed arithmetic should be preferred over unsigned arithmetic wherever possible for best throughput on SMM. The C language standard places more restrictions on overflow behavior for unsigned math, limiting compiler optimization opportunities.

> ### Larger, Dedicated Shared Memory (96KB)

> ### Larger L2 Cache

> ### Shared Memory Atomics
> Maxwell introduces native shared memory atomic operations for 32-bit integers and native shared memory 32-bit and 64-bit compare-and-swap (CAS), which can be used to implement other atomic functions with reduced overhead compared to the Fermi and Kepler methods. This should make it much more efficient to implement things like list and stack data structures shared by the threads of a block.

> ### More Active Thread Blocks Per SM
> Maxwell increases the maximum active thread blocks per SM from 16 to 32. This should help improve occupancy of kernels running on small thread blocks (such as 64 threads per block).

-----

* [Understanding CUDA scheduling](https://devtalk.nvidia.com/default/topic/743377/understanding-cuda-scheduling/)
* [How do nVIDIA CC 2.1 GPU warp schedulers issue 2 instructions at a time for a warp?](https://stackoverflow.com/questions/9886002/how-do-nvidia-cc-2-1-gpu-warp-schedulers-issue-2-instructions-at-a-time-for-a-wa)



## Kepler
* https://en.wikipedia.org/wiki/Kepler_%28microarchitecture%29
* https://www.nvidia.com/object/nvidia-kepler.html

## Fermi
* https://en.wikipedia.org/wiki/Fermi_(microarchitecture)
* https://github.com/hyqneuron/asfermi

-----

* https://www.nvidia.com/content/PDF/fermi_white_papers/NVIDIA_Fermi_Compute_Architecture_Whitepaper.pdf

The key architectural highlights of Fermi are:
* • Third Generation Streaming Multiprocessor (SM)
* * o 32 CUDA cores per SM, 4x over GT200
* * o 8x the peak double precision floating point performance over GT200
* * o Dual Warp Scheduler simultaneously schedules and dispatches instructions from two independent warps
* * o 64 KB of RAM with a configurable partitioning of shared memory and L1 cache
* • Second Generation Parallel Thread Execution ISA
* * o Unified Address Space with Full C++ Support
* * o Optimized for OpenCL and DirectCompute
* * o Full IEEE 754-2008 32-bit and 64-bit precision
* * o Full 32-bit integer path with 64-bit extensions
* * o Memory access instructions to support transition to 64-bit addressing
* * o Improved Performance through Predication
* • Improved Memory Subsystem
* * o NVIDIA Parallel DataCache hierarchy with Configurable L1 and Unified L2 Caches
* * o First GPU with ECC memory support
* * o Greatly improved atomic memory operation performance
* • NVIDIA GigaThread Engine
* * o 10x faster application context switching
* * o Concurrent kernel execution
* * o Out of Order thread block execution
* * o Dual overlapped memory transfer engines


> Each thread within a thread block executes an instance of the kernel, and has a thread ID within its thread block, program counter, registers, per-thread private memory, inputs, and output results. 
>
> In the CUDA parallel programming model, each thread has a per-thread private memory space used for register spills, function calls, and C automatic array variables. Each thread block has a per-Block shared memory space used for inter-thread communication, data sharing, and result sharing in parallel algorithms. Grids of thread blocks share results in Global Memory space after kernel-wide global synchronization. 

> CUDA’s hierarchy of threads maps to a hierarchy of processors on the GPU;
> a GPU executes one or more kernel grids; a streaming multiprocessor (SM) executes one or more thread blocks;
> and CUDA cores and other execution units in the SM execute threads.
> The SM executes threads in groups of 32 threads called a warp.

### Third Generation Streaming Multiprocessor
#### 512 High Performance CUDA cores
* Each SM features 32 CUDA processors.
* Each CUDA processor has a fully pipelined integer arithmetic logic unit (ALU) and floating point unit (FPU).
* The Fermi architecture implements the new _IEEE 754-2008_ floating-point standard, providing the fused multiply-add (FMA) instruction for both single and double precision arithmetic. FMA improves over a multiply-add (MAD) instruction by doing the multiplication and addition with a single final rounding step, with no loss of precision in the addition. FMA is more accurate than performing the operations separately.
#### 16 Load/Store Units
> Each SM has 16 load/store units, allowing source and destination addresses to be calculated for sixteen threads per clock. Supporting units load and store the data at each address to cache or DRAM.
#### Four Special Function Units
> Special Function Units (SFUs) execute transcendental instructions such as sin, cosine, reciprocal, and square root. Each SFU executes one instruction per thread, per clock; a warp executes over eight clocks. The SFU pipeline is decoupled from the dispatch unit, allowing the dispatch unit to issue to other execution units while the SFU is occupied.
#### Designed for Double Precision
> up to 16 double precision fused multiply-add operations can be performed per SM, per clock
#### Dual Warp Scheduler
> Fermi’s dual warp scheduler selects two warps, and issues one instruction from each warp to a group of sixteen cores, sixteen load/store units, or four SFUs. Because warps execute independently, Fermi’s scheduler does not need to check for dependencies from within the instruction stream.
#### 64 KB Configurable Shared Memory and L1 Cache

### Second Generation Parallel Thread Execution ISA
The primary goals of PTX are:
*  Provide a stable ISA that spans multiple GPU generations
*  Achieve full GPU performance in compiled applications
*  Provide a machine-independent ISA for C, C++, Fortran, and other compiler targets.
*  Provide a code distribution ISA for application and middleware developers
*  Provide a common ISA for optimizing code generators and translators, which map PTX to specific target machines.
*  Facilitate hand-coding of libraries and performance kernels
*  Provide a scalable programming model that spans GPU sizes from a few cores to many parallel cores

PTX 2.0 introduces several new features that greatly improve GPU programmability, accuracy, and performance:  full IEEE 32-bit floating point precision, unified address space for all variables and pointers, 64-bit addressing, and new instructions for OpenCL and DirectCompute. Most importantly, PTX 2.0 was specifically designed to provide full support for the C++ programming language.

#### Unified Address Space enables Full C++ Support
Fermi and the PTX 2.0 ISA implement a unified address space that unifies the three separate address spaces (thread private local, block shared, and global) for load and store operations.
#### Optimized for OpenCL and DirectCompute
#### IEEE 32-bit Floating Point Precision

### Memory Subsystem Innovations
#### NVIDIA Parallel DataCache with Configurable L1 and Unified L2 Cache
> Traditional GPU architectures support a read-only "load" path for texture operations and a write-only "export" path for pixel data output. However, this approach is poorly suited to executing general purpose C or C++ thread programs that expect reads and writes to be ordered. (read after write hazard)
>
> The Fermi architecture addresses this challenge by implementing a single unified memory request path for loads and stores, with an L1 cache per SM multiprocessor and unified L2 cache that services all operations (load, store and texture). 
#### First GPU with ECC Memory Support
> Naturally occurring radiation can cause a bit stored in memory to be altered, resulting in a soft error. ECC technology detects and corrects single-bit soft errors before they affect the system. 

> Fermi supports Single-Error Correct Double-Error Detect (SECDED) ECC codes that correct any single bit error in hardware as the data is accessed. In addition, SECDED ECC ensures that all double bit errors and many multi-bit errors are also be detected and reported so that the program can be re-run rather than being allowed to continue executing with bad data.

> Fermi’s register files, shared memories, L1 caches, L2 cache, and DRAM memory are ECC protected.

> Fermi supports industry standards for checking of data during transmission from chip to chip.
#### Fast Atomic Memory Operations

### GigaThread Thread Scheduler
> At the chip level, a global work distribution engine schedules thread blocks to various SMs, while at the SM level, each warp scheduler distributes warps of 32 threads to its execution units.
#### 10x Faster Application Context Switching
> The Fermi pipeline is optimized to reduce the cost of an application context switch to below 25 microseconds
#### Concurrent Kernel Execution
> On the Fermi architecture, different kernels of the same CUDA context can execute concurrently, allowing maximum utilization of GPU resources. Kernels from different application contexts can still run sequentially with great efficiency thanks to the improved context switching performance.

-----

* [NVIDIA Fermi Architecture](http://www.orangeowlsolutions.com/archives/388)
* [Nvidia's 'Fermi' GPU architecture revealed](https://techreport.com/review/17670/nvidia-fermi-gpu-architecture-revealed)

## Tesla
* https://en.wikipedia.org/wiki/Tesla_(microarchitecture)

* [NVIDIA GT200 GPU and Architecture Analysis - Page 8](https://www.beyond3d.com/content/reviews/51/8)

## Volta
* [Independent Thread Scheduling since Volta](https://stackoverflow.com/questions/70987051/independent-thread-scheduling-since-volta)
* [Hacker News: Gentle introduction to GPUs inner workings](https://news.ycombinator.com/item?id=28728138)
* [Hacker News: SIMD < SIMT < SMT: Parallelism in Nvidia GPUs (2011)](https://news.ycombinator.com/item?id=40630676)

## Hopper
* [[Hopper 架构特性学习笔记 Part1] Distributed Shared Memory](https://zhuanlan.zhihu.com/p/708645371)
* [[Hopper 架构特性学习笔记 Part2] Tensor Memory Access（TMA）](https://zhuanlan.zhihu.com/p/709750258)

* [NVIDIA Hopper Features "SM-to-SM" Comms Within GPC That Minimize Cache Roundtrips and Boost Multi-Instance Performance](https://www.techpowerup.com/298096/nvidia-hopper-features-sm-to-sm-comms-within-gpc-that-minimize-cache-roundtrips-and-boost-multi-instance-performance)

* [跟着NV Hopper学异构：从GPGPU到DSA](https://zhuanlan.zhihu.com/p/487076260)

### warp specialization

* https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#spatial-partitioning-also-known-as-warp-specialization
* [[cutlass doc] Hopper Warp Specialization](https://github.com/NVIDIA/cutlass/blob/main/media/docs/cpp/efficient_gemm.md#hopper-warp-specialization)

* [为什么Hopper架构上warp-specialization比multi-stage要好？](https://www.zhihu.com/question/11261005710)

---

[sc11] CudaDMA - Optimizing GPU Memory Bandwidth via Warp Specialization

#### 2.3 GPU Performance Challenges

##### 2.3.1 Computational Bottlenecks

* **Many long-latency memory accesses**: If enough long latency memory accesses fill up the memory system’s buffers, then a warp’s instruction stream will stall due to the in-order nature of SMs, preventing independent computational instructions from being issued.
* **Coarse-grained synchronization**: Using coarse grained barriers implies that all threads within a CTA must always wait for the slowest warp to finish executing before execution on all warps can continue, even when independent work could be executed.
* **Data Access Patterns**: Accessing data different from the CTA size and dimensionality will require conditional branches which can lead to intra-warp divergence and bank conflicts in accessing shared memory.

##### 2.3.2 Memory System Bottlenecks

Memory Level Parallelism (MLP)

* **Instruction Issue**: If a warp’s instruction stream stalls due to computational resources being over-subscribed then independent memory operations could be prevented from issuing.
* **Data Access Patterns**: Accessing data sufficiently different from the CTA size and dimensionality can prevent memory operations from coalescing, which would result in serialization. This effect severely decreases the MLP achieved by a GPU.


#### 4.2 Fine-Grained Synchronization

* We use the PTX instruction `bar.arrive`, which allows a thread to signal its arrival at a named barrier without blocking the thread’s execution.
* For blocking operations we use the PTX instruction `bar.sync` to block on a named barrier.

![WXWorkCapture_17436708054783](https://github.com/user-attachments/assets/0ebd9762-e436-4e43-a822-1e50bb9a3d0f)

#### 4.3 Buffering Techniques

* **single buffering**:
* * Pros: allow the hardware to overlap the compute threads of one CTA with the DMA warps of another.
* * Cons: at any point in time only the DMA threads or the compute threads are active.
* **double buffering**:
* * Pros: The compute threads will always be busy computing on one of the two buffers. Additionally at least one set of DMA warps will be issuing memory operations at all times ensuring better MLP.
* * Cons: Double buffering does incur a cost by having many DMA warps.If an application is limited by registers, then double buffering will waste these resources as some DMA warps will be inactive at all points in time.
* **manual double buffering**:

![WXWorkCapture_17436710145890](https://github.com/user-attachments/assets/c735c7ba-1c4f-409f-9056-11e26ec76ebb)

---

* [GPGPU Arch(二) —— 漫谈 Hopper WarpSpecialization Pingpong/Cooperative 设计](https://zhuanlan.zhihu.com/p/1929932276499722808)

## Blackwell

* https://images.nvidia.cn/aem-dam/Solutions/geforce/blackwell/nvidia-rtx-blackwell-gpu-architecture.pdf