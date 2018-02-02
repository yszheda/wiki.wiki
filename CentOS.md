# bashrc
* [What's the equivalent of .bashrc for CentOS?](https://superuser.com/questions/943348/whats-the-equivalent-of-bashrc-for-centos)
* [Where is the system profile that gets sourced at login on CentOS 5.8?](https://unix.stackexchange.com/questions/36762/where-is-the-system-profile-that-gets-sourced-at-login-on-centos-5-8)

# version
```
cat /etc/centos-release
```

* [How to Check CentOS Version Number](https://www.rackaid.com/blog/check-your-centos-version-number/)

# package
## axel
```
yum install epel-release
yum install axel
```
* [Installing Axel on CentOS 6](https://www.hugeserver.com/blog/tutorials/installing-axel-centos/)
## vim

```
curl -L https://copr.fedorainfracloud.org/coprs/mcepl/vim8/repo/epel-7/mcepl-vim8-epel-7.repo -o /etc/yum.repos.d/mcepl-vim8-epel-7.repo
yum update vim
```

* [How to upgrade vim to version 8 on CentOS 7?](https://www.systutorials.com/qa/2544/how-to-upgrade-vim-to-version-8-on-centos-7)


```
sudo -s
yum remove vim-minimal
yum install vim
yum install sudo
```

* https://unix.stackexchange.com/questions/119310/transaction-check-error-in-installing-vim

## X window

```
yum groupinstall "X Window System"
```

* https://wiki.centos.org/HowTos/Xming
* https://www.quora.com/How-can-I-install-X-Windows-on-CentOS-7

## Desktop Enviornment (DE)

```
yum -y groupinstall "KDE desktop" "X Window System" "Fonts"

yum -y groupinstall "GNOME Desktop" "Graphical Administration Tools"
```

* [Installing Gnome/KDE (GUI) on Ubuntu/CentOS](https://www.vultr.com/docs/installing-gnome-kde-gui-on-ubuntu-centos)

# Monitor
* [[CentOS 0005] CentOS性能监控工具](http://www.cnblogs.com/me-sa/articles/2077660.html)

# Docker
* https://docs.docker.com/install/linux/docker-ce/centos/
## Trouble-shooting
### docker: Error response from daemon: OCI runtime create failed: unable to retrieve OCI runtime error
* 升级libseccomp：[最新docker-ce安装及配置阿里云镜像加速](https://chegva.com/2802.html)
### Error response from daemon: mkdir /var/lib/docker/overlay/XXXX/merged/dev/shm: invalid argument
* Change storage driver to device mapper: [Cannt run or build Docker images on CentOS 7](https://stackoverflow.com/questions/42248571/cannt-run-or-build-docker-images-on-centos-7)
* https://github.com/moby/moby/issues/10294
* https://docs.docker.com/storage/storagedriver/device-mapper-driver/



# Trouble-shooting
## kernel:NMI watchdog: BUG: soft lockup
* [CentOS7运行报错kernel:NMI watchdog: BUG: soft lockup - CPU#0 stuck for 26s](https://www.cnblogs.com/vmtauto/p/7427913.html)
* [CPU 出现soft lockup的解决办法](http://blog.csdn.net/zgl07/article/details/46493421)
* [ubuntu16.04死机,log里反复有NMI watchdog: BUG: soft lockup - CPU#6](http://forum.ubuntu.org.cn/viewtopic.php?t=485465)
* [CentOS7运行报错kernel:NMI watchdog: BUG: soft lockup - CPU#0 stuck for 26s](http://www.dongcoder.com/detail-652854.html)
* [What does “kernel:NMI watchdog: BUG: soft lockup” followed by other errors mean?](https://unix.stackexchange.com/questions/216959/what-does-kernelnmi-watchdog-bug-soft-lockup-followed-by-other-errors-mean)
* [报错kernel:NMI watchdog: BUG: soft lockup - CPU#0 stuck for 26s](http://www.cnblogs.com/nulige/p/8000490.html)
* [linux内核线程死锁或死循环（soft lockup）之后如何让系统宕机重启](http://blog.csdn.net/fivedoumi/article/details/50865106)
* [NMI watchdog: BUG: soft lockup - CPU#2 stuck for 23s! [plymouthd:305]](https://askubuntu.com/questions/875173/nmi-watchdog-bug-soft-lockup-cpu2-stuck-for-23s-plymouthd305)

## "Oh no! Something has gone wrong. A problem has occurred and the system can't recover. Please log out and try again (or sometimes call the system administrator)"
* [Centos 7 problem logging in after update](https://www.centos.org/forums/viewtopic.php?t=55824)