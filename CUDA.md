# Assembly

## PTX

* [从PTX到SASS：编译器视角](https://zhuanlan.zhihu.com/p/707409842)

## SASS

---

* [CUDA微架构与指令集（3）-SASS指令集分类](https://zhuanlan.zhihu.com/p/163865260)

### predicate

> branch在出现divergence的时候，内部也有一个mask，表明当前这个thread是否active，但是用户不能直接修改这个mask。PTX中可以通过warp vote或是load特殊寄存器`%lanemask_*`之类的方法获得当前warp内的mask情况。

### Opcode 和 Opcode Modifier
#### Float指令

> 没有直接的除法指令。浮点除法开销很大，`x/y`的近似算法是用`x * rcp(y)`来算的。精确算法一般是需要`rcp(y)`得到初值后，进行多步迭代。所以浮点数除法是比较慢的操作。

#### Integer指令

> 逻辑操作指令：现在多数逻辑操作都用3输入逻辑指令`LOP3`来实现，它支持三输入的任意按位逻辑操作。

* https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#logic-and-shift-instructions-lop3

> 整数乘法的实现。通用的32bit乘法或乘加，除了Maxwell和Pascal中用的是`XMAD`，Kepler和Volta、Turing、Ampere都是用`IMAD`。但是很多地址计算中有这种模式：`d=a*Stride+c`，在Stride是2的幂次时，可以用移位和加法来实现。这正是`LEA`指令的工作模式。Turing的`IMAD`和`LEA`分属不同的dispatch port，两者可以独立发射。因此这是一个可能增加ILP的小优化。

> Turing的`IMAD`是个挺神奇的指令。大量的情况下会用来做`MOV`操作，比如`IMAD.MOV.U32 R1, RZ, RZ, R0; `的作用就相当于`MOV R1, R0;`。那好处在哪呢？这个应该与Turing把Float32与普通ALU的dispatch port分开有关，`IMAD`用的也是float32的pipe，所以可以与MOV的发射错开，这个到聊指令发射逻辑的时候再细讲。`IMAD`还有带shift的模式，如`IMAD.SHL.U32 R0, R0, 0x10, RZ ;`，还有`IMAD.WIDE`可以用64bit数做第三操作数，等等。

#### 格式转换指令

#### 数据移动指令

> warp shuffle指令`SHFL`。warp内如果需要进行数据交换，第一要想到的就是这个指令。它支持多种交换模式，对其他warp没有依赖，因而在一些场景下有很大的用处。其中一个典型应用是做warp内的reduction，比如scan（或者叫prefix sum）之类。有兴趣的读者可以看看cuda sample里shfl_scan这个例子。

#### Predicate操作指令

#### 内存操作指令

#### 跳转和分支指令

#### Uniform DataPath指令

### Operand 和 Operand Modifier

* GPR
* Predicate Register
* Constant memory
* Immediate
* Uniform Register和Uniform Predicate
* 地址操作数

---

* [CUDA微架构与指令集（4）-指令发射与warp调度](https://zhuanlan.zhihu.com/p/166180054)

### Control codes

* https://github.com/NervanaSystems/maxas/wiki/Control-Codes

#### Register Reuse Cache

#### Wait Dependency Barrier

#### Read Dependency Barrier

#### Write Dependency Barrier

#### Yield Hint Flag

如果Yield，就表示下一个cycle会优先发射其他warp的指令。

#### Stall Count

---

* [CUDA微架构与指令集（5）-Independent Thread Scheduling](https://zhuanlan.zhihu.com/p/186192189)


---

## Compute Cache
* [CUDA Pro Tip: Understand Fat Binaries and JIT Caching](https://devblogs.nvidia.com/cuda-pro-tip-understand-fat-binaries-jit-caching/)
* [NVIDIA Cache by NVIDIA](http://shouldicleanit.com/apps/nvidia-cache)
## FMAD
* [FMAD on CUDA](https://codeyarns.com/2012/05/12/fmad-on-cuda/)
* https://stackoverflow.com/questions/12011708/fmad-false-gives-good-performance

# context switch
* https://stackoverflow.com/questions/24254975/measure-the-overhead-of-context-switching-in-gpu
* https://stackoverflow.com/questions/6605581/what-is-the-context-switching-mechanism-in-gpu

# Header
* [Difference between cuda.h, cuda_runtime.h, cuda_runtime_api.h](https://stackoverflow.com/questions/6302695/difference-between-cuda-h-cuda-runtime-h-cuda-runtime-api-h)
* [How to properly link cuda header file with device functions?](https://stackoverflow.com/questions/24459495/how-to-properly-link-cuda-header-file-with-device-functions)

# intrinsic
* [intrinsic math functions for float2, float4](https://devtalk.nvidia.com/default/topic/371108/intrinsic-math-functions-for-float2-float4/)
* [SIMD intrinsics - are they usable on gpus?](https://stackoverflow.com/questions/14959065/simd-intrinsics-are-they-usable-on-gpus)
* [Can CUDA use SIMD extensions?](https://stackoverflow.com/questions/5238743/can-cuda-use-simd-extensions)
* [Performance in CUDA](https://stackoverflow.com/questions/13611261/performance-in-cuda)


# `printf`
* https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#formatted-output
* [printf inside CUDA __global__ function](https://stackoverflow.com/questions/2173771/printf-inside-cuda-global-function)


# Math API
* [Integer min/max in CUDA](https://stackoverflow.com/questions/29978155/integer-min-max-in-cuda)
## type conversion
* [Fastest way to convert float4 to uchar4? Texture conversion](https://devtalk.nvidia.com/default/topic/465003/fastest-way-to-convert-float4-to-uchar4-texture-conversion/)


* [Accessing float4/int4 elements using a loop in CUDA](https://stackoverflow.com/questions/9044139/accessing-float4-int4-elements-using-a-loop-in-cuda)

```cpp
typedef union {
    float4 vec;
    float a[4];
} U4;

U4 u;

for (int i = 0; i < 4; ++i) u.a[i] = ...;
```


## sqrt
* [sqrt(), sqrtf() and use_fast_math](https://devtalk.nvidia.com/default/topic/817571/sqrt-sqrtf-and-use_fast_math/)
* [Performance of sqrt in CUDA](http://supercomputingblog.com/cuda/performance-of-sqrt-in-cuda/)
## Half Precision FP16
* [Float16 and Quantized Int8 Type](https://github.com/Xreki/Xreki.github.io/blob/master/multi_data_types_in_dl_framework/ppt/float16_and_quantized_type.md)
* [Can anyone provide sample code demonstrating the use of 16 bit floating point in cuda?](https://stackoverflow.com/questions/32735292/can-anyone-provide-sample-code-demonstrating-the-use-of-16-bit-floating-point-in)
* [How FP32 and FP16 units are implemented in GP100 GPU's](https://devtalk.nvidia.com/default/topic/1001191/how-fp32-and-fp16-units-are-implemented-in-gp100-gpus/)
* [fp16 support in cuda thrust](https://stackoverflow.com/questions/36196829/fp16-support-in-cuda-thrust)
## error: identifier not found
* [error when trying to use half (fp16)](https://devtalk.nvidia.com/default/topic/883897/error-when-trying-to-use-half-fp16-/)
* [(github nccl) Undefined identifiers in all_reduce.cu](https://github.com/NVIDIA/nccl/issues/9)
* [CUDA compilation error: __hmul and __hneg are undefined](https://stackoverflow.com/questions/44215043/cuda-compilation-error-hmul-and-hneg-are-undefined)
### error: class "__half2" has no member "y"
* https://stackoverflow.com/questions/37133128/use-of-half2-in-cuda
* https://stackoverflow.com/questions/43120062/cuda-cublas-and-half-precision-data-types

## `__umul24`
* https://stackoverflow.com/questions/5544355/cuda-umul24-function-useful-or-not
* [__umul24](http://datamining.xmu.edu.cn/documentation/cuda4.1/group__CUDA__MATH__INTRINSIC__INT_g2b1446551e854d164e3d4aae25f94a3f.html)

# CUDA Stream
* [GPU Pro Tip: CUDA 7 Streams Simplify Concurrency](https://devblogs.nvidia.com/gpu-pro-tip-cuda-7-streams-simplify-concurrency/)
* [Is there a maximum number of streams in CUDA?](https://stackoverflow.com/questions/3565793/is-there-a-maximum-number-of-streams-in-cuda)

* [The behavior of stream 0 (default) and other streams](https://stackoverflow.com/questions/18443205/the-behavior-of-stream-0-default-and-other-streams)
* [Get rid of busy waiting during asynchronous cuda stream executions](https://stackoverflow.com/questions/5107265/get-rid-of-busy-waiting-during-asynchronous-cuda-stream-executions)

* [3. Stream synchronization behavior](http://docs.nvidia.com/cuda/cuda-runtime-api/stream-sync-behavior.html#stream-sync-behavior)

* [Does CPU waits for DEVICE to let it finish its kernel execution…?](https://stackoverflow.com/questions/12639552/does-cpu-waits-for-device-to-let-it-finish-its-kernel-execution)
## dependency
* [cudaStreamWaitEvent does not seem to wait](https://stackoverflow.com/questions/15501699/cudastreamwaitevent-does-not-seem-to-wait)
* [Wait for event in subsequent stream](https://stackoverflow.com/questions/27146253/wait-for-event-in-subsequent-stream)
* [CUDA并发相关（流并发、主机设备并发）](http://blog.csdn.net/LIYUAN123ZHOUHUI/article/details/53842384)
* [CUDA ---- Stream and Event](http://www.cnblogs.com/1024incn/p/5891051.html)

* [【GPU编程系列之三】cuda stream和event相关内容](http://chenrudan.github.io/blog/2015/07/22/cudastream.html)

* [Concurrency of CUDA default stream with created streams](https://stackoverflow.com/questions/13331995/concurrency-of-cuda-default-stream-with-created-streams/29058674#29058674)

## `cudaStreamAddCallback`
* http://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#stream-callbacks
* [cuda streams: callback not getting called after stream execution](https://stackoverflow.com/questions/29566346/cuda-streams-callback-not-getting-called-after-stream-execution)
* [CUDA Example: Stream Callbacks](http://www.stephenconover.com/cuda-example-stream-callbacks/)
* [how can I use cudaStreamAddCallback() with a class member method?](https://stackoverflow.com/questions/17943295/how-can-i-use-cudastreamaddcallback-with-a-class-member-method)
* https://github.com/sarvex/multicore/blob/fb6ce5e6814c1b63044e4a40573de8ad687e6a4b/Chapter6_GPU/memcpyTestCallback.cu
* [Why does cudaStreamAddCallback serialize kernel execution and break concurrency?](https://devtalk.nvidia.com/default/topic/822942/why-does-cudastreamaddcallback-serialize-kernel-execution-and-break-concurrency-/?offset=9)


# vectorization
* [CUDA Pro Tip: Increase Performance with Vectorized Memory Access](https://devblogs.nvidia.com/parallelforall/cuda-pro-tip-increase-performance-with-vectorized-memory-access/)

> In almost all cases vectorized loads are preferable to scalar loads. Note however that using vectorized loads increases register pressure and reduces overall parallelism. So if you have a kernel that is already register limited or has very low parallelism, you may want to stick to scalar loads. Also, as discussed earlier, if your pointer is not aligned or your data type size in bytes is not a power of two you cannot use vectorized loads.

* [How can I load the 128 bit data the fastest and with compatibility both GPU (CUDA C++) and with CPU (C++)?](https://stackoverflow.com/questions/12046797/how-can-i-load-the-128-bit-data-the-fastest-and-with-compatibility-both-gpu-cud)
* [Efficiency of CUDA vector types (float2, float3, float4)](https://stackoverflow.com/questions/26676806/efficiency-of-cuda-vector-types-float2-float3-float4)
* [Are there advantages to using the CUDA vector types?](https://stackoverflow.com/questions/12340384/are-there-advantages-to-using-the-cuda-vector-types)
* [Why are CUDA vector types (int4, float4) faster?](https://stackoverflow.com/questions/31447619/why-are-cuda-vector-types-int4-float4-faster)
* [Vector operations in cuda?](https://devtalk.nvidia.com/default/topic/370615/vector-operations-in-cuda-/)
* [How to properly cast a global memory array using the uint4 vector in CUDA to increase memory throughput?](https://stackoverflow.com/questions/13102205/how-to-properly-cast-a-global-memory-array-using-the-uint4-vector-in-cuda-to-inc)

# Macro
* [where can I find the macro](https://devtalk.nvidia.com/default/topic/526448/where-can-i-find-the-macro/?offset=2)

# Atomic

-----

* [CUDA Pro Tip: Optimized Filtering with Warp-Aggregated Atomics](https://devblogs.nvidia.com/cuda-pro-tip-optimized-filtering-warp-aggregated-atomics/)

> CUDA 9 NVCC compiler now performs warp aggregation for atomics automatically in many cases, so you can get higher performance with no extra effort.

> One way to improve filtering performance is to use shared memory atomics.

> Another approach is to first use a parallel prefix sum to compute the output index of each element.

## Warp-Aggregated Atomics

1. Threads in the warp elect a leader thread.
1. Threads in the warp compute the total atomic increment for the warp.
1. The leader thread performs an atomic add to compute the offset for the warp.
1. The leader thread broadcasts the offset to all other threads in the warp.
1. Each thread adds its own index within the warp to the warp offset to get its position in the output array.




-----

* [GPU Pro Tip: Fast Histograms Using Shared Atomics on Maxwell](https://devblogs.nvidia.com/parallelforall/gpu-pro-tip-fast-histograms-using-shared-atomics-maxwell/)

-----

* [Voting and Shuffling to Optimize Atomic Operations](https://devblogs.nvidia.com/voting-and-shuffling-optimize-atomic-operations/)

-----


* [atomicAdd and shared memory issue Running the histogram code from "Cuda by example" book.](https://devtalk.nvidia.com/default/topic/496823/atomicadd-and-shared-memory-issue-running-the-histogram-code-from-34-cuda-by-example-34-book-/)
* [Atomic Operations and Low-Wait Algorithms in CUDA](http://www.drdobbs.com/parallel/atomic-operations-and-low-wait-algorithm/240160177)
* [CUDA Pro Tip: Optimized Filtering with Warp-Aggregated Atomics](https://devblogs.nvidia.com/parallelforall/cuda-pro-tip-optimized-filtering-warp-aggregated-atomics/)
* [gist: sleeepyjack/cuda_atomic_agg_inc.cuh](https://gist.github.com/sleeepyjack/9ff972b93e630a3a218b60a9744cb289)
* [How does warp work with atomic operation?](https://stackoverflow.com/questions/20726299/how-does-warp-work-with-atomic-operation)

* [How to use atomicCAS for multiple variables with conditionals in CUDA](https://stackoverflow.com/questions/19363066/how-to-use-atomiccas-for-multiple-variables-with-conditionals-in-cuda)



* [CUDA atomic operation performance in different scenarios](https://stackoverflow.com/questions/22367238/cuda-atomic-operation-performance-in-different-scenarios)
* [Worse atomic performance in shared than global memory](https://devtalk.nvidia.com/default/topic/1020637/worse-atomic-performance-in-shared-than-global-memory/)
* [How much faster are atomicAdd() operations to __shared__ on SM >= 5X?](https://devtalk.nvidia.com/default/topic/1025528/how-much-faster-are-atomicadd-operations-to-__shared__-on-sm-gt-5x-/)

# Warp-level Primitives
* https://docs.nvidia.com/cuda/cuda-c-programming-guide/#warp-vote-functions
* https://docs.nvidia.com/cuda/cuda-c-programming-guide/#warp-shuffle-functions

-----

* [Using CUDA Warp-Level Primitives](https://devblogs.nvidia.com/using-cuda-warp-level-primitives/)

* In a SIMD architecture, each instruction applies the same operation in parallel across many data elements. SIMD is typically implemented using processors with vector registers and execution units; a scalar thread issues vector instructions that execute in SIMD fashion.
* In a SIMT architecture, rather than a single thread issuing vector instructions applied to data vectors, multiple threads issue common instructions to arbitrary data.

```
#define FULL_MASK 0xffffffff
for (int offset = 16; offset > 0; offset /= 2)
    val += __shfl_down_sync(FULL_MASK, val, offset);
```

> For a thread at lane **X** in the warp, `__shfl_down_sync(FULL_MASK, val, offset)` gets the value of the `val` variable from the thread at lane **X+offset** of the same warp.

## Synchronized Data Exchange

## Active Mask Query

`__activemask()`

## Warp Synchronization

```
void __syncwarp(unsigned mask=0xffffffff);
```

> The `__syncwarp()` primitive causes the executing thread to wait until all threads specified in mask have executed a `__syncwarp()` (with the same mask) before resuming execution. It also provides a memory fence to allow threads to communicate via memory before and after calling the primitive.

> Make sure that `__syncwarp()` separates shared memory reads and writes to avoid race conditions. 

## Opportunistic Warp-level Programming

## Implicit Warp-Synchronous Programming is Unsafe

## Update Legacy Warp-Level Programming




-----

# Cooperative Groups

-----

* https://docs.nvidia.com/cuda/cuda-c-programming-guide/#cooperative-groups

C.2.4. Coalesced Groups

> In CUDA’s SIMT architecture, at the hardware level the multiprocessor executes threads in groups of 32 called warps. If there exists a data-dependent conditional branch in the application code such that threads within a warp diverge, then the warp serially executes each branch disabling threads not on that path. The threads that remain active on the path are referred to as coalesced.

C.2.5.1. Discovery Pattern

```
{
    unsigned int writemask = __activemask();
    unsigned int total = __popc(writemask);
    unsigned int prefix = __popc(writemask & __lanemask_lt());
    // Find the lowest-numbered active lane
    int elected_lane = __ffs(writemask) - 1;
    int base_offset = 0;
    if (prefix == 0) {
        base_offset = atomicAdd(p, total);
    }
    base_offset = __shfl_sync(writemask, base_offset, elected_lane);
    int thread_offset = prefix + base_offset;
    return thread_offset;
}
```

```
{
    cg::coalesced_group g = cg::coalesced_threads();
    int prev;
    if (g.thread_rank() == 0) {
        prev = atomicAdd(p, g.size());
    }
    prev = g.thread_rank() + g.shfl(prev, 0);
    return prev;
}
```


-----

* [CUDA 9 Features Revealed: Volta, Cooperative Groups and More](https://devblogs.nvidia.com/cuda-9-features-revealed/)

-----

* [Cooperative Groups: Flexible CUDA Thread Programming](https://devblogs.nvidia.com/cooperative-groups/)

## Discovering Thread Concurrency

```
coalesced_group active = coalesced_threads();
```

> Keep in mind that since threads from different warps are never coalesced, the largest group that `coalesced_threads()` can return is a full warp.


-----


# Mutex / Lock
* [Cuda atomics change flag](https://stackoverflow.com/questions/18963293/cuda-atomics-change-flag/)
* [Try to use lock and unlock in CUDA](https://devtalk.nvidia.com/default/topic/1014009/cuda-programming-and-performance/try-to-use-lock-and-unlock-in-cuda/)
* [CUDA, mutex and atomicCAS()](https://stackoverflow.com/questions/21341495/cuda-mutex-and-atomiccas)
* [Lock reading/writing for rows in two dimension array in global memory](https://stackoverflow.com/questions/37113675/lock-reading-writing-for-rows-in-two-dimension-array-in-global-memory)
* [Implementing a critical section in CUDA](https://stackoverflow.com/questions/2021019/implementing-a-critical-section-in-cuda)
* [Atomic float operations. especially add](https://devtalk.nvidia.com/default/topic/391295/cuda-programming-and-performance/atomic-float-operations-especially-add/)
* [atomic read or write](https://devtalk.nvidia.com/default/topic/413970/atomic-read-or-write/)

# `cudaSetDeviceFlags`
* [Correct place to use cudaSetDeviceFlags?](https://stackoverflow.com/questions/47175958/correct-place-to-use-cudasetdeviceflags)


# CUDA Launch
* [CUDA: Forgetting kernel launch configuration does not result in NVCC compiler warning or error](https://stackoverflow.com/questions/44285347/cuda-forgetting-kernel-launch-configuration-does-not-result-in-nvcc-compiler-wa)
* [CUDA kernel launch parameters explained right?](https://stackoverflow.com/questions/19240658/cuda-kernel-launch-parameters-explained-right)

## `__cudaRegisterFatBinary`
* [what are the parameters for __cudaRegisterFatBinary and __cudaRegisterFunction functions?](https://stackoverflow.com/questions/6392407/what-are-the-parameters-for-cudaregisterfatbinary-and-cudaregisterfunction-f)

# Tensor Core
* [Nvidia Tensor Core-CUDA HGEMM Advanced Optimization](https://bruce-lee-ly.medium.com/nvidia-tensor-core-cuda-hgemm-advanced-optimization-5a17eb77dd85)
* [NVIDIA Tensor Core Programming](https://leimao.github.io/blog/NVIDIA-Tensor-Core-Programming/)

* https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#warp-level-matrix-instructions-mma

* [Nvidia Tensor Core-Preliminary Exploration](https://bruce-lee-ly.medium.com/nvidia-tensor-core-preliminary-exploration-10618787615a)
* [Nvidia Tensor Core-Getting Started with WMMA API Programming](https://bruce-lee-ly.medium.com/nvidia-tensor-core-introduction-to-wmma-api-programming-21bcfee4ec45)
* [Nvidia Tensor Core-Getting Started with MMA PTX Programming](https://bruce-lee-ly.medium.com/nvidia-tensor-core-getting-started-with-mma-ptx-programming-508e44a6cb7d)

* [Tips for Optimizing GPU Performance Using Tensor Cores](https://developer.nvidia.com/blog/optimizing-gpu-performance-tensor-cores/)

* [NVIDIA Hopper架构TensorCore分析(1)](https://zhuanlan.zhihu.com/p/601288749)
* [NVIDIA Hopper架构TensorCore分析(2)](https://zhuanlan.zhihu.com/p/601521031)
* [NVIDIA Hopper架构TensorCore分析(3)](https://zhuanlan.zhihu.com/p/605279737)
* [NVIDIA Hopper架构TensorCore分析(4)](https://zhuanlan.zhihu.com/p/654067822)
* [NVIDIA Blackwell架构TensorCore分析(1)](https://zhuanlan.zhihu.com/p/20334340942)

* [Does PTX (8.4) not cover smaller-shape WMMA instructions?](https://stackoverflow.com/questions/78146946/does-ptx-8-4-not-cover-smaller-shape-wmma-instructions)

* [揭秘 Tensor Core 底层：如何让AI计算速度飞跃](https://zhuanlan.zhihu.com/p/697571068)
* [加速矩阵计算：英伟达TensorCore架构演进与原理最全解析](https://zhuanlan.zhihu.com/p/695336039)

## Layout

* [CUDA Tensor Layouts for Convolution](https://leimao.github.io/blog/CUDA-Convolution-Tensor-Layouts/)
* [NHWC vs NCHW : A memory access perspective on GPUs](https://medium.com/@deepika_writes/nhwc-vs-nchw-a-memory-access-perspective-on-gpus-4e79bd3b1b54)
* [How much faster is NCHW compared to NHWC in TensorFlow/cuDNN?](https://stackoverflow.com/questions/44280335/how-much-faster-is-nchw-compared-to-nhwc-in-tensorflow-cudnn)
* [tensorflow layout optimizer && conv autotune](https://www.cnblogs.com/deepllz/p/11350964.html)

### DP4A
* [Mixed-Precision Programming with CUDA 8](https://developer.nvidia.com/blog/mixed-precision-programming-cuda-8/)

![image](https://github.com/user-attachments/assets/47d553af-86f0-46c4-a345-6904dae41db1)

### MegEngine
* https://www.megengine.org.cn/doc/stable/zh/user-guide/model-development/tensor/layout.html
* [全局图优化：提升 MegEngine 模型推理性能的又一神器](https://juejin.cn/post/7085653261679591437)
* [黑科技：用 cutlass 进行低成本、高性能卷积算子定制开发](https://www.infoq.cn/article/zgtpqgb4lk2skd9chrhd)

## MindSpore AKG (Auto Kernel Generator)
* [How to Optimize GEMM By Using Tensor Cores](https://gitee.com/mindspore/akg/wikis/Documentation/Optimize%20Tensor%20Operators/How%20to%20optimize%20Gemm%20By%20using%20TensorCore)
* [How to Program Tensor Cores with Polyhedral Model for GEMM](https://gitee.com/mindspore/akg/wikis/Documentation/Optimize%20Tensor%20Operators/How%20to%20Program%20Tensor%20Cores%20with%20Polyhedral%20Model%20for%20GEMM)
* [How to optimize Convolution using Tensor Cores](https://gitee.com/mindspore/akg/wikis/Documentation/Optimize%20Tensor%20Operators/How%20to%20optimize%20Convolution%20using%20Tensor%20Cores)

# Trouble-shooting
## code=4(cudaErrorLaunchFailure) "cudaFreeHost"
* https://stackoverflow.com/questions/6153035/cuda-fails-when-freeing-memory-after-kernel-execution-error
## “invalid argument” error when starting kernel
* https://stackoverflow.com/questions/34340527/cuda-invalid-argument-error-when-starting-kernel

block size超过限制大小

* https://stackoverflow.com/questions/13994799/cuda-invalid-argument-error-on-second-kernel

## Driver/library version mismatch
* [NVIDIA NVML Driver/library version mismatch](https://stackoverflow.com/questions/43022843/nvidia-nvml-driver-library-version-mismatch)


## misaligned address
* https://stackoverflow.com/questions/37323053/misaligned-address-in-cuda
* https://stackoverflow.com/questions/12778949/cuda-memory-alignment
* https://en.cppreference.com/w/cpp/language/alignas
* [CUDA Runtime API error 74: misaligned address](https://devtalk.nvidia.com/default/topic/975906/cuda-runtime-api-error-74-misaligned-address/)



## error : argument of type "cudaStream_t" is incompatible with parameter of type "size_t"
```
// correct
kernel<<< blocks, threads, bytes, streamID >>>();
// wrong
kernel<<< blocks, threads, streamID >>>();
```
* [Calling Cuda Kernel as arguement to another function Passing Kernel As arguement](https://devtalk.nvidia.com/default/topic/517279/calling-cuda-kernel-as-arguement-to-another-function-passing-kernel-as-arguement/)

## cudaErrorInvalidValue
memcpy: 非法地址

* [cudaMemcpy returns invalid value](https://devtalk.nvidia.com/default/topic/817979/cudamemcpy-returns-invalid-value/)
* https://stackoverflow.com/questions/3079880/cuda-cudamemcpy-returns-cudaerrorinvalidvalue-for-device-array

## clamp
* https://stackoverflow.com/questions/5883358/clamping-short-to-unsigned-char

## Template

* [CUDA C++: Using a template function which calls a template kernel](https://stackoverflow.com/questions/31705764/cuda-c-using-a-template-function-which-calls-a-template-kernel)
* [Problem when calling template CUDA kernel](https://stackoverflow.com/questions/6342220/problem-when-calling-template-cuda-kernel)
* [How to run templatized global function cuda templates](https://devtalk.nvidia.com/default/topic/368554/how-to-run-templatized-global-function-cuda-templates/)
* [forcing template compilation in CUDA C](https://devtalk.nvidia.com/default/topic/490971/forcing-template-compilation-in-cuda-c/)

* [template cuda kernel function cannot be called in another template function on vs2013](https://devtalk.nvidia.com/default/topic/890246/template-cuda-kernel-function-cannot-be-called-in-another-template-function-on-vs2013/?offset=8)
* [Unresolved externals in CUDA expression template library under Visual Studio 2010](https://devtalk.nvidia.com/default/topic/536793/unresolved-externals-in-cuda-expression-template-library-under-visual-studio-2010/)

* [calling templated CUDA kernels from a .cpp file](https://stackoverflow.com/questions/19387009/calling-templated-cuda-kernels-from-a-cpp-file)

```cpp
// kernel.cu
template <class T>
__global__ void kernel_axpy(T* x, T* y, int len) { ... }

void axpy(float* x, float* y, int len){ kernel_axpy<<<...>>>(x,y,len); }
void axpy(double* x, double* y, int len){ kernel_axpy<<<...>>>(x,y,len); }

// axpy.h

extern void axpy(float* x, float* y, int len);
extern void axpy(double* x, double* y, int len);

template <class T> void cpp_axpy(T* x, T* y, int len) { std::cerr<<"Not implemented.\n"<<std::endl; }
template <> void cpp_axpy<float>(float* x, float* y, int len) { axpy(x,y,len); }
template <> void cpp_axpy<double>(double* x, double* y, int len) { axpy(x,y,len); }

// main.cpp

#include "axpy.h"

...
{
    axpy(xx,yy,length);
    cpp_axpy<double>(xxx,yyy,lll);
}
...
```

* [CUDA: Template Kernels](https://codeyarns.com/2011/03/14/cuda-template-kernels/)
* [CUDA: Device Function in Header File](https://codeyarns.com/2011/03/15/cuda-device-function-in-header-file/)

## extern "C"
* [how solve [extern "C" template]?](https://devtalk.nvidia.com/default/topic/404006/how-solve-extern-quot-c-quot-template-/)
* [How to make CUDA object file with C linkage?](https://stackoverflow.com/questions/13992446/how-to-make-cuda-object-file-with-c-linkage)
* [Is extern “C” no longer needed anymore in cuda? [closed]](https://stackoverflow.com/questions/27756187/is-extern-c-no-longer-needed-anymore-in-cuda)
* [Compiling C and CUDA code Problems linking CUDA code and C code](https://devtalk.nvidia.com/default/topic/506228/compiling-c-and-cuda-code-problems-linking-cuda-code-and-c-code/)
* [CUDA学习笔记2](http://blog.sina.com.cn/s/blog_675662490100i86b.html)
* [CUDA ，extern "C" --NVCC编译器的问题， whole program compilation与separate compilation](http://blog.sina.com.cn/s/blog_98740ded0101joow.html)
* [Noob Q: How to extern c function?](https://devtalk.nvidia.com/default/topic/381962/cuda-programming-and-performance/noob-q-how-to-extern-c-function-/)

## constant: identifier undefined in device code
* [[!]host float constant usage in a kernel in CUDA](https://stackoverflow.com/questions/15004955/host-float-constant-usage-in-a-kernel-in-cuda)
* [How can I use static const members in CUDA?](https://stackoverflow.com/questions/29112305/how-can-i-use-static-const-members-in-cuda)
* [CUDA - Using __constant__ variables and cudaMemcpyFromSymbol](https://stackoverflow.com/questions/35110540/cuda-using-constant-variables-and-cudamemcpyfromsymbol)
* [__constant__ memory which is device-side only (avoiding cudaMemcpyToSymbol)](https://devtalk.nvidia.com/default/topic/1014292/cuda-programming-and-performance/__constant__-memory-which-is-device-side-only-avoiding-cudamemcpytosymbol-/)

## `Program hit cudaErrorCudartUnloading (error 29) due to "driver shutting down" on CUDA API call to cudaFree.`

### related bug reports
* https://github.com/BVLC/caffe/issues/6281
* [cudaErrorCudartUnloading (error 29) due to “driver shutting down”](https://stackoverflow.com/questions/40979060/cudaerrorcudartunloading-error-29-due-to-driver-shutting-down)
* https://github.com/opencv/opencv/issues/7816

* [出现这个错误是在程序成功运行之后出现的，也就是说，所有的功能可以正常实现，最后报了这个错误。经过不断尝试，找到原因由于加载模型时。这些变量定义全局变量，导致上面的问题。详细原因暂时没有思路。](https://blog.csdn.net/jobbofhe/article/details/79386160)

* [Trace for function name from the output of cuda-memcheck](https://php.wekeepcoding.com/article/14472884/Trace+for+function+name+from+the+output+of+cuda-memcheck)

* https://github.com/NVlabs/SASSI/issues/4

-----

* [freeing kernel memory leaked by nvidia driver](https://superuser.com/questions/1062929/freeing-kernel-memory-leaked-by-nvidia-driver)

* [Ubuntu挂起后cuda和GPU不能使用，运行a = mx.nd.array([1,2,3], mx.gpu())就报错e == cudaErrorCudartUnloading，必须重启，有人遇到过吗？](https://discuss.gluon.ai/t/topic/3340)

* [cudaError_t 77 : "an illegal memory access was encountered" returned from 'cudaFree(p.first.pointer)'](https://groups.google.com/forum/#!topic/kaldi-help/czhQcr-PV-E)

### CUDA APIs within destructor

* [When cuda driver will be unloaded in cuda program?](https://devtalk.nvidia.com/default/topic/922654/when-cuda-driver-will-be-unloaded-in-cuda-program-/)

* [cuda call fails in destructor](https://stackoverflow.com/questions/35815597/cuda-call-fails-in-destructor)
> From _community wiki_
>
> Your code is unknowingly relying on undefined behaviour (the order of destruction of translation unit objects) and there is no real workaround other than to explicitly control and lifespan of objects containing CUDA runtime API calls in their destructor, or simply avoid using those API calls in destructors altogether.
>
> In detail:
>
> The CUDA front end invoked by nvcc silently adds a lot of boilerplate code and translation unit scope objects which perform CUDA context setup and teardown. That code must run before any API calls which rely on a CUDA context can be executed. If your object containing CUDA runtime API calls in its destructor invokes the API after the context is torn down, your code may fail with a runtime error. C++ doesn't define the order of destruction when objects fall out of scope. Your singleton or object needs to be destroyed before the CUDA context is torn down, but there is no guarantee that will occur. This is effectively undefined behaviour.

> From _Robert Crovella_
>
> The placement of CUDA calls in a global object outside of main scope will lead to problematic behavior. See [here](https://stackoverflow.com/questions/24869167/trouble-launching-cuda-kernels-from-static-initialization-code). Although that description mostly focuses on kernel calls in such a class/object, the hazard applies to any CUDA call, as you have discovered.
>
> To be clear, I should have said "The placement of CUDA calls in constructors and destructors of a global object outside of main scope will lead to problematic behavior. " Use of CUDA in other class methods may be possible (assuming e.g these methods don't get called by constructors/destructors, etc.)

* [Trouble launching CUDA kernels from static initialization code](https://stackoverflow.com/questions/24869167/trouble-launching-cuda-kernels-from-static-initialization-code/24883665#24883665)

> From _talonmies_
>
> There is an internally generated routine (__cudaRegisterFatBinary) which must be run to load and register kernels, textures and statically defined device symbols contained in the fatbin payload of any runtime API program with the CUDA driver API before the kernel can be called without error.

* [Cuda Run time library unload](https://devtalk.nvidia.com/default/topic/1019780/?comment=5191690)
> For instance, can I have my class maintain certain variables/handles that will force cuda run time library to stay loaded.
>
> No. It is a bad design practice to put calls to the CUDA runtime API in constructors that may run before main and destructors that may run after main.


* [Proper use of cudaDeviceReset()](https://stackoverflow.com/questions/11608350/proper-use-of-cudadevicereset)

-----

* [Global static destructors called when a dynamic library is unloaded?](http://compgroups.net/comp.lang.c++.moderated/global-static-destructors-called-when/363808)
* [CUDA: Why is it not possible to define static global member functions?](https://stackoverflow.com/questions/18551859/cuda-why-is-it-not-possible-to-define-static-global-member-functions)
* [Why is there no support for static class members?](https://devtalk.nvidia.com/default/topic/573203/why-is-there-no-support-for-static-class-members-/?offset=4)

## loaded shared lib
* /lib64/libcuda.so
* /lib64/libnvidia-fatbinaryloader.so


## Solutions

### Do not call CUDA API in dctor of static/global classes
* [CUDA de-initialization](https://github.com/kaldi-asr/kaldi/issues/2178)

### skip checking `cudaErrorCudartUnloading`
* https://github.com/arrayfire/arrayfire/pull/170

### Have a seperate de-initialisation / finalize method which calls CUDA API

* [CUDA streams destruction and CudaDeviceReset](https://stackoverflow.com/questions/16979982/cuda-streams-destruction-and-cudadevicereset/16982503?noredirect=1#comment24536013_16982503)
> From _talonmies_
>
> The obvious answer is don't put CUDA API calls in the destructor. In your class you have an explicit intialisation method not called through the constructor, so why not have an explicit de-initialisation method as well? That way scope becomes a non-issue


* https://github.com/apache/incubator-mxnet/issues/4219
* * `MXNotifyShutdown` (https://github.com/apache/incubator-mxnet/blob/master/src/c_api/c_api.cc)


### register exit function after CUDA driver is loaded

```cpp
int gpu_num;
cudaError_t err = cudaGetDeviceCount(&gpu_num);

std::atexit([](){
    // Call CUDA APIs to clean up
});
```




## CUDA error 10 "invalid device ordinal" (when using `cudaMemAdvise`)

* [How to specify GPU id for cudaMemAdviseSetPreferredLocation](https://stackoverflow.com/questions/41058748/how-to-specify-gpu-id-for-cudamemadvisesetpreferredlocation)
```
int device_id = 0, result = 0;
cudaDeviceGetAttribute (&result, cudaDevAttrConcurrentManagedAccess, device_id);
if (result) {
    // Call cudaMemAdvise
}
```

## an illegal memory access was encountered
* https://github.com/nicehash/nheqminer/issues/223
* https://github.com/BVLC/caffe/issues/4169
* https://github.com/NVIDIA/caffe/issues/226
* https://github.com/my89/SituationCrf/issues/3
* https://github.com/BVLC/caffe/issues/2417
* https://github.com/BVLC/caffe/issues/5058

* https://github.com/BVLC/caffe/issues/6345
> this error has been reported several times, usually being resolved as the GPU's fault, not Caffe's.


* [Illegal Memory Access on cudaDeviceSynchronize](https://stackoverflow.com/questions/28289312/illegal-memory-access-on-cudadevicesynchronize)
* [Unspecified launch failure on Memcpy](https://stackoverflow.com/questions/27277365/unspecified-launch-failure-on-memcpy/27278218?s=1|0.3183#27278218)


------
* https://github.com/ethereum-mining/ethminer/issues/72
> From rizwansarwar 
>
> Some more information, depending on your driver version, you get different crash error. So at I got 381.22 driver version, I got illegal memory error, but at 375.66 I get unspecified launch failure.

> From derubm
>
> Illegal memory access error is in case of Nvidia cards happen due to having a card running on max overclocked memory on Power state 2. When your miner does switch to P0 state for whatever reason, memory gets an additional 200 mhz and can (or will) get unstable, which causes this error.

> From [GPU Performance State Interface](https://docs.nvidia.com/gameworks/content/gameworkslibrary/coresdk/nvapi/group__gpupstate.html)
>
>             P-States are GPU active/executing performance capability states.
>             They range from P0 to P15, with P0 being the highest performance state,
>             and P15 being the lowest performance state. Each P-State, if available,
>             maps to a performance level. Not all P-States are available on a given system.
>             The definition of each P-States are currently as follow:
>             - P0/P1 - Maximum 3D performance
>             - P2/P3 - Balanced 3D performance-power
>             - P8 - Basic HD video playback
>             - P10 - DVD playback
>             - P12 - Minimum idle power consumption


* [XID Errors](https://docs.nvidia.com/deploy/xid-errors/index.html)
* https://github.com/NVIDIA/nvidia-docker/wiki/CUDA#requirements

* https://github.com/ethereum-mining/ethminer/issues/128
* https://github.com/ethereum-mining/ethminer/issues/94

> GTX1060 +150/+500/65%TDP @ 23-24MHs
>
> 1. Try Update Drivers.
> Download and install the latests.
>
> 2. Try Update Ethminer.
> Download (or beter build) the latest.
>
> 3. Try use -U for CUDA devices.
> CUDA Hardware Test Launch Command:
> ethminer -RH -U -S eu1.ethermine.org:4444 -FS us1.ethermine.org:4444 -O 0x7013275311fc37ccc1e40193D75086293eCb43A4.issue128
>
> 4. Try to change P2 State and Power managment mode.
> You can use NVidiaProfileInspectorDmW.
> For the best mining hashrate choose from sector "5 - Common":
>
> CUDA - Force P2 State (Set to "Off")
> Power managment mode (Set to "Prefer maximum performance")
>
> 5. Try Tweak Win10.
> You can use Windows10MiningTweaksDmW (#695).
>
> 6. Try Optimize/Overclock GPUs.
> You can use MSI Afterburner for GPU OverClock/Optimize.
>
> 7. Try use a WatchDog
> You can use ETHminerWatchDogDmW (#735).


* [NVRM Xid error 59 with Kepler card (CUDA) on 4th PCIe 3.0 port](https://devtalk.nvidia.com/default/topic/524306/nvrm-xid-error-59-with-kepler-card-cuda-on-4th-pcie-3-0-port/)

* [How to Squeeze Some Extra Performance Mining Ethereum on Nvidia](https://cryptomining-blog.com/7341-how-to-squeeze-some-extra-performance-mining-ethereum-on-nvidia/)
* [nvidia-smi GPU performance measure does not make sense](https://stackoverflow.com/questions/30663524/nvidia-smi-gpu-performance-measure-does-not-make-sense)
* [nvidia-smi Volatile GPU-Utilization explanation?](https://stackoverflow.com/questions/40937894/nvidia-smi-volatile-gpu-utilization-explanation/40938696#40938696)


* [Frequent compositor crashes with 384+](https://devtalk.nvidia.com/default/topic/1025550/frequent-compositor-crashes-with-384-/)
* [GTX 970 with KDE/KWIN :NVRM: Xid (PCI:0000:01:00): 31, Ch 00000028, engmask 0000...](https://devtalk.nvidia.com/default/topic/1025701/linux/gtx-970-with-kde-kwin-nvrm-xid-pci-0000-01-00-31-ch-00000028-engmask-0000-/1)

## NVRM Xid Graphics SM Warp Exception on : MMU Fault
* [Error: Graphics SM Warp Exception on (GPC 1, TPC 0): Out Of Range Address (Xid 13/Xid 43)](https://devtalk.nvidia.com/default/topic/987301/error-graphics-sm-warp-exception-on-gpc-1-tpc-0-out-of-range-address-xid-13-xid-43-/?offset=1)

## `CUDNN_STATUS_MAPPING_ERROR`
* https://github.com/keras-team/keras/issues/2124
* https://github.com/chainer/chainer/issues/3060
* [Check failed: status == CUBLAS_STATUS_SUCCESS (11 vs. 0) CUBLAS_STATUS_MAPPING_ERROR](http://www.voidcn.com/article/p-dgxzrrrl-nh.html)

## `CUDNN_STATUS_EXECUTION_FAILED`
* https://github.com/BVLC/caffe/issues/2197

## warning: Cuda API error detected: cudaMemcpy returned (0xb)
* [cudaGetLastError returned (0xb)](https://stackoverflow.com/questions/22360493/cudagetlasterror-returned-0xb)