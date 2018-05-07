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

* [How is CUDA memory managed?](https://stackoverflow.com/questions/8684770/how-is-cuda-memory-managed)

## Texture Memory

* [Texture Memory in CUDA | What is Texture Memory in CUDA programming](https://cuda-programming.blogspot.jp/2013/02/texture-memory-in-cuda-what-is-texture.html)

-----------------------
### When to Use Texture Memory in CUDA

* If you update your data rarely but read it often...especially if there tends to be some kind of spatial locality to the read access pattern...
* * i.e. nearby threads access nearby locations in the texture
* * especially if the precise read access pattern is difficult to predict
* Also, you need to use texture memory in order to visualize your data using the graphics pipeline

### When Not to Use Texture Memory in CUDA

* We should not use texture memory when we read our input data exactly once after update it.

-----------------------

* [cudaChannelFormatDesc () in CUDA | How to use cudaChannelFormatDesc in CUDA](https://cuda-programming.blogspot.jp/2013/02/cudachannelformatdesc-in-cuda-how-to.html)

* [Do cudaBindTextureToArray and cudaUnbindTexture break GPU-CPU concurrency?](https://stackoverflow.com/questions/16168905/do-cudabindtexturetoarray-and-cudaunbindtexture-break-gpu-cpu-concurrency)

* [Combining texture memory Unified Memory in CUDA 6](https://stackoverflow.com/questions/24672523/combining-texture-memory-unified-memory-in-cuda-6)
* [Converting array to texture representation](https://stackoverflow.com/questions/27586173/converting-array-to-texture-representation/27586872)

* [CUDA streams, texture binding and async memcpy](https://stackoverflow.com/questions/12411896/cuda-streams-texture-binding-and-async-memcpy)
## Texture Object
* [Texture reference parameter in kernel function](https://devtalk.nvidia.com/default/topic/393184/texture-reference-parameter-in-kernel-function/)
* [Is there a workaround to the inflexible use of texture references in CUDA](https://stackoverflow.com/questions/9710813/is-there-a-workaround-to-the-inflexible-use-of-texture-references-in-cuda)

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


* [cudaMemcpy too slow](https://stackoverflow.com/questions/7430003/cudamemcpy-too-slow)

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

-----

* [零复制(Zero Copy)(零拷贝内存)](https://www.jianshu.com/p/831edc17cd0d)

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

-----

* http://on-demand.gputechconf.com/gtc/2017/presentation/s7285-nikolay-sakharnykh-unified-memory-on-pascal-and-volta.pdf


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

## cudaMemcpyDefault
* [Caffe中的底层数学计算函数](https://xmfbit.github.io/2017/03/08/mathfunctions-in-caffe/)
* [CUDA学习（九十九）](https://yq.aliyun.com/articles/494858)


# Shared Memory Bank Conflict
## 32-Bit Strided Access
```c
extern __shared__ float shared[];
float data = shared[BaseIndex + s * tid];
```

# smart pointer
* [Is there a CUDA smart pointer?](https://stackoverflow.com/questions/16509414/is-there-a-cuda-smart-pointer)
* https://github.com/dzitkowskik/CUDA-smart-pointers
* [How to check where pointers lead](https://devtalk.nvidia.com/default/topic/410771/how-to-check-where-pointers-lead/)