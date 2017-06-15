http://oprofile.sourceforge.net

# Install
* [ubuntu 安装OProfile](http://sunnyshineboy.blog.163.com/blog/static/20281511820121127962274/)
* https://unix.stackexchange.com/questions/160517/configuration-error-iberty-library-not-found
* [[可用] 交叉编译OProfile到Android步骤](http://ljgabc.github.io/2015/02/11/2015-02-11-%E4%BA%A4%E5%8F%89%E7%BC%96%E8%AF%91OProfile%E5%88%B0Android%E6%AD%A5%E9%AA%A4/)
* [移植OProfile到Android](http://ljgabc.github.io/2014/01/18/2014-01-18-%E7%A7%BB%E6%A4%8DOProfile%E5%88%B0Android/)
* [Linux 在海思3516上移植Oprofile](http://www.cnblogs.com/lovesaber/archive/2012/01/07/2315999.html)
* [Android 5.1 上运行Oprofile 虚拟机与nexus](http://blog.csdn.net/lqc1992/article/details/48948325)
* [Android性能测试工具--Oprofile](http://blog.csdn.net/louieuser/article/details/6152175)

```
./configure --with-kernel-support --target=arm-linux-androideabi --host=arm-linux-androideabi --with-kernel=/opt/android-hikey-linaro-4.4-headers/ CFLAGS="-I/opt/popt/include -I/opt/binutils/include -fPIC -v"  CXXFLAGS="-fPIC -I/opt/popt/include -I/opt/binutils/include -lstdc++ -v" SYSROOT="/opt/android-toolchain/sysroot/" LDFLAGS="-L/opt/popt/lib -L/opt/binutils/lib -static -lm -lstdc++" APP_STL=c++_static
```

## popt
```
./configure --with-kernel-support --target=arm-linux-android --host=arm-linux-android  --enable-install-libfd  --prefix=/opt/pop
```

* http://www.linuxfromscratch.org/blfs/view/8.0/general/popt.html

## androideabi
* https://stackoverflow.com/questions/4594736/configure-does-not-recognize-androideabi

## C compiler cannot create executables
* https://stackoverflow.com/questions/8941143/configure-failing-with-android-ndk-standalone-toolchain

## ld: error: cannot open crtbegin_dynamic.o
* [Android imx6平台 iw移植笔记](http://www.lai18.com/content/2050675.html)
* https://github.com/tensorflow/tensorflow/issues/9016
* [Android下libdvbpsi的使用](http://blog.csdn.net/coroutines/article/details/8131625)
* [HOWTO Cross compiling on Android](https://gist.github.com/Tydus/11109634)

## liberty library not found
* [[patch]: native binutils build on arm](http://lists.uclibc.org/pipermail/uclibc/2006-August/036947.html)
* https://dev.openwrt.org/browser/trunk/toolchain/binutils/patches/2.20/112-arm-uclibc-gas-needs-libm.patch?rev=20594
* https://github.com/openembedded/openembedded/blob/master/recipes/binutils/binutils-2.19.51/binutils-uclibc-gas-needs-libm.patch
* https://sourceware.org/bugzilla/show_bug.cgi?id=6768

## error: libz library not found; required by libbfd
Cross compile [zlib](http://www.zlib.net/) and install

## error: Unable to find clock_gettime function; required by ocount
// TODO

## iostream: No such file or directory
```
APP_STL:=stlport_static
```

* https://stackoverflow.com/questions/9130429/android-ndk-build-iostream-no-such-file-or-directory
* https://stackoverflow.com/questions/22604519/iostream-no-such-file-or-directory-in-android-ndk-environment

##  error: 'AT_BASE_PLATFORM' undeclared (first use in this function)
* http://bylnote.blogspot.sg/2014/04/cross-compile-oprofile-for-arm-linux.html
* https://sourceforge.net/p/oprofile/bugs/245/

##  iostream: No such file or directory
```
APP_STL                 := stlport_static
APP_STL=c++_static
APP_STL := gnustl_static
```

* https://developer.android.com/ndk/guides/cpp-support.html?hl=zh-cn
* https://developer.android.com/ndk/guides/standalone_toolchain.html?hl=zh-cn
* https://stackoverflow.com/questions/4893403/cant-include-c-headers-like-vector-in-android-ndk
* [在Android JNI环境下使用C++的几个问题与解决](http://www.xuebuyuan.com/648317.html)

# References

* [IBM: 用 OProfile 彻底了解性能](https://www.ibm.com/developerworks/cn/linux/l-oprof/)
* [oProfile的安装与使用](http://www.lenky.info/archives/2012/03/1371)
* [使用 OProfile 进行性能分析](http://hutaow.com/blog/2013/12/29/performance-analysis-with-oprofile/)
* [Linux下运行OProfile进行系统性能分析](http://blog.csdn.net/nanjianhui/article/details/6454812)
* [Oprofile分析（android oprofile性能分析）](http://www.cnblogs.com/wenrenhua08/p/3934300.html)
* [Oprofile-1.0.0使用方法](http://ljgabc.github.io/2015/03/16/2015-03-16-Oprofile-1-0-0%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95/)
* [Software profiling in embedded systems with O-profile](http://www.cnx-software.com/2010/03/25/profiling-in-embedded-systems-with-o-profile/)
* [Oprofile在Android中的应用](https://www.oschina.net/question/54100_24025)
* [[Android] oprofile 使用步驟](http://brownydev.blogspot.sg/2012/06/android-oprofile.html)

* [[-] ARM 的 Oprofile](https://blog.richliu.com/2009/12/12/820/arm-%E7%9A%84-oprofile)
* [Xilinx: 如何使用oprofile对软件做profiling](https://forums.xilinx.com/t5/%E5%B5%8C%E5%85%A5%E5%BC%8F%E5%B7%A5%E5%85%B7%E4%B8%8EIP/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8oprofile%E5%AF%B9%E8%BD%AF%E4%BB%B6%E5%81%9Aprofiling/td-p/397453)

------------

```
./configure --with-kernel-support --target=arm-linux-androideabi --host=arm-linux-androideabi --with-kernel=/opt/android-hikey-linaro-4.4-headers/ CFLAGS="-I/opt/popt/include"  CXXFLAGS="-I/opt/popt/include" LDFLAGS="-L/opt/popt/lib -static -lm"
```


