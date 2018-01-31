# `CV::Point`

* [OpenCV Point(x,y) represent (column,row) or (row,column)](https://stackoverflow.com/questions/25642532/opencv-pointx-y-represent-column-row-or-row-column)

# `Ptr`
* [cv::Ptr< T > Struct Template Reference](http://docs.opencv.org/3.3.0/d0/de7/structcv_1_1Ptr.html)

# `Mat`
* [What is the best practise for passing cv::Mats around](http://answers.opencv.org/question/14798/what-is-the-best-practise-for-passing-cvmats-around/)
## array to `Mat`
* [How to convert C++ array to opencv Mat](https://stackoverflow.com/questions/44453088/how-to-convert-c-array-to-opencv-mat)
* [initialize an OpenCV Mat with an 2D array](https://stackoverflow.com/questions/12139402/initialize-an-opencv-mat-with-an-2d-array)
## `Mat` to vector
* [Convert Mat to Array/Vector in OpenCV](https://stackoverflow.com/questions/26681713/convert-mat-to-array-vector-in-opencv)
* [Convert Mat to vector <float> and Vector<float> to mat in opencv](https://stackoverflow.com/questions/20980723/convert-mat-to-vector-float-and-vectorfloat-to-mat-in-opencv)

# `CV::sum`
* http://docs.opencv.org/2.4/modules/core/doc/operations_on_arrays.html

# Time Measurement
```cpp
e1 = cv2.getTickCount()
# your code execution
e2 = cv2.getTickCount()
time = (e2 - e1)/ cv2.getTickFrequency()
```

```cpp

struct CVTimer {
    double pcFrequency;
    double start;
    double end;

    CVTimer()
    {
        pcFrequency = static_cast<double>(cvGetTickFrequency() * 1000);
        restart();
    }

    ~CVTimer()
    {
    }

    void restart()
    {
        start = static_cast<double>(cvGetTickCount());
    }

    double elapsedTime()
    {
        end = static_cast<double>(cvGetTickCount());
        return (end - start) / pcFrequency;
    }
};				/* ----------  end of struct OpenCVTimer  ---------- */

typedef struct CVTimer CVTimer;
```

* [OpenCV: Performance Measurement and Improvement Techniques](http://docs.opencv.org/trunk/dc/d71/tutorial_py_optimization.html)
* [Opencv计算算法运行时间](https://loopvoid.github.io/2017/02/23/Opencv%E8%AE%A1%E7%AE%97%E7%AE%97%E6%B3%95%E8%BF%90%E8%A1%8C%E6%97%B6%E9%97%B4/)
* [OpenCV深入学习(3)--opencv中测量运行时间的函数](http://blog.csdn.net/ljbkiss/article/details/7378392)
* [opencv测量程序运行时间](http://blog.csdn.net/xiatiandefeng9073/article/details/8314712)

# pyramid resize
* [Image Pyramids](https://docs.opencv.org/2.4/doc/tutorials/imgproc/pyramids/pyramids.html)
* [How can I resize an image with OpenCV ?](http://answers.opencv.org/question/12825/how-can-i-resize-an-image-with-opencv/)
* https://docs.opencv.org/2.4/modules/imgproc/doc/filtering.html

# `VideoCapture`
* https://docs.opencv.org/2.4/modules/highgui/doc/reading_and_writing_images_and_video.html
* [VideoCapture: access the same webcam from two threads](http://answers.opencv.org/question/50963/videocapture-access-the-same-webcam-from-two-threads/)
* [highgui.VideoCapture buffer introducing lag](http://answers.opencv.org/question/29957/highguivideocapture-buffer-introducing-lag/post-id-38217/)
* [OpenCV Python cv2.VideoCapture.read() returns wrong images](https://stackoverflow.com/questions/23318336/opencv-python-cv2-videocapture-read-returns-wrong-images)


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

# convolution / filter2D
* [OpenCV - Gaussian Blur](https://www.tutorialspoint.com/opencv/opencv_gaussian_blur.htm)
* http://docs.opencv.org/2.4/doc/tutorials/imgproc/imgtrans/filter_2d/filter_2d.html
* [filter2D demo](https://github.com/opencv/opencv/blob/master/samples/cpp/tutorial_code/ImgTrans/filter2D_demo.cpp)
* https://stackoverflow.com/questions/13981699/opencv-how-does-the-filter2d-method-actually-work

# IO
* http://docs.opencv.org/2.4/modules/highgui/doc/reading_and_writing_images_and_video.html

# split
* http://answers.opencv.org/question/59529/how-do-i-separate-the-channels-of-an-rgb-image-and-save-each-one-using-the-249-version-of-opencv/

# threshold
* http://docs.opencv.org/2.4/modules/imgproc/doc/miscellaneous_transformations.html?#threshold
* [OpenCV二值化cvThreshold和自适应二值化cvAdaptiveThreshold及Otsu](http://blog.csdn.net/lsh_2013/article/details/44853393)

# `getOptimalDFTSize`
* [cv::getOptimalDFTSize --- OpenCV代码阅读](http://www.cnblogs.com/zhuangzhuang1988/archive/2012/07/18/2597024.html)
* https://github.com/opencv/opencv/blob/f1c8094f5fef19f3d381e86eb9578c5bd9981d94/modules/core/src/dxt.cpp

# `minAreaRect`
* [minAreaRect函数](http://www.voidcn.com/article/p-emcpncjs-bek.html)
* [Creating Bounding rotated boxes and ellipses for contours](http://docs.opencv.org/2.4/doc/tutorials/imgproc/shapedescriptors/bounding_rotated_ellipses/bounding_rotated_ellipses.html)

# Affine Transformations
* http://docs.opencv.org/2.4/doc/tutorials/imgproc/imgtrans/warp_affine/warp_affine.html

# multithread
* [Turn on/off multithreading?](http://answers.opencv.org/question/36065/turn-onoff-multithreading/)
* [OpenCV parallel_for not using multiple processors](https://stackoverflow.com/questions/13736634/opencv-parallel-for-not-using-multiple-processors)
* [How to use the OpenCV parallel_for_ to parallelize your code](http://docs.opencv.org/trunk/d7/dff/tutorial_how_to_use_OpenCV_parallel_for_.html)
* [Enable Multithreading with TBB during cascade training](http://answers.opencv.org/question/63/enable-multithreading-with-tbb-during-cascade-training/)

# CUDA
* [Configuring CUDA and OpenCV with Visual Studio on 64 bit machine](https://stackoverflow.com/questions/3816486/configuring-cuda-and-opencv-with-visual-studio-on-64-bit-machine)
* [Build/Compile OpenCV v3.2 on Windows with CUDA 8.0 and Intel MKL+TBB](http://jamesbowley.co.uk/build-opencv-v3-2-with-cuda-8-0-and-intel-mkltbb/)

# XML / YAML
* [File Input and Output using XML and YAML files](http://docs.opencv.org/2.4/doc/tutorials/core/file_input_output_with_xml_yml/file_input_output_with_xml_yml.html)
* https://github.com/opencv/opencv/blob/master/samples/cpp/filestorage.cpp
* [File Input and Output using XML and YAML files](http://docs.opencv.org/3.0-rc1/dd/d74/tutorial_file_input_output_with_xml_yml.html)

# Makefile
* [Makefile to Compile OpenCV Code in C++ on Ubuntu/Linux](https://stackoverflow.com/questions/9870297/makefile-to-compile-opencv-code-in-c-on-ubuntu-linux)

# cross compile
* [Cross compilation for ARM based Linux systems](https://docs.opencv.org/2.4/doc/tutorials/introduction/crosscompilation/arm_crosscompile_with_cmake.html)
* [Installing OpenCV on Debian Linux](https://indranilsinharoy.com/2012/11/01/installing-opencv-on-linux/)

## `imread` not implemented
* [cross compiling opencv with gtk](http://answers.opencv.org/question/23096/cross-compiling-opencv-with-gtk/)
* https://www.zhihu.com/question/263917089