* http://wiki.t-firefly.com/index.php/Firefly-RK3288
* https://github.com/Planet15/linux/wiki/How-to-apply-Firefly-Rk3288

# Linux kernel
* [[原创] [FirePrime学习笔记] Kernel編譯和修正錯誤](http://www.ickey.cc/community/forum.php?mod=viewthread&tid=42967)

## ERROR: "mali_platform_device_register" [drivers/gpu/arm/mali400/mali/mali.ko] undefined!
* [根据wiki编译内核模块报错 "mali_platform_device_register" undefined!](http://developer.t-firefly.com/thread-3397-1-1.html)

```
diff --git a/arch/arm/configs/fireprime-linux_defconfig b/arch/arm/configs/fireprime-linux_defconfig
index ab3a97f..2c59c08 100644
--- a/arch/arm/configs/fireprime-linux_defconfig
+++ b/arch/arm/configs/fireprime-linux_defconfig
@@ -405,6 +405,7 @@ CONFIG_MALI_PLATFORM_THIRDPARTY_NAME="rk"
CONFIG_MALI400=m
# CONFIG_MALI400_PROFILING is not set
CONFIG_MALI_SHARED_INTERRUPTS=y
+CONFIG_MALI_DT=y
CONFIG_FB=y
CONFIG_BACKLIGHT_LCD_SUPPORT=y
# CONFIG_LCD_CLASS_DEVICE is not set
```

# OpenCL
* [Firefly rk3288 OpenCL](http://dev.t-firefly.com/thread-2925-1-1.html)
* [Mali kernel driver TX011-SW-99002-r5p1-00rel0 for firefly](http://bbs.t-firefly.com/forum.php?mod=viewthread&tid=321&highlight=mali)

# Android
* [关于5.1系统如何ROOT(免授权)](http://dev.t-firefly.com/forum.php?mod=viewthread&tid=9810)