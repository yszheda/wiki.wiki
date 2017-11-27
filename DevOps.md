* https://stackoverflow.com/questions/839360/how-to-automate-development-environment-setup
* [让开发自动化系列专栏](https://www.gitbook.com/book/wizardforcel/ibm-j-ap)
* [deployment-tool-ansible-puppet-chef-salt.md](https://gist.github.com/jaceklaskowski/bd3d06489ec004af6ed9)

# Blog
* [冬大少爷的程序世界](https://pure-earth-7284.herokuapp.com/)

# Printer
* https://wiki.archlinux.org/index.php/CUPS
* [Using Network Printers](http://localhost:631/help/network.html)

# Log
* [How To View and Configure Linux Logs on Ubuntu and Centos](https://www.digitalocean.com/community/tutorials/how-to-view-and-configure-linux-logs-on-ubuntu-and-centos)
* https://help.ubuntu.com/community/LinuxLogFiles

# WMIC (Windows Management Instrumentation Client)
* [WMI client (WMIC) for Linux](https://www.krenger.ch/blog/wmi-commands-from-linux/)
* [Installing wmic on Ubuntu 16.04 LTS](https://askubuntu.com/questions/885407/installing-wmic-on-ubuntu-16-04-lts)

# Uncompress

```
uncompress *.Z
tar -xvf *.tar
```

* [ARCHIVED: In Unix, how can I uncompress *.Z or *.tar.Z files?](https://kb.iu.edu/d/acsy)

# Synopsys VCS©

* [一个小时搞定VCS安装](http://www.eecourse.com/group/7/thread/267)
* [synopsys_DC for Ubuntu10.04安装步骤](https://wenku.baidu.com/view/39088ff2856a561252d36f4f.html)

## Cannot connect to license server system. 
* [redhat安装synopsys软件（Installer_v3.0、SCL 11.5、vcs_mx_vH-2013.06等）](http://blog.sina.com.cn/s/blog_61e10f020101e3o7.html)
* [Accessing Mentor FlexLM License Server via SSH Port Forwarding](https://tenthousandfailures.com/blog/2014/2/1/accessing-mentor-flexlm-license-server-via-ssh-port-forwarding)
* [Determining the Correct FLEXnet hostid](https://www.synopsys.com/support/licensing-installation-computeplatforms/licensing/determining-the-correct-flexnet-hostid.html)

## /lib/ld-linux.so.2: bad ELF interpreter: No such file or directory

```
yum -y install glibc.i686
```

* [How to fix /lib/ld-linux.so.2: bad ELF interpreter: No such file or directory](http://www.howtodoityourself.org/how-to-fix-libld-linux-so-2-bad-elf-interpreter-no-such-file-or-directory.html)
* [CentOS 64 bit bad ELF interpreter](https://stackoverflow.com/questions/8328250/centos-64-bit-bad-elf-interpreter)

## lib64ld-lsb-x86-64.so.3: bad ELF interpreter
```
yum -y install redhat-lsb
```

* [Lmutil error: lib64ld-lsb-x86-64.so.3: bad ELF interpreter](https://knowledge.autodesk.com/support/maya/troubleshooting/caas/sfdcarticles/sfdcarticles/Lmutil-error-lib64ld-lsb-x86-64-so-3-bad-ELF-interpreter.html)

## snpslmd exited with status 0 signal = 17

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


# Trouble-shooting
## device not accepting address
* [How to fix "device not accepting address" error](https://paulphilippov.com/articles/how-to-fix-device-not-accepting-address-error)
## serious errors while checking the disk drives for
## screen resolution
* [Ubuntu12.04设置屏幕分辨率](http://www.cnblogs.com/cobbliu/p/3818064.html)
## [Kubuntu] kde-config-telepathy-accounts
```
$ sudo dpkg --remove unity-scope-gdrive
$ sudo dpkg --remove account-plugin-google
$ sudo apt-get -f install
```
* [[master] kde-config-telepathy-accounts package install error](https://bugs.launchpad.net/kubuntu-ppa/+bug/1451728)

## autojump: invalid literal for float() 
Restore `~/.local/share/autojump/autojump.txt.bak`:
[invalid literal for float() #463](https://github.com/wting/autojump/issues/463)