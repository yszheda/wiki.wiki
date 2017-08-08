# Device Memory Spaces

| Memory     |  Location | on/off chip  Cached | Access | Scope                 |   Lifetime       |     
| -------    |  -------  | ---------           | ------ | -----                 |   --------       |
| Register   |  On       | n/a                 |   R/W  |  1 thread             |   Thread         |     
| Local      |  Off      | Yes                 |   R/W  |  1 thread             |   Thread         |     
| Shared     |  On       | n/a                 |   R/W  |  All threads in block |   Block          |     
| Global     |  Off      | †                   |   R/W  |  All threads + host   |   Host allocation|
| Constant   |  Off      | Yes                 |   R    |  All threads + host   |   Host allocation|
| Texture    |  Off      | Yes                 |   R    |  All threads + host   |   Host allocation|



# Host Memory
## Pinned memory
* [CUDA Pinned memory](https://en.wikipedia.org/wiki/CUDA_Pinned_memory)
* [Why is CUDA pinned memory so fast?](http://stackoverflow.com/questions/5736968/why-is-cuda-pinned-memory-so-fast)

* Host memory that is essentially from virtual memory 
* OS guarantees the page-locked memory will never be <del>paged</del> swapped out, which means it’s always in physical memory. 
* Also called Page-locked memory

* https://en.wikipedia.org/wiki/CUDA_Pinned_memory
* [Why is CUDA pinned memory so fast?](https://stackoverflow.com/questions/5736968/why-is-cuda-pinned-memory-so-fast)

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

* [(cuda) Zero-copy memory and Unified Virtual Addressing (UVA)](http://sett.com/gpgpu/cuda-zero-copy-memory-and-unified-virtual-addressing-uva)

## Write-combining memory
* Pinned memory is allocated as cacheable by default 
* When allocated as write-combining memory, it frees up L1 and L2 cache resource usage.

* Advantage and disadvantage
* * Write-combining memory is not snooped during transfers across bus, which can improve transfer performance by up to 40%
* * Reading from write-combining memory from host is slow, which should in general be used for memory that the host only write to.

* [Write combining](https://en.wikipedia.org/wiki/Write_combining)
* [Write Combining Buffer对代码性能的影响](http://peg.hengtiansoft.com/article/write-combining-bufferdui-dai-ma-xing-neng-de-ying-xiang/)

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

* [Does CudaMallocManaged allocate memory on the device?](https://stackoverflow.com/questions/36778089/does-cudamallocmanaged-allocate-memory-on-the-device)
* [Is “cudaMallocManaged” slower than “cudaMalloc”?](https://stackoverflow.com/questions/21986542/is-cudamallocmanaged-slower-than-cudamalloc)


# memcpy
* [Does cuda memcpy from host to host perform synchronization?](https://stackoverflow.com/questions/22430446/does-cuda-memcpy-from-host-to-host-perform-synchronization)
* [Better or the same: CPU memcpy() vs device cudaMemcpy() on pinned, mapped memory in CUDA?](https://stackoverflow.com/questions/12453677/better-or-the-same-cpu-memcpy-vs-device-cudamemcpy-on-pinned-mapped-memory)
* [Poor Memcpy Performance Copying To Pinned Memory On Host](https://devtalk.nvidia.com/default/topic/719289/poor-memcpy-performance-copying-to-pinned-memory-on-host/?offset=13)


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

# `cuda-memcheck`
## nvprof and Nsight Visual Studio Edition are not being run simultaneously

```
    Internal Memcheck Error: Memcheck failed initialization
    as some other tools is currently attached. Please make 
    sure that nvprof and Nsight Visual Studio Edition are 
    not being run simultaneously
```

```
unset CUDA_INJECTION32_PATH
unset CUDA_INJECTION64_PATH
```

* [JCuda Debugging](http://www.jcuda.org/debugging/Debugging.html#Troubleshooting)
* https://stackoverflow.com/questions/19323560/internal-memcheck-error-memcheck-failed-initialization-as-profiler-is-attached

# `nvprof`
```
nvprof --events all --metrics all <your application>
```

# `nvcc`
* [NVCC compilation options for generating the best code (using JIT)](https://stackoverflow.com/questions/23949928/nvcc-compilation-options-for-generating-the-best-code-using-jit)
## The 'compute_20', 'sm_20', and 'sm_21' architectures are deprecated, and may be removed in a future release
* https://devtalk.nvidia.com/default/topic/995286/nvcc-compiler-warning-compute_20-/?offset=6
* https://stackoverflow.com/questions/42382987/nvcc-warning-in-cuda-8-0

# `NSight`
* https://stackoverflow.com/questions/16272368/cuda-perfomance-profiling-with-nvidia-nsight-in-vs2010-nvreport-report-file

# `nvidia-smi`
* [Where can I find nvidia-smi.exe utility](https://devtalk.nvidia.com/default/topic/488454/where-can-i-find-nvidia-smi-exe-utility/)

# Trouble-shooting
## code=4(cudaErrorLaunchFailure) "cudaFreeHost"
* https://stackoverflow.com/questions/6153035/cuda-fails-when-freeing-memory-after-kernel-execution-error