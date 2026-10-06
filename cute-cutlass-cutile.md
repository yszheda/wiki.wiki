# cutlass
https://github.com/NVIDIA/cutlass

* [CUTLASS: Fast Linear Algebra in CUDA C++](https://developer.nvidia.com/blog/cutlass-linear-algebra-cuda/)
* [CUTLASS 2.x & CUTLASS 3.x Intro 学习笔记](https://mp.weixin.qq.com/s?__biz=MzA4MjY4NTk0NQ==&mid=2247523684&idx=1&sn=2e1aafc7c56bf22b944b6c18d39f038a&chksm=9f8327f2a8f4aee4f2456940f4937d416b3ba5e48d57d408efe9c554caa77a8baae9c1dabd60&mpshare=1&scene=1&srcid=0724UJRTTirefVHFMay1hIN0&sharer_shareinfo=2207a231b7a593578ce0233dcd50d32c&sharer_shareinfo_first=9466fa9ab3f45fe53bd48b71a9c6816a&version=4.1.26.6024&platform=win&nwr_flag=1#wechat_redirect)

---

## [reed的专栏 CUDA高性能编程: 高性能计算中CUDA软硬件体系](https://www.zhihu.com/column/c_1696937812497235968)

* [cute 之 Layout](https://zhuanlan.zhihu.com/p/661182311)
* [cute Layout 的代数和几何解释](https://zhuanlan.zhihu.com/p/662089556)
* [cute 之 Tensor](https://zhuanlan.zhihu.com/p/663093816)

---

---

## CUTLASS Tutorial from research.colfax-intl Blog

### [Tutorial: Matrix Transpose in CUTLASS](https://research.colfax-intl.com/tutorial-matrix-transpose-in-cutlass/)

### [CUTLASS Tutorial: Mastering the NVIDIA® Tensor Memory Accelerator (TMA)](https://research.colfax-intl.com/tutorial-hopper-tma/)

* TMA load: `mbarrier`
* TMA store: memory fence (`fence.proxy.async.shared::cta`)
  * two important qualifiers that describe the effect of the fence: the scope and the proxykind.

### [CUTLASS Tutorial: Fast Matrix-Multiplication with WGMMA on NVIDIA® Hopper™ GPUs](https://research.colfax-intl.com/cutlass-tutorial-wgmma-hopper/)

### [CUTLASS Tutorial: Efficient GEMM kernel designs with Pipelining](https://research.colfax-intl.com/cutlass-tutorial-design-of-a-gemm-kernel/)

### [Epilogue Fusion in CUTLASS with Epilogue Visitor Trees](https://research.colfax-intl.com/epilogue_visitor_tree/)

### [CUTLASS Tutorial: Persistent Kernels and Stream-K](https://research.colfax-intl.com/cutlass-tutorial-persistent-kernels-and-stream-k/)

* [CUTLASS Tutorial: Writing GEMM Kernels Using Tensor Memory For NVIDIA® Blackwell GPUs](https://research.colfax-intl.com/cutlass-tutorial-writing-gemm-kernels-using-tensor-memory-for-nvidia-blackwell-gpus/)
* [CUTLASS Tutorial: GEMM with Thread Block Clusters on NVIDIA® Blackwell GPUs](https://research.colfax-intl.com/cutlass-tutorial-gemm-with-thread-block-clusters-on-nvidia-blackwell-gpus/)
* [CUTLASS Tutorial: Sub-byte GEMM on NVIDIA® Blackwell GPUs](https://research.colfax-intl.com/cutlass-tutorial-sub-byte-gemm-on-nvidia-blackwell-gpus/)

* [CUTLASS 3.x APIs: Orthogonal, Reusable, and Composable Abstractions for GEMM Kernel Design (External)](https://research.colfax-intl.com/cutlass-3-x-apis-orthogonal-reusable-and-composable-abstractions-for-gemm-kernel-design-external/)

---

---

## Learn CUTLASS the hard way!

* [Learn CUTLASS the hard way!](https://www.kapilsharma.dev/posts/learn-cutlass-the-hard-way/)
* [Learn CUTLASS the hard way - part 2!](https://www.kapilsharma.dev/posts/learn-cutlass-the-hard-way-2/)

---


* [Nvidia Cute 实战-WarpSpecialization Gemm](https://zhuanlan.zhihu.com/p/8488333314)

## Layout

* [CuTe Layout Algebra](https://leimao.github.io/article/CuTe-Layout-Algebra/)
* [CuTe Index To Coordinate](https://leimao.github.io/blog/CuTe-Index-To-Coordinate/)
* [CuTe Inverse Layout](https://leimao.github.io/blog/CuTe-Inverse-Layout/)


* [cute 之 MMA抽象](https://zhuanlan.zhihu.com/p/663092747)

---

* [On CuTe layouts](https://hyhieu.github.io/blog/on_cute_layouts)

---

* [CUDA Tensor Layouts for Convolution](https://leimao.github.io/blog/CUDA-Convolution-Tensor-Layouts/)

---

---

* [NVIDIA Tensor Core TN Layout MMA Instruction](https://leimao.github.io/blog/NVIDIA-Tensor-Core-MMA-Instruction-TN-Layout/)

### Implementing Non-TN Layout GEMM Using NVIDIA Tensor Core TN Layout MMA Instructions

1. [GM -> SM] Physically transpose the input matrix $A$ from column-major to row-major layout in shared memory before loading it into registers for the MMA instruction.
2. [LM -> Reg] Logically transpose the input matrix $A$ by swapping the thread mapping and the value mapping when loading data from shared memory to registers for the MMA instruction.

---

---

* [CUTLASS CuTe GEMM细节分析（一）——ldmatrix的选择](https://zhuanlan.zhihu.com/p/702818267)


* [CUTLASS CuTe GEMM细节分析（二）——TiledCopy与cp.async](https://zhuanlan.zhihu.com/p/703560147)


* [cutlass GEMM 流水线——single-stage、pipelined、multi-stage](https://zhuanlan.zhihu.com/p/712451053)

## Swizzle

* [cutlass swizzle机制解析（一）](https://zhuanlan.zhihu.com/p/710337546)

* [CUDA Shared Memory Swizzling](https://leimao.github.io/blog/CUDA-Shared-Memory-Swizzling/)

* [实用 Swizzle 教程（一）](https://zhuanlan.zhihu.com/p/20579515046)
* [实用 Swizzle 教程（二）](https://zhuanlan.zhihu.com/p/21142007017)

## persistent kernel

* [What's the differences between the kernel fusion and persistent thread?](https://stackoverflow.com/questions/58402802/whats-the-differences-between-the-kernel-fusion-and-persistent-thread)

## warp specialization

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


# CuTe DSL

* [如何评价 CUTLASS 4.0 和 Python 版 CuTe DSL？](https://www.zhihu.com/question/1906035334489276939)
* [模型工程分享-搜广推场景下CuTe DSL Dense部分算子性能优化实践](https://zhuanlan.zhihu.com/p/1958539414352422756)

# cutile

* https://github.com/NVIDIA/cutile-python
* https://github.com/NVIDIA/cuda-tile
* https://docs.nvidia.com/cuda/tile-ir/

* [cuTile Python 学习笔记](https://mp.weixin.qq.com/s?__biz=MzYyNTg1OTA5MQ==&mid=2247486725&idx=1&sn=88cd006c2c49ec862ce136247144af72&poc_token=HIOSNmmjGcH7avqqLrEmD0_3rtIWvoF4-XWQMfnD)

* [NVIDIA TileIR Internals: from CuTile to MLIR/LLVM to SASS](https://maknee.github.io/blog/2026/NVIDIA-TileIR-Internals-from-CuTile-to-MLIR-LLVM-to-SASS/)

# GEMM / Matmul

* [CuTe ldmatrix](https://leimao.github.io/blog/CuTe-ldmatrix/)

* [[pytorch blog] Deep Dive on CUTLASS Ping-Pong GEMM Kernel](https://pytorch.org/blog/cutlass-ping-pong-gemm-kernel/)

---

# nv developer blog

## [(CUTLASS 1.x) CUTLASS: Fast Linear Algebra in CUDA C++](https://developer.nvidia.com/blog/cutlass-linear-algebra-cuda/)
### Software Pipelining

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/a7e4e6cf-0c83-407d-9708-b6f375209316" />

* We use double buffering at each level of the GEMM hierarchy to enable the upstream pipeline stage to write data to shared memory or registers while the dependent pipeline stage loads from its storage elements.
* Refer to: [`block_task::consume_tile()`](https://github.com/NVIDIA/cutlass/blob/v0.1.1/cutlass/gemm/block_task.h)

## [(CUTLASS 2.x) Implementing High Performance Matrix Multiplication Using CUTLASS v2.8](https://developer.nvidia.com/blog/implementing-high-performance-matrix-multiplication-using-cutlass-v2-8/)

## [(CUTLASS 3.x) CUTLASS: Principled Abstractions for Handling Multidimensional Data Through Tensors and Spatial Microkernels](https://developer.nvidia.com/blog/cutlass-principled-abstractions-for-handling-multidimensional-data-through-tensors-and-spatial-microkernels)
### CuTe layouts to transform and partition

TV layout: `(thread_idx,value_idx)`