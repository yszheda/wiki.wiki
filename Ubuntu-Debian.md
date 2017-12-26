# Trouble shooting
## Sub-process /usr/bin/dpkg returned an error code
* [“E: Sub-process /usr/bin/dpkg returned an error code (1) ” What does this mean?](https://unix.stackexchange.com/questions/139586/e-sub-process-usr-bin-dpkg-returned-an-error-code-1-what-does-this-mean)
* [E: Sub-process /usr/bin/dpkg returned an error code (1) 解决方案](http://www.cnblogs.com/eddy-he/archive/2012/06/20/2555918.html)

## ubuntu W: There is no public key available for the following key IDs
```
sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 3B4FE6ACC0B21F32
sudo apt-get update
```

* [“no public key available” while upgrading using update-manager](https://askubuntu.com/questions/520718/no-public-key-available-while-upgrading-using-update-manager)