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

# Trouble-shooting
## code=4(cudaErrorLaunchFailure) "cudaFreeHost"
* https://stackoverflow.com/questions/6153035/cuda-fails-when-freeing-memory-after-kernel-execution-error