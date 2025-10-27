* [Modern Linux Tools](https://ikrima.dev/dev-notes/linux/linux-modern-tools/)

# Hardware
* [Linux 查看系统硬件信息(实例详解)](http://www.cnblogs.com/ggjucheng/archive/2013/01/14/2859613.html)

```
$ lscpu

# Hardware
$ lsblk --nodeps -o name,model

# Memory
$ sudo dmidecode -t memory | grep 'Size\|Speed\|Part Number'

# Motherboard
$ sudo dmidecode -t System Information | grep 'Manufacturer\|Product Name'
```

## CPU Core Number
```
lscpu | egrep '^Thread|^Core|^Socket|^CPU\('

nproc --all
```
* [How to know number of cores of a system in Linux?](https://unix.stackexchange.com/questions/218074/how-to-know-number-of-cores-of-a-system-in-linux)
* [Linux: Find Number of CPU Cores Command](https://www.cyberciti.biz/faq/linux-get-number-of-cpus-core-command/)

* https://github.com/BVLC/caffe/pull/439#issuecomment-49251490
```
# Get the CPU
grep 'physical id' /proc/cpuinfo | sort -u

# Get the core
grep 'core id' /proc/cpuinfo | sort -u | wc -l

# Get the threads
grep 'processor' /proc/cpuinfo | sort -u | wc -l

# Get the cpu version
dmidecode -s processor-version
```

## CPU micro

* [How to update CPU microcode in Linux](https://www.pcsuggest.com/update-cpu-microcode-in-linux/)

## page size

```
getconf PAGESIZE
getconf PAGE_SIZE
```

* [how is page size determined in virtual address space?](https://unix.stackexchange.com/questions/128213/how-is-page-size-determined-in-virtual-address-space)
* [Linux Find Out Virtual Memory PAGESIZE](https://www.cyberciti.biz/faq/linux-check-the-size-of-pagesize/)

# OOM Killer
* [How to Configure the Linux Out-of-Memory Killer](http://www.oracle.com/technetwork/articles/servers-storage-dev/oom-killer-1911807.html)


# File System
* [如何在 Linux 中删除超大的（100-200GB）文件](https://zhuanlan.zhihu.com/p/27103604)
* [pyinotify：在 Linux 中实时监控文件系统更改](https://zhuanlan.zhihu.com/p/26353329)
* [Linux 的 EXT4 文件系统的历史、特性以及最佳实践](https://zhuanlan.zhihu.com/p/27875337)

# User / Group Management
```
echo username:new_password | chpasswd
```

* [How to automatically add user account AND password with a Bash script?](https://stackoverflow.com/questions/2150882/how-to-automatically-add-user-account-and-password-with-a-bash-script)
* https://www.cyberciti.biz/faq/how-to-use-chmod-and-chown-command/
* https://wiki.archlinux.org/index.php/Users_and_groups

## `usermod`
* [usermod -a -G group user not work [duplicate]](https://unix.stackexchange.com/questions/277240/usermod-a-g-group-user-not-work)

```
$ su terdon -   ## start a new login shell
```

# Capacity

* [Linux Capabilities Revisited](https://dfir.ch/posts/linux_capabilities/)

```
# To see how many capabilities our Linux host is aware of
$ cat /proc/sys/kernel/cap_last_cap
40
```

```
# The `capsh --print` command displays the current capabilities and related settings of the shell or the process invoking the command.
$ capsh --print
Current: =ep
Bounding set =cap_chown,cap_dac_override,cap_dac_read_search,cap_fowner,cap_fsetid,cap_kill,cap_setgid,cap_setuid,cap_setpcap,cap_linux_immutable,cap_net_bind_service,cap_net_broadcast,cap_net_admin,cap_net_raw,cap_ipc_lock,cap_ipc_owner,cap_sys_module,cap_sys_rawio,cap_sys_chroot,cap_sys_ptrace,cap_sys_pacct,cap_sys_admin,cap_sys_boot,cap_sys_nice,cap_sys_resource,cap_sys_time,cap_sys_tty_config,cap_mknod,cap_lease,cap_audit_write,cap_audit_control,cap_setfcap,cap_mac_override,cap_mac_admin,cap_syslog,cap_wake_alarm,cap_block_suspend,cap_audit_read,cap_perfmon,cap_bpf,cap_checkpoint_restore
```

* `setcap`
* `getcap -r`
* [LinPeas](https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS)
* [Process Capability Set via setcap Utility](https://www.elastic.co/docs/reference/security/prebuilt-rules/rules/linux/persistence_process_capability_set_via_setcap)

# `pkexec`
* [Linux命令-2：强大的pkexec](http://www.itwendao.com/article/detail/15955.html)
* [How do I run GUI applications as root by using pkexec?](https://unix.stackexchange.com/questions/203136/how-do-i-run-gui-applications-as-root-by-using-pkexec/203149)
* [How to configure pkexec?](https://askubuntu.com/questions/287845/how-to-configure-pkexec)
* https://www.freedesktop.org/software/polkit/docs/0.105/pkexec.1.html


# `dmesg`
* [Convert dmesg timestamp to custom date format](https://stackoverflow.com/questions/13890789/convert-dmesg-timestamp-to-custom-date-format)
* [convert dmesg timestamp to date time](https://fordodone.com/2015/11/06/convert-dmesg-timestamp-to-date-time/)
* [How to make dmesg timestamp human readable](https://linuxaria.com/article/how-to-make-dmesg-timestamp-human-readable)

* [How can I see dmesg output as it changes?](https://unix.stackexchange.com/questions/95842/how-can-i-see-dmesg-output-as-it-changes)
```
$ dmesg -wH
```


# Printer
* https://wiki.archlinux.org/index.php/CUPS
* [Using Network Printers](http://localhost:631/help/network.html)

# Log
* [How To View and Configure Linux Logs on Ubuntu and Centos](https://www.digitalocean.com/community/tutorials/how-to-view-and-configure-linux-logs-on-ubuntu-and-centos)
* https://help.ubuntu.com/community/LinuxLogFiles
* [`lnav`：Linux 下一个基于控制台的高级日志文件查看器](https://zhuanlan.zhihu.com/p/26489556)

# WMIC (Windows Management Instrumentation Client)
* [WMI client (WMIC) for Linux](https://www.krenger.ch/blog/wmi-commands-from-linux/)
* [Installing wmic on Ubuntu 16.04 LTS](https://askubuntu.com/questions/885407/installing-wmic-on-ubuntu-16-04-lts)

# Image size
* [Fast way to get image dimensions (not filesize)](https://stackoverflow.com/questions/4670013/fast-way-to-get-image-dimensions-not-filesize)


# Uncompress

```
uncompress *.Z
tar -xvf *.tar
```

* [ARCHIVED: In Unix, how can I uncompress *.Z or *.tar.Z files?](https://kb.iu.edu/d/acsy)

# `systemd`
* [Linux 系统开机启动项清理](https://zhuanlan.zhihu.com/p/29148642)

# `top`
> %CPU -- CPU Usage : The percentage of your CPU that is being used by the process. By default, top displays this as a percentage of a single CPU. On multi-core systems, you can have percentages that are greater than 100%. For example, if 3 cores are at 60% use,  top will show a CPU use of 180%. See here for more information. You can toggle this behavior by hitting Shifti while top is running to show the overall percentage of available CPUs in use.

* [Understanding %CPU while running top command [duplicate]](https://unix.stackexchange.com/questions/145247/understanding-cpu-while-running-top-command)
* [Why is the CPU usage reported by top in Linux over 100%?](https://superuser.com/questions/174660/why-is-the-cpu-usage-reported-by-top-in-linux-over-100)

* [How to dynamically monitor CPU per core usage on Linux?](https://stackoverflow.com/questions/20124508/how-to-dynamically-monitor-cpu-per-core-usage-on-linux)
```
dstat -C 0,1,2,3,total
```
* [How do I get per-cpu stats (system, idle, nice, …) like the “top” command does?](https://stackoverflow.com/questions/2122778/how-do-i-get-per-cpu-stats-system-idle-nice-like-the-top-command-does)


# grub
## `nomodeset`
* [nomodeset的作用](https://www.douban.com/note/343152353/)
* [解决安装Ubuntu后，启动出现屏幕空白（全黑，无内容）](http://www.cnblogs.com/ericsun/archive/2011/08/02/2125468.html)
## `console`
* [How do I boot into true text mode?](https://askubuntu.com/questions/92276/how-do-i-boot-into-true-text-mode)
* [GRUB in text-only mode?](https://superuser.com/questions/462092/grub-in-text-only-mode)
## EDD
* [probing EDD boot message stays for ten minutes on centos 6.6](https://serverfault.com/questions/708447/probing-edd-boot-message-stays-for-ten-minutes-on-centos-6-6)
* [LiveUSB stuck after “Probing EDD” during boot](https://unix.stackexchange.com/questions/272701/liveusb-stuck-after-probing-edd-during-boot)
* [Why does installation halt at the "Probing EDD" message on the Fujitsu PRIMERGY TX120 S2?](https://access.redhat.com/solutions/47621)
* [Altering the default boot option on CentOS](https://unix.stackexchange.com/questions/28658/altering-the-default-boot-option-on-centos)
* [How do I disable X at boot time so that the system boots in text mode?](https://askubuntu.com/questions/16371/how-do-i-disable-x-at-boot-time-so-that-the-system-boots-in-text-mode)

# Change default shell
* [Changing a Users Default Shell](https://unix.stackexchange.com/questions/237631/changing-a-users-default-shell)
* [How to change from csh to bash as default shell](https://unix.stackexchange.com/questions/20629/how-to-change-from-csh-to-bash-as-default-shell)

`~/.profile`:
```
export SHELL=/bin/bash
exec /bin/bash
```


# file encoding
* [How to change character encoding of a text file on Linux](http://ask.xmodulo.com/change-character-encoding-text-file-linux.html)

```
$ file --mime-encoding filename
$ iconv -f old_encoding -t new_encoding filename
```

* [How to Convert Files to UTF-8 Encoding in Linux](https://www.tecmint.com/convert-files-to-utf-8-encoding-in-linux/)


# smb
* [How do I grep a file in a smb mount point without using mount or fstab?](https://unix.stackexchange.com/questions/109291/how-do-i-grep-a-file-in-a-smb-mount-point-without-using-mount-or-fstab)
* [Where can I find the mount point for SMB shares in 13.04?](https://askubuntu.com/questions/343205/where-can-i-find-the-mount-point-for-smb-shares-in-13-04)

```
/run/user/<username>/gvfs
```


# `sysctl`
* [Setting persistent tuning parameters](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_MRG/1.3/html/Realtime_Tuning_Guide/sect-Realtime_Tuning_Guide-General_System_Tuning-Setting_persistent_tuning_parameters.html)
## mqueue
* [POSIX queues and msg_max](https://stackoverflow.com/questions/10558721/posix-queues-and-msg-max)
* http://man7.org/linux/man-pages/man7/mq_overview.7.html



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

## random: nonblocking pool is initialized
* [Is it usual Ubuntu 14.04.2 to take a long time at “random: nonblocking pool is initialized” step during boot process?](https://askubuntu.com/questions/672121/is-it-usual-ubuntu-14-04-2-to-take-a-long-time-at-random-nonblocking-pool-is-i)

## Kernel panic - not syncing: UFS: Unable to mount root fs on unknown-block(0,0)
* [Linux系统更新后启动异常](http://www.linuxdiyf.com/linux/27819.html)

## boot in text console
* [Linux Disable X Window System](https://www.cyberciti.biz/faq/linux-disable-x-windows-system/)
* [SysVinit to Systemd Cheatsheet](https://fedoraproject.org/wiki/SysVinit_to_Systemd_Cheatsheet)
* [How to Change Runlevels (targets) in SystemD](https://www.tecmint.com/change-runlevels-targets-in-systemd/)
* [Intro to Systemd Runlevels and Service Management Commands](https://www.linux.com/learn/intro-systemd-runlevels-and-service-management-commands)
* [How to disable X server autostart in Debian Jessie?](https://unix.stackexchange.com/questions/264393/how-to-disable-x-server-autostart-in-debian-jessie)
* https://wiki.archlinux.org/index.php/Systemd-boot