# Compile Naive Code
* https://stackoverflow.com/questions/5856383/how-do-i-compile-simple-native-code-using-android-mk
* [编译且移植FFTW3到Android手机上(2)](https://he-kai.com/2014/01/16/%E7%BC%96%E8%AF%91%E4%B8%94%E7%A7%BB%E6%A4%8Dfftw3%E5%88%B0android%E6%89%8B%E6%9C%BA%E4%B8%8A2/)

```
$NDK_ROOT/build/tools/make_standalone_toolchain.py --arch=arm --force --stl=libc++ --force -v --install-dir=/opt
/android-toolchain
/opt/android-ndk-r14b/build/tools/make_standalone_toolchain.py --arch=arm --force --stl=gnustl --force -v --install-dir=/opt/android-toolchain
```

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

## uses VFP register arguments, output does not
When using `armeabi-v7a-hard`:
```
LOCAL_CFLAGS += -mhard-float -D_NDK_MATH_NO_SOFTFP=1
LOCAL_LDFLAGS += -Wl,--no-warn-mismatch -lm_hard
```

* [OpenBLAS issue: Android fails to run basic example compiled with openblas (in emulator)](https://github.com/xianyi/OpenBLAS/issues/787)

# `ndk-stack`

```
adb logcat | ./ndk-stack -sym ~/<path>/obj/local/armeabi
```