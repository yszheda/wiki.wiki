# Trouble-shooting
## [Compilation] undefined reference to `cv::imread`...

```
make clean
ldconfig
make
```

* https://stackoverflow.com/questions/7816607/opencv-2-3-compiling-issue-undefined-refence-ubuntu-11-10
* https://github.com/BVLC/caffe/issues/3700
* http://answers.opencv.org/question/5498/undefined-reference-to-cvimreadstdstring-const-int/

## can't find hdf5.h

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
