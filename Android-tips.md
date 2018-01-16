# References
* [Android官方培训课程中文版](http://hukai.me/android-training-course-in-chinese/index.html)
* [那些年我们踩过的RN坑——android](http://www.jianshu.com/p/5cbd7a120905)
* http://www.androiddevtools.cn/
* [AndroidDevTools](https://github.com/inferjay/AndroidDevTools)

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

# Memory
* [Android内存优化之OOM](http://hukai.me/android-performance-oom/)
* [Android性能优化之内存篇](http://hukai.me/android-performance-memory/)

* [Android使用procrank和dumpsys meminfo分析内存占用情况](http://blog.csdn.net/deng0zhaotai/article/details/34848929)
* [Android 分析应用程序占用native内存](http://blog.csdn.net/typename/article/details/13189495)

* [android Native堆](https://yq.aliyun.com/articles/63755)

* [How do I discover memory usage of my application in Android?](https://stackoverflow.com/questions/2298208/how-do-i-discover-memory-usage-of-my-application-in-android)

* [android内存耗用：VSS/RSS/PSS/USS](http://www.cnblogs.com/lzl-sml/p/3970020.html)
* [浅谈Android应用性能之内存](http://blogs.360.cn/blog/%E6%B5%85%E8%B0%88android%E5%BA%94%E7%94%A8%E6%80%A7%E8%83%BD%E4%B9%8B%E5%86%85%E5%AD%98/)
-----

* [调查 RAM 使用情况](https://developer.android.com/studio/profile/investigate-ram.html#hdanalyze)
* [Is it possible to trigger an Android heap dump from the command line?](https://stackoverflow.com/questions/25795458/is-it-possible-to-trigger-an-android-heap-dump-from-the-command-line)

```
adb shell am dumpheap your.package.name /sdcard/heap-original.hprof
adb pull /sdcard/heap-original.hprof .
$ANDROID_SDK/platform-tools/hprof-conv heap-original.hprof heap-converted.hprof
```

-----
* [How to find memory usage of my android application written C++ using NDK](https://stackoverflow.com/questions/17109284/how-to-find-memory-usage-of-my-android-application-written-c-using-ndk)
* https://developer.android.com/reference/android/os/Debug.html#getNativeHeapAllocatedSize%28%29
```
static long getNativeHeapAllocatedSize(JNIEnv *env)
{
    jclass clazz = env->FindClass("android/os/Debug");
    if (clazz)
    {
        jmethodID mid = env->GetStaticMethodID(clazz, "getNativeHeapAllocatedSize", "()J");
        if (mid)
        {
            return env->CallStaticLongMethod(clazz, mid);
        }
    }
    return -1L;
}

static long getNativeHeapSize(JNIEnv *env)
{
    jclass clazz = env->FindClass("android/os/Debug");
    if (clazz)
    {
        jmethodID mid = env->GetStaticMethodID(clazz, "getNativeHeapSize", "()J");
        if (mid)
        {
            return env->CallStaticLongMethod(clazz, mid);
        }
    }
    return -1L;
}
```
## DDMS
* [How to enable native heap tracking in DDMS](https://bricolsoftconsulting.com/how-to-enable-native-heap-tracking-in-ddms/)
* https://groups.google.com/forum/#!topic/android-porting/nIS6oQzru2g
* [Android NDK: Dalvik Heap and Native Heap - How Separate Between the two](https://stackoverflow.com/questions/21520110/android-ndk-dalvik-heap-and-native-heap-how-separate-between-the-two)
* [DDMS调试native heap实战](http://blog.csdn.net/sunnytina/article/details/50737294)
* [使用android ddms native heap查看Native层内存 by 空子](https://www.douban.com/note/251843138/)
* [How to Find memory leaks from native code in android](https://stackoverflow.com/questions/5094242/how-to-find-memory-leaks-from-native-code-in-android)
* [android调试工具DDMS](http://blog.163.com/bluesky_07_06_1/blog/static/164440083201142352334597/)
* [How to automate the DDMS snapshot mechanism?](https://stackoverflow.com/questions/19954420/how-to-automate-the-ddms-snapshot-mechanism)

## Memory Leak
* [Android开发————分析Native层内存泄漏](http://blog.csdn.net/u010307119/article/details/53144176)
* [[Android Memory] 内存分析工具 MAT 的使用](http://www.cnblogs.com/0616--ataozhijia/p/3954423.html)
* [Android应用内存泄露分析、改善经验总结](https://zhuanlan.zhihu.com/p/20831913)
* [Android 性能优化之使用MAT分析内存泄露问题](http://blog.csdn.net/xiaanming/article/details/42396507)

## `dumpNativeHeap`
* https://android.googlesource.com/platform/frameworks/base/+/kitkat-release/core/jni/android_os_Debug.cpp
* [How to call dumpNativeHeap api?](https://stackoverflow.com/questions/20608448/how-to-call-dumpnativeheap-api)
* [Android : How to analyse the native heap dump?](https://stackoverflow.com/questions/20001153/android-how-to-analyse-the-native-heap-dump)

# GPU

```
adb shell dumpsys
```

* https://stackoverflow.com/questions/15804365/is-there-any-way-to-get-gpu-information

## GPU monitor
* https://stackoverflow.com/questions/10512706/how-do-i-check-gpu-usage-of-android-device
* https://stackoverflow.com/questions/32882946/gpu-monitoring-doesnt-work-in-android-studio-1-4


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


# Android Studio
* [Maven Dependencies with Android Studio / Gradle](https://stackoverflow.com/questions/16671277/maven-dependencies-with-android-studio-gradle)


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
## Enable NEON
* [How can i enable VFP or NEON support in my C++ Android appolication?](https://stackoverflow.com/questions/9324940/how-can-i-enable-vfp-or-neon-support-in-my-c-android-appolication)
* [How do I enable ARM NEON builds using Gradle?](https://stackoverflow.com/questions/34958125/how-do-i-enable-arm-neon-builds-using-gradle)
## error: only position independent executables (PIE) are supported.
* [Android 5.0 运行Linux C++程序?](https://www.zhihu.com/question/30575223)
## Lib
### OpenCV
* [Android 使用OpenCV的三种方式(Android Studio)](http://blog.csdn.net/sbsujjbcy/article/details/49520791)
### OpenBLAS
* [Openblas编译Android NDK库的步骤](http://www.dongcoder.com/detail-112306.html)
* [[笔记]如何在android中使用mxnet的10M以内的小型CNN做图像识别](http://tieba.baidu.com/p/4505020289)
* https://github.com/xianyi/OpenBLAS/wiki/How-to-build-OpenBLAS-for-Android
* [Building for Android doesn't generate shared lib (.so)](https://github.com/xianyi/OpenBLAS/issues/1173)
* https://stackoverflow.com/questions/37099605/undefined-reference-to-cblas-sgemm
## Relocations in generic ELF (EM: 40)
* https://stackoverflow.com/questions/23185341/relocations-in-generic-elf-em-40
* https://stackoverflow.com/questions/8168950/cross-compiling-c-project-relocations-in-generic-elf-em-3
* https://stackoverflow.com/questions/41859579/how-to-resolve-relocations-in-generic-elf-during-ndk-build


# Android.mk
* [Android.mk relative or absolute paths?](https://stackoverflow.com/questions/19720421/android-mk-relative-or-absolute-paths)
* http://android.mk/
* [Read environment variable in make file](https://stackoverflow.com/questions/16853224/read-environment-variable-in-make-file)
* [How to print a var using echo o print in a NDK-build Android.mk file to debug compilation?](https://stackoverflow.com/questions/9499038/how-to-print-a-var-using-echo-o-print-in-a-ndk-build-android-mk-file-to-debug-co)


# AndroidManifest.xml
* [Android应用程序的debug属性](http://blog.csdn.net/hudashi/article/details/8698142)



# The file name must end with .xml or .png
* https://stackoverflow.com/questions/6726722/ppm-images-in-android
* [Android: Using SVG in res leads to error: “The file name must end with .xml or .png”](https://stackoverflow.com/questions/30533861/android-using-svg-in-res-leads-to-error-the-file-name-must-end-with-xml-or)

# Launch or kill APP
```
adb shell am start -n com.package.name/com.package.name.ActivityName
adb shell am kill com.package.name/com.package.name.ActivityName
```

* https://stackoverflow.com/questions/4567904/how-to-start-an-application-using-android-adb-tools
* https://stackoverflow.com/questions/3117095/stopping-an-android-app-from-console


# Memory check
* [Memory leaks in Android — identify, treat and avoid](https://medium.com/freenet-engineering/memory-leaks-in-android-identify-treat-and-avoid-d0b1233acc8)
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
### library "libclang_rt.asan-arm-android.so" not found
Run `asan_device_setup` script from NDK.

* https://github.com/google/sanitizers/issues/732
* https://github.com/google/sanitizers/issues/620
* [address-sanitizer maillist › Issue 324 in address-sanitizer: Asan support for Chrome on Android](https://groups.google.com/forum/#!topic/address-sanitizer/XruJQjh0WHI)
* http://www.chromium.org/developers/testing/addresssanitizer