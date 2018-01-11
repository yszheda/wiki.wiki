# Install
* https://wiki.qt.io/Install_Qt_5_on_Ubuntu

# OpenCV
* [How to link opencv in QtCreator and use Qt library](https://stackoverflow.com/questions/15881913/how-to-link-opencv-in-qtcreator-and-use-qt-library)
* [Using OpenCV 3 on Qt Creator 3.2 (Qt 5.3)](http://rodrigoberriel.com/2014/11/using-opencv-3-qt-creator-3-2-qt-5-3/)
* https://wiki.qt.io/OpenCV_with_Qt
* [Building OpenCV for ARM Cortex-A8](http://processors.wiki.ti.com/index.php/Building_OpenCV_for_ARM_Cortex-A8)
* [Linux下移植OpenCV + Qt 到ARM(Tiny6410)总结](http://www.cnblogs.com/s_agapo/archive/2011/11/24/2262346.html)

# MVC
* http://doc.qt.io/archives/qt-4.8/model-view-programming.html
* [细说Qt中的MVC （一）](https://www.tuicool.com/articles/UbYVRjE)

# API
## `QFileDialog`
* [QT之文件对话框](http://www.cnblogs.com/ylan2009/archive/2012/05/06/2486606.html)
* [How to set selected filter on QFileDialog?](https://stackoverflow.com/questions/1604440/how-to-set-selected-filter-on-qfiledialog)

## button
* [QT 为按钮添加事件](http://blog.csdn.net/ly0303521/article/details/54097434)

## `QImage`
```
QImage Mat2QImage(cv::Mat const& src)
{
     cv::Mat temp; // make the same cv::Mat
     cvtColor(src, temp,CV_BGR2RGB); // cvtColor Makes a copt, that what i need
     QImage dest((const uchar *) temp.data, temp.cols, temp.rows, temp.step, QImage::Format_RGB888);
     dest.bits(); // enforce deep copy, see documentation 
     // of QImage::QImage ( const uchar * data, int width, int height, Format format )
     return dest;
}

cv::Mat QImage2Mat(QImage const& src)
{
     cv::Mat tmp(src.height(),src.width(),CV_8UC3,(uchar*)src.bits(),src.bytesPerLine());
     cv::Mat result; // deep copy just in case (my lack of knowledge with open cv)
     cvtColor(tmp, result,CV_BGR2RGB);
     return result;
}
```

* [cv::Mat to QImage and back](https://stackoverflow.com/questions/17127762/cvmat-to-qimage-and-back)
* [opencv cv::MAT 和 QT QImage 相互转化代码](http://www.cnitblog.com/schkui/archive/2013/09/05/88529.html)
* [QImage 与 cv::Mat 之间的相互转换](http://blog.csdn.net/liyuanbhu/article/details/46662115)
* [IplImage QImage Mat 格式互转](http://www.cnblogs.com/emouse/archive/2013/03/29/2988807.html)
* [人脸识别系统开发(7) -- cv::Mat与QImage相互转换](http://blog.csdn.net/china_jeffery/article/details/78962939)
* [How to convert QImage to opencv Mat](https://stackoverflow.com/questions/11886123/how-to-convert-qimage-to-opencv-mat)


## `QString`
* [QString与std::string的相互转换](http://blog.csdn.net/mangobar/article/details/37519327)
* [How to convert QString to std::string?](https://stackoverflow.com/questions/4214369/how-to-convert-qstring-to-stdstring)

* [How to format a QString?](https://stackoverflow.com/questions/4784155/how-to-format-a-qstring)
```
QString str;
str.sprintf("%s %d", "string", 213);
```

* [QString 使用 -- 输出， 数字 字符串 转换等](http://blog.csdn.net/yunccll/article/details/6861109)