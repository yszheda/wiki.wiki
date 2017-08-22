# Device Memory Spaces

| Memory     |  Location | on/off chip  Cached | Access | Scope                 |   Lifetime       |     
| -------    |  -------  | ---------           | ------ | -----                 |   --------       |
| Register   |  On       | n/a                 |   R/W  |  1 thread             |   Thread         |     
| Local      |  Off      | Yes                 |   R/W  |  1 thread             |   Thread         |     
| Shared     |  On       | n/a                 |   R/W  |  All threads in block |   Block          |     
| Global     |  Off      | †                   |   R/W  |  All threads + host   |   Host allocation|
| Constant   |  Off      | Yes                 |   R    |  All threads + host   |   Host allocation|
| Texture    |  Off      | Yes                 |   R    |  All threads + host   |   Host allocation|

-----

* [CUDA and pointers to pointers](https://codeofhonour.blogspot.jp/2014/10/cuda-and-pointers-to-pointers.html)
* [Texture Memory in CUDA | What is Texture Memory in CUDA programming](https://cuda-programming.blogspot.jp/2013/02/texture-memory-in-cuda-what-is-texture.html)

## Texture Memory
* [cudaChannelFormatDesc () in CUDA | How to use cudaChannelFormatDesc in CUDA](https://cuda-programming.blogspot.jp/2013/02/cudachannelformatdesc-in-cuda-how-to.html)

# Host Memory
## Pinned memory

* Host memory that is essentially from virtual memory 
* OS guarantees the page-locked memory will never be <del>paged</del> swapped out, which means it’s always in physical memory. 
* Also called Page-locked memory

-----

* https://en.wikipedia.org/wiki/CUDA_Pinned_memory
* [Why is CUDA pinned memory so fast?](https://stackoverflow.com/questions/5736968/why-is-cuda-pinned-memory-so-fast)
* [Advantages/Disadvantages of using pinned memory](https://devtalk.nvidia.com/default/topic/767368/advantages-disadvantages-of-using-pinned-memory-/)
* [Is CUDA pinned memory zero-copy?](https://stackoverflow.com/questions/21611252/is-cuda-pinned-memory-zero-copy)
* [When to use cudaHostRegister() and cudaHostAlloc()? What is the meaning of “Pinned or page-locked” memory? Which are the equivalent in OpenCL?](https://stackoverflow.com/questions/39454465/when-to-use-cudahostregister-and-cudahostalloc-what-is-the-meaning-of-pinn)
* [cuda的Pinned Memory（分页锁定内存）](http://blog.csdn.net/zhangpinghao/article/details/21046435)

* [Is cudaHostRegister equivalent to mlock() system call?](https://stackoverflow.com/questions/10648849/is-cudahostregister-equivalent-to-mlock-system-call)

## Mapped memory
* The page-locked host memory can be mapped into the address space of the device using flag `cudaHostAllocMapped`
* Hardware may not support this function
* * Using `cudaGetDeviceProperties` to check the canMapHostMemory property

* Advantages:
* * No explicit memory copy. 
* * Can perform read/write concurrently

* Disadvantages:
* * GPU and CPU can write the same address simultaneously
* * Atomic functions cannot guarantee for CPU concurrent writes

-----

* [(cuda) Zero-copy memory and Unified Virtual Addressing (UVA)](http://sett.com/gpgpu/cuda-zero-copy-memory-and-unified-virtual-addressing-uva)
* [CPU memory access latency of data allocated with malloc() vs. cudaHostAlloc() on Tegra TK1](https://stackoverflow.com/questions/27972491/cpu-memory-access-latency-of-data-allocated-with-malloc-vs-cudahostalloc-on)
* [Pinned memory slows CPU computation](https://devtalk.nvidia.com/default/topic/908507/pinned-memory-slows-cpu-computation/)
* [Does CUDA mapped memory take up GPU RAM?](https://stackoverflow.com/questions/25060433/does-cuda-mapped-memory-take-up-gpu-ram)
* Use [`cudaMemGetInfo`](https://www.cs.cmu.edu/afs/cs/academic/class/15668-s11/www/cuda-doc/html/group__CUDART__MEMORY_gd5d6772f4b2f3355078ecd6059e6aa74.html) to query device memory.
* [Default Pinned Memory Vs Zero-Copy Memory](https://stackoverflow.com/questions/5209214/default-pinned-memory-vs-zero-copy-memory)

## Write-combining memory
* Pinned memory is allocated as cacheable by default 
* When allocated as write-combining memory, it frees up L1 and L2 cache resource usage.

* Advantage and disadvantage
* * Write-combining memory is not snooped during transfers across bus, which can improve transfer performance by up to 40%
* * Reading from write-combining memory from host is slow, which should in general be used for memory that the host only write to.

-----

* [Write combining](https://en.wikipedia.org/wiki/Write_combining)
* [Write Combining Buffer对代码性能的影响](http://peg.hengtiansoft.com/article/write-combining-bufferdui-dai-ma-xing-neng-de-ying-xiang/)
* [Write Combined Memory How it enhences performance?](https://devtalk.nvidia.com/default/topic/462781/write-combined-memory-how-it-enhences-performance-/)
* [Write-Combining memory can slow down your application?](https://devtalk.nvidia.com/default/topic/456724/write-combining-memory-can-slow-down-your-application-/)
* [When should I prefer write-combined CUDA-allocated mapped host memory?](https://stackoverflow.com/questions/35977061/when-should-i-prefer-write-combined-cuda-allocated-mapped-host-memory)

## Unified Memory
* [Unified Memory for CUDA Beginners](https://devblogs.nvidia.com/parallelforall/unified-memory-cuda-beginners/)

> Pascal GPUs such as the NVIDIA Titan X and the NVIDIA Tesla P100 are the first GPUs to include the Page Migration Engine, which is hardware support for Unified Memory page faulting and migration

> On systems with pre-Pascal GPUs like the Tesla K80, calling `cudaMallocManaged()` allocates size bytes of managed memory on the **GPU device** that is active when the call is made. Internally, the driver also sets up page table entries for all pages covered by the allocation, so that the system knows that the pages are resident on that GPU.

> On Pascal and later GPUs, managed memory may not be physically allocated when `cudaMallocManaged()` returns; it may only be populated on access (or prefetching). In other words, pages and page table entries may not be created until they are accessed by the GPU or the CPU. The pages can migrate to any processor’s memory at any time, and the driver employs heuristics to maintain data locality and prevent excessive page faults.

> The kernel launches without any migration overhead, and when it accesses any absent pages, the GPU stalls execution of the accessing threads, and the Page Migration Engine migrates the pages to the device before resuming the threads.

Use Unified Memory prefetching to move the data to the GPU after initializing it: `cudaMemPrefetchAsync()`

> Simultaneous access to managed memory from the CPU and GPUs of compute capability lower than 6.0 is not possible. This is because pre-Pascal GPUs lack hardware page faulting, so coherence can’t be guaranteed. On these GPUs, an access from the CPU while a kernel is running will cause a segmentation fault.

> On Pascal and later GPUs, the CPU and the GPU can simultaneously access managed memory, since they can both handle page faults; however, it is up to the application developer to ensure there are no race conditions caused by simultaneous accesses.

> Calling `cudaDeviceSynchronize()` after the kernel launch ensures that the kernel runs to completion before the CPU tries to read the results from the managed memory pointer. Otherwise, the CPU may read invalid data (on Pascal and later), or get a segmentation fault (on pre-Pascal GPUs).

-----

* [CUDA 8 Features Revealed](https://devblogs.nvidia.com/parallelforall/cuda-8-features-revealed/)

> Memory page faulting support in GP100 is a crucial new feature that provides more seamless Unified Memory functionality. Combined with the system-wide virtual address space, page faulting provides several benefits. First, page faulting means that the CUDA system software doesn’t need to synchronize all managed memory allocations to the GPU before each kernel launch. If a kernel running on the GPU accesses a page that is not resident in its memory, it faults, allowing the page to be automatically migrated to the GPU memory on-demand. Alternatively, the page may be mapped into the GPU address space for access over the PCIe or NVLink interconnects (mapping on access can sometimes be faster than migration). Note that Unified Memory is system-wide: GPUs (and CPUs) can fault on and migrate memory pages either from CPU memory or from the memory of other GPUs in the system.

> With the new page fault mechanism, global data coherency is guaranteed with Unified Memory. This means that with GP100, the CPUs and GPUs can access Unified Memory allocations simultaneously. This was illegal on Kepler and Maxwell GPUs, because coherence could not be guaranteed if the CPU accessed a Unified Memory allocation while a GPU kernel was active. Note, as with any parallel application, developers need to ensure correct synchronization to avoid data hazards between processors.

-----

* [Does CudaMallocManaged allocate memory on the device?](https://stackoverflow.com/questions/36778089/does-cudamallocmanaged-allocate-memory-on-the-device)
* [Is “cudaMallocManaged” slower than “cudaMalloc”?](https://stackoverflow.com/questions/21986542/is-cudamallocmanaged-slower-than-cudamalloc)

-----

> * Issues related to “transfer/execution overlap”:
> * * Pages from managed allocations touched by CPU migrated back to GPU before any kernel launch
> * * * Consequence: there is no kernel execution/data transfer overlap in that stream 
> * * * Overlap possible with UM but just like before it requires multiple kernels in separate streams
> * * * * Enabled by the fact that a managed allocation can be specific to a stream
> * * * * Allows one to control which allocations are synchronized on specific kernel launches, enables concurrency

如果有足够的active warp，Unified Memory可以overlap data transfer和kernel execution。

# CUDA Array
* [CUDA Array in CUDA | How to use CUDA Array in CUDA](https://cuda-programming.blogspot.jp/2013/02/cuda-array-in-cuda-how-to-use-cuda.html)
* [[!] cudaArray vs. device pointer](https://stackoverflow.com/questions/14450029/cudaarray-vs-device-pointer)
* [cudaMallocPitch and cudaMemcpy2D](https://stackoverflow.com/questions/35771430/cudamallocpitch-and-cudamemcpy2d)

# memcpy
* [Does cuda memcpy from host to host perform synchronization?](https://stackoverflow.com/questions/22430446/does-cuda-memcpy-from-host-to-host-perform-synchronization)
* [Better or the same: CPU memcpy() vs device cudaMemcpy() on pinned, mapped memory in CUDA?](https://stackoverflow.com/questions/12453677/better-or-the-same-cpu-memcpy-vs-device-cudamemcpy-on-pinned-mapped-memory)
* [Poor Memcpy Performance Copying To Pinned Memory On Host](https://devtalk.nvidia.com/default/topic/719289/poor-memcpy-performance-copying-to-pinned-memory-on-host/?offset=13)

## `cudaMemcpy2D`
* [cuda之二维数组的高效内存管理（cudaMallocPitch/cudaMemcpy2D）](https://my.oschina.net/zzw922cn/blog/648189)
* [GPU和CPU中二维数组的转换与应用（cudaMallocPitch与cudaMemcpy2D的用法](http://johnwaindinger.lofter.com/post/3a7245_2a83f9e)

# Shared Memory Bank Conflict
## 32-Bit Strided Access
```c
extern __shared__ float shared[];
float data = shared[BaseIndex + s * tid];
```

# Assembly
## FMAD
* [FMAD on CUDA](https://codeyarns.com/2012/05/12/fmad-on-cuda/)
* https://stackoverflow.com/questions/12011708/fmad-false-gives-good-performance

# context switch
* https://stackoverflow.com/questions/24254975/measure-the-overhead-of-context-switching-in-gpu
* https://stackoverflow.com/questions/6605581/what-is-the-context-switching-mechanism-in-gpu

# Math API
* [Integer min/max in CUDA](https://stackoverflow.com/questions/29978155/integer-min-max-in-cuda)
## sqrt
* [sqrt(), sqrtf() and use_fast_math](https://devtalk.nvidia.com/default/topic/817571/sqrt-sqrtf-and-use_fast_math/)
* [Performance of sqrt in CUDA](http://supercomputingblog.com/cuda/performance-of-sqrt-in-cuda/)

## `__umul24`
* https://stackoverflow.com/questions/5544355/cuda-umul24-function-useful-or-not
* [__umul24](http://datamining.xmu.edu.cn/documentation/cuda4.1/group__CUDA__MATH__INTRINSIC__INT_g2b1446551e854d164e3d4aae25f94a3f.html)

# CUDA Stream
* [Is there a maximum number of streams in CUDA?](https://stackoverflow.com/questions/3565793/is-there-a-maximum-number-of-streams-in-cuda)

* [Does CPU waits for DEVICE to let it finish its kernel execution…?](https://stackoverflow.com/questions/12639552/does-cpu-waits-for-device-to-let-it-finish-its-kernel-execution)
* [cudaStreamWaitEvent does not seem to wait](https://stackoverflow.com/questions/15501699/cudastreamwaitevent-does-not-seem-to-wait)
* [Wait for event in subsequent stream](https://stackoverflow.com/questions/27146253/wait-for-event-in-subsequent-stream)

# error handling
```c
#define CHECK(call) { \
 cudaError_t err; \
 if ( (err = (call)) != cudaSuccess) { \
 fprintf(stderr, "Got error %s at %s:%d\n", cudaGetErrorString(err), \
 __FILE__, __LINE__); \
 exit(1); \
 } \
}
```

```c
template< typename T >
void check(T result, char const *const func, const char *const file, int const line)
{
    if (result)
    {
        fprintf(stderr, "CUDA error at %s:%d code=%d(%s) \"%s\" \n",
                file, line, static_cast<unsigned int>(result), _cudaGetErrorEnum(result), func);
        DEVICE_RESET
        // Make sure we call CUDA Device Reset before exiting
        exit(EXIT_FAILURE);
    }
}

#ifdef __DRIVER_TYPES_H__
// This will output the proper CUDA error strings in the event that a CUDA host call returns an error
#define checkCudaErrors(val)           check ( (val), #val, __FILE__, __LINE__ )

// This will output the proper error string when calling cudaGetLastError
#define getLastCudaError(msg)      __getLastCudaError (msg, __FILE__, __LINE__)

inline void __getLastCudaError(const char *errorMessage, const char *file, const int line)
{
    cudaError_t err = cudaGetLastError();

    if (cudaSuccess != err)
    {
        fprintf(stderr, "%s(%i) : getLastCudaError() CUDA error : %s : (%d) %s.\n",
                file, line, errorMessage, (int)err, cudaGetErrorString(err));
        DEVICE_RESET
        exit(EXIT_FAILURE);
    }
}
#endif
```

* [CUDA编程中的错误处理](http://notes.maxwi.com/2017/03/29/cuda-error-handle/)

* [How to debug kernel throwing an exception?](https://devtalk.nvidia.com/default/topic/545591/how-to-debug-kernel-throwing-an-exception-/)
* [Error handling in CUDA kernels](https://devtalk.nvidia.com/default/topic/495403/error-handling-in-cuda-kernels/)
```cpp
// Macro to catch CUDA errors in kernel launches
#define CHECK_LAUNCH_ERROR()                                          \
do {                                                                  \
    /* Check synchronous errors, i.e. pre-launch */                   \
    cudaError_t err = cudaGetLastError();                             \
    if (cudaSuccess != err) {                                         \
        fprintf (stderr, "Cuda error in file '%s' in line %i : %s.\n",\
                 __FILE__, __LINE__, cudaGetErrorString(err) );       \
        exit(EXIT_FAILURE);                                           \
    }                                                                 \
    /* Check asynchronous errors, i.e. kernel failed (ULF) */         \
    err = cudaThreadSynchronize();                                    \
    if (cudaSuccess != err) {                                         \
        fprintf (stderr, "Cuda error in file '%s' in line %i : %s.\n",\
                 __FILE__, __LINE__, cudaGetErrorString( err) );      \
        exit(EXIT_FAILURE);                                           \
    }                                                                 \
} while (0)
```

* [How to do error checking in CUDA](https://codeyarns.com/2011/03/02/how-to-do-error-checking-in-cuda/)

```cpp
// Define this to turn on error checking
#define CUDA_ERROR_CHECK

#define CudaSafeCall( err ) __cudaSafeCall( err, __FILE__, __LINE__ )
#define CudaCheckError()    __cudaCheckError( __FILE__, __LINE__ )

inline void __cudaSafeCall( cudaError err, const char *file, const int line )
{
#ifdef CUDA_ERROR_CHECK
    if ( cudaSuccess != err )
    {
        fprintf( stderr, "cudaSafeCall() failed at %s:%i : %s\n",
                 file, line, cudaGetErrorString( err ) );
        exit( -1 );
    }
#endif

    return;
}

inline void __cudaCheckError( const char *file, const int line )
{
#ifdef CUDA_ERROR_CHECK
    cudaError err = cudaGetLastError();
    if ( cudaSuccess != err )
    {
        fprintf( stderr, "cudaCheckError() failed at %s:%i : %s\n",
                 file, line, cudaGetErrorString( err ) );
        exit( -1 );
    }

    // More careful checking. However, this will affect performance.
    // Comment away if needed.
    err = cudaDeviceSynchronize();
    if( cudaSuccess != err )
    {
        fprintf( stderr, "cudaCheckError() with sync failed at %s:%i : %s\n",
                 file, line, cudaGetErrorString( err ) );
        exit( -1 );
    }
#endif

    return;
}
```

* [CUDA::Minimal and Error Handling](http://blogs.perl.org/users/david_mertens/2011/07/cudaminimal-and-error-handling.html)

# Timer
```cpp
#ifndef __GPU_TIMER_H__
#define __GPU_TIMER_H__

struct GpuTimer
{
      cudaEvent_t start;
      cudaEvent_t stop;

      GpuTimer()
      {
            cudaEventCreate(&start);
            cudaEventCreate(&stop);
      }

      ~GpuTimer()
      {
            cudaEventDestroy(start);
            cudaEventDestroy(stop);
      }

      void Start()
      {
            cudaEventRecord(start, 0);
      }

      void Stop()
      {
            cudaEventRecord(stop, 0);
      }

      float Elapsed()
      {
            float elapsed;
            cudaEventSynchronize(stop);
            cudaEventElapsedTime(&elapsed, start, stop);
            return elapsed;
      }
};

#endif  /* __GPU_TIMER_H__ */
```

* https://stackoverflow.com/questions/7876624/timing-cuda-operations
* https://github.com/thrust/thrust/blob/master/examples/include/timer.h

# vectorization
* [CUDA Pro Tip: Increase Performance with Vectorized Memory Access](https://devblogs.nvidia.com/parallelforall/cuda-pro-tip-increase-performance-with-vectorized-memory-access/)

> In almost all cases vectorized loads are preferable to scalar loads. Note however that using vectorized loads increases register pressure and reduces overall parallelism. So if you have a kernel that is already register limited or has very low parallelism, you may want to stick to scalar loads. Also, as discussed earlier, if your pointer is not aligned or your data type size in bytes is not a power of two you cannot use vectorized loads.

* [How can I load the 128 bit data the fastest and with compatibility both GPU (CUDA C++) and with CPU (C++)?](https://stackoverflow.com/questions/12046797/how-can-i-load-the-128-bit-data-the-fastest-and-with-compatibility-both-gpu-cud)
* [Efficiency of CUDA vector types (float2, float3, float4)](https://stackoverflow.com/questions/26676806/efficiency-of-cuda-vector-types-float2-float3-float4)
* [Are there advantages to using the CUDA vector types?](https://stackoverflow.com/questions/12340384/are-there-advantages-to-using-the-cuda-vector-types)
* [Why are CUDA vector types (int4, float4) faster?](https://stackoverflow.com/questions/31447619/why-are-cuda-vector-types-int4-float4-faster)
* [Vector operations in cuda?](https://devtalk.nvidia.com/default/topic/370615/vector-operations-in-cuda-/)
* [How to properly cast a global memory array using the uint4 vector in CUDA to increase memory throughput?](https://stackoverflow.com/questions/13102205/how-to-properly-cast-a-global-memory-array-using-the-uint4-vector-in-cuda-to-inc)

# Trouble-shooting
## code=4(cudaErrorLaunchFailure) "cudaFreeHost"
* https://stackoverflow.com/questions/6153035/cuda-fails-when-freeing-memory-after-kernel-execution-error
## “invalid argument” error when starting kernel
* https://stackoverflow.com/questions/34340527/cuda-invalid-argument-error-when-starting-kernel

block size超过限制大小

* https://stackoverflow.com/questions/13994799/cuda-invalid-argument-error-on-second-kernel

## misaligned address
* https://stackoverflow.com/questions/37323053/misaligned-address-in-cuda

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

# extern "C"
* [how solve [extern "C" template]?](https://devtalk.nvidia.com/default/topic/404006/how-solve-extern-quot-c-quot-template-/)
* [How to make CUDA object file with C linkage?](https://stackoverflow.com/questions/13992446/how-to-make-cuda-object-file-with-c-linkage)
* [Is extern “C” no longer needed anymore in cuda? [closed]](https://stackoverflow.com/questions/27756187/is-extern-c-no-longer-needed-anymore-in-cuda)
* [Compiling C and CUDA code Problems linking CUDA code and C code](https://devtalk.nvidia.com/default/topic/506228/compiling-c-and-cuda-code-problems-linking-cuda-code-and-c-code/)
* [CUDA学习笔记2](http://blog.sina.com.cn/s/blog_675662490100i86b.html)
* [CUDA ，extern "C" --NVCC编译器的问题， whole program compilation与separate compilation](http://blog.sina.com.cn/s/blog_98740ded0101joow.html)
* [Noob Q: How to extern c function?](https://devtalk.nvidia.com/default/topic/381962/cuda-programming-and-performance/noob-q-how-to-extern-c-function-/)