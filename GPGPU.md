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



## Maxwell
* https://en.wikipedia.org/wiki/Maxwell_(microarchitecture)
* https://developer.nvidia.com/maxwell-compute-architecture
## Kepler
* https://en.wikipedia.org/wiki/Kepler_%28microarchitecture%29
* https://www.nvidia.com/object/nvidia-kepler.html
## Fermi
* https://www.nvidia.com/content/PDF/fermi_white_papers/NVIDIA_Fermi_Compute_Architecture_Whitepaper.pdf