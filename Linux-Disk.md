# SSD
* [SSD (固态硬盘)](http://linux-wiki.cn/wiki/SSD_(%E5%9B%BA%E6%80%81%E7%A1%AC%E7%9B%98))
* [硬盘类型和Linux分区](http://blog.csdn.net/zollty/article/details/7001950)

-----
* https://unix.stackexchange.com/questions/65595/how-to-know-if-a-disk-is-an-ssd-or-an-hdd
* [Linux下判断磁盘是SSD还是HDD的几种方法](http://blog.csdn.net/sch0120/article/details/77725658)

```
# 1=HDD, 0=SSD
grep ^ /sys/block/*/queue/rotational
```
-----


# Backup
* [面向Linux服务器的8款最佳开源“磁盘克隆/备份”软件](http://os.51cto.com/art/201407/445275.htm)
## `FSArchiver`
* http://www.fsarchiver.org/

# `dd`
* [How do I create a 1GB random file in Linux?](https://superuser.com/questions/470949/how-do-i-create-a-1gb-random-file-in-linux)

```
dd if=/dev/urandom of=sample.txt bs=64M count=16
```

# Trouble-shooting
## read-only file system

* [usb drive complains 'read-only file system'](https://www.linuxquestions.org/questions/linux-hardware-18/usb-drive-complains-'read-only-file-system'-4175620681/)

```
mount -o remount rw /mountpoint
```

* [read-only file system on USB drive](https://ubuntuforums.org/showthread.php?t=1716391)

```
1. sudo fdisk -l <--- this tells you the device name i.e. /dev/sdc1 or whatever.
2. umount /dev/sdc1 <--- You MUST unmount the device.
3. sudo fsck -y /dev/sdc1 <--- Automatically fix any issues.
```

* [Fix read only file system usb [closed]](https://unix.stackexchange.com/questions/411647/fix-read-only-file-system-usb)