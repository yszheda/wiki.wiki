* [Installing and testing CUDA in Ubuntu 14.04](https://askubuntu.com/questions/451672/installing-and-testing-cuda-in-ubuntu-14-04)
* [How can I install CUDA on Ubuntu 16.04?](https://askubuntu.com/questions/799184/how-can-i-install-cuda-on-ubuntu-16-04)
* [How to install NVIDIA.run?](https://askubuntu.com/questions/149206/how-to-install-nvidia-run)
* [Ubuntu 16.04 安装英伟达（Nvidia）显卡驱动](https://gist.github.com/dangbiao1991/7825db1d17df9231f4101f034ecd5a2b)
* [Ubuntu 16.04 安装 NVIDIA CUDA Toolkit 7.5](https://gist.github.com/dangbiao1991/2c895917ea888ce33af8c1c72444b7bf)
* [Ubuntu 16.04 nvidia安装](http://www.cnblogs.com/MimiSnowing/p/5655054.html)

# Trouble shooting
## The system is running in low-graphics mode
* [Ubuntu更新出现 The system is running in low-graphics mode解决](http://blog.sina.com.cn/s/blog_66439a3e0101bnce.html)

## The driver installation is unable to locate the kernel source. Please make sure that the kernel source packages are installed and set up correctly. If you know that the kernel source packages are installed and set up correctly, you may pass the location of the kernel source with the '--kernel-source-path' flag.

```
sudo yum install epel-release
yum install --enablerepo=epel dkms
```

* https://stackoverflow.com/questions/38016466/installing-cuda-7-5-on-centos-7-unable-to-locate-the-kernel-source