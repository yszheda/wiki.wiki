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