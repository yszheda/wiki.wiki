# Installation
* http://caffe.berkeleyvision.org/installation.html
* [Caffe + Ubuntu 14.04 64bit + CUDA 6.5 配置说明](http://www.cnblogs.com/platero/p/3993877.html)
* [Ubuntu 16.04 安装配置Caffe 图文详解](http://www.linuxidc.com/Linux/2016-12/138870.htm)

# Extract weight
* [Extract weights of network in caffe](https://stackoverflow.com/questions/39169012/extract-weights-of-network-in-caffe)
* https://pastebin.com/nAGEV9EK
* [Extracting weights from .caffemodel without caffe installed in Python](https://stackoverflow.com/questions/37572948/extracting-weights-from-caffemodel-without-caffe-installed-in-python)

# pycaffe
* [pyCaffe Tools, Examples and Resources](http://davidstutz.de/pycaffe-tools-examples-and-resources/)
* [caffe学习入门：pycaffe的使用](http://blog.csdn.net/liyaohhh/article/details/50932430)
* [caffe学习笔记2：使用pycaffe提取CNN特征](http://blog.csdn.net/happyer88/article/details/51723625)

# mini caffe
## MemPool
* [[Proposal] Strategy to reduce memory usage #29](https://github.com/luoyetx/mini-caffe/issues/29)
## Performance
* [Why the speed in minicaffe is much worse than caffe with same prototxt #48](https://github.com/luoyetx/mini-caffe/issues/48)

# multi-gpu
* https://github.com/BVLC/caffe/blob/master/docs/multigpu.md

# multi-thread
* https://github.com/BVLC/caffe/issues/4595
* https://github.com/luoyetx/mini-caffe/issues/54

# multi CUDA Stream
* [Use CUDA 7's per-thread default stream, with automatic syncing #2077](https://github.com/BVLC/caffe/pull/2077)
* [Synchronous SGD via layer-wise parallelism #2219](https://github.com/BVLC/caffe/pull/2219)

# log
`GLOG_minloglevel`

* [Setting GLOG_minloglevel=1 to prevent output in shell from Caffe](https://stackoverflow.com/questions/29788075/setting-glog-minloglevel-1-to-prevent-output-in-shell-from-caffe)
* [Monitor training/validation process in Caffe](https://stackoverflow.com/questions/31978186/monitor-training-validation-process-in-caffe)
* [【神经网络与深度学习】【C/C++】C++日志操作开源函数库之Google-glog](http://www.voidcn.com/article/p-smjmvdnn-bgn.html)
* [Google glog rolling files](https://stackoverflow.com/questions/16439857/google-glog-rolling-files)
* [How To Use Google Logging Library (glog)](https://hpc.nih.gov/development/glog.html)


# google protobuf
* https://github.com/google/protobuf
* https://developers.google.com/protocol-buffers/docs/reference/cpp/google.protobuf.io.coded_stream
* https://developers.google.com/protocol-buffers/docs/reference/cpp/google.protobuf.io.zero_copy_stream

* [Serialiazing your data with Protobuf](https://blog.conan.io/2019/03/06/Serializing-your-data-with-Protobuf.html)
* [ZMQ with Google Protocol Buffers Serialization](https://biicode-docs.readthedocs.io/c++/examples/zmq_protobuf.html)

## from google import protobuf ImportError: No module named google
* https://github.com/googlesamples/assistant-sdk-python/issues/8
* https://github.com/tensorflow/tensorflow/issues/6341



# Trouble-shooting
## [Build] undefined reference to `cv::imread`...

```
make clean
ldconfig
make
```

* https://stackoverflow.com/questions/7816607/opencv-2-3-compiling-issue-undefined-refence-ubuntu-11-10
* https://github.com/BVLC/caffe/issues/3700
* http://answers.opencv.org/question/5498/undefined-reference-to-cvimreadstdstring-const-int/

## [Build] make: protoc: Command not found
* [how to address “make: protoc: Command not found”](https://stackoverflow.com/questions/32148440/how-to-address-make-protoc-command-not-found)

## [Build] can't find hdf5.h

`Makefile.config`:
```
INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include /usr/include/hdf5/serial/
```

`Makefile:`
```
--- LIBRARIES += glog gflags protobuf boost_system boost_filesystem m hdf5_hl hdf5
+++ LIBRARIES += glog gflags protobuf boost_system boost_filesystem m hdf5_serial_hl hdf5_serial
```

* [can't find hdf5.h when build caffe](https://github.com/NVIDIA/DIGITS/issues/156)
* [Optimize build process on debian jessie](https://github.com/BVLC/caffe/issues/2347)

## [Build] This program requires version 3.4.0 of the Protocol Buffer runtime library, but the installed version is 2.5.0. Please update your library.

源码编译[protobuf](https://github.com/google/protobuf)
* https://stackoverflow.com/questions/31307181/installation-issue-with-protobuf-and-caffe
* [This program requires version 3.3.0 of the Protocol Buffer runtime library](https://github.com/BVLC/caffe/issues/5711)
* [Protobuf 3.0.0 beta4 support](https://github.com/BVLC/caffe/issues/4512)

## [Build] Python
* [Strange Issue using Python #782](https://github.com/BVLC/caffe/issues/782)
### ImportError: No module named skimage.io
* [make pycaffe error #50](https://github.com/BVLC/caffe/issues/50)
* [ImportError: No module named skimage.io #5716](https://github.com/BVLC/caffe/issues/5716)
* [ImportError: No module named skimage.io #13](https://github.com/yahoo/open_nsfw/issues/13)

## libdc1394 error: Failed to initialize libdc1394
```
sudo ln /dev/null /dev/raw1394
```

* [ctypes error: libdc1394 error: Failed to initialize libdc1394](https://stackoverflow.com/questions/12689304/ctypes-error-libdc1394-error-failed-to-initialize-libdc1394)
* [OpenCV: libdc1394 error: Failed to initialize libdc1394](https://stackoverflow.com/questions/29274638/opencv-libdc1394-error-failed-to-initialize-libdc1394)

## cannot find -lopenblas
* [“/usr/bin/ld: cannot find -lopenblas” error in Caffe compilation](https://stackoverflow.com/questions/32353509/usr-bin-ld-cannot-find-lopenblas-error-in-caffe-compilation)

## `Check failed: status == CUDNN_STATUS_SUCCESS (8 vs. 0) CUDNN_STATUS_EXECUTION_FAILED`
* https://github.com/BVLC/caffe/issues/2197

## `Program hit cudaErrorCudartUnloading (error 29) due to "driver shutting down" on CUDA API call to cudaFree.`
* https://github.com/BVLC/caffe/issues/6281


## CUDA: invalid device ordinal
* [CUDA: invalid device ordinal](https://stackoverflow.com/questions/22175825/cuda-invalid-device-ordinal)

## gpu-0
* [I set device id not 0, but caffe always use gpu0 #6042](https://github.com/BVLC/caffe/issues/6042)
* [CUDA Pro Tip: Control GPU Visibility with CUDA_VISIBLE_DEVICES](https://devblogs.nvidia.com/cuda-pro-tip-control-gpu-visibility-cuda_visible_devices/)
* [would the instance of caffe running on gpu 1 with pythonlayer always take some memory of gpu 0? #5983](https://github.com/BVLC/caffe/issues/5983)
* [GPU 0 is also used when running on other GPUs (#440 reocurred?) #2186](https://github.com/BVLC/caffe/issues/2186)
* [GPU Memory Usage for Multiple GPUS #1399](https://github.com/BVLC/caffe/issues/1399)

## classification.o: undefined reference to symbol '_ZN2cv6imreadERKNS_6StringEi'
* USE OpenCV 3

## static library
* [linux下用cmake对caffe静态编译时-static-libstdc++参数无效的问题](https://cloud.tencent.com/developer/article/1011595)

## `Check failed: registry.count(type) == 1 (0 vs. 1) Unknown layer type: Input (known types: )`


* [Can't build as a library #2799](https://github.com/BVLC/caffe/issues/2799)

```
-Wl,--whole-archive libcaffe.a -Wl,--no-whole-archive
```

* [C++ global variable not initialized when linked through static libraries, but OK when compiled with source](https://stackoverflow.com/questions/9459980/c-global-variable-not-initialized-when-linked-through-static-libraries-but-ok)
* [How to solve Unknown layer type in Caffe IOS.?](https://stackoverflow.com/questions/31218110/how-to-solve-unknown-layer-type-in-caffe-ios)

### CMake
* [C/cmake - how to add a linker flag to an (unused) library when the library is specified in TARGET_LINK_LIBRARIES?](https://stackoverflow.com/questions/17470350/c-cmake-how-to-add-a-linker-flag-to-an-unused-library-when-the-library-is-sp)
* [specifying link flags for only one static lib while linking executable](https://stackoverflow.com/questions/5693405/specifying-link-flags-for-only-one-static-lib-while-linking-executable)


## `A protocol message was rejected because it was too big (more than 67108864 bytes).  To increase the limit (or to disable these warnings), see CodedInputStream::SetTotalBytesLimit() in google/protobuf/io/coded_stream.h.`