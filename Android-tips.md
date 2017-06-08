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
* [Ignoring "set but not used [-Wunused-but-set-variable]" error in Wireshark](https://ask.wireshark.org/questions/34365/ignoring-set-but-not-used-wunused-but-set-variable-error-in-wireshark)