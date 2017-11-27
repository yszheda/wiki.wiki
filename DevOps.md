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