# Compile Naive Code
* https://stackoverflow.com/questions/5856383/how-do-i-compile-simple-native-code-using-android-mk
* [编译且移植FFTW3到Android手机上(2)](https://he-kai.com/2014/01/16/%E7%BC%96%E8%AF%91%E4%B8%94%E7%A7%BB%E6%A4%8Dfftw3%E5%88%B0android%E6%89%8B%E6%9C%BA%E4%B8%8A2/)

```
$NDK_ROOT/build/tools/make_standalone_toolchain.py --arch=arm --force --stl=libc++ --force -v --install-dir=/opt
/android-toolchain
/opt/android-ndk-r14b/build/tools/make_standalone_toolchain.py --arch=arm --force --stl=gnustl --force -v --install-dir=/opt/android-toolchain
```

## STL
* https://stackoverflow.com/questions/15516275/what-s-the-difference-between-gnustl-and-stlport-in-android-ndk-development
* [Android NDK支持STL的一些注意事项](http://www.cppblog.com/kongque/archive/2011/06/29/149781.html)
* [Android NDK中对STL的两种支持gnustl和stlport有什么区别？](https://www.zhihu.com/question/20845153)

# Android.mk / Makefile
* [Official Guide](https://developer.android.com/ndk/guides/android_mk.html)

## `LOCAL_LDLIBS` / `LOCAL_SHARED_LIBRARIES` / `LOCAL_LDFLAGS`
* [【转】 NDK LOCAL_SHARED_LIBRARIES 与 LOCAL_LDLIBS，LOCAL_LDFLAGS的区别](http://www.cnblogs.com/soniclq/archive/2013/02/25/2932391.html)
## build lib or execution file
* [android ndk 编译方式，静态库、动态库、可执行文件](http://blog.csdn.net/fishrain/article/details/10236037)

```
include $(BUILD_EXECUTABLE)
```
```
include $(BUILD_STATIC_LIBRARY)
```
```
include $(BUILD_SHARED_LIBRARY)
```

# print in native code
* https://stackoverflow.com/questions/32553876/where-is-android-ndk-printf-output
* https://stackoverflow.com/questions/12159316/logging-values-of-variables-in-android-native-ndk
* https://stackoverflow.com/questions/19548055/jni-java-from-c-print-to-output
* https://stackoverflow.com/questions/10274920/how-to-get-printf-messages-written-in-ndk-application

# Build
* [理解 Android Build 系统](https://www.ibm.com/developerworks/cn/opensource/os-cn-android-build/)
* [Want to compile native Android binary I can run in terminal on the phone](https://stackoverflow.com/questions/10798357/want-to-compile-native-android-binary-i-can-run-in-terminal-on-the-phone)

## ndk-build
* [Official Guide](https://developer.android.com/ndk/guides/ndk-build.html)
* [Compiling and deploying NDK sample applications](https://www.packtpub.com/books/content/creating-compiling-and-deploying-native-projects-android-ndk)
* [NDK build C++ only application](https://stackoverflow.com/questions/10266291/ndk-build-c-only-application)
* [How to compile C into an executable binary file and run it in Android from Android Shell?](https://stackoverflow.com/questions/9868309/how-to-compile-c-into-an-executable-binary-file-and-run-it-in-android-from-andro)
* [How to incorporate existing make file with Android NDK](https://stackoverflow.com/questions/17352005/how-to-incorporate-existing-make-file-with-android-ndk)

### NEON
* https://stackoverflow.com/questions/7679363/android-build-system-neon-and-non-neon-builds
* [USING NEON WITH NDK-BUILD](https://philwrightdev.wordpress.com/2014/09/04/using-neon-with-ndk-build/)
### c++11
* https://stackoverflow.com/questions/15616254/enable-c11-support-on-android



# `ndk-stack`

```
adb logcat | ./ndk-stack -sym ~/<path>/obj/local/armeabi
```


# Trouble Shooting
## cannot find `-lrt`
* Remove it
* [Android Build Error ：cannot find -lrt and -lpthread](https://github.com/daniel-yu-papa/Maggie-OpenMax/issues/1)
## NDK can't find the application directory
```
ndk-build NDK_PROJECT_PATH=<proj>
```

> You need to specify 3 things.
> NDK_PROJECT_PATH - the location of your project
> NDK_APPLICATION_MK - the path of the Application.mk file
> APP_BUILD_SCRIPT - the path to the Android.mk file
>
> These are needed to override the default values of the build script, which expects things to be in the jni folder.
>
> When calling ndk-build use
> ndk-build NDK_PROJECT_PATH=/path/to/proj NDK_APPLICATION_MK=/path/to/Application.mk
>
> In Application.mk add
> APP_BUILD_SCRIPT := /path/to/Android.mk

* https://stackoverflow.com/questions/14156596/ndk-cant-find-the-application-directory
* [Android问题集锦之四十：Android NDK: Could not find application project directory](http://blog.csdn.net/lincyang/article/details/45971655)
* https://stackoverflow.com/questions/25868989/build-android-shared-lib-using-ndk-build-without-have-jni-folder

## uses VFP register arguments, output does not
When using `armeabi-v7a-hard`:
```
LOCAL_CFLAGS += -mhard-float -D_NDK_MATH_NO_SOFTFP=1
LOCAL_LDFLAGS += -Wl,--no-warn-mismatch -lm_hard
```

* https://github.com/xianyi/OpenBLAS/wiki/How-to-build-OpenBLAS-for-Android
* [OpenBLAS issue: Android fails to run basic example compiled with openblas (in emulator)](https://github.com/xianyi/OpenBLAS/issues/787)
* https://stackoverflow.com/questions/19256461/android-ndk-eabi-how-to-make-ndk-know-to-use-hard-fp
* https://github.com/sh1r0/caffe-android-lib/issues/108

## link third-party static library
Use pre-compiled static library in `Android.mk`:

```
LOCAL_PATH := $(call my-dir)/..

include $(CLEAR_VARS)

LOCAL_MODULE := openblas
# ld: fatal error: jni/../jni/../: pread failed
# LOCAL_SRC_FILES += $(LOCAL_PATH)/lib/libopenblas.a
LOCAL_SRC_FILES := $(LOCAL_PATH)/lib/libopenblas.a
LOCAL_EXPORT_C_INCLUDES := $(LOCAL_PATH)/include

include $(PREBUILT_STATIC_LIBRARY)
```

```
LOCAL_C_INCLUDES += $(LOCAL_PATH)/include
LOCAL_STATIC_LIBRARIES := openblas
```

* https://stackoverflow.com/questions/5463518/android-ndk-link-using-a-pre-compiled-static-library
* https://stackoverflow.com/questions/18983037/include-prebuilt-static-library
* https://stackoverflow.com/questions/10106965/how-to-link-any-library-in-ndk-application
* [Android NDK: Link static library to your JNI library](http://blog.marcingil.com/android-ndk-link-static-library-to-your-jni-library/)

## fatal error: :pread failed:Is a directory

* [fatal error:jni:pread failed:Is a directory](https://tieba.baidu.com/p/3254458316)
* https://stackoverflow.com/questions/37866942/how-to-fix-the-ndk-build-error-pread-failed-is-a-directory

## no implementation found for native
* [Android NDK C++ JNI (no implementation found for native…)](https://stackoverflow.com/questions/2197889/android-ndk-c-jni-no-implementation-found-for-native?rq=1)