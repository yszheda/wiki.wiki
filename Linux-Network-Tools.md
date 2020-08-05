# `tcpdump` #

* [man page 看例子](http://www.tcpdump.org/tcpdump_man.html)
* [pcap-savefile](http://www.tcpdump.org/manpages/pcap-savefile.5.html)
* [A Quick and Practical Reference for tcpdump](http://bencane.com/2014/10/13/quick-and-practical-reference-for-tcpdump/)

# `wireshark`
## non-root user

* [Wireshark setup Linux for nonroot user](https://osqa-ask.wireshark.org/questions/7976/wireshark-setup-linux-for-nonroot-user)

```
sudo usermod -a -G wireshark $USER
```

## filter
* [filtering out protocol, sequence number, and ack using tshark](https://ask.wireshark.org/question/530/filtering-out-protocol-sequence-number-and-ack-using-tshark/)
* [set a filter of packet length in wireshark](https://stackoverflow.com/questions/10022710/set-a-filter-of-packet-length-in-wireshark)

```
frame.len
```

* [Can we use No in the filter expression?](https://osqa-ask.wireshark.org/questions/7000/can-we-use-no-in-the-filter-expression)

```
frame.number
```

## time display format

* https://www.wireshark.org/docs/wsug_html_chunked/ChWorkTimeFormatsSection.html



# `tcpreplay`
* https://tcpreplay.appneta.com/wiki/howto.html
* http://tcpreplay.synfin.net/wiki/manual



# `ss` #

[《篡权的ss》-linux命令五分钟系列之三十一](http://roclinux.cn/?p=2420)

```
$ ss -s
Total: 295 (kernel 312)
TCP:   48 (estab 1, closed 31, orphaned 0, synrecv 0, timewait 0/0), ports 13

Transport Total     IP        IPv6
*         312       -         -
RAW       0         0         0
UDP       2         2         0
TCP       17        12        5
INET      19        14        5
FRAG      0         0         0
```

```
$ ss -l
Recv-Q Send-Q           Local Address:Port               Peer Address:Port
0      128                         :::webcache                      :::*
0      128                         :::http                         :::*
0      128                         :::snapenetio                      :::*
0      128                          *:snapenetio                       *:*
0      50                           *:8531                          *:*
0      9                           :::ftp                          :::*
0      9                            *:ftp                           *:*
0      128                          *:ddi-tcp-1                       *:*
0      100                        ::1:smtp                         :::*
0      100                  127.0.0.1:smtp                          *:*
0      128                          *:8541                          *:*
0      128                  127.0.0.1:entextxid                       *:*
0      50                           *:12421                         *:*
0      10                           *:amqp                          *:*
0      128                          *:12521                         *:*
0      50                           *:mysql                         *:*
```

```
# sockets
$ ss -l
# TCP sockets
$ ss -ta
# UDP sockets
$ ss -ua
# RAW sockets
$ ss -wa
# UNIX sockets
$ ss -xa
```


* [ss command: Display Linux TCP / UDP Network/Socket Information](https://www.cyberciti.biz/tips/linux-investigate-sockets-network-connections.html)

![](http://roclinux.cn/wp-content/uploads/2012/07/netstat_subsititute.jpg)

# `ip`

![](http://roclinux.cn/wp-content/uploads/2012/07/iproute2.png)
* [试试Linux下的ip命令，ifconfig已经过时了](https://linux.cn/article-3144-1.html)

# `sar` 监控
* [Linux Tools Quick Tutorial / sar 找出系统瓶颈的利器](http://linuxtools-rst.readthedocs.io/zh_CN/latest/tool/sar.html)
* [手把手教你用Sar诊断问题](https://huoding.com/2016/12/02/561)
* [《sar访谈》-linux命令五分钟系列之二十九](http://roclinux.cn/?p=1647)
* [Generate CPU, Memory & I/O report using SAR command](https://www.linuxtechi.com/generate-cpu-memory-io-report-sar-command/)
* [Howto install sar & ksar system activity info in centos and Fedora](https://www.unixmen.com/howto-install-sar-a-ksar-system-activity-info-in-centos-and-fedora/)
* [centos 下安装监控工具 sar,iostat](http://blog.csdn.net/bjbs_270/article/details/4639635)

# `traceroute`
* [[转]Traceroute网络排障实用指南（1）](http://www.cnblogs.com/ld1226/p/6202674.html)
* [[转]Traceroute网络排障实用指南（2）](http://www.cnblogs.com/ld1226/p/6202680.html)
* [从Traceroute看网络问题](https://www.qcloud.com/community/article/627525001490342814)

# DHCP
* [What is DHCP and how to configure DHCP server in Linux](https://linuxconfig.org/what-is-dhcp-and-how-to-configure-dhcp-server-in-linux)

# References
* [ping tracert 用法](https://yq.aliyun.com/articles/45783?spm=5176.8246799.0.0.46kHnu)

# monitor 监控
* [3 个简单、优秀的 Linux 网络监视器: `iftop` `nethogs` `vnstat`](https://zhuanlan.zhihu.com/p/30787331)

# `bmon`
* [bmon：Linux 下一个强大的网络带宽监视和调试工具](https://zhuanlan.zhihu.com/p/26307811)

# `nmap`
* [用 NMAP 探测操作系统](https://zhuanlan.zhihu.com/p/27655551)

# `ethtool`
* https://linuxhint.com/ethtool_commands_examples/
* [Linux LAN card: Find out full duplex / half speed or mode](https://www.cyberciti.biz/faq/howto-setup-linux-lan-card-find-out-full-duplex-half-speed-or-mode/)
* [Get maximum bandwidth of a Network Adapter](https://askubuntu.com/questions/171174/get-maximum-bandwidth-of-a-network-adapter)


# `iperf`
* [10Gbps network bandwidth test – Iperf tutorial](https://datapacket.com/blog/10gbps-network-bandwidth-test-iperf-tutorial/)

# `telnet`
## login without typing username and password
* [remote telnet without password](https://www.linuxquestions.org/questions/linux-newbie-8/remote-telnet-without-password-602707/)

```
#!/usr/bin/expect

spawn "telnet" "the.host.machine"

expect "Login:"
send "youruser\r"
expect "Password:"
send "yourpassword\r"
expect "Login successful"
interact
```

* [How to automate telnet session using Expect?](https://codeday.me/en/qa/20190306/7800.html)
* [How to automate telnet session using Expect?](https://stackoverflow.com/questions/11250564/how-to-automate-telnet-session-using-expect)
* https://github.com/aguther/example-telnet-expect/blob/master/telnet.sh
* [expect script to telnet into a router](https://www.linuxquestions.org/questions/programming-9/expect-script-to-telnet-into-a-router-822952/)

# `netcat`
* [How To Use Netcat to Establish and Test TCP and UDP Connections on a VPS](https://www.digitalocean.com/community/tutorials/how-to-use-netcat-to-establish-and-test-tcp-and-udp-connections-on-a-vps)
* [Why is “nc -l xxxx” not opening a port?](https://superuser.com/questions/455875/why-is-nc-l-xxxx-not-opening-a-port)
* [How to Simulate a TCP/UDP Client Using Netcat](https://ubidots.com/blog/how-to-simulate-a-tcpudp-client-using-netcat/)
* [Three ways to check whether a port is open on remote Linux system?](https://www.2daygeek.com/how-to-check-whether-a-port-is-open-on-the-remote-linux-system-server/)
* [How to Check Remote Ports are Reachable Using ‘nc’ Command](https://www.tecmint.com/check-remote-port-in-linux/)
* [How to Use Netcat Commands: Examples and Cheat Sheets](https://blogvaronis2.wpengine.com/netcat-commands/)

# `nmap`
* https://nmap.org/book/man.html