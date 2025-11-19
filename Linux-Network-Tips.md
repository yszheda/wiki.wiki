# static IP
* [Linux Basics - Set A Static IP On Ubuntu](https://www.howtoforge.com/linux-basics-set-a-static-ip-on-ubuntu)
* [How to Set Static IP Address and Configure Network in Linux](https://www.tecmint.com/set-add-static-ip-address-in-linux/)
* [Linux Static IP Address Configuration](https://www.cyberciti.biz/faq/linux-configure-a-static-ip-address-tutorial/)
* [Linux Static IP Configuration](https://www.linode.com/docs/networking/linux-static-ip-configuration/)
* https://gist.github.com/fernandoaleman/2172388

## CentOS

`/etc/sysconfig/network-scripts/ifcfg-enp0s3`:

```
HWADDR=08:00:27:6C:FF:91
TYPE=Ethernet
BOOTPROTO=static
DEFROUTE=yes
PEERDNS=yes
PEERROUTES=yes
IPV4_FAILURE_FATAL=no
IPADDR=192.168.0.88
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_PEERDNS=yes
IPV6_PEERROUTES=yes
IPV6_FAILURE_FATAL=no
NAME=enp0s3
UUID=ea68db6e-461e-427d-b9a8-bfcf6e1a4fc6
ONBOOT=yes
```

* [Configure Static IP Address in CentOS](http://www.mustbegeek.com/configure-static-ip-address-in-centos/)
* [How to configure a static IP address on CentOS 7 / RHEL 7](https://www.cyberciti.biz/faq/howto-setting-rhel7-centos-7-static-ip-configuration/)
* [How to configure static ip address on CentOS 7](https://lintut.com/how-to-configure-static-ip-address-on-centos-7/)
* https://wiki.centos.org/FAQ/CentOS7

# Ethernet device not managed
* https://askubuntu.com/questions/882806/ethernet-device-not-managed
* https://askubuntu.com/questions/71159/network-manager-says-device-not-managed

# DNS
* [How do I add a DNS server via resolv.conf?](https://askubuntu.com/questions/130452/how-do-i-add-a-dns-server-via-resolv-conf)
* https://wiki.archlinux.org/index.php/Resolv.conf
* [resolveconf -u keeps adding an unwanted search domain to resolve.conf](https://askubuntu.com/questions/755297/resolveconf-u-keeps-adding-an-unwanted-search-domain-to-resolve-conf)
* [Ubuntu resolveconf setting](http://blog.carlcarl.me/1378/ubuntu_resolveconf_setting/)
* [Linux下域名解析的优化](http://ming.theyan.gs/2016/09/Linux%E4%B8%8B%E5%9F%9F%E5%90%8D%E8%A7%A3%E6%9E%90%E7%9A%84%E4%BC%98%E5%8C%96/)
* [linux下DNS解析（nslookup、dig、host）](http://122269875.blog.51cto.com/1660536/1713947)

# System Proxy
* [在桌面版Ubuntu中用命令行更改系统代理设置](http://www.linuxdiyf.com/linux/12664.html)

# route
* [How to configure Static routing in Linux](http://www.cloudibee.com/static-route-linux/)
* [Linux route Add Command Examples](https://www.cyberciti.biz/faq/linux-route-add/)
* [每天一个linux命令（53）：route命令](http://www.cnblogs.com/peida/archive/2013/03/05/2943698.html)

# `nftables` / `iptables`

* [How to build your own VPN, or: the history of WARP](https://blog.cloudflare.com/how-to-build-your-own-vpn-or-the-history-of-warp/)

# close socket
* [How to kill a process running on particular port in Linux?](https://stackoverflow.com/questions/11583562/how-to-kill-a-process-running-on-particular-port-in-linux)

```
fuser -k 8080/tcp
```

* [check all socket opened in linux OS](https://stackoverflow.com/questions/17523389/check-all-socket-opened-in-linux-os/17523444)