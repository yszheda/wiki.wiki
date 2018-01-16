* [Android性能专项测试](https://www.kancloud.cn/digest/itfootballprefermanc/100904)
* [Android性能优化典范 - 第1季](http://hukai.me/android-performance-patterns/)
* [GPU Monitor](https://developer.android.com/studio/profile/am-gpu.html)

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

```
System.nanoTime()
```
* [System.currentTimeMillis vs System.nanoTime](https://stackoverflow.com/questions/351565/system-currenttimemillis-vs-system-nanotime)
* [System.nanoTime与System.currentTimeMillis的区别](http://blog.csdn.net/dliyuedong/article/details/8806868)
* [Is System.nanoTime() completely useless?](https://stackoverflow.com/questions/510462/is-system-nanotime-completely-useless)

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

## TraceView
* [Inspect Trace Logs with Traceview](https://developer.android.com/studio/profile/traceview.html)

```
// Starts recording a trace log with the name you provide. For example, the
// following code tells the system to start recording a .trace file to the
// device with the name "sample.trace".
Debug.startMethodTracing("sample");
...
// The system begins buffering the generated trace data, until your
// application calls stopMethodTracing(), at which time it writes
// the buffered data to the output file.
Debug.stopMethodTracing();
```

* [Generate Trace Logs by Instrumenting Your App](https://developer.android.com/studio/profile/generate-trace-logs.html)
* [android TraceView 使用方法搜集](http://blog.csdn.net/xiabo851205/article/details/8313462)

## Memory
* [View the Java Heap and Memory Allocations with Memory Profiler](https://developer.android.com/studio/profile/memory-profiler.html)