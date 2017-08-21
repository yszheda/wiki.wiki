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
* [NVIDIA® Nsight™ Development Platform, Visual Studio Edition 4.7 User Guide: Memory Transactions](http://docs.nvidia.com/gameworks/content/developertools/desktop/analysis/report/cudaexperiments/sourcelevel/memorytransactions.htm)

# `nvidia-smi`
* [Where can I find nvidia-smi.exe utility](https://devtalk.nvidia.com/default/topic/488454/where-can-i-find-nvidia-smi-exe-utility/)
