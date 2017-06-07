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