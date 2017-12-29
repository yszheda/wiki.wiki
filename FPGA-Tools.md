# Vivado
* https://www.xilinx.com/support/download/installer-info.html
* https://wiki.archlinux.org/index.php/Xilinx_Vivado
* [Running Vivado on a CentOS 7 Virtual Machine](http://zedboard.org/content/running-vivado-centos-7-virtual-machine)
* [Vivado HLS 简单上手](http://blog.michiru.me/post/vivado-hls-hands-on/)
* [Running Vivado on Linux (Ubuntu)](http://mboers.github.io/zynq-notes/3-running-vivado/)


* [Vivado Hardware Server Linux + Cable drivers](https://forums.xilinx.com/t5/Installation-and-Licensing/Vivado-Hardware-Server-Linux-Cable-drivers/td-p/660086)
* [Xilinx Vivado on Linux](https://www.reddit.com/r/FPGA/comments/528br9/xilinx_vivado_on_linux/)


* [Embedded Design Hub - Software Development Kit (SDK)](https://www.xilinx.com/support/documentation-navigation/design-hubs/dh0015-sdk-hub.html)

## JTAG driver
* [ubuntu vivado hardware manager 找不到板子，要安装JTAG驱动](http://blog.csdn.net/cirs_q/article/details/60777912)


## Remote JTAG
* [在远程服务器上完成本地设备的程序烧写和调试（基于vivado ,SDK软件）](http://www.cnblogs.com/jiandahao/p/5734388.html)
* [Remote JTAG with Vivado](https://www.beyond-circuits.com/wordpress/2015/01/remote-jtag-with-vivado/)


# Synopsys VCS©

## Compile

```
-j<n>
```

```
# x为0或者1，快速编译
vcs -lca -fastcomp=<x>
```

* [求教：VCS仿真加速的方法！](http://xilinx.eetop.cn/viewthread-338090)

## Install Trouble-shooting

* [一个小时搞定VCS安装](http://www.eecourse.com/group/7/thread/267)
* [synopsys_DC for Ubuntu10.04安装步骤](https://wenku.baidu.com/view/39088ff2856a561252d36f4f.html)
* [VCS安装](http://blog.csdn.net/hemmingway/article/details/44896519)
* [使用 synopsys vcs 的问题列表及解决方法](http://besky.me/2016/3/error-list-and-solutions-of-synopsys-vcs-useage)

### Cannot connect to license server system. 
* [redhat安装synopsys软件（Installer_v3.0、SCL 11.5、vcs_mx_vH-2013.06等）](http://blog.sina.com.cn/s/blog_61e10f020101e3o7.html)
* [Accessing Mentor FlexLM License Server via SSH Port Forwarding](https://tenthousandfailures.com/blog/2014/2/1/accessing-mentor-flexlm-license-server-via-ssh-port-forwarding)
* [Determining the Correct FLEXnet hostid](https://www.synopsys.com/support/licensing-installation-computeplatforms/licensing/determining-the-correct-flexnet-hostid.html)

### /lib/ld-linux.so.2: bad ELF interpreter: No such file or directory

```
yum -y install glibc.i686
```

* [How to fix /lib/ld-linux.so.2: bad ELF interpreter: No such file or directory](http://www.howtodoityourself.org/how-to-fix-libld-linux-so-2-bad-elf-interpreter-no-such-file-or-directory.html)
* [CentOS 64 bit bad ELF interpreter](https://stackoverflow.com/questions/8328250/centos-64-bit-bad-elf-interpreter)

### lib64ld-lsb-x86-64.so.3: bad ELF interpreter

```
yum -y install redhat-lsb
```

* [Lmutil error: lib64ld-lsb-x86-64.so.3: bad ELF interpreter](https://knowledge.autodesk.com/support/maya/troubleshooting/caas/sfdcarticles/sfdcarticles/Lmutil-error-lib64ld-lsb-x86-64-so-3-bad-ELF-interpreter.html)

### snpslmd exited with status 0 signal = 17

* [[原创] 安装SYNOPSYS LICENSE 报错，请专家帮忙！](http://bbs.eetop.cn/thread-440734-1-1.html)

> 1、在grub里增加biosdevname=0的启动参数，形如
> kernel /vmlinuz-2.6.32-131.21.1.el6.i686 ro root=/dev/mapper/vg_test-lv_root rd_LVM_LV=vg_test/lv_root rd_LVM_LV=vg_test/lv_swap rd_NO_LUKS rd_NO_MD rd_NO_DM LANG=en_US.UTF-8 SYSFONT=latar
> cyrheb-sun16 KEYBOARDTYPE=pc KEYTABLE=us crashkernel=auto rhgb quiet biosdevname=0
>
> 2、删除udev的配置文件rm -f /etc/udev/rules.d/70-persistent-net.rules
>
> 3、把网卡配置文件改名
>
> mv ifcfg-em1 ifcfg-eth0
>
> 4、把网卡配置文件内容修正，把em1的全部改成eth0
> 可以使用 perl -p -i -e 's/em1/eth0/g' ifcfg-eth0 或sed -i 's/em1/eth0/g' ifcfg-eth0 进行替换。
> 5、重启系统即可.


`/etc/sysconfig/grub`: `net.ifnames=0 biosdevname=0`

```
grub2-mkconfig -o /boot/grub2/grub.cfg
```

* [CentOS 7下网卡重新命名](http://www.linuxidc.com/Linux/2014-07/104537.htm)
* [关于CentOS 6.X下修改网卡名称的方法](http://www.linuxidc.com/Linux/2014-02/96941.htm)

### dve.exe: error while loading shared libraries: libtermcap.so.2: cannot open shared object file: No such file or directory
* https://centos.pkgs.org/6/centos-x86_64/compat-libtermcap-2.0.8-49.el6.x86_64.rpm.html

### lmstat cannot connect to lmgrd
`/etc/hosts`

# nLint

* Install:
* * qtwebkit-devel.x86_64
* * motif-devel.x86_64

## libQtSolutions_MotifExtension-2.7.so.1 => not found

```
setenv LD_LIBRARY_PATH/export/tool/SpringSoft/laker/2011.06/platform/LINUX/bin/LD_LIBRARY_PATH
setenv LD_LIBRARY_PATH/export/tool/SpringSoft/laker/2011.06/platform/LINUX64/bin/LD_LIBRARY_PATH

執行32位元 /export/tool/SpringSoft/laker/2011.06/platform/LINUX/bin/laker &
執行64位元 /export/tool/SpringSoft/laker/2011.06/platform/LINUX64/bin/laker&
```

* http://bbs.eetop.cn/thread-317975-4-1.html

`/etc/ld.so.conf`:
```
include ld.so.conf.d/*.conf
/opt/software/verdi/platform/LINUX64/bin/
```

# WaveDrom
* [WaveDrom 是一个非常棒的绘制时序图工具](http://blog.michiru.me/post/wavedrom-a-great-tool/)