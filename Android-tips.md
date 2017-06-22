# Hardware specs
* https://android.stackexchange.com/questions/6372/how-to-get-hardware-specs-of-android-device

# CPU
```
adb shell getprop ro.product.cpu.abi
```

* https://stackoverflow.com/questions/10920747/android-cpu-arm-architectures
* [How do I know if an Android device is running on ARMv7 or ARMv6?](https://www.quora.com/How-do-I-know-if-an-Android-device-is-running-on-ARMv7-or-ARMv6)
* [How to See What Kind of Processor You Have (ARM, ARM64, or x86)](https://android.gadgethacks.com/how-to/android-basics-see-what-kind-processor-you-have-arm-arm64-x86-0168051/)

## number of cpu cores
```
cat /sys/devices/system/cpu/present
cat /sys/devices/system/cpu/possible
```

* https://stackoverflow.com/questions/30119604/how-to-get-the-number-of-cores-of-an-android-device

# GPU

```
adb shell dumpsys
```

* https://stackoverflow.com/questions/15804365/is-there-any-way-to-get-gpu-information

# Busybox
* [Busybox FAQ](https://www.busybox.net/FAQ.html)
* [为Android加入busybox工具(三篇)](http://blog.csdn.net/chuekup/article/details/8471900)
* [busybox1.9编译错误问题解决方法](http://blog.csdn.net/crazyervip/article/details/2046864)
## warnings as errors
* [Ignoring "set but not used [-Wunused-but-set-variable]" error in Wireshark](https://ask.wireshark.org/questions/34365/ignoring-set-but-not-used-wunused-but-set-variable-error-in-wireshark)
## static cannot use -fsanitize=address
* [Google wiki: AddressSanitizer](https://github.com/google/sanitizers/wiki/AddressSanitizer)
* [Clang 5 documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)
* [gcc: 3.11 Program Instrumentation Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html)
* [利用Address Sanitizer工具检查内存访问错误](https://wizardforcel.gitbooks.io/100-gcc-tips/content/address-sanitizer.html)
* [Address-Sanitizer(ASAN): 一個 C/C++ 記憶體偵錯的工具](https://tech.mozilla.com.tw/posts/4282/address-sanitizerasan-%E4%B8%80%E5%80%8B-cc-%E8%A8%98%E6%86%B6%E9%AB%94%E5%81%B5%E9%8C%AF%E7%9A%84%E5%B7%A5%E5%85%B7)
## -llsan not found
## modutils-24.c query_module undefined
* https://dev.openwrt.org/ticket/7460
* https://dev.openwrt.org/ticket/8933#no2
* [编译busybox-1.3.2的时候遇到的错误解决办法](http://blog.csdn.net/qiaoliang328/article/details/4724507)
## Static linking against glibc, can't use --gc-sections
* https://github.com/longsleep/build-pine64-image/issues/9
* [编译busybox-1.26](http://tianwaifeixian.leanote.com/post/%E7%BC%96%E8%AF%91busybox-1.26)

# SDK
* https://hub.docker.com/r/chibatching/docker-android-sdk/~/dockerfile/
## ConstraintLayout
* https://stackoverflow.com/questions/39252102/how-to-install-android-constraint-layout-tools-outside-of-android-studio-by-usin
* https://stackoverflow.com/questions/38930654/unable-to-find-and-use-android-constraintlayout-as-before
* [Android Studio 2.2 NDK/JNI配置](http://www.jianshu.com/p/b667baf10306)

# Gradle
* https://guides.gradle.org/using-an-existing-gradle-build/
* https://stackoverflow.com/questions/17466227/build-unsigned-apk-with-gradle
## apk installation INSTALL_FAILED_POLICY_REJECTED_PERMISSION
* https://stackoverflow.com/questions/39375314/android-apk-installation-install-failed-policy-rejected-permission
* [Android Studio 生成签名的APK](http://blog.csdn.net/renfufei/article/details/50085091)

# Lint
* https://stackoverflow.com/questions/36860021/gradle-build-execution-failed-for-task-applint

# Tools
* [Android Tools](http://elinux.org/Android_Tools)
* https://stackoverflow.com/questions/12166917/android-how-to-strace-an-app-using-adb-shell-am-start
* [Android学习系列(29)--App调试的几个命令实践](http://www.cnblogs.com/qianxudetianxia/archive/2012/05/14/2497073.html)

# Cross compile
## error: only position independent executables (PIE) are supported.
* [Android 5.0 运行Linux C++程序?](https://www.zhihu.com/question/30575223)

# Profile
* [有什么比较好用的android ndk c/c++性能分析工具吗？](https://github.com/android-cn/android-discuss/issues/282)
* https://stackoverflow.com/questions/7704704/android-is-there-any-tool-for-profiling-native-code
* [Android性能调优工具TraceView介绍](http://blog.csdn.net/wulong710/article/details/41895517)
* [Performance Tuning On Android](http://blog.venmo.com/hf2t3h4x98p5e13z82pl8j66ngcmry/performance-tuning-on-android)
* [Android性能优化典范 - 第1季](http://hukai.me/android-performance-patterns/)
## Time Measurement
```
SystemClock.currentThreadTimeMillis()
```
* [如何正确地统计函数执行时间](https://zhuanlan.zhihu.com/p/22817626)
## android-ndk-profiler
* [Android 平台用 Gprof 给 Cocos2d-x 做性能分析](http://leenjewel.github.io/blog/2015/04/17/android-ping-tai-yong-gprof-gei-cocos2d-x-zuo-xing-neng-fen-xi/)
## ndk-perf / fplutil
* [Profiling native NDK code in Android](https://www.virag.si/2015/08/profiling-native-ndk-code-in-android/)
* https://google.github.io/fplutil/android_ndk_perf.html
* [用profiler工具对android ndk程序进行性能分析](http://blog.csdn.net/loushuai/article/details/41550069)
## simpleperf
* [Introduction of simpleperf](https://chromium.googlesource.com/android_ndk/+/next/simpleperf/README.md)
* [Simpleperf介绍](http://www.jianshu.com/p/90f4afbdd2ae)
* [另一个Android性能剖析工具——simpleperf](https://zhuanlan.zhihu.com/p/25277481)
* [Profile 工具系列之四：simpleperf](http://blog.csdn.net/zsl_oo7/article/details/72799628)
### Event type 'cpu-cycles' is not supported by the kernel
* https://stackoverflow.com/questions/42114783/simpleperf-cpu-cycles-not-supported-in-android-devices
## Systrace
* [手把手教你使用Systrace（一）](https://zhuanlan.zhihu.com/p/27331842)
## shinyprofiler
* https://code.google.com/archive/p/shinyprofiler/
## perf
* https://wiki.linaro.org/LMG/Engineering/UsingPerfOnAndroid

# AndroidManifest.xml
* [Android应用程序的debug属性](http://blog.csdn.net/hudashi/article/details/8698142)