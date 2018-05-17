# GPUDirect
* https://developer.nvidia.com/gpudirect
* [Developing a Linux Kernel Module using GPUDirect RDMA](http://docs.nvidia.com/cuda/gpudirect-rdma/)

# HBM
* https://en.wikipedia.org/wiki/High_Bandwidth_Memory

# NVLINK
* https://zh.wikipedia.org/wiki/NVLink
* https://en.wikipedia.org/wiki/NVLink
* [总线间的竞争——NVLINK for NVIDIA](http://bbs.expreview.com/thread-64213-1-1.html)

# NCCL
* https://developer.nvidia.com/nccl

# Architecture
* [Hardware scheduler](https://devtalk.nvidia.com/default/topic/1025994/cuda-programming-and-performance/hardware-scheduler/)
## Volta
* https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf
## Pascal
* https://en.wikipedia.org/wiki/Pascal_(microarchitecture)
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

## Maxwell
* https://en.wikipedia.org/wiki/Maxwell_(microarchitecture)
* https://developer.nvidia.com/maxwell-compute-architecture

* [Maxwell: The Most Advanced CUDA GPU Ever Made](https://devblogs.nvidia.com/maxwell-most-advanced-cuda-gpu-ever-made/)
> Each SMM provides eight texture units, one polymorph engine (geometry processing for graphics), and dedicated register file and shared memory.

> there are now specialized integer instructions that can accelerate pointer arithmetic. These instructions are most efficient when data structures are a power of two in size, and here’s a tip provided by the Maxwell Tuning Guide:
> > Note: As was already the recommended best practice, signed arithmetic should be preferred over unsigned arithmetic wherever possible for best throughput on SMM. The C language standard places more restrictions on overflow behavior for unsigned math, limiting compiler optimization opportunities.

> ### Shared Memory Atomics
> Maxwell introduces native shared memory atomic operations for 32-bit integers and native shared memory 32-bit and 64-bit compare-and-swap (CAS), which can be used to implement other atomic functions with reduced overhead compared to the Fermi and Kepler methods. This should make it much more efficient to implement things like list and stack data structures shared by the threads of a block.

> Maxwell increases the maximum active thread blocks per SM from 16 to 32. This should help improve occupancy of kernels running on small thread blocks (such as 64 threads per block).

## Kepler
* https://en.wikipedia.org/wiki/Kepler_%28microarchitecture%29
* https://www.nvidia.com/object/nvidia-kepler.html

## Fermi
* https://www.nvidia.com/content/PDF/fermi_white_papers/NVIDIA_Fermi_Compute_Architecture_Whitepaper.pdf

The key architectural highlights of Fermi are:
* • Third Generation Streaming Multiprocessor (SM)
* * o 32 CUDA cores per SM, 4x over GT200
* * o 8x the peak double precision floating point performance over GT200
* * o Dual Warp Scheduler simultaneously schedules and dispatches instructions
* * from two independent warps
* * o 64 KB of RAM with a configurable partitioning of shared memory and L1 cache
* • Second Generation Parallel Thread Execution ISA
* * o Unified Address Space with Full C++ Support
* * o Optimized for OpenCL and DirectCompute
* * o Full IEEE 754-2008 32-bit and 64-bit precision
* * o Full 32-bit integer path with 64-bit extensions
* * o Memory access instructions to support transition to 64-bit addressing
* * o Improved Performance through Predication
* • Improved Memory Subsystem
* * o NVIDIA Parallel DataCacheTM hierarchy with Configurable L1 and Unified L2 Caches
* * o First GPU with ECC memory support
* * o Greatly improved atomic memory operation performance
* • NVIDIA GigaThread Engine
* * o 10x faster application context switching
* * o Concurrent kernel execution
* * o Out of Order thread block execution
* * o Dual overlapped memory transfer engines