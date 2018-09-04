# NTFS
* [Mac OS X原生读写NTFS移动硬盘的方法](https://blog.bbzhh.com/index.php/archives/82.html)

```
diskutil info /Volumes/Toshiba Portable Hard Drive/
hdiutil eject /Volumes/Toshiba Portable Hard Drive/
sodu mkdir /Volumes/MYHD
sudo mount_ntfs -o rw,nobrowse /dev/disk1s1 /Volumes/MYHD/
```


# Trouble Shooting
## xcrun: error: invalid active developer path
* [解决mac升级后，出现的 xcrun: error: invalid active developer path, missing xcrun 错误](http://www.cnblogs.com/snifferhu/p/6196687.html)