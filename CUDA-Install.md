* [NVIDIA Accelerated Linux Graphics Driver README and Installation Guide](http://us.download.nvidia.com/XFree86/Linux-x86_64/381.22/README/index.html)


* [Installing and testing CUDA in Ubuntu 14.04](https://askubuntu.com/questions/451672/installing-and-testing-cuda-in-ubuntu-14-04)
* [How can I install CUDA on Ubuntu 16.04?](https://askubuntu.com/questions/799184/how-can-i-install-cuda-on-ubuntu-16-04)
* [How to install NVIDIA.run?](https://askubuntu.com/questions/149206/how-to-install-nvidia-run)
* [Ubuntu 16.04 安装英伟达（Nvidia）显卡驱动](https://gist.github.com/dangbiao1991/7825db1d17df9231f4101f034ecd5a2b)
* [Ubuntu 16.04 安装 NVIDIA CUDA Toolkit 7.5](https://gist.github.com/dangbiao1991/2c895917ea888ce33af8c1c72444b7bf)
* [Ubuntu 16.04 nvidia安装](http://www.cnblogs.com/MimiSnowing/p/5655054.html)

# Driver List
* https://www.nvidia.com/Download/Find.aspx?lang=en-us

# Trouble shooting
## The system is running in low-graphics mode
* [Ubuntu更新出现 The system is running in low-graphics mode解决](http://blog.sina.com.cn/s/blog_66439a3e0101bnce.html)

## The driver installation is unable to locate the kernel source. Please make sure that the kernel source packages are installed and set up correctly. If you know that the kernel source packages are installed and set up correctly, you may pass the location of the kernel source with the '--kernel-source-path' flag.

```
sudo yum install epel-release
yum install --enablerepo=epel dkms
```

* https://stackoverflow.com/questions/38016466/installing-cuda-7-5-on-centos-7-unable-to-locate-the-kernel-source

## PAM authentication failed, cannot start X server

`/etc/pam.d/xserver`:

```
#%PAM-1.0
auth sufficient pam_rootok.so
#auth required pam_console.so
auth sufficient pam_permit.so
account sufficient pam_permit.so
session optional pam_keyinit.so force revoke
```

* [[SOLVED] CentOS 6.4: Cannot run startx as non-root user](https://www.centos.org/forums/viewtopic.php?t=4743)
* [PAM authentication failed, cannot start X server](https://listman.redhat.com/archives/pam-list/2001-December/msg00069.html)

## kernel: NVRM: API mismatch
* [解决Driver/library version mismatch](https://comzyh.com/blog/archives/967/)
### CentOS

```
yum erase kmod-nvidia nvidia-x11-drv
yum install kmod-nvidia nvidia-x11-drv
```

* http://centosfaq.org/centos/nvidia-error/

## NVIDIA(0): Failed to initialize the nvidia kernel module
* [(EE) NVIDIA(0): Failed to initialize the nvidia kernel module](https://www.linuxquestions.org/questions/slackware-14/ee-nvidia-0-failed-to-initialize-the-nvidia-kernel-module-250076/)

## nvidia-drm-priv.h linux/fence.h not found
* [375.39 has compile errors on Fedora 25 running 4.10.10 kernel targeting GTX1070](https://devtalk.nvidia.com/default/topic/1005455/375-39-has-compile-errors-on-fedora-25-running-4-10-10-kernel-targeting-gtx1070/)
* [Linux 4.9-git(rc1) - 375.10 build errors](https://devtalk.nvidia.com/default/topic/972761/linux-4-9-git-rc1-375-10-build-errors/)
* https://github.com/negativo17/nvidia-driver/issues/19#issuecomment-294179636
* [Unable to install Nvidia driver *linux-x86_64-378.13 on kernel 4.10.10-200.fc25.x86_64](https://devtalk.nvidia.com/default/topic/1005246/linux/unable-to-install-nvidia-driver-linux-x86_64-378-13-on-kernel-4-10-10-200-fc25-x86_64/)
* https://pleiades.ucsc.edu/hyades/DKMS_on_CentOS_7

* [Unable to install driver 375.66 on CentOS 7](https://devtalk.nvidia.com/default/topic/1012901/unable-to-install-driver-375-66-on-centos-7/?offset=5)
* [Heads up: 375.26 build breaks after recent commits to kernel](https://devtalk.nvidia.com/default/topic/982667/heads-up-375-26-build-breaks-after-recent-commits-to-kernel/)
* http://rglinuxtech.com/?p=1834
* [Nvidia proprietary driver compile fail on kernels >4.9.x - patch.](https://forums-archive.eveonline.com/default.aspx?g=posts&t=510830)



* [CUDA 8 downgrades the driver 384.59 to 375.26](https://devtalk.nvidia.com/default/topic/1021752/cuda-setup-and-installation/cuda-8-downgrades-the-driver-384-59-to-375-26/)

## NVRM: RmInitAdapter failed
* [NVRM: RmInitAdapter failed](https://stackoverflow.com/questions/46107222/nvrm-rminitadapter-failed)
* [NVRM: RmInitAdapter failed! with Gigabyte GTX 750 on Kubuntu and Arch](https://devtalk.nvidia.com/default/topic/776693/nvrm-rminitadapter-failed-with-gigabyte-gtx-750-on-kubuntu-and-arch/)
* [GTX 1080 Throwing Bad TLP PCIe Bus Errors](https://forums.geforce.com/default/topic/957456/geforce-drivers/gtx-1080-throwing-bad-tlp-pcie-bus-errors/post/4969345/#4969345)

## [Debian]Can't locate InstallUtils.pm in @INC (you may need to install the InstallUtils module)
* [Can't locate InstallUtils.pm in @INC](https://devtalk.nvidia.com/default/topic/983777/cuda-setup-and-installation/can-t-locate-installutils-pm-in-inc/)
* [CUDA 8.0 on Debian](https://devtalk.nvidia.com/default/topic/968656/cuda-8-0-on-debian/)
* [Install CUDA on Debian](https://devtalk.nvidia.com/default/topic/992023/install-cuda-on-debian/)

```
unpack .run file ./cuda*.run –tar mxvf
copy InstallUtils.pm to /usr/lib/x86_64-linux-gnu/perl-base
export $PERL5LIB
```

## [Debian, gcc6, CUDA8] Unsupported compiler
* [CUDA incompatible with my gcc version](https://stackoverflow.com/questions/6622454/cuda-incompatible-with-my-gcc-version)
* https://www.udacity.com/wiki/cs344/troubleshoot-gcc47

```
sudo update-alternatives --install /usr/bin/gcc gcc /usr/local/bin/gcc-5.4.0 60 --slave /usr/bin/g++ g++ /usr/local/bin/g++-5.4.0
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 40 --slave /usr/bin/g++ g++ /usr/bin/g++-6
sudo update-alternatives --config gcc
```

## PREEMPT_RT kernel

* [[!] Real Time Kernel On Nvidia Jetson TX2](http://www.numerickly.com/2018/12/30/real-time-kernel-on-nvidia-jetson-tx2/)
* [[!] Building a real-time kernel for the Nvidia Jetson TK1](https://www.jann.cc/2015/05/18/peempt_rt_for_the_nvidia_jetson_tk1.html)
* [Realtime Preemption](https://elinux.org/Realtime_Preemption)
* [Real-time GPU computing with RT PREEMPT](https://elinux.org/Real-time_GPU_computing_with_RT_PREEMPT)

* https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=883793

* https://www.concurrent-rt.com/products/gpu-workbench/
* https://rt.wiki.kernel.org/index.php/RT_NvidiaGraphicsDriver
* https://www.cs.unc.edu/~anderson/projects/rtgpu.html

* https://github.com/ApolloAuto/apollo/issues/1872
* [ubuntu14.04下安装apollo-kernel和N卡驱动.md](https://note.youdao.com/ynoteshare1/index.html?id=f1f44a10594d9134281b917e3923a3e4&type=note#/)
* [Nvidia 340.107 and real-time kernel](https://www.linuxquestions.org/questions/slackware-14/nvidia-340-107-and-real-time-kernel-4175645485/)
* [the better distro kernel](https://liquorix.net/)
* [Linux realtime kernel + NVIDIA drivers](https://forum.level1techs.com/t/linux-realtime-kernel-nvidia-drivers/137427)
* [Problem installing Nvidia driver on a real time kernel](https://forum.linuxcnc.org/38-general-linuxcnc-questions/36176-problem-installing-nvidia-driver-on-a-real-time-kernel)
* https://www.quora.com/Is-anyone-using-GPUs-for-real-time-computer-vision-or-image-processing

* [NVidia Driver 295.20 and the RT-Preempt Patch](http://www.clemensrabe.com/linux/nvidia-driver-295-20-and-the-rt-preempt-patch)

* https://devtalk.nvidia.com/default/topic/1045608/jetson-agx-xavier/xavier-preempt-rt-patch/
* https://devtalk.nvidia.com/default/topic/777636/simply-impossible-to-use-an-nvidia-card-on-a-real-time-kernel-no-musician-can-use-nvidia-/
* https://devtalk.nvidia.com/default/topic/1042378/jetson-agx-xavier/preempt-rt-patch-on-jetson-kernel/
* https://devtalk.nvidia.com/default/topic/1030560/jetson-tx2/how-can-i-take-a-preempt_rt-patch-to-kernel-on-tx2-/


* https://github.com/christianjann/L4T_PREEMPT_RT
* https://github.com/kozyilmaz/nvidia-jetson-rt


* [HOWTO setup Linux with PREEMPT_RT properly](https://wiki.linuxfoundation.org/realtime/documentation/howto/applications/preemptrt_setup)
* [HOWTO build a simple RT application](https://wiki.linuxfoundation.org/realtime/documentation/howto/applications/application_base)
* [Scheduling - Policy and Priority](https://wiki.linuxfoundation.org/realtime/documentation/technical_basics/sched_policy_prio/start)
* [Memory for Real-time Applications](https://wiki.linuxfoundation.org/realtime/documentation/howto/applications/memory#memory_locking)

### archlinux
* https://aur.archlinux.org/packages/linux-rt/
* https://aur.archlinux.org/packages/nvidia-rt/
* [[RESOLVED] linux-rt > linux-rt-lts > nvidia-rt > nvidia-rt-lts](https://bbs.archlinux.org/viewtopic.php?id=226516)
* [nvidia-dkms not working along with linux-rt](https://bbs.archlinux.org/viewtopic.php?id=222958)
* [linux-rt and NVIDIA](https://bbs.archlinux.org/viewtopic.php?id=135164)

### manjaro
* https://github.com/manjaro/packages-community/issues/367
* https://github.com/manjaro/packages-community/issues/195

### gentoo
* [Real Time preemption patched kernel and NVIDIA drivers](https://forums.gentoo.org/viewtopic-t-814331-start-0.html)

### apollo
* https://github.com/ApolloAuto/apollo-kernel

* https://github.com/torvalds/linux/blob/master/kernel/sched/sched.h
* https://github.com/torvalds/linux/blob/master/kernel/sched/completion.c