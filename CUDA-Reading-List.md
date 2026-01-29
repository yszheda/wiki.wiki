# Official Documents
* http://docs.nvidia.com/cuda/cuda-c-best-practices-guide
* https://docs.nvidia.com/cuda/parallel-thread-execution/index.html

# Official devblogs reading list

* https://devblogs.nvidia.com/parallelforall/tag/linear-algebra/
* https://devblogs.nvidia.com/parallelforall/tag/parallel-programming/
* https://github.com/parallel-forall/code-samples

# Papers

* [Fung et al., “Dynamic Warp Formation and Scheduling for Efficient GPU Control Flow”, MICRO 2007.](https://safari.ethz.ch/architecture/fall2020/lib/exe/fetch.php?media=30470407.pdf)
* [Narasiman et al., “Improving GPU Performance via Large Warps and Two-Level Warp Scheduling”, MICRO 2011]()

* [Performance Upper Bound Analysis and Optimization of SGEMM on Fermi and Kepler GPUs](https://inria.hal.science/file/index/docid/789958/filename/112_Lai.pdf)

# Courses

* [[Oxford] Course on CUDA Programming on NVIDIA GPUs, July 21-25, 2025](https://people.maths.ox.ac.uk/gilesm/cuda/)

# Learning Notes

* https://github.com/gpu-mode/lectures
* https://github.com/xlite-dev/LeetCUDA

* [[CUDA_101] 基础硬件知识相关整理](https://zhuanlan.zhihu.com/p/719710816)

* http://www.icl.utk.edu/~mgates3/docs/cuda.html
* https://github.com/eyalroz/cuda-api-wrappers/

* https://devblogs.nvidia.com/tag/cudacasts/

# review
* http://stackoverflow.com/tags/cuda/info
* http://stackoverflow.com/questions/1958320/interview-questions-on-cuda-programming

---

# Performance Measure
* [How to Implement Performance Metrics in CUDA C/C++](https://devblogs.nvidia.com/parallelforall/how-implement-performance-metrics-cuda-cc/)

> A problem with using host-device synchronization points, such as `cudaDeviceSynchronize()`, is that they stall the GPU pipeline.
>
> # Memory Bandwidth
>
> ## THEORETICAL BANDWIDTH
>
> Theoretical bandwidth can be calculated using hardware specifications available in the product literature. For example, the NVIDIA Tesla M2050 GPU uses DDR (double data rate) RAM with a memory clock rate of 1,546 MHz and a 384-bit wide memory interface. Using these data items, the peak theoretical memory bandwidth of the NVIDIA Tesla M2050 is 148 GB/sec, as computed in the following.
>
> BW_Theoretical = 1546 * 10^6 * (384/8) * 2 / 10^9 = 148 GB/s
>
> In this calculation, we convert the memory clock rate to Hz, multiply it by the interface width (divided by 8, to convert bits to bytes) and multiply by 2 due to the double data rate. Finally, we divide by 109 to convert the result to GB/s.
>
> ## EFFECTIVE BANDWIDTH
>
> We calculate effective bandwidth by timing specific program activities and by knowing how our program accesses data. We use the following equation.
> 
> BW_Effective = (R_B + W_B) / (t * 10^9)
> 
> Here, BW_Effective is the effective bandwidth in units of GB/s, R_B is the number of bytes read per kernel, W_B is the number of bytes written per kernel, and t is the elapsed time given in seconds.
> 
> # Computational Throughput
> 
> A common measure of computational throughput is GFLOP/s, which stands for “Giga-FLoating-point OPerations per second”, where Giga is that prefix for 10^9.

----

# Dynamic Parallelism
* [Adaptive Parallel Computation with CUDA Dynamic Parallelism](https://devblogs.nvidia.com/introduction-cuda-dynamic-parallelism/)
* [CUDA Dynamic Parallelism API and Principles](https://devblogs.nvidia.com/cuda-dynamic-parallelism-api-principles/)

> A child grid inherits from the parent grid certain attributes and limits, such as the L1 cache / shared memory configuration and stack size. 

> Grids launched with dynamic parallelism are fully nested. This means that child grids always complete before the parent grids that launch them, even if there is no explicit synchronization

```cpp
void threadBlockDeviceSynchronize(void) {
  __syncthreads();
  if(threadIdx.x == 0) {
    cudaDeviceSynchronize();
  }
  __syncthreads();
}
```

> This means that if the parent writes to a location, and then launches a child grid, the child is guaranteed to see the value actually written by the parent. Similarly, if the child writes a memory location, and the parent performs synchronization, the parent is guaranteed to see the value written by the child. This also means that if several child grids are executed sequentially (for example in the same stream), then any writes performed by earlier child grids are seen by child grids started later, even if no synchronization has occurred between them.

> Note that the view of global memory is not consistent when the kernel launch construct is executed. 
_To avoid race conditions, memory which can be read by the child should not be written by the parent after kernel launch but before explicit synchronization._

> Passing Pointers to Child Grids

| Can be passed | Cannot be passed |
 ------------- | -------------
| * global memory (incl. `__device__` variables and malloc’ed memory) | * shared memory (`__shared__` variables) |
| * zero-copy host memory | * local memory (incl. stack variables) |
| * constant memory (inherited and not writeable) | |

> Recursion Depth and Device Limits
>
> * _nesting depth_, which is the deepest nesting level of recursive grid launches, with kernels launched from the host having depth 0;
> * _synchronization depth_, which is the deepest nesting level at which cudaDeviceSynchronize() is called.

* [A CUDA Dynamic Parallelism Case Study: PANDA](https://devblogs.nvidia.com/a-cuda-dynamic-parallelism-case-study-panda/)

# Warp

* [零基础入门SIMT Stack](https://zhuanlan.zhihu.com/p/593248814)
* [零基础入门Dynamic Warp Formation](https://zhuanlan.zhihu.com/p/595278239)

# Reduce Shared Memory Bank Conflict
* Randomized mapping: [Rau, “Pseudo-randomly interleaved memory,” ISCA 1991]()
* Hash functions: V.d.Braak+, “Configurable XOR Hash Functions for Banked Scratchpad Memories in GPUs,” IEEE TC, 2016


# C++11
* https://devblogs.nvidia.com/parallelforall/tag/c11/
* https://github.com/klmr/cpp11-range/



# warp #
* http://stackoverflow.com/questions/10460742/how-do-cuda-blocks-warps-threads-map-onto-cuda-cores

# memory #
## bank conflict ##
* http://stackoverflow.com/questions/3843032/why-arent-there-bank-conflicts-in-global-memory-for-cuda-opencl
* http://stackoverflow.com/questions/3841877/what-is-a-bank-conflict-doing-cuda-opencl-programming
* [CUDA SHARED MEMORY](http://www.cnblogs.com/1024incn/p/4605502.html)
* [GPU 共享内存bank冲突(shared memory bank conflicts)](https://www.findhao.net/easycoding/1784)

# sgemm ##
* [[!] NervanaSystems wiki](https://github.com/NervanaSystems/maxas/wiki/SGEMM)
* https://github.com/xldrx/maxas.wiki.fixed/blob/master/SGEMM.md


* [GPU编程之进击的优化系列二--GPU矩阵乘法优化技术](https://yq.aliyun.com/articles/512495?spm=a2c4e.11153959.0.0.6f526086Bo5BLr)


# Examples
## Gaussian Blur
* [高斯滤波/高斯平滑/高斯模糊的实现及其快速算法(Gaussian Filter, Gaussian Smooth, Gaussian Blur, Fast implementation)](http://blog.csdn.net/mulinb/article/details/7328279)
* [GPU Recursive Filtering](https://github.com/andmax/gpufilter)

# error-checking #
* http://stackoverflow.com/questions/14038589/what-is-the-canonical-way-to-check-for-errors-using-the-cuda-runtime-api
* http://cuda.it168.com/a2011/1221/1292/000001292129.shtml

# matrix multiplication #
* http://www.es.ele.tue.nl/~mwijtvliet/5KK73/?page=mmcuda
* http://stackoverflow.com/questions/9244747/cuda-matrix-multiplication-write-to-wrong-memory-location
* http://stackoverflow.com/questions/9250897/dynamic-matrix-multiplication-with-cuda

# Mega Kernel

* https://github.com/mirage-project/mirage

---

* [CMU 15-779 Lecture 7: Advanced CUDA Programming: Mega-Kernel](https://www.cs.cmu.edu/~zhihaoj2/15-779/slides/07-mega-kernel.pdf)

## Limitations of Existing Kernel-Per-Operator Approach

* No Inter-Layer Pipelining: Kernel barriers prevent interlayer pipelining
* No Overlapping: Coarse-grained dependency prevents comp. & comm. overlap
* Limited Dynamism: Rely on CUDA graphs to reduce kernel launch overhead

## Advantages of Mega-Kernel

* Inter-Layer Pipelining: All layers are fused in the same mega-kernel
* Overlapping Comp/Comm: Fine-grained dependency + operator reordering
* Dynamic Workloads: No need for CUDA graphs + load balancing

<img width="924" height="504" alt="WXWorkCapture_17682883681937" src="https://github.com/user-attachments/assets/11b2639b-3152-4767-9a41-cdc8c5e21e19" />

---

* [Compiling LLMs into a MegaKernel: A Path to Low-Latency Inference](https://zhihaojia.medium.com/compiling-llms-into-a-megakernel-a-path-to-low-latency-inference-cf7840913c17)

---

* [Tutorial: Superoptimizing RMSNorm and Linear](https://mirage-project.readthedocs.io/en/latest/tutorials/rms-norm-linear.html)

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/e95e4934-9e4c-42be-993d-b9fffe5637bc" />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/476cd84b-af6c-4017-a990-6243ef5a546c" />


---

* [Look Ma, No Bubbles! Designing a Low-Latency Megakernel for Llama-1B](https://hazyresearch.stanford.edu/blog/2025-05-27-no-bubbles)

---

* [Megakernel 学习：把 LLM 推理塞进一个 Kernel](https://mp.weixin.qq.com/s/aCw-zislLjG7Yl6OgNNY8Q)



---

# CUDA and OpenGL #
* http://blog.csdn.net/ruby97/article/details/8851403
* http://stackoverflow.com/questions/6481123/cuda-and-opengl-interop
* http://www.nvidia.com/content/gtc/documents/1055_gtc09.pdf
* http://www.seas.upenn.edu/~cis565/LECTURES/Lecture3.pdf

* https://www.olcf.ornl.gov/wp-content/uploads/2013/02/GPU_Opt_Fund-CW1.pdf

# Fermi Architecture #
* https://cinwell.wordpress.com/2013/09/06/overview-of-gpu-architecture-fermi-based/

# cuDNN
* [Optimizing Recurrent Neural Networks in cuDNN 5](https://devblogs.nvidia.com/parallelforall/optimizing-recurrent-neural-networks-cudnn-5/)
* [How to know which cuDNN version one should use?](https://stackoverflow.com/questions/33760192/how-to-know-which-cudnn-version-one-should-use)

# restrict
* [CUDA Pro Tip: Optimize for Pointer Aliasing](https://devblogs.nvidia.com/parallelforall/cuda-pro-tip-optimize-pointer-aliasing/)