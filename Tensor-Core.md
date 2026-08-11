# Architecture

---

## [NVIDIA Tensor Core Evolution: From Volta To Blackwell](https://newsletter.semianalysis.com/p/nvidia-tensor-core-evolution-from-volta-to-blackwell)
### Tensor Core Architecture Evolution
#### Volta
##### Why NVIDIA Added Tensor Cores

<img width="797" height="226" alt="image" src="https://github.com/user-attachments/assets/d23f7fa3-15de-426d-a175-1b81cbaaa3c4" />

##### 1st Generation Tensor Core - Warp-scoped MMA
#### Turing (sm75)

+ INT8 and INT4

#### Ampere (sm80)
##### Asynchronous Data Copy

> Pre-Ampere: MMA instructions have high register usage and must share the register file with data-loading operations, causing high register pressure and wasting memory bandwidth for copying data in and out of RF.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/09ea9e09-3ffe-4ba2-b4c0-5936a51378a0" />

##### 3rd Generation Tensor Core - Warp-level Synchronous MMA

* [warp-level `ldmatrix`](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#warp-level-matrix-instructions-ldmatrix)
  * [Developing CUDA Kernels to Push Tensor Cores to the Absolute Limit on NVIDIA A100](https://www.nvidia.com/en-us/on-demand/session/gtcsj20-s21745/)
* + BF16

#### Hopper (sm90)
##### Thread Block Cluster

* + cooperative grid array (CGA)
  * [what's cga in cuda programming model](https://stackoverflow.com/questions/78510678/whats-cga-in-cuda-programming-model)
  * https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#cooperative-groups
  * https://developer.nvidia.com/blog/cooperative-groups/
* + distributed shared memory (DSMEM)

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/d1f95e64-822b-4888-b37a-84c6029c7b37" />

##### Tensor Memory Accelerator

* + Tensor Memory Accelerator (TMA) to each Hopper SM
* TMA frees up threads to execute other independent work, handling address generation and offering additional benefits such as out-of-bounds handling.
* [`cp.async.bulk`](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html?highlight=tcgen05%2520cp#data-movement-and-conversion-instructions-bulk-copy)
* However, for small requests, TMA loads have higher latency than regular async data copies because of the address generation overhead.
  => in LLM inference, TMA is not suitable for workloads that load KV cache in small chunks, but works well when each chunk is a multiple of 16 bytes.
  * [SGLang prefix caching](https://lmsys.org/blog/2024-01-17-sglang/)
  * paper [FlashInfer](https://arxiv.org/abs/2501.01005) section 3.2.1
  * paper [Hardware-Efficient Attention for Fast Decoding](https://arxiv.org/abs/2505.21487v1) section 4.2
  * [ThunderKittens MLA decode](https://github.com/HazyResearch/ThunderKittens/blob/mla/kernels/attn/demo/mla_decode/template_mla_decode.cu#L117)
* TMA supports a mode of loading data called multicast => reduces L2 cache traffic and subsequently reduces HBM traffic
  * [Jay Shah’s TMA tutorial](https://research.colfax-intl.com/tutorial-hopper-tma/)

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/579fcac2-3446-4d0f-92aa-3bb180ad80ef" />

##### 4th Generation Tensor Core - Warpgroup-level Asynchronous MMA

> While all threads in a warpgroup collectively hold the output matrix in their registers, Hopper Tensor Cores can directly load operands from shared memory instead of registers, saving register space and bandwidth. Specifically, operand matrix A can reside in either registers or shared memory, while operand matrix B can only be accessed through shared memory.

* [CUDA documentation wgmma section](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html?highlight=tcgen05%2520cp#asynchronous-warpgroup-level-matrix-instructions)

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/1427b124-106a-422b-a459-6e838f05f654" />

* + FP8 (E4M3 and E5M2)
  *  [the accumulation path was implemented as a 22-bit fixed-point format (13-bit mantissa plus sign and exponent bits)](https://arxiv.org/abs/2412.19437)

References:
* GTC talk: [Inside the NVIDIA Hopper Architecture](https://www.nvidia.com/en-us/on-demand/session/gtcspring22-s42663/)
* NVIDIA blog post overview: [NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)
* Whitepaper: [NVIDIA H100 Tensor Core GPU Architecture](https://resources.nvidia.com/en-us-data-center-overview/gtc22-whitepaper-hopper)
* Microbenchmarking: [Benchmarking and Dissecting the Nvidia Hopper GPU Architecture](https://arxiv.org/abs/2402.13499)
* Microbenchmarking: [Dissecting the NVIDIA Hopper Architecture through Microbenchmarking and Multiple Level Analysis](https://arxiv.org/abs/2501.12084)

* Programming:
  * GTC talk: [Optimizing Applications for Hopper Architecture](https://www.nvidia.com/en-us/on-demand/session/gtcspring23-s51119/?playlistId=playList-43cec6e2-ef10-488a-aba2-6ef775db065a)
  * CUTLASS talk: [Developing Optimal CUDA Kernels on Hopper Tensor Cores](https://www.nvidia.com/en-us/on-demand/session/gtcspring23-s51413/)
  * Colfax blog post: [CUTLASS Tutorial: Fast Matrix-Multiplication with WGMMA on NVIDIA Hopper GPUs](https://research.colfax-intl.com/cutlass-tutorial-wgmma-hopper/)

#### Blackwell (sm100)
##### Tensor Memory

* + Tensor Memory (TMEM) specialized for Tensor Core operations
* On every SM, TMEM has 128 rows (lanes) and 512 columns of 4-byte cells, totaling to 256 KB, which is also the size of the register file on an SM.
* restricted memory access pattern: it takes a warpgroup to access the whole TMEM, and each warp in a warpgroup can only access a specific set of lanes. =>
  * hardware designers can reduce the number of access ports, saving chip space.
  * epilogue operations need a warpgroup to operate.

##### CTA Pair

A CTA pair maps to a Texture Processing Cluster (TPC), which consists of two SMs and combines with other TPCs to form a GPC. When Blackwell Tensor Core operations perform at a CTA pair granularity, the two CTAs are able to share input operands. => reduces both SMEM capacity and bandwidth requirements.

##### Tensor Core 5th Generation MMA

* + `tcgen05.mma`: single thread semantics
* Operands now reside in shared memory and Tensor Memory.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/8a63073c-5679-4bf8-be15-883fc9782275" />

* + `MMA.2SM`

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/b707f177-6b57-4a7f-a524-a2c550d06b13" />

* + convolutions: [weight stationary MMA instruction](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#tcgen05-mma-instructions-mma-ws)
* + microscaling floating-point format (MXFP), including MXFP8, MXFP6, and MXFP4.
  * [Microscaling Data Formats for Deep Learning](https://arxiv.org/abs/2310.10537)

### Side Note: Structured Sparsity

* Ampere: 2:4 structured sparsity
  * [Dissecting the NVIDIA Hopper Architecture through Microbenchmarking and Multiple Level Analysis](https://arxiv.org/abs/2501.12084)
* Blackwell: pair‑wise 4 : 8 structured sparsity for the NVFP4 data type.

### Tensor Core Size Increases

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/b3a55650-3a0a-4d69-90b2-fb40ea13d208" />

<img width="882" height="350" alt="image" src="https://github.com/user-attachments/assets/e55d7e7c-16e6-4791-8bcb-7de4d260de6d" />

* Cons:
  * having a large number of cores suffer from the [tile quantization effect](https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html#tile-quant)
  * having a large core size leads to [wave quantization effect](https://docs.nvidia.com/deeplearning/performance/dl-performance-matrix-multiplication/index.html#wave-quant).

* Pros:
  * Having larger MMA shapes enhances the operand sharing granularity. Specifically, launching fewer larger tiles would increase the data reuse, saving memory footprint and bandwidth of RF and SMEM.
    * a quadpair of 8 threads (Volta) -> a warp of 32 threads (Ampere) -> a warpgroup of 128 threads (Hopper)

### Memory Size Increase

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/508b3fa7-0359-4576-b6b1-6b75592ef420" />

> Tensor Core throughput doubled every generation, but global memory load latency didn’t decrease and in fact increased. As a result, we need to increase the staging memory size for buffering more data.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/df048be0-8c86-4427-8679-05d4b6cdbad9" />

### Asynchrony of MMA Instruction

<img width="882" height="270" alt="image" src="https://github.com/user-attachments/assets/14885be4-0cb1-4e18-b12f-187f42ce8b27" />

* `MMA` from synchronous to asynchronous => overlap `LDSM` instructions.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/1ecbf9ce-bcce-47a5-82b1-aec6fde8dbb0" />

### Data Type Precision Reduction

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/710a0839-0844-4af3-937f-cb61854bdfa2" />


---


## Hopper

* [NVIDIA Hopper架构TensorCore分析(1)](https://zhuanlan.zhihu.com/p/601288749)
* [NVIDIA Hopper架构TensorCore分析(2)](https://zhuanlan.zhihu.com/p/601521031)
* [NVIDIA Hopper架构TensorCore分析(3)](https://zhuanlan.zhihu.com/p/605279737)
* [NVIDIA Hopper架构TensorCore分析(4)](https://zhuanlan.zhihu.com/p/654067822)

## Blackwell

* [NVIDIA Blackwell架构TensorCore分析(1)](https://zhuanlan.zhihu.com/p/20334340942)

---

* [Nvidia Tensor Core-CUDA HGEMM Advanced Optimization](https://bruce-lee-ly.medium.com/nvidia-tensor-core-cuda-hgemm-advanced-optimization-5a17eb77dd85)
* [NVIDIA Tensor Core Programming](https://leimao.github.io/blog/NVIDIA-Tensor-Core-Programming/)

* https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#warp-level-matrix-instructions-mma

* [Nvidia Tensor Core-Preliminary Exploration](https://bruce-lee-ly.medium.com/nvidia-tensor-core-preliminary-exploration-10618787615a)
* [Nvidia Tensor Core-Getting Started with WMMA API Programming](https://bruce-lee-ly.medium.com/nvidia-tensor-core-introduction-to-wmma-api-programming-21bcfee4ec45)
* [Nvidia Tensor Core-Getting Started with MMA PTX Programming](https://bruce-lee-ly.medium.com/nvidia-tensor-core-getting-started-with-mma-ptx-programming-508e44a6cb7d)

* [Tips for Optimizing GPU Performance Using Tensor Cores](https://developer.nvidia.com/blog/optimizing-gpu-performance-tensor-cores/)


* [Does PTX (8.4) not cover smaller-shape WMMA instructions?](https://stackoverflow.com/questions/78146946/does-ptx-8-4-not-cover-smaller-shape-wmma-instructions)

* [揭秘 Tensor Core 底层：如何让AI计算速度飞跃](https://zhuanlan.zhihu.com/p/697571068)
* [加速矩阵计算：英伟达TensorCore架构演进与原理最全解析](https://zhuanlan.zhihu.com/p/695336039)

## Layout

* [CUDA Tensor Layouts for Convolution](https://leimao.github.io/blog/CUDA-Convolution-Tensor-Layouts/)
* [NHWC vs NCHW : A memory access perspective on GPUs](https://medium.com/@deepika_writes/nhwc-vs-nchw-a-memory-access-perspective-on-gpus-4e79bd3b1b54)
* [How much faster is NCHW compared to NHWC in TensorFlow/cuDNN?](https://stackoverflow.com/questions/44280335/how-much-faster-is-nchw-compared-to-nhwc-in-tensorflow-cudnn)
* [tensorflow layout optimizer && conv autotune](https://www.cnblogs.com/deepllz/p/11350964.html)

### NC/32HW32 Memory Layout

* https://docs.nvidia.com/deeplearning/cudnn/frontend/latest/developer/core-concepts.html#nc-32hw32-memory-layout

---

# TMA (Tensor Memory Accelerator)

---

## [reed的专栏 CUDA高性能编程: 高性能计算中CUDA软硬件体系](https://www.zhihu.com/column/c_1696937812497235968)

### [cute 之 Hopper TMA](https://zhuanlan.zhihu.com/p/1985678344352731952)
### [cute 之 Hopper MBarrier](https://zhuanlan.zhihu.com/p/1962636004235153810)
### [cute 之 TMA Descriptor编码与隐藏的第21bit](https://zhuanlan.zhihu.com/p/2037200219700449995)
---