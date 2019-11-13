# `CV::Point`

* [OpenCV Point(x,y) represent (column,row) or (row,column)](https://stackoverflow.com/questions/25642532/opencv-pointx-y-represent-column-row-or-row-column)

# `Ptr`
* [cv::Ptr< T > Struct Template Reference](http://docs.opencv.org/3.3.0/d0/de7/structcv_1_1Ptr.html)

# `Mat`
* [What is the best practise for passing cv::Mats around](http://answers.opencv.org/question/14798/what-is-the-best-practise-for-passing-cvmats-around/)

* [Filter OpenCV Mat for NAN values](https://stackoverflow.com/questions/41759247/filter-opencv-mat-for-nan-values)
* [OpenCV cv::Mat set if](https://stackoverflow.com/questions/23573311/opencv-cvmat-set-if)

```
cv::Mat mask = M == 0;
M.setTo(0.5, mask);
```

## array to `Mat`
* [How to convert C++ array to opencv Mat](https://stackoverflow.com/questions/44453088/how-to-convert-c-array-to-opencv-mat)
* [initialize an OpenCV Mat with an 2D array](https://stackoverflow.com/questions/12139402/initialize-an-opencv-mat-with-an-2d-array)
## `Mat` to vector
* [Convert Mat to Array/Vector in OpenCV](https://stackoverflow.com/questions/26681713/convert-mat-to-array-vector-in-opencv)
* [Convert Mat to vector <float> and Vector<float> to mat in opencv](https://stackoverflow.com/questions/20980723/convert-mat-to-vector-float-and-vectorfloat-to-mat-in-opencv)
* [Converting a row of cv::Mat to std::vector](https://stackoverflow.com/questions/9790124/converting-a-row-of-cvmat-to-stdvector)

```
// Pointer to the i-th row
const double* p = mat.ptr<double>(i);

// Copy data to a vector.  Note that (p + mat.cols) points to the
// end of the row.
std::vector<double> vec(p, p + mat.cols);
```

## `Mat.at`
* [How to use Mat.at<Internal type>(i,j)?](http://answers.opencv.org/question/16357/how-to-use-matatinternal-typeij/)
* https://docs.opencv.org/2.4/modules/core/doc/basic_structures.html#id7
```cpp
Mat_<double> M(20,20);
for(int i = 0; i < M.rows; i++)
    for(int j = 0; j < M.cols; j++)
        M(i,j) = 1./(i+j+1);
Mat E, V;
eigen(M,E,V);
cout << E.at<double>(0,0)/E.at<double>(M.rows-1,0);
```

## load Mat
* [Efficiently load a large Mat into memory in OpenCV](https://stackoverflow.com/questions/32332920/efficiently-load-a-large-mat-into-memory-in-opencv/32357875#32357875)


# Depth Image
* http://answers.opencv.org/question/90699/depth-image/
* [OpenCV: How to visualize a depth image](https://stackoverflow.com/questions/13840013/opencv-how-to-visualize-a-depth-image)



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

* [OpenCV capture loops video/Does not detect last frame](https://stackoverflow.com/questions/13798795/opencv-capture-loops-video-does-not-detect-last-frame)
* [How to tell if video reached end in opencv?](https://stackoverflow.com/questions/17725079/how-to-tell-if-video-reached-end-in-opencv)

## 'CAP_PROP_FRAME_COUNT' was not declared in this scope
* [CAP_PROP_FRAME_WIDTH undeclared in 'How to build applications with OpenCV inside the Microsoft Visual Studio' sample code](https://stackoverflow.com/questions/19278012/cap-prop-frame-width-undeclared-in-how-to-build-applications-with-opencv-inside)


# contour
* [Finding contours in your image](https://docs.opencv.org/2.4/doc/tutorials/imgproc/shapedescriptors/find_contours/find_contours.html)
* [Contours : Getting Started](https://docs.opencv.org/3.4.0/d4/d73/tutorial_py_contours_begin.html)

# blob detection
* [Blob Detection Using OpenCV ( Python, C++ )](https://www.learnopencv.com/blob-detection-using-opencv-python-c/)
* [cv::SimpleBlobDetector Class Reference](https://docs.opencv.org/3.4/d0/d7a/classcv_1_1SimpleBlobDetector.html#details)


# fillConvexPoly
* https://docs.opencv.org/3.4/d6/d6e/group__imgproc__draw.html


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


# Image rectification
* https://en.wikipedia.org/wiki/Image_rectification
## `initUndistortRectifyMap`
* https://docs.opencv.org/2.4/modules/imgproc/doc/geometric_transformations.html#initundistortrectifymap
## `remap`
* https://docs.opencv.org/3.4/d1/da0/tutorial_remap.html


# XML / YAML
* [File Input and Output using XML and YAML files](http://docs.opencv.org/2.4/doc/tutorials/core/file_input_output_with_xml_yml/file_input_output_with_xml_yml.html)
* https://github.com/opencv/opencv/blob/master/samples/cpp/filestorage.cpp
* [File Input and Output using XML and YAML files](http://docs.opencv.org/3.0-rc1/dd/d74/tutorial_file_input_output_with_xml_yml.html)

# Makefile
* [Makefile to Compile OpenCV Code in C++ on Ubuntu/Linux](https://stackoverflow.com/questions/9870297/makefile-to-compile-opencv-code-in-c-on-ubuntu-linux)


# multithread
* [Turn on/off multithreading?](http://answers.opencv.org/question/36065/turn-onoff-multithreading/)
* [Enable Multithreading with TBB during cascade training](http://answers.opencv.org/question/63/enable-multithreading-with-tbb-during-cascade-training/)
## `parallel_for_`
* [OpenCV parallel_for not using multiple processors](https://stackoverflow.com/questions/13736634/opencv-parallel-for-not-using-multiple-processors)
* [How to use the OpenCV parallel_for_ to parallelize your code](http://docs.opencv.org/trunk/d7/dff/tutorial_how_to_use_OpenCV_parallel_for_.html)
* [How to use lambda as a parameter to parallel_for_](http://answers.opencv.org/question/65800/how-to-use-lambda-as-a-parameter-to-parallel_for_/)
* [core: add an ability to use c++ 11 lambda expression as a parallel_for_ body #9017](https://github.com/opencv/opencv/pull/9017#ref-commit-5f1b6ee)

```cpp
  class LambdaParallLoopBody : public cv::ParallelLoopBody {
    private:
      std::function<void(const cv::Range&)> functor_;
    public:
      LambdaParallLoopBody(std::function<void(const cv::Range&)> functor):
        functor_(functor) {}
      virtual void operator() (const cv::Range& range) const {
        functor_(range);
      }
  };

  inline void parallel_for(const cv::Range& range, std::function<void(const cv::Range&)> functor, double nstripes = -1.) {
    cv::parallel_for_(range, LambdaParallLoopBody(functor), nstripes);
  }
```



# CUDA
* [Configuring CUDA and OpenCV with Visual Studio on 64 bit machine](https://stackoverflow.com/questions/3816486/configuring-cuda-and-opencv-with-visual-studio-on-64-bit-machine)
* [Build/Compile OpenCV v3.2 on Windows with CUDA 8.0 and Intel MKL+TBB](http://jamesbowley.co.uk/build-opencv-v3-2-with-cuda-8-0-and-intel-mkltbb/)

# Trouble shooting
## Corrupt JPEG data: 1 extraneous bytes before marker 0x0d

## `drawContours`: OpenCV Error: Assertion failed (i < 0) in getMat
* [drawContours vector<Point>](https://answers.opencv.org/question/68788/drawcontours-vectorpoint/)