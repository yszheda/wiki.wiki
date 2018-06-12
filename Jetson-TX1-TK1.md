* https://developer.nvidia.com/embedded/develop/hardware
* https://developer.nvidia.com/embedded/linux-tegra-archive

-----

* https://elinux.org/Jetson_TX1
* https://elinux.org/Jetson/Installing_CUDA

-----

* http://www.jetsonhacks.com/

-----

* [Jetson Download Center](https://developer.nvidia.com/embedded/downloads#?tx=$product,jetson_tx1$hardware,design,reference,physical,interface,thermal,testing,schematics)

-----

* https://github.com/dusty-nv/jetson-inference

-----

* [NVIDIA Jetson TK1学习与开发（七）：图文详解OpenCV在Jetson TK1上的安装和使用](https://blog.csdn.net/frd2009041510/article/details/42930113)
* [TX1刷机教程（安装caffe、cuda/cudnn)](https://blog.csdn.net/xiao__run/article/details/78776834)
* [Jetson TX1 开发教程（1）--配置与刷机](https://blog.csdn.net/jesse_mx/article/details/53315886)
* [Jetson TX1/TX2配置教程--拷贝离线安装包](https://blog.csdn.net/StefanSalvatore/article/details/78551109)
* [史上最全Jetson TX1使用介绍（干货 福利，不买慎入）](http://www.360doc.com/content/16/0816/12/35684338_583587763.shtml)
* [Jetson TX1/TX2配置教程](http://huchaowei.com/2017/04/19/TX1/)


# Architecture
* http://www.nvidia.in/object/tegra-whitepapers-in.html


# CUDA
* [CUDA Development for Jetson with NVIDIA Nsight Eclipse Edition](https://devblogs.nvidia.com/cuda-jetson-nvidia-nsight-eclipse-edition/)


# Caffe
* https://github.com/RALSpaceASG/jetson-tx2-caffe


# version
* [How do I know what version of L4T my Jetson TK1 is running?](https://devtalk.nvidia.com/default/topic/860092/how-do-i-know-what-version-of-l4t-my-jetson-tk1-is-running-/)
```
cat /etc/nv_tegra_release
```

# Performance
## TX1
* https://elinux.org/Jetson/TX1_Controlling_Performance

```
sudo su
echo userspace > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
echo userspace > /sys/devices/system/cpu/cpu1/cpufreq/scaling_governor
echo userspace > /sys/devices/system/cpu/cpu2/cpufreq/scaling_governor
echo userspace > /sys/devices/system/cpu/cpu3/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq > /sys/devices/system/cpu/cpu0/cpufreq/scaling_min_freq
cat /sys/devices/system/cpu/cpu1/cpufreq/scaling_max_freq > /sys/devices/system/cpu/cpu1/cpufreq/scaling_min_freq
cat /sys/devices/system/cpu/cpu2/cpufreq/scaling_max_freq > /sys/devices/system/cpu/cpu2/cpufreq/scaling_min_freq
cat /sys/devices/system/cpu/cpu3/cpufreq/scaling_max_freq > /sys/devices/system/cpu/cpu3/cpufreq/scaling_min_freq
echo 0 > /sys/devices/system/cpu/cpuquiet/tegra_cpuquiet/enable
for file in /sys/devices/system/cpu/cpu*/online; do
 if [ `cat $file` -eq 0 ]; then
 echo 1 > $file
 fi
done
echo runnable > /sys/devices/system/cpu/cpuquiet/current_governor
cat /sys/kernel/debug/clock/gpu_dvfs_t
cat /sys/kernel/debug/clock/dvfs_table
cat /sys/kernel/debug/clock/gbus/max >
/sys/kernel/debug/clock/override.gbus/rate
echo 1 > /sys/kernel/debug/clock/override.gbus/state
```


* [NVIDIA Jetson TK1 CUDA performance](https://www.pugetsystems.com/labs/hpc/NVIDIA-Jetson-TK1-CUDA-performance-569/)

## TK1
* https://elinux.org/Jetson/Performance
```
# Maximizing CPU performance
echo 0 > /sys/devices/system/cpu/cpuquiet/tegra_cpuquiet/enable
echo 1 > /sys/devices/system/cpu/cpu0/online
echo 1 > /sys/devices/system/cpu/cpu1/online
echo 1 > /sys/devices/system/cpu/cpu2/online
echo 1 > /sys/devices/system/cpu/cpu3/online
echo performance > /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# Controlling GPU performance
echo 852000000 > /sys/kernel/debug/clock/override.gbus/rate
echo 1 > /sys/kernel/debug/clock/override.gbus/state
```


# Development
## zero-copy memory
* [Zero Copy on Tegra K1](http://arrayfire.com/zero-copy-on-tegra-k1/)
* [NVIDIA TX-1 的零拷贝(Zero Copy)和分页锁定内存(Pinned Memory)](http://s1nh.org/post/tx-1-zero-copy/)
* [NVIDIA Tegra TK/X系列板子的零拷贝(zero copy)问题](https://zhuanlan.zhihu.com/p/28656176)

* [Jetson TK1: Mobile Embedded Supercomputer Takes CUDA Everywhere](https://devblogs.nvidia.com/jetson-tk1-mobile-embedded-supercomputer-cuda-everywhere/)

> Jetson TK1 supports the complete CUDA Toolkit version 6.0. Tegra K1 supports Unified Memory, however in contrast to current desktop / server GPUs, the memory on Tegra is **physically unified**. However, there are separate GPU and CPU caches. This just means that you need to use the `cudaMallocManaged` API to allocate memory on Tegra K1, just like you do on Tesla and GeForce; you have the same programming model across all GPUs.


* [OpenCV Performance TK1](https://devtalk.nvidia.com/default/topic/810053/jetson-tk1/opencv-performance-tk1/post/4479121/#4479121)
* [Jetson TK1 latency too high](https://devtalk.nvidia.com/default/topic/781450/jetson-tk1-latency-too-high/)
* [Zero-Copy and Managed memory on Jetson](https://devtalk.nvidia.com/default/topic/932957/zero-copy-and-managedmemory-%20on-jetson/)

* [Zero-Copy and Managed memory on Jetson](https://devtalk.nvidia.com/default/topic/932957/zero-copy-and-managedmemory-%20on-jetson/)
> On Tegra, GPU and CPU allocate memory from the same hardware.
> The main difference is in sync and cache handling.
>
>
> Sync:
> * Unified: auto-sync via GPU driver
> * Zero-copy: pinned memory, but may have slow access on some location.
>
>
> Cache:
> * Unified: YES
> * Zero-copy: NO
>
>
> We recommend Jetson user to use unified memory, and more information can be found here:
> http://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#um-introduction

* [Regarding Usage of Zero Copy on TX1 to improve performance](https://devtalk.nvidia.com/default/topic/922626/jetson-tx1/regarding-usage-of-zero-copy-on-tx1-to-improve-performance/)

> Regarding the article http://arrayfire.com/zero-copy-on-tegra-k1/ from 2014 stating that zero-copy is faster than cudaMalloc, this article is mis-leading and generalizes the zero-copy case. This is not really accurate.
>
> Zero copy is only faster in some cases where the access pattern does not benefit from caches.
>
> Zero-Copy memory on Tegra is CPU and GPU uncached. So every access by the CUDA kernel goes to DRAM. So if the kernel repeatedly accesses the same memory location from then it is likely that the cudaMalloc memory is faster.


* [Zero Copy vs Managed Memory in Tegra K/X](https://groups.google.com/forum/#!topic/arrayfire-users/2Cm0VrmG7wc)


* [CUDA Zero Copy On TX1](https://devtalk.nvidia.com/default/topic/998962/jetson-tx1/cuda-zero-copy-on-tx1/1)

> `cudaHostRegister()` is not supported on ARM platforms.
> This is because the caching attribute of an existing allocation can't be changed on the fly.
>
> If required, please use `cudaHostAlloc()` with the flag `cudaHostAllocMapped` to allocate device-mapped host-accessible memory.


## Unified Memory
> From https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#um-requirements
>
> K.1.1. System Requirements
> Unified Memory has two basic requirements:
> * a GPU with SM architecture 3.0 or higher (Kepler class or newer)
> * a 64-bit host application and non-embedded operating system (Linux, Windows, macOS)


* [Data transfer between CPU and GPU on Jetson TK1?](https://devtalk.nvidia.com/default/topic/898086/?comment=4733920)
* [GPU Direct RDMA for Jetson TK1](https://devtalk.nvidia.com/default/topic/912470/?comment=4802579)
* [Jetson Tegra TX1 Shared Memory](https://stackoverflow.com/questions/38108031/jetson-tegra-tx1-shared-memory)


# OpenCV
* [Jetson/Computer Vision Performance](https://elinux.org/Jetson/Computer_Vision_Performance#Hardware_Acceleration_of_OpenCV)



# Trouble shooting
## CUDA driver version is insufficient for CUDA runtime version
* [TX1 CUDA insufficient driver version](https://devtalk.nvidia.com/default/topic/981653/cuda-insufficient-driver-version/)
* [CUDA driver version is insufficient for CUDA runtime version](https://stackoverflow.com/questions/3253257/cuda-driver-version-is-insufficient-for-cuda-runtime-version)
## monitor
```
sudo ~/tegrastats
sudo ~/jetson_clocks.sh --show
```

* [nvidia-smi command not found... I'm obviously missing something](https://devtalk.nvidia.com/default/topic/1023581/jetson-tx1/nvidia-smi-command-not-found-i-m-obviously-missing-something/)
* [GPU usage monitoring on TX1](https://devtalk.nvidia.com/default/topic/928386/gpu-usage-monitoring-on-tx1/)
* [Tx2 with jetpack 3.1 , GPU utilization issue for video encoding MSENC/NVENC](https://devtalk.nvidia.com/default/topic/1024771/tx2-with-jetpack-3-1-gpu-utilization-issue-for-video-encoding-msenc-nvenc/)

* [Tegra Stats Utility](https://docs.nvidia.com/drive/archive/4.1.8.0L/nvvib_docs/index.html#page/NVIDIA%20Vibrante%20Linux%20DPX%20Development%20Guide/Utilities/AppendixTegraStats.html)

* https://elinux.org/Jetson/TX1_Controlling_Performance

## status == CUDNN_STATUS_SUCCESS (4 vs. 0)  CUDNN_STATUS_INTERNAL_ERROR
需用root执行

## TK1n安装libopencv4tegra
```
Depends: libavcodec54 (>= 6:9.1-1) but it is not installable or
libavcodec-extra-54 (>= 6:9.16) but it is not installable
Depends: libavformat54 (>= 6:9.1-1) but it is not installable
Depends: libavutil52 (>= 6:9.1-1) but it is not installable
Depends: libswscale2 (>= 6:9.1-1) but it is not installable
E: Unable to correct problems, you have held broken packages.
```

* [unmet dependency of libopencv4tegra](https://devtalk.nvidia.com/default/topic/791387/embedded-systems/unmet-dependency-of-libopencv4tegra/)
```
sudo apt-add-repository universe
```

* [Incorrect configuration in OpenCV4Tegra debian packages and solution](https://devtalk.nvidia.com/default/topic/835118/embedded-systems/incorrect-configuration-in-opencv4tegra-debian-packages-and-solution/)