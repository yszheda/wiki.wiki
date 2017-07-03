* http://gold.xitu.io/entry/5779d6e65bbb5000595763e8

# info
## ARM CPU
* https://stackoverflow.com/questions/6630386/how-to-find-arm-processor-version-on-android-device

# vendor key
* https://stackoverflow.com/questions/32132434/set-adb-vendor-keys
* https://stackoverflow.com/questions/26213954/how-to-solve-adb-device-unauthorized-in-android-adb-host-device

# profile #
* http://jingyan.baidu.com/article/ac6a9a5e7e5f352b653eacfa.html
* https://testerhome.com/topics/3849
* http://blog.gaoyuan.xyz/2013/11/22/android-app-profile-tools/
* http://blog.chengyunfeng.com/?p=458
* http://www.rudy-yuan.net/archives/59/

# dumpsys #
* http://stackoverflow.com/questions/11201659/whats-the-android-adb-shell-dumpsys-tool-and-what-are-its-benefits
* http://qa.blog.163.com/blog/static/190147002201611833520773/
* http://log4think.com/adb-shell-dumpsys-parameter-list/
* https://stackoverflow.com/questions/11201659/whats-the-android-adb-shell-dumpsys-tool-and-what-are-its-benefits

# activity
* [使用adb shell dumpsys检测Android的Activity任务栈](http://blog.iderzheng.com/debug-activity-task-stack-with-adb-shell-dumpsys/)
* https://stackoverflow.com/questions/13380590/is-it-possible-to-start-activity-through-adb-shell
* [Andoird开发调试时不修改Manifest直接启动任意Activity的方法](http://www.jianshu.com/p/54fd9627860a)
* [Android 用 adb shell啟動 Activity](http://fytsai.blogspot.sg/2013/04/android-adb-activity.html)
* [如何透過 adb command line 指令啟動 Android App](https://kkboxsqa.wordpress.com/2014/08/20/%E5%A6%82%E4%BD%95%E9%80%8F%E9%81%8E-adb-command-line-%E6%8C%87%E4%BB%A4%E5%95%9F%E5%8B%95-android-app/)
* https://stackoverflow.com/questions/20230285/error-activity-class-does-not-exist-when-launching-android-app-with-adb-shell
## strace
* https://stackoverflow.com/questions/12166917/android-how-to-strace-an-app-using-adb-shell-am-start
* https://stackoverflow.com/questions/12166308/how-to-strace-adb-shell-am-start-myandroidapp

# logcat #
* https://developer.android.com/studio/command-line/logcat.html
* https://segmentfault.com/a/1190000000426049
* http://www.cnblogs.com/imouto/archive/2012/12/11/filtering-adb-logcat-output.html

# Change orientation
* https://stackoverflow.com/questions/25864385/changing-android-device-orientation-with-adb
* https://stackoverflow.com/questions/40094761/rotate-android-display-without-changing-orientation
* https://stackoverflow.com/questions/11420617/android-emulator-screen-rotation

# Problems
## adb push: Permission denied
* http://www.cnblogs.com/zhanglanyun/archive/2012/01/03/2310968.html
## chmod: bad mode
* [ADB Shell giving bad mode when executing chmod (under su)](https://stackoverflow.com/questions/9285903/adb-shell-giving-bad-mode-when-executing-chmod-under-su)
* [How to execute a file on /sdcard?](https://stackoverflow.com/questions/19106197/how-to-execute-a-file-on-sdcard)
## error: more than one device and emulator
* [How to use ADB Shell when Multiple Devices are connected? Fails with “error: more than one device and emulator”](https://stackoverflow.com/questions/14654718/how-to-use-adb-shell-when-multiple-devices-are-connected-fails-with-error-mor)
## insufficient permissions for device
1. `lsusb` find the vendor id.
2. create `/etc/udev/rules.d/51-android.rules`:
```
SUBSYSTEM=="usb", ATTR{idVendor}=="0bb4", MODE="0666", GROUP="plugdev" 
```
3. `chmod a+r /etc/udev/rules.d/51-android.rules`
4. `udevadm control --reload-rules`
5. 
```
adb kill-server
adb start-server
```

* https://developer.android.com/studio/run/device.html
* https://stackoverflow.com/questions/5510284/adb-devices-command-not-working
* ['Insufficient permissions' error on `adb push` command on 12.04](https://askubuntu.com/questions/246913/insufficient-permissions-error-on-adb-push-command-on-12-04/349191)
* [Android adb shell 无法启动:insufficient permissions for device 解决方案](http://www.cppblog.com/kongque/archive/2014/02/06/143247.html)
* [Debian wiki: How To Identify A Device USB](https://wiki.debian.org/HowToIdentifyADevice/USB)

## Read-only file system

```
su
mount -o rw,remount /system
# do stuff
mount -o ro,remount /system
```

* https://stackoverflow.com/questions/6066030/read-only-file-system-on-android
* [adb push 失败提示 ‘Read-only file system’](http://www.jianshu.com/p/eca9a8ad4996)