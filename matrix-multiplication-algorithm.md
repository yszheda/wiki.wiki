* https://en.wikipedia.org/wiki/Matrix_multiplication
* https://en.wikipedia.org/wiki/Strassen_algorithm
* https://en.wikipedia.org/wiki/Cache-oblivious_algorithm

* https://github.com/flame/how-to-optimize-gemm
* [BLISlab: A Sandbox for Optimizing GEMM](https://github.com/flame/blislab)

* [Eigen](http://eigen.tuxfamily.org/dox/index.html)

* [BLAS-level CPU Performance in 100 Lines of C](https://cs.stanford.edu/people/shadjis/blas.html)
* https://github.com/HazyResearch/blocking-tutorial

* https://github.com/yuninxia/awesome-gemm

# Emulation of FP32 and FP64 matmuls
## [DGEMM on Integer Matrix Multiplication Unit](https://arxiv.org/abs/2306.11975)

## [Performance Enhancement of the Ozaki Scheme on Integer Matrix Multiplication Unit](https://arxiv.org/abs/2409.13313)

## [Hardware Trends Impacting Floating-Point Computations In Scientific Applications](https://arxiv.org/abs/2411.12090)

## [Recovering single precision accuracy from Tensor Cores while surpassing the FP32 theoretical peak performance](https://arxiv.org/pdf/2203.03341)

# FP8 FP4 Quantization

* [[CUDA] Using FP8 and FP4 with Transformer Engine](https://docs.nvidia.com/deeplearning/transformer-engine/user-guide/examples/fp8_primer.html)
* [Per-Tensor and Per-Block Scaling Strategies for Effective FP8 Training](https://developer.nvidia.com/blog/per-tensor-and-per-block-scaling-strategies-for-effective-fp8-training/)

* [DeepSeek-V3 FP8量化浅析](https://zhuanlan.zhihu.com/p/20269638568)
* https://github.com/NVIDIA/cutlass/pull/1932
* https://github.com/NVIDIA/cutlass/pull/2037

* [Blockwise FP8 Fused Gated GEMM](https://zhuanlan.zhihu.com/p/2005308056888701925)
* [Blockwise FP8 Fused Gated GEMM--v2 优化版](https://zhuanlan.zhihu.com/p/2012194912192442403)

## colfax tutorials

* [CUTLASS Tutorial: Sub-byte GEMM on NVIDIA® Blackwell GPUs](https://research.colfax-intl.com/cutlass-tutorial-sub-byte-gemm-on-nvidia-blackwell-gpus/)
* [CUTLASS Tutorial: Hardware-supported Block-scaling with NVIDIA Blackwell GPUs](https://research.colfax-intl.com/cutlass-tutorial-hardware-supported-block-scaling-with-nvidia-blackwell-gpus/)
* [NVFP4 Blockscaled GEMM on NVIDIA RTX Pro Blackwell GPUs (SM12x)](https://research.colfax-intl.com/cutlass-tutorial-nvfp4-blockscaled-gemm-on-nvidia-rtx-pro-blackwell-gpus-sm12x/)

# Optimization
* https://github.com/flame/how-to-optimize-gemm/wiki
* [QNNPACK: Open source library for optimized mobile deep learning](https://engineering.fb.com/2018/10/29/ml-applications/qnnpack/)

* [Tutorial: OpenCL SGEMM tuning for Kepler](https://cnugteren.github.io/tutorial/pages/page15.html)

* [通用矩阵乘（GEMM）优化算法](https://jackwish.net/2019/gemm-optimization.html)

* [斯坦福CS217(三)GEMM计算加速](https://zhuanlan.zhihu.com/p/280771849)

* https://github.com/AyakaGEMM/Hands-on-GEMM

## TVM
* [a hgemm tvm schedule](https://leiblog.wang/a-hgemm-tvm-schedule/)
* [tir effcient gemm](https://leiblog.wang/tir-effcient-gemm/)

## CUDA
* [Cuda矩阵乘法GeMM性能优化](https://zhuanlan.zhihu.com/p/593462636)
* [一步步优化 GEMM by Tensorcore](https://zhuanlan.zhihu.com/p/638522893)
* [如何高效实现矩阵乘？万文长字带你从CUDA初学者的角度入门](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2650862207&idx=3&sn=fbdec1c1c1a7464bb925c742b8623d1d&chksm=84e53601b392bf1728b3e223a23bd5fa9d88a902680385100bb34be8501261bc34e16690127a&mpshare=1&scene=1&srcid=1127ozxBfhiPwVfp9zy8MQJr&sharer_sharetime=1669527496684&sharer_shareid=f55b1e9881f2ffebea346aa5431335af&version=3.1.20.6008&platform=win#rd)
* [[施工中] CUDA GEMM 理论性能分析与 kernel 优化](https://zhuanlan.zhihu.com/p/441146275)

* [Nvidia CUDA Core-CUDA HGEMV Optimization : How to extremely optimize CUDA HGEMV with CUDA Core?](https://bruce-lee-ly.medium.com/nvidia-cuda-core-cuda-hgemv-optimization-51c25927ad43)
* [Nvidia Tensor Core-CUDA HGEMM Advanced Optimization : How to extremely optimize CUDA HGEMM with Tensor Core?](https://bruce-lee-ly.medium.com/nvidia-tensor-core-cuda-hgemm-advanced-optimization-5a17eb77dd85)

* [A gentle introduction to GEMM using MMA tensor cores](https://am17an.bearblog.dev/a-gentle-introduction-to-gemm-using-mma-tensor-cores/)

* https://github.com/xgqdut2016/hpc_project/tree/main/cuda/matrix

* [一个到达cuBLAS 98%性能的Hopper DenseGEMM kernel的cutlass实现](https://zhuanlan.zhihu.com/p/2065029913896400426)

### [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM)

* [DeepGEMM: Unlocking the Efficient FP8 GEMM Library](https://medium.com/@ashlyajith619/deepgemm-unlocking-the-efficient-fp8-gemm-library-a5d7188c251b)

* [Optimizing DeepSeek-V3.2 Throughput on NVIDIA H200 GPUs](https://docs.gpustack.ai/2.1/performance-lab/deepseek-v3.2/h200/)

#### DeepGEMM V2

* [CUDA专场-DeepGEMM 2.0 技术概述 ： 核心特性、整体架构以及在Blackwell 架构上的实现和优化](https://www.bilibili.com/video/BV1JjyEB8EUK/)

* https://github.com/deepseek-ai/DeepGEMM/issues/160

### [Marlin kernel](https://github.com/IST-DASLab/marlin)
* [Marlin W4A16&W4A8代码走读](https://zhuanlan.zhihu.com/p/707470647)

## Autotuning

* [Improving GEMM Kernel Auto-Tuning Efficiency on NVIDIA GPUs with Heuristics and CUTLASS 4.2](https://developer.nvidia.com/blog/improving-gemm-kernel-auto-tuning-efficiency-on-nvidia-gpus-with-heuristics-and-cutlass-4-2/)

# BLAS
* https://stackoverflow.com/questions/1303182/how-does-blas-get-such-extreme-performance
* https://www.quora.com/What-algorithm-does-BLAS-use-for-matrix-multiplication-Of-all-the-considerations-e-g-cache-popular-instruction-sets-Big-O-etc-which-one-turned-out-to-be-the-primary-bottleneck
* [GEMM: From Pure C to SSE Optimized Micro Kernels](http://apfel.mathematik.uni-ulm.de/~lehn/sghpc/gemm/)
* [OpenBLAS矩阵乘法源码结构分析](http://blog.csdn.net/zzk1995/article/details/70991878)
* [OpenBLAS项目与矩阵乘法优化 | AI 研习社](https://www.leiphone.com/news/201704/Puevv3ZWxn0heoEv.html)

# Systolic Array
* [Experiment 3: Systolic-Array Implementation of Matrix-By-Matrix Multiplication](http://ecelabs.njit.edu/ece459/lab3.php)

* [无废话说AI算子——Basic Matmul及其在NPU中的实现](https://zhuanlan.zhihu.com/p/6965244634)
* [无废话说AI算子——Basic Matmul在NPU中的时间局部性和多播优化](https://zhuanlan.zhihu.com/p/20965994920)