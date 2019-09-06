# Documents
* https://sourceware.org/systemtap/tutorial/
* [SystemTap Language Reference](https://sourceware.org/systemtap/langref/)
* https://sourceware.org/systemtap/wiki/HomePage
* https://sourceware.org/systemtap/examples/

* [Linux 自检和 SystemTap](https://www.ibm.com/developerworks/cn/linux/l-systemtap/index.html)
* http://dtrace.org/blogs/brendan/2011/10/15/using-systemtap/
* [SystemTap Beginners Guide](https://sourceware.org/systemtap/SystemTap_Beginners_Guide/)

* [Adding User Space Probing to an Application (heapsort example)](https://sourceware.org/systemtap/wiki/AddingUserSpaceProbingToApps)

# CPP

* [Systemtap simple userspace example (function tracing, Ubuntu)?](https://stackoverflow.com/questions/46783960/systemtap-simple-userspace-example-function-tracing-ubuntu)
* [Overloaded c++ methods profiling using SystemTap](https://stackoverflow.com/questions/7836343/overloaded-c-methods-profiling-using-systemtap)

* [用 SystemTap 追踪 user space 程式執行的流程](https://medium.com/fcamels-notes/%E7%94%A8-systemtap-%E8%BF%BD%E8%B8%AA-user-space-%E7%A8%8B%E5%BC%8F%E5%9F%B7%E8%A1%8C%E7%9A%84%E6%B5%81%E7%A8%8B-2d0b116dcf20)

# Installation
## Ubuntu
* https://wiki.ubuntu.com/Kernel/Systemtap
* http://ddebs.ubuntu.com/pool/main/l/linux/
* [Redhat & Ubuntu systemtap 安装及使用](http://jaseywang.me/2014/07/12/redhat-ubuntu-systemtap-%E5%AE%89%E8%A3%85%E5%8F%8A%E4%BD%BF%E7%94%A8/)

## Redhat
* http://wiki.laptop.org/go/Systemtap

## CentOS
* https://sourceware.org/systemtap/wiki/SystemTapOnCentOS

# cross compile
* http://omappedia.org/wiki/Systemtap
* https://wiki.linaro.org/Platform/DevPlatform/Tools/Systemtap
* [systemtap交叉编译](http://blog.chinaunix.net/uid-10705106-id-3886742.html)


* [How to compile elfutils for x86 ?](http://www.lynxbee.com/how-to-compile-elfutils-for-x86/)

# Trouble shooting
## Kernel module: Invalid module format
### version magic mismatch

Change `UTS_RELEASE` macro in `include/generated/utsrelease.h`.

* [Linux kernel version magic: Adding the missing plus suffix](http://billauer.co.il/blog/2013/10/version-magic-insmod-modprobe-force/)
* [ [!] The Linux Kernel Module Programming Guide: 2.8. Building modules for a precompiled kernel](http://tldp.org/LDP/lkmpg/2.6/html/x380.html)
* [insmod invalid module format](https://www.linuxquestions.org/questions/linux-hardware-18/insmod-invalid-module-format-280500/)
* [How to change the vermagic of a module](https://www.linuxquestions.org/questions/linux-kernel-70/how-to-change-the-vermagic-of-a-module-728387/)
* [version magic error](https://www.linuxquestions.org/questions/slackware-14/version-magic-error-651716/)
* [Loading a android kernel module with vermagic mismatch](https://stackoverflow.com/questions/15010642/loading-a-android-kernel-module-with-vermagic-mismatch)
* [Cross compiled ARM Kernel instead of ARMHF](https://stackoverflow.com/questions/22319093/cross-compiled-arm-kernel-instead-of-armhf)

### WARNING: Kernel function symbol table missing
* https://wiki.archlinux.org/index.php/SystemTap

### Unknown symbol
* [“Unknown symbol in module” on module insertion despite EXPORT_SYMBOL](https://stackoverflow.com/questions/32392611/unknown-symbol-in-module-on-module-insertion-despite-export-symbol)
* [insmod模块时出现"-1 Unknown symbol in module"错误](http://unixresources.net/linux/clf/driver/archive/00/00/65/31/653102.html)

### Unknown symbol __stack_chk_guard / Unknown symbol __stack_chk_fail
```
-fno-stack-protector
```

* [Linux内核gprof与insmod模块报Unknown symbol __gnu_mcount_nc (err 0)](http://blog.csdn.net/tankai19880619/article/details/41866635)
* [mips-openwrt交叉编译 undefined reference to `__stack_chk_guard 错误](http://blog.csdn.net/clirus/article/details/50146883)
* [undefined reference to `__stack_chk_fail'](http://blog.csdn.net/xiaominthere/article/details/18084865)
* [有人遇到过 Unknown symbol __stack_chk_fail 这样的问题么](http://bbs.chinaunix.net/thread-2049091-1-1.html)

### modprobe: can't change directory to '/lib/modules'

### kmod_search_moddep() could not open moddep file '/lib/modules/x.x.x.x/modules.dep.bin'

* [“Could not open moddep file '/lib/modules/3.XX-generic/modules.dep.bin'” when mounting using a loop](https://askubuntu.com/questions/459296/could-not-open-moddep-file-lib-modules-3-xx-generic-modules-dep-bin-when-mo)