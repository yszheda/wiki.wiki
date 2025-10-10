# Thrust
* https://docs.nvidia.com/cuda/thrust/index.html
* [Part B - CUDA Programming Model: Thrust](https://scs.senecac.on.ca/~gpu610/pages/content/cudat.html)

* [GPU PROGRAMMING WITH THRUST TEMPLATE LIBRARY](https://nusit.nus.edu.sg/technus/hpc/gpu-programming-thrust-template-library/)

## Debug
* https://github.com/thrust/thrust/wiki/Debugging

## CUDA stream
```
thrust::cuda::par.on(stream)
```
* [Getting CUDA Thrust to use a CUDA stream of your choice](https://stackoverflow.com/questions/24368197/getting-cuda-thrust-to-use-a-cuda-stream-of-your-choice)
* [Thrust and streams](https://devtalk.nvidia.com/default/topic/1023642/thrust-and-streams/)
* https://thrust.github.io/doc/group__execution__policies.html
* https://github.com/thrust/thrust/blob/master/examples/cuda/simple_cuda_streams.cu


## vector
* [Array of vectors using Thrust](https://stackoverflow.com/questions/12406948/array-of-vectors-using-thrust)
* [Is it possible to use thrust::device_vector and thrust::fill for 2D arrays using thrust library in CUDA](https://stackoverflow.com/questions/15682254/is-it-possible-to-use-thrustdevice-vector-and-thrustfill-for-2d-arrays-using)
* [how to cast a 2-dimensional thrust::device_vector<thrust::device_vector<int>> to raw pointer](https://stackoverflow.com/questions/38056472/how-to-cast-a-2-dimensional-thrustdevice-vectorthrustdevice-vectorint-to)

### `host_vector`
* [difference between thrust::host_vector and std::vector?](https://groups.google.com/forum/#!topic/thrust-users/siFgi6m2o24)

## `counting_iterator`
* https://thrust.github.io/doc/classthrust_1_1counting__iterator.html
* [Purpose and usage of counting_iterators in CUDA Thrust library](https://stackoverflow.com/questions/18705190/purpose-and-usage-of-counting-iterators-in-cuda-thrust-library)

## Trouble-shooting

### `thrust::raw_reference_cast`
Not needed in CUDA-8 thrust (1.8.1)

### `thrust::max_element` crash
* [Cuda Thrust min_element crashes](https://stackoverflow.com/questions/36608199/cuda-thrust-min-element-crashes)
* https://github.com/thrust/thrust/issues/776

### 1.9.x: `STATIC_ASSERTION_FAILURE`
* https://github.com/thrust/thrust/issues/526

# NPP
* [NVIDIA NPP](http://www.cnblogs.com/hlwfirst/articles/5003576.html)
* https://stackoverflow.com/questions/12422498/arent-npp-functions-completely-optimized
* [NPP Dilate and Erode functions' examples](https://devtalk.nvidia.com/default/topic/488237/npp-dilate-and-erode-functions-39-examples/)
* [Morphological Operations with CUDA](https://devtalk.nvidia.com/default/topic/457951/morphological-operations-with-cuda/?offset=5)
* [nppiErode_8u_C1R from NPP library](https://devtalk.nvidia.com/default/topic/486980/nppierode_8u_c1r-from-npp-library/)
## stream
* [Cuda, two streams created by a NPP function](https://stackoverflow.com/questions/39202436/cuda-two-streams-created-by-a-npp-function)
## example
* https://github.com/jbmulligan/quip/blob/30c22dd7b9f29f9debbdd3a600665439029070b8/libsrc/cuda/cuda_npp.cpp

# CUB
* http://nvlabs.github.io/cub/
* https://github.com/NVlabs/cub

# cuFFT
## cufftPlan2d
* [4.1: cufftPlan2d(): X & Y params reversed?](https://devtalk.nvidia.com/default/topic/508501/4-1-cufftplan2d-x-38-y-params-reversed-/)
* [cufftPlan2d exception](https://stackoverflow.com/questions/19424113/cufftplan2d-exception)
* https://stackoverflow.com/questions/5529212/cuda-cufftplan2d-plan-size-question

## spRadix kernel1Mem
* https://stackoverflow.com/questions/35488348/cuda-cufft-api-behavior-in-concurrent-streams

## Error Handling
* [CUFFT error handling](https://devtalk.nvidia.com/default/topic/542160/cufft-error-handling/)
* https://stackoverflow.com/questions/16267149/cufft-error-handling
* https://stackoverflow.com/questions/20847021/cufft-how-to-calculate-the-fft-when-the-input-is-a-pitched-array

## Half Precision FP16
* [Unexpectedly low performance of cuFFT with half floating point (FP16)](https://devtalk.nvidia.com/default/topic/1014402/unexpectedly-low-performance-of-cufft-with-half-floating-point-fp16-/)
* [[!] Half precision cuFFT Transforms](https://devtalk.nvidia.com/default/topic/974803/half-precision-cufft-transforms/)
### Sample code
* https://github.com/murphy17/YipLab-HoloDeconv/blob/master/src/main.cu
* https://github.com/mpicbg-scicomp/gearshifft/blob/bfa433497cee48243f96040c44b4ec2eb0b2a201/inc/libraries/cufft/cufft.hpp

## Error Handling
```cpp
// cuFFT API errors
static const char *_cudaGetErrorEnum(cufftResult error)
{
    switch (error)
    {
        case CUFFT_SUCCESS:
            return "CUFFT_SUCCESS";

        case CUFFT_INVALID_PLAN:
            return "CUFFT_INVALID_PLAN";

        case CUFFT_ALLOC_FAILED:
            return "CUFFT_ALLOC_FAILED";

        case CUFFT_INVALID_TYPE:
            return "CUFFT_INVALID_TYPE";

        case CUFFT_INVALID_VALUE:
            return "CUFFT_INVALID_VALUE";

        case CUFFT_INTERNAL_ERROR:
            return "CUFFT_INTERNAL_ERROR";

        case CUFFT_EXEC_FAILED:
            return "CUFFT_EXEC_FAILED";

        case CUFFT_SETUP_FAILED:
            return "CUFFT_SETUP_FAILED";

        case CUFFT_INVALID_SIZE:
            return "CUFFT_INVALID_SIZE";

        case CUFFT_UNALIGNED_DATA:
            return "CUFFT_UNALIGNED_DATA";

        case CUFFT_INCOMPLETE_PARAMETER_LIST:
            return "CUFFT_INCOMPLETE_PARAMETER_LIST";

        case CUFFT_INVALID_DEVICE:
            return "CUFFT_INVALID_DEVICE";

        case CUFFT_PARSE_ERROR:
            return "CUFFT_PARSE_ERROR";

        case CUFFT_NO_WORKSPACE:
            return "CUFFT_NO_WORKSPACE";

        case CUFFT_NOT_IMPLEMENTED:
            return "CUFFT_NOT_IMPLEMENTED";

        case CUFFT_LICENSE_ERROR:
            return "CUFFT_LICENSE_ERROR";

        case CUFFT_NOT_SUPPORTED:
            return "CUFFT_NOT_SUPPORTED";
    }

    return "<unknown>";
}

#define CUFFT_SAFE_CALL(call) { \
    cufftResult_t err; \
    if ((err = (call)) != CUFFT_SUCCESS) { \
        fprintf(stderr, "Got error %d:%s at %s:%d\n", err, _cudaGetErrorEnum(err), \
                __FILE__, __LINE__); \
        exit(1); \
    } \
}
```

* [Error String for cufft?](https://devtalk.nvidia.com/default/topic/490138/error-string-for-cufft-/)
* https://stackoverflow.com/questions/16267149/cufft-error-handling
* [CUFFT error handling](https://devtalk.nvidia.com/default/topic/542160/cufft-error-handling/)

# `cuBLAS` / `cuBLASLt`
* [cuBLASLt notes](https://www.corsix.org/content/cublaslt-notes)

# `cuDPP`
* http://cudpp.github.io/

# `CuDNN`
* https://docs.nvidia.com/deeplearning/sdk/cudnn-developer-guide/index.html

-----
> `CUDNN_CONVOLUTION_FWD_PREFER_FASTEST`
>
> In this configuration, the routine `cudnnGetConvolutionForwardAlgorithm()` will return the fastest algorithm regardless how much workspace is needed to execute it.
>
> `CUDNN_CONVOLUTION_FWD_SPECIFY_​WORKSPACE_LIMIT`
>
> In this configuration, the routine `cudnnGetConvolutionForwardAlgorithm()` will return the fastest algorithm that fits within the memory limit that the user provided.

> `CUDNN_STATUS_EXECUTION_FAILED`
>
> The GPU program failed to execute. This is usually caused by a failure to launch some cuDNN kernel on the GPU, which can occur for multiple reasons.
>
> To correct: check that the hardware, an appropriate version of the driver, and the cuDNN library are correctly installed.
>
> Otherwise, this may indicate a internal error/bug in the library.

-----

* [How to verify CuDNN installation?](https://stackoverflow.com/questions/31326015/how-to-verify-cudnn-installation)

* [Convolutions with cuDNN](http://www.goldsborough.me/cuda/ml/cudnn/c++/2017/10/01/14-37-23-convolutions_with_cudnn/)
* [Choosing Convolution Algo in cuDNN v2](https://devtalk.nvidia.com/default/topic/820974/choosing-convolution-algo-in-cudnn-v2/)


* https://github.com/tensorflow/tensorflow/issues/8928

* [Accelerate Machine Learning with the cuDNN Deep Neural Network Library](https://devblogs.nvidia.com/accelerate-machine-learning-cudnn-deep-neural-network-library/)


* [CUDNN学习笔记（1）](https://yq.aliyun.com/articles/497073?spm=a2c4e.11153940.blogcont497077.16.32ed11a3iJ2oBr)
* [CUDNN学习笔记（2）](https://yq.aliyun.com/articles/497075?spm=a2c4e.11153940.blogcont497073.18.58e9e481qyrcRn)
* [CUDNN学习笔记（3）](https://yq.aliyun.com/articles/497076?spm=a2c4e.11153940.blogcont497075.10.67336e01U1t9AK)
* [CUDNN学习笔记（4）](https://yq.aliyun.com/articles/497077?spm=a2c4e.11153940.blogcont497076.18.70b768a4WPQfeA)

## status == CUDNN_STATUS_SUCCESS (4 vs. 0)  CUDNN_STATUS_INTERNAL_ERROR


# CUTLASS CUTE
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

* [Tutorial: Matrix Transpose in CUTLASS](https://research.colfax-intl.com/tutorial-matrix-transpose-in-cutlass/)
* [CUTLASS Tutorial: Mastering the NVIDIA® Tensor Memory Accelerator (TMA)](https://research.colfax-intl.com/tutorial-hopper-tma/)
* [CUTLASS Tutorial: Fast Matrix-Multiplication with WGMMA on NVIDIA® Hopper™ GPUs](https://research.colfax-intl.com/cutlass-tutorial-wgmma-hopper/)
* [CUTLASS Tutorial: Efficient GEMM kernel designs with Pipelining](https://research.colfax-intl.com/cutlass-tutorial-design-of-a-gemm-kernel/)
* [Epilogue Fusion in CUTLASS with Epilogue Visitor Trees](https://research.colfax-intl.com/epilogue_visitor_tree/)
* [CUTLASS Tutorial: Persistent Kernels and Stream-K](https://research.colfax-intl.com/cutlass-tutorial-persistent-kernels-and-stream-k/)

* [CUTLASS Tutorial: Writing GEMM Kernels Using Tensor Memory For NVIDIA® Blackwell GPUs](https://research.colfax-intl.com/cutlass-tutorial-writing-gemm-kernels-using-tensor-memory-for-nvidia-blackwell-gpus/)
* [CUTLASS Tutorial: GEMM with Thread Block Clusters on NVIDIA® Blackwell GPUs](https://research.colfax-intl.com/cutlass-tutorial-gemm-with-thread-block-clusters-on-nvidia-blackwell-gpus/)
* [CUTLASS Tutorial: Sub-byte GEMM on NVIDIA® Blackwell GPUs](https://research.colfax-intl.com/cutlass-tutorial-sub-byte-gemm-on-nvidia-blackwell-gpus/)

* [CUTLASS 3.x APIs: Orthogonal, Reusable, and Composable Abstractions for GEMM Kernel Design (External)](https://research.colfax-intl.com/cutlass-3-x-apis-orthogonal-reusable-and-composable-abstractions-for-gemm-kernel-design-external/)

---


* [Nvidia Cute 实战-WarpSpecialization Gemm](https://zhuanlan.zhihu.com/p/8488333314)

## Layout

* [On CuTe layouts](https://hyhieu.github.io/blog/on_cute_layouts)

---

* [CUDA Tensor Layouts for Convolution](https://leimao.github.io/blog/CUDA-Convolution-Tensor-Layouts/)

* [CuTe Layout Algebra](https://leimao.github.io/article/CuTe-Layout-Algebra/)
* [CuTe Index To Coordinate](https://leimao.github.io/blog/CuTe-Index-To-Coordinate/)
* [CuTe Inverse Layout](https://leimao.github.io/blog/CuTe-Inverse-Layout/)



* [cute 之 MMA抽象](https://zhuanlan.zhihu.com/p/663092747)



---

---

* [CUTLASS CuTe GEMM细节分析（一）——ldmatrix的选择](https://zhuanlan.zhihu.com/p/702818267)


* [CUTLASS CuTe GEMM细节分析（二）——TiledCopy与cp.async](https://zhuanlan.zhihu.com/p/703560147)


* [cutlass GEMM 流水线——single-stage、pipelined、multi-stage](https://zhuanlan.zhihu.com/p/712451053)

## Swizzle

* [cutlass swizzle机制解析（一）](https://zhuanlan.zhihu.com/p/710337546)

* [CUDA Shared Memory Swizzling](https://leimao.github.io/blog/CUDA-Shared-Memory-Swizzling/)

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


## CuTe DSL

* [如何评价 CUTLASS 4.0 和 Python 版 CuTe DSL？](https://www.zhihu.com/question/1906035334489276939)
* [模型工程分享-搜广推场景下CuTe DSL Dense部分算子性能优化实践](https://zhuanlan.zhihu.com/p/1958539414352422756)

# NVTX
* [CUDA Pro Tip: Generate Custom Application Profile Timelines with NVTX](https://devblogs.nvidia.com/cuda-pro-tip-generate-custom-application-profile-timelines-nvtx/)
* [CUDA Pro Tip: Profiling MPI Applications](https://devblogs.nvidia.com/cuda-pro-tip-profiling-mpi-applications/)

# NVML
* [Increase Performance with GPU Boost and K80 Autoboost](https://devblogs.nvidia.com/increase-performance-gpu-boost-k80-autoboost/)


# TensorRT
* [TensorRT简介](https://blog.csdn.net/fengbingchun/article/details/78469551?locationNum=6&fps=1)
* https://developer.nvidia.com/tensorrt

* [Deploying Deep Neural Networks with NVIDIA TensorRT](https://devblogs.nvidia.com/deploying-deep-learning-nvidia-tensorrt/)


* [TensorRT 3.0在Jetson TX2部署实战](https://zhuanlan.zhihu.com/p/36207779)
* [高性能深度学习支持引擎实战——TensorRT](https://yq.aliyun.com/articles/580307?utm_content=m_46063)
* [入门必读！一堂来自NVIDIA的深度学习公开课](http://baijiahao.baidu.com/s?id=1562762102523402&wfr=spider&for=pc)

# Big number
* https://github.com/NVlabs/CGBN
* https://github.com/NVlabs/xmp
* [Big Integer Support on CUDA?](https://www.reddit.com/r/CUDA/comments/dex4xp/big_integer_support_on_cuda/)

* [Modular exponentiation & BigInteger](https://forums.developer.nvidia.com/t/modular-exponentiation-biginteger/30827)
* [large integer addition with CUDA](https://stackoverflow.com/questions/12957116/large-integer-addition-with-cuda)

# DALI
* https://docs.nvidia.com/deeplearning/dali/user-guide/docs/examples/getting%20started.html#Defining-the-pipeline
* [Case Study: ResNet50 with DALI](https://developer.nvidia.com/blog/case-study-resnet50-dali/)

# static link CUDA libs

* [How to link host code with a static CUDA library after separable compilation?](https://stackoverflow.com/questions/16289086/how-to-link-host-code-with-a-static-cuda-library-after-separable-compilation)

cuDNN静态链接CMake范例：
```
target_link_libraries(${OUTPUT_LIBRARY_NAME}
    dl
    rt
    pthread
    /usr/local/cuda/lib64/libcurand_static.a
    /usr/local/cuda/lib64/libcublas_static.a
    /usr/local/cuda/lib64/libcudnn_static.a
    /usr/local/cuda/lib64/libculibos.a
    /usr/local/cuda/lib64/libcudart_static.a
    )
```


## undefined reference to `culibosInit'
* `culibos`
* [CUDNN Static Linking Error](https://devtalk.nvidia.com/default/topic/1032775/cuda-programming-and-performance/cudnn-static-linking-error/post/5254368/)

## undefined reference to `shm_unlink' / undefined reference to `shm_open'
* `-lrt`
* [undefined reference 'shm_open', already add -lrt flag here](https://stackoverflow.com/questions/9923495/undefined-reference-shm-open-already-add-lrt-flag-here)
## undefined reference to `__cudaUnregisterFatBinary'
* `libcudart_static.a`在其他CUDA lib后面链接
* [CUDA 6.0 Linking error: undefined reference to `__cudaUnregisterFatBinary'](https://stackoverflow.com/questions/23936170/cuda-6-0-linking-error-undefined-reference-to-cudaunregisterfatbinary)
## undefined reference to `dlopen'
* `-ldl`
* [How do I deal with “undefined reference to dlopen” errors while compiling and using OpenFST on Ubuntu?](https://askubuntu.com/questions/454443/how-do-i-deal-with-undefined-reference-to-dlopen-errors-while-compiling-and-us)
* [Linux c++ error: undefined reference to 'dlopen'](https://stackoverflow.com/questions/956640/linux-c-error-undefined-reference-to-dlopen)