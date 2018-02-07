# OpenCV 3
* https://docs.opencv.org/master/d7/d9f/tutorial_linux_install.html
* https://github.com/BVLC/caffe/wiki/OpenCV-3.2-Installation-Guide-on-Ubuntu-16.04
```
sudo apt-get install --assume-yes build-essential cmake git
sudo apt-get install --assume-yes pkg-config unzip ffmpeg qtbase5-dev python-dev python3-dev python-numpy python3-numpy
sudo apt-get install --assume-yes libopencv-dev libgtk-3-dev libdc1394-22 libdc1394-22-dev libjpeg-dev libpng12-dev libtiff5-dev libjasper-dev
sudo apt-get install --assume-yes libavcodec-dev libavformat-dev libswscale-dev libxine2-dev libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev
sudo apt-get install --assume-yes libv4l-dev libtbb-dev libfaac-dev libmp3lame-dev libopencore-amrnb-dev libopencore-amrwb-dev libtheora-dev
sudo apt-get install --assume-yes libvorbis-dev libxvidcore-dev v4l-utils python-vtk
sudo apt-get install --assume-yes liblapacke-dev libopenblas-dev checkinstall
sudo apt-get install --assume-yes libgdal-dev
```

```
mkdir build
cd build/    
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/opt -D WITH_TBB=ON -D WITH_V4L=ON -D WITH_QT=ON -D WITH_OPENGL=ON -D WITH_CUBLAS=ON -D CUDA_NVCC_FLAGS="-D_FORCE_INLINES" -D ENABLE_FAST_MATH=1 -D CUDA_FAST_MATH=1 -D WITH_GDAL=ON -D WITH_XINE=ON -D BUILD_EXAMPLES=ON -D CUDA_CUDA_LIBRARY=/usr/local/cuda -D CUDA_GENERATION="Pascal" ..
make -j $(($(nproc) + 1))
```

## cuda_compile_generated_gpu_mat.cu.o Error
```
-D CUDA_GENERATION="Kepler" 
```
* [Build OpenCV with CUDA support](https://stackoverflow.com/questions/28010399/build-opencv-with-cuda-support)

## `fast_math`
```
-D ENABLE_FAST_MATH=1 -D CUDA_FAST_MATH=1
```
* [Build and install OpenCV](http://blog.aicry.com/ubuntu-14-04-install-opencv-with-cuda/)
* [Compiling OpenCV with CUDA support](https://www.pyimagesearch.com/2016/07/11/compiling-opencv-with-cuda-support/)

## undefined reference to `cuInit'
`samples/gpu/CMakeLists.txt`:
```
target_link_libraries(${the_target} ${OPENCV_LINKER_LIBS} ${OPENCV_GPU_SAMPLES_REQUIRED_DEPS} cuda)
```

* [Sample build failed with CUDA 5.5 and OpenCV 2.4.6.1](http://answers.opencv.org/question/18721/sample-build-failed-with-cuda-55-and-opencv-2461/)

## ``

## /usr/lib/libblas.so.3: undefined symbol: gotoblas
```
sudo apt-get remove libopenblas-base
```
* https://github.com/xianyi/OpenBLAS/issues/1114
* https://stackoverflow.com/questions/8917977/installing-lapack-for-numpy
* [OpenCV 使用记录 #8](https://github.com/zhiyue/mirror-blog/issues/8)
* [/usr/lib/libblas.so.3: undefined symbol: gotoblas](https://askubuntu.com/questions/880730/usr-lib-libblas-so-3-undefined-symbol-gotoblas)



# cross compile
* [Cross compilation for ARM based Linux systems](https://docs.opencv.org/2.4/doc/tutorials/introduction/crosscompilation/arm_crosscompile_with_cmake.html)
* [Installing OpenCV on Debian Linux](https://indranilsinharoy.com/2012/11/01/installing-opencv-on-linux/)

## `imread` not implemented
* [cross compiling opencv with gtk](http://answers.opencv.org/question/23096/cross-compiling-opencv-with-gtk/)
* https://www.zhihu.com/question/263917089


# multithread
* [Turn on/off multithreading?](http://answers.opencv.org/question/36065/turn-onoff-multithreading/)
* [OpenCV parallel_for not using multiple processors](https://stackoverflow.com/questions/13736634/opencv-parallel-for-not-using-multiple-processors)
* [How to use the OpenCV parallel_for_ to parallelize your code](http://docs.opencv.org/trunk/d7/dff/tutorial_how_to_use_OpenCV_parallel_for_.html)
* [Enable Multithreading with TBB during cascade training](http://answers.opencv.org/question/63/enable-multithreading-with-tbb-during-cascade-training/)

# CUDA
* [Configuring CUDA and OpenCV with Visual Studio on 64 bit machine](https://stackoverflow.com/questions/3816486/configuring-cuda-and-opencv-with-visual-studio-on-64-bit-machine)
* [Build/Compile OpenCV v3.2 on Windows with CUDA 8.0 and Intel MKL+TBB](http://jamesbowley.co.uk/build-opencv-v3-2-with-cuda-8-0-and-intel-mkltbb/)


# Android
* [OpenCV and Android NDK integration in Android Studio](https://medium.com/@siantlords/opencv-and-android-ndk-integration-in-android-studio-883a810189e2)
* [Android 使用OpenCV的三种方式(Android Studio)](http://blog.csdn.net/sbsujjbcy/article/details/49520791)
* [OpenCV4Android释疑: 透析Android以JNI调OpenCV的三种方式(让OpenCVManager永不困扰)](http://blog.csdn.net/yanzi1225627/article/details/27863615)
* [OpenCV在Android环境下的使用方法](http://blog.shiqichan.com/android-development-with-opencv/)
* https://stackoverflow.com/questions/27406303/opencv-in-android-studio
* [Building OpenCV4Android from trunk](http://code.opencv.org/projects/opencv/wiki/Building_OpenCV4Android_from_trunk)
* https://stackoverflow.com/questions/13191874/error-installing-opencv-2-4-3-on-ubuntu
* [Build OpenCV for Android with CUDA](http://eevee.cc/2017/05/05/build-ocv-for-android-with-cuda/)
* https://stackoverflow.com/questions/40948953/building-opencv-for-android-and-using-it-with-the-ndk
* [gist: build-android-opencv.sh](https://gist.github.com/tzutalin/f07f5633fd599001101006561689062b)

* [Android 接入 OpenCV库的三种方式](https://www.idaima.com/article/11176)
* [在Android Studio上进行OpenCV 3.1开发](http://johnhany.net/2016/01/opencv-3-development-in-android-studio/)
* [Android Studio上Native方式使用OpenCV](http://cxuef.github.io/android/Android-Studio%E4%B8%8ANative%E6%96%B9%E5%BC%8F%E4%BD%BF%E7%94%A8OpenCV/)
* https://stackoverflow.com/questions/22516593/use-ndk-in-android-studio-opencv

## undefined reference
`Application.mk`:
```
APP_STL := gnustl_static
```

* [Building native OpenCV using Android NDK gives “undefined reference to 'cv::String::deallocate()'”](https://stackoverflow.com/questions/38509157/building-native-opencv-using-android-ndk-gives-undefined-reference-to-cvstri)
* https://stackoverflow.com/questions/38104404/android-mk-include-opencv-directory-for-native-c-compliation-with-ndk
* https://stackoverflow.com/questions/34740413/using-native-opencv-3-0-0-in-android-studio-1-5-with-gradle-experimental-0-4-0
* [Android Studio，NDK，OpenCV若干问题总结](http://blog.sina.com.cn/s/blog_6a740b360102vf9w.html)
* [Android Studio中通过CMake使用NDK并编译自定义库和添加预编译库](http://www.jianshu.com/p/4e3c0c20c244)
* http://answers.opencv.org/question/63283/opencv30-compile-issues-undefined-references/
* http://answers.opencv.org/question/18608/android-ndk-many-undefined-references/
* https://stackoverflow.com/questions/34664456/how-do-i-support-c11-in-opencv-3-android-ndk
* https://stackoverflow.com/questions/14649710/opencv-with-android-ndk-undefined-references

* https://stackoverflow.com/questions/41556894/android-mk-and-application-mk-to-build-opencv-3-2