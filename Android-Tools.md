# Tools
* [Android Tools](http://elinux.org/Android_Tools)
* https://stackoverflow.com/questions/12166917/android-how-to-strace-an-app-using-adb-shell-am-start
* [Android学习系列(29)--App调试的几个命令实践](http://www.cnblogs.com/qianxudetianxia/archive/2012/05/14/2497073.html)


# Gradle
* https://guides.gradle.org/using-an-existing-gradle-build/
* https://stackoverflow.com/questions/17466227/build-unsigned-apk-with-gradle
## apk installation INSTALL_FAILED_POLICY_REJECTED_PERMISSION
* https://stackoverflow.com/questions/39375314/android-apk-installation-install-failed-policy-rejected-permission
* [Android Studio 生成签名的APK](http://blog.csdn.net/renfufei/article/details/50085091)

# Lint
* https://stackoverflow.com/questions/36860021/gradle-build-execution-failed-for-task-applint

# Android Studio
* [Maven Dependencies with Android Studio / Gradle](https://stackoverflow.com/questions/16671277/maven-dependencies-with-android-studio-gradle)


# proguard
* https://www.guardsquare.com/en/proguard
* [proguard 原理](http://www.cnblogs.com/royi123/archive/2013/02/28/2937657.html)
* [cocos2dx项目使用proguard](http://www.cnblogs.com/geniusalex/p/4034579.html)
* [Remove all debug logging calls before publishing: are there tools to do this?](https://stackoverflow.com/questions/2446248/remove-all-debug-logging-calls-before-publishing-are-there-tools-to-do-this/2466662#)


# Memory check
* [Android开发————分析Native层内存泄漏](http://blog.csdn.net/u010307119/article/details/53144176)
* [[Android Memory] 内存分析工具 MAT 的使用](http://www.cnblogs.com/0616--ataozhijia/p/3954423.html)
* [Android应用内存泄露分析、改善经验总结](https://zhuanlan.zhihu.com/p/20831913)
* [Android 性能优化之使用MAT分析内存泄露问题](http://blog.csdn.net/xiaanming/article/details/42396507)
* [Memory leaks in Android — identify, treat and avoid](https://medium.com/freenet-engineering/memory-leaks-in-android-identify-treat-and-avoid-d0b1233acc8)
* [一个给开发者使用的Android App内存清理、监控工具](http://www.see-source.com/blog/300000040/1187.html)

* [Detecting native memory leaks in Android JNI code](https://stackoverflow.com/questions/3768463/detecting-native-memory-leaks-in-android-jni-code)
* [Tracing the Memory/Window Leaks in Android?](https://stackoverflow.com/questions/2851483/tracing-the-memory-window-leaks-in-android)

* [3.5 Diagnose Leaks in Native Code](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/memleaks005.html)

## Valgrind
* http://valgrind.org/docs/manual/dist.readme-android.html
* https://source.android.com/devices/tech/debug/valgrind
* https://stackoverflow.com/questions/15131126/building-valgrind-for-android
* https://github.com/xperroni/Valdroid
* [Android valgrind build fails](https://stackoverflow.com/questions/16450650/android-valgrind-build-fails/19255251#19255251)
* [Can't run a Java Android program with Valgrind](https://stackoverflow.com/questions/13531496/cant-run-a-java-android-program-with-valgrind/19235439#19235439)
* [使用Valgrind找出Android中Native程序内存泄露问题](http://blog.csdn.net/roland_sun/article/details/46049485)
### C compiler cannot create executables
* https://stackoverflow.com/questions/25488975/install-valgrind-for-android-c-compiler-doesnt-work
### crtbegin_dynamic.o not found
Use full path as sysroot (`CPPFLAGS="--sysroot=/opt/android-ndk-r14b/platforms/android-21/arch-ar
m64" CFLAGS="--sysroot=/opt/android-ndk-r14b/platforms/android-21/arch-arm64"` instead of `CPPFLAGS="--sysroot=$NDKROOT/platforms/android-21/arch-arm64" CFLAGS="
--sysroot=$NDKROOT/platforms/android-21/arch-arm64"`)

* [Getting “cannot open crtbegin_dynamic.o: No such file or directory” With standalone Toolchain](https://stackoverflow.com/questions/14565820/getting-cannot-open-crtbegin-dynamic-o-no-such-file-or-directory-with-standal)
* [crtbegin_so.o missing for android toolchain (custom build)](https://stackoverflow.com/questions/6881164/crtbegin-so-o-missing-for-android-toolchain-custom-build)
* [Cannot find crtbegin_dynamic.o](https://github.com/buffer51/android-gfortran/issues/8)

## LeakTracer
* http://www.andreasen.org/LeakTracer/
## Sanitizer
* https://github.com/google/sanitizers/wiki/AddressSanitizerOnAndroid
* [Android 擦除器（AddressSanitizer、UndefinedBehaviorSanitizer 和 SanitizerCoverage）](http://www.see-source.com/blog/300000040/9972.html)
### library "libclang_rt.asan-arm-android.so" not found
Run `asan_device_setup` script from NDK.

* https://github.com/google/sanitizers/issues/732
* https://github.com/google/sanitizers/issues/620
* [address-sanitizer maillist › Issue 324 in address-sanitizer: Asan support for Chrome on Android](https://groups.google.com/forum/#!topic/address-sanitizer/XruJQjh0WHI)
* http://www.chromium.org/developers/testing/addresssanitizer

# Perfetto
* https://perfetto.dev/
* https://github.com/google/perfetto
* [Perfetto for linux-使用 Perfetto 分析调度问题](https://oskernellab.com/2020/11/21/2020/1121-0002-Perfetto_for_linux/)