# `cuda-memcheck`
## cannot find mem leaks
https://docs.nvidia.com/cuda/cuda-memcheck/index.html#leak-checking

> For an accurate leak checking summary to be generated, the application's CUDA context must be destroyed at the end. This can be done explicitly by calling `cuCtxDestroy()` in applications using the CUDA driver API, or by calling `cudaDeviceReset()` in applications programmed against the CUDA run time API.
>
> The `--leak-check full` option must be specified to enable leak checking.

* [How to use cuda memcheck](http://jasonjuang.blogspot.com/2014/10/how-to-use-cuda-memcheck.html)

* [What is the role of cudaDeviceReset() in Cuda](https://stackoverflow.com/questions/36012289/what-is-the-role-of-cudadevicereset-in-cuda)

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

## Unspecified launch failure

* [错误：Unspecified launch failure](http://bbs.gpuworld.cn/thread-10739-1-1.html)
* [cudaMemcpyAsync()从device向host拷贝数据的时候报错](http://bbs.gpuworld.cn/forum.php?mod=viewthread&tid=9584&fromuid=1)
* http://docs.nvidia.com/gameworks/content/developertools/desktop/timeout_detection_recovery.htm
* https://stackoverflow.com/questions/13177214/disabling-tdr-for-cuda-in-windows-8

# `nvprof`
```
nvprof --events all --metrics all <your application>
```

* [CUDA Pro Tip: nvprof is Your Handy Universal GPU Profiler](https://devblogs.nvidia.com/parallelforall/cuda-pro-tip-nvprof-your-handy-universal-gpu-profiler/)

# `nvcc`

-----

* https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html


![cuda-compilation-from-cu-to-executable](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/graphics/cuda-compilation-from-cu-to-executable.png)


> `--default-stream {legacy|null|per-thread} (-default-stream)`

## 4.2.7. Options for Steering GPU Code Generation

> `--gpu-architecture arch (-arch)`
> Specify the name of the class of NVIDIA virtual GPU architecture for which the CUDA input files must be compiled.

> `--gpu-code code,... (-code)`
> Specify the name of the NVIDIA GPU to assemble and optimize PTX for.
> During runtime, such embedded PTX code is dynamically compiled by the CUDA runtime system if no binary load image is found for the current GPU.

## 5. GPU Compilation

> The virtual architecture should always be chosen as low as possible, thereby maximizing the actual GPUs to run on. The real architecture should be chosen as high as possible (assuming that this always generates better code), but this is only possible with knowledge of the actual GPUs on which the application is expected to run. 

![](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/graphics/virtual-architectures.png)

### 5.6.1. Just-in-Time Compilation

![](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/graphics/just-in-time-compilation.png)

> The disadvantage of just in time compilation is increased application startup delay, but this can be alleviated by letting the CUDA driver use a compilation cache which is persistent over multiple runs of the applications.


### GPU Feature List

<table cellpadding="4" cellspacing="0" summary="" class="table" frame="border" border="1" rules="all">
<tbody class="tbody">
<tr class="row">
<td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">sm_30</samp> and <samp class="ph codeph">sm_32</samp></td>
<td class="entry" valign="top" width="75%" rowspan="1" colspan="1">
<p class="p">Basic features</p>
<p class="p">+ Kepler support</p>
<p class="p">+ Unified memory programming</p>
</td>
</tr>
<tr class="row">
<td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">sm_35</samp></td>
<td class="entry" valign="top" width="75%" rowspan="1" colspan="1">+ Dynamic parallelism support</td>
</tr>
<tr class="row">
<td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">sm_50</samp>, <samp class="ph codeph">sm_52</samp>, and
<samp class="ph codeph">sm_53</samp></td>
<td class="entry" valign="top" width="75%" rowspan="1" colspan="1">+ Maxwell support</td>
</tr>
<tr class="row">
<td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">sm_60</samp>, <samp class="ph codeph">sm_61</samp>, and
<samp class="ph codeph">sm_62</samp></td>
<td class="entry" valign="top" width="75%" rowspan="1" colspan="1">+ Pascal support</td>
</tr>
<tr class="row">
<td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">sm_70</samp> and <samp class="ph codeph">sm_72</samp></td>
<td class="entry" valign="top" width="75%" rowspan="1" colspan="1">+ Volta support</td>
</tr>
<tr class="row">
<td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">sm_75</samp></td>
<td class="entry" valign="top" width="75%" rowspan="1" colspan="1">+ Turing support</td>
</tr>
</tbody>
</table>

### Virtual Architecture Feature List

<table cellpadding="4" cellspacing="0" summary="" class="table" frame="border" border="1" rules="all">
<tbody class="tbody">
<tr class="row">
<td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">compute_30</samp> and <samp class="ph codeph">compute_32</samp></td>
<td class="entry" valign="top" width="75%" rowspan="1" colspan="1">
<p class="p">Basic features</p>
<p class="p">+ Kepler support</p>
<p class="p">+ Unified memory programming</p>
</td>
</tr>
<tr class="row">
<td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">compute_35</samp></td>
<td class="entry" valign="top" width="75%" rowspan="1" colspan="1">+ Dynamic parallelism support</td>
</tr>
<tr class="row">
<td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">compute_50</samp>,
  <samp class="ph codeph">compute_52</samp>, and
  <samp class="ph codeph">compute_53</samp></td>
  <td class="entry" valign="top" width="75%" rowspan="1" colspan="1">+ Maxwell support</td>
  </tr>
  <tr class="row">
  <td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">compute_60</samp>,
  <samp class="ph codeph">compute_61</samp>, and
  <samp class="ph codeph">compute_62</samp></td>
  <td class="entry" valign="top" width="75%" rowspan="1" colspan="1">+ Pascal support</td>
  </tr>
  <tr class="row">
  <td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">compute_70</samp> and <samp class="ph codeph">compute_72</samp></td>
  <td class="entry" valign="top" width="75%" rowspan="1" colspan="1">+ Volta support</td>
  </tr>
  <tr class="row">
  <td class="entry" valign="top" width="25%" rowspan="1" colspan="1"><samp class="ph codeph">compute_75</samp></td>
  <td class="entry" valign="top" width="75%" rowspan="1" colspan="1">+ Turing support</td>
  </tr>
 </tbody>
</table>

## 6. Using Separate Compilation in CUDA

![](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/graphics/nvcc-options-for-separate-compilation.png)

> Note that only static libraries are supported by the device linker.

## Printing Code Generation Statistics

`--resource-usage`


-----


* [NVCC compilation options for generating the best code (using JIT)](https://stackoverflow.com/questions/23949928/nvcc-compilation-options-for-generating-the-best-code-using-jit)

## Compute Capacibility
* [Does 'code=sm_X' embed only binary (cubin) code, or also PTX code, or both?](https://stackoverflow.com/questions/26232500/does-code-sm-x-embed-only-binary-cubin-code-or-also-ptx-code-or-both/26238964#26238964)
* [CUDA: How to use -arch and -code and SM vs COMPUTE](https://stackoverflow.com/questions/35656294/cuda-how-to-use-arch-and-code-and-sm-vs-compute)
* [What is the purpose of using multiple “arch” flags in Nvidia's NVCC compiler?](https://stackoverflow.com/questions/17599189/what-is-the-purpose-of-using-multiple-arch-flags-in-nvidias-nvcc-compiler)

### The 'compute_20', 'sm_20', and 'sm_21' architectures are deprecated, and may be removed in a future release
* https://devtalk.nvidia.com/default/topic/995286/nvcc-compiler-warning-compute_20-/?offset=6
* https://stackoverflow.com/questions/42382987/nvcc-warning-in-cuda-8-0

## `-use-fast-math`
* [Does -use-fast-math option translate SP multiplications to intrinsics?](https://stackoverflow.com/questions/11507440/does-use-fast-math-option-translate-sp-multiplications-to-intrinsics)

## `--default-stream per-thread`
* http://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#options-for-steering-cuda-compilation
* https://github.com/BVLC/caffe/pull/2077
* [Concurrency about default stream](https://devtalk.nvidia.com/default/topic/820443/concurrency-about-default-stream/)
* [How to enable CUDA 7.0+ per-thread default stream in Visual Studio 2013?](https://stackoverflow.com/questions/34259948/how-to-enable-cuda-7-0-per-thread-default-stream-in-visual-studio-2013)
### `cudaStreamPerThread`
* [CUDA stream per-thread and library behaviour](https://stackoverflow.com/questions/46244238/cuda-stream-per-thread-and-library-behaviour)
* [3. Stream synchronization behavior](http://docs.nvidia.com/cuda/cuda-driver-api/stream-sync-behavior.html)
* [CUDA per-thread and cudnn behaviour](https://devtalk.nvidia.com/default/topic/1023965/cuda-per-thread-and-cudnn-behaviour/)

## relocation R_X86_64_32 against `.bss' can not be used when making a shared object; recompile with -fPIC
* https://github.com/nrc-cnrc/EGSnrc/issues/129

* https://github.com/colmap/colmap/issues/186
```
# In CMakeLists.txt:
list(APPEND CUDA_NVCC_FLAGS "--compiler-options -fPIC")
```

* [“relocation R_X86_64_32S against ” linking Error](https://stackoverflow.com/questions/19768267/relocation-r-x86-64-32s-against-linking-error)

## maxrregcount
* [慎用 maxrregcount](https://www.cnblogs.com/xingzifei/p/7482454.html)
* [Limiting register usage in CUDA: __launch_bounds__ vs maxrregcount](https://stackoverflow.com/questions/44704506/limiting-register-usage-in-cuda-launch-bounds-vs-maxrregcount)

## `-Xcompiler`
* [nvcc test.cu -std=c++11 -Xcompiler "-std=c++14"](https://devtalk.nvidia.com/default/topic/985604/cuda-programming-and-performance/nvcc-test-cu-std-c-11-xcompiler-quot-std-c-14-quot-/)


# `cuobjdump` `nvdisasm` `nvprune`
* https://docs.nvidia.com/cuda/cuda-binary-utilities/index.html

# `nvidia-xconfig`
* [X server on NVIDIA card with no screen](https://superuser.com/questions/1278256/x-server-on-nvidia-card-with-no-screen)


# `NSight`
* https://stackoverflow.com/questions/16272368/cuda-perfomance-profiling-with-nvidia-nsight-in-vs2010-nvreport-report-file
* [NVIDIA® Nsight™ Development Platform, Visual Studio Edition 4.7 User Guide: Memory Transactions](http://docs.nvidia.com/gameworks/content/developertools/desktop/analysis/report/cudaexperiments/sourcelevel/memorytransactions.htm)
* [Use the Memory Checker](http://docs.nvidia.com/gameworks/content/developertools/desktop/nsight/use_memory_checker.htm)
## Application received signal 139
* Uncheck "Enable concurrent kernel profiling". [NSight Profiler Signal 139](https://stackoverflow.com/questions/14363314/nsight-profiler-signal-139)
## org.eclipse.swt.SWTException.: Failed to execute runnable (java.long.OutOfMemoryError: Java heap space)
* [Out of memory during profiling](https://devtalk.nvidia.com/default/topic/523764/nsight-eclipse-edition/out-of-memory-during-profiling/)
* [JVM内存的设置（解决eclipse下out of memory问题）](http://blog.csdn.net/SJF0115/article/details/8889201)


# `nvidia-smi`
* [Where can I find nvidia-smi.exe utility](https://devtalk.nvidia.com/default/topic/488454/where-can-i-find-nvidia-smi-exe-utility/)
* [Useful nvidia-smi Queries](http://nvidia.custhelp.com/app/answers/detail/a_id/3751/~/useful-nvidia-smi-queries)

* [nvidia-smi: Control Your GPUs](https://www.microway.com/hpc-tech-tips/nvidia-smi_control-your-gpus/)

* [Using multi-threaded programs with multiple GPUs in EXCLUSIVE_PROCESS compute mode](https://devtalk.nvidia.com/default/topic/764384/using-multi-threaded-programs-with-multiple-gpus-in-exclusive_process-compute-mode/)
* [How to prevent two CUDA programs from interfering](https://stackoverflow.com/questions/13900078/how-to-prevent-two-cuda-programs-from-interfering)
* [https://stackoverflow.com/questions/31731535/switch-cuda-compute-mode-to-default-mode](https://stackoverflow.com/questions/31731535/switch-cuda-compute-mode-to-default-mode)

```
nvidia-smi  --query | grep 'Compute Mode'
sudo nvidia-smi -c $i
# i=0 Default
# i=1 Exclusive_Thread
# i=2 Prohibited 
# i=3 Exclusive_Process
```

* [How can I flush GPU memory using CUDA (physical reset is unavailable)](https://stackoverflow.com/questions/15197286/how-can-i-flush-gpu-memory-using-cuda-physical-reset-is-unavailable)
```
sudo fuser -v /dev/nvidia*
```

* [Reset driver without rebooting on linux](https://devtalk.nvidia.com/default/topic/902781/reset-driver-without-rebooting-on-linux/?offset=1)
* [11 GB of GPU RAM used, and no process listed by nvidia-smi](https://devtalk.nvidia.com/default/topic/958159/11-gb-of-gpu-ram-used-and-no-process-listed-by-nvidia-smi/)

* [nvidia-smi "Type" field meaning](https://devtalk.nvidia.com/default/topic/897562/linux/nvidia-smi-quot-type-quot-field-meaning/)

# NVML
* [Increase Performance with GPU Boost and K80 Autoboost](https://devblogs.nvidia.com/increase-performance-gpu-boost-k80-autoboost/)
* [CUDA Pro Tip: Increase Application Performance with NVIDIA GPU Boost](https://devblogs.nvidia.com/cuda-pro-tip-increase-application-performance-nvidia-gpu-boost/)
* [GPU Boost on NVIDIA’s Tesla K40 GPUs](http://acceleware.com/blog/gpu-boost-nvidias-tesla-k40-gpus)

# monitor
* [GPU usage monitoring (CUDA)](https://unix.stackexchange.com/questions/38560/gpu-usage-monitoring-cuda)