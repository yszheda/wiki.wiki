# Documents
* https://sourceware.org/systemtap/tutorial/
* [SystemTap Language Reference](https://sourceware.org/systemtap/langref/)
* https://sourceware.org/systemtap/wiki/HomePage
* [Linux 自检和 SystemTap](https://www.ibm.com/developerworks/cn/linux/l-systemtap/index.html)
* http://dtrace.org/blogs/brendan/2011/10/15/using-systemtap/
* [SystemTap Beginners Guide](https://sourceware.org/systemtap/SystemTap_Beginners_Guide/)

# Installation
## Ubuntu
* https://wiki.ubuntu.com/Kernel/Systemtap
* http://ddebs.ubuntu.com/pool/main/l/linux/
* [Redhat & Ubuntu systemtap 安装及使用](http://jaseywang.me/2014/07/12/redhat-ubuntu-systemtap-%E5%AE%89%E8%A3%85%E5%8F%8A%E4%BD%BF%E7%94%A8/)

## Redhat
* http://wiki.laptop.org/go/Systemtap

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

### WARNING: Kernel function symbol table missing
* https://wiki.archlinux.org/index.php/SystemTap

### Unknown symbol
* [“Unknown symbol in module” on module insertion despite EXPORT_SYMBOL](https://stackoverflow.com/questions/32392611/unknown-symbol-in-module-on-module-insertion-despite-export-symbol)