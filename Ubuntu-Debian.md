* https://wiki.debian.org/Multiarch/HOWTO

# Trouble shooting
## Sub-process /usr/bin/dpkg returned an error code
* [“E: Sub-process /usr/bin/dpkg returned an error code (1) ” What does this mean?](https://unix.stackexchange.com/questions/139586/e-sub-process-usr-bin-dpkg-returned-an-error-code-1-what-does-this-mean)
* [E: Sub-process /usr/bin/dpkg returned an error code (1) 解决方案](http://www.cnblogs.com/eddy-he/archive/2012/06/20/2555918.html)

## W: There is no public key available for the following key IDs
```
sudo apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 3B4FE6ACC0B21F32
sudo apt-get update
```

* [“no public key available” while upgrading using update-manager](https://askubuntu.com/questions/520718/no-public-key-available-while-upgrading-using-update-manager)

## software package version
```
dpkg -l | grep '^ii' | grep <>
```

* [How can I find the version number of an installed package via dpkg?](https://askubuntu.com/questions/15452/how-can-i-find-the-version-number-of-an-installed-package-via-dpkg)
* [How do I list all installed packages with specific version numbers?](https://askubuntu.com/questions/347555/how-do-i-list-all-installed-packages-with-specific-version-numbers)

## mount: wrong fs type, bad option, bad superblock
* [mount: wrong fs type, bad option, bad superblock](https://unix.stackexchange.com/questions/315063/mount-wrong-fs-type-bad-option-bad-superblock)
* [Why do I get “wrong fs type, bad option, bad superblock” error?](https://askubuntu.com/questions/525243/why-do-i-get-wrong-fs-type-bad-option-bad-superblock-error/525246)
* [mount: wrong fs type, bad option, bad superblock on . .](https://askubuntu.com/questions/523178/mount-wrong-fs-type-bad-option-bad-superblock-on)

## lightdm
```
[+474.68s] DEBUG: Session pid=2060: Continue authentication
[+474.93s] DEBUG: Session pid=3069: Authentication complete with return value 0: Success
[+474.93s] DEBUG: Session pid=2060: Authenticate result for user linaro: Success
[+474.93s] DEBUG: Session pid=2060: User linaro authorized
[+474.96s] DEBUG: Session pid=2060: Greeter requests session gnome-shell
[+474.96s] DEBUG: Seat: Failed to find session configuration gnome-shell
[+474.96s] DEBUG: Seat: Can't find session 'gnome-shell'
[+474.96s] DEBUG: Session pid=2060: Greeter start authentication for linaro
[+474.96s] DEBUG: Session pid=3069: Sending SIGTERM
[+474.96s] DEBUG: Session pid=3082: Started with service 'lightdm', username 'linaro'
[+474.96s] DEBUG: Session pid=3069: Terminated with signal 15
[+474.96s] DEBUG: Seat: Session stopped
[+474.96s] WARNING: Error using VT_GETSTATE on /dev/console: Inappropriate ioctl for device
[+475.00s] DEBUG: Session pid=3082: Got 1 message(s) from PAM
[+475.00s] DEBUG: Session pid=2060: Prompt greeter with 1 message(s)
```

* [How do I change the default session for when using auto-logins?](https://askubuntu.com/questions/62833/how-do-i-change-the-default-session-for-when-using-auto-logins)
### login
* `rm ~/.Xauthority`
* [lightdm登录重复循环](http://forum.ubuntu.com.cn/viewtopic.php?f=77&t=386091)
* [How To Re-Install Xorg Xserver Completely In Ubuntu](https://www.computersnyou.com/4945/re-install-xorg-xserver-completely-ubuntu/)
* [lightdm failed to start session; user folder requesting Gnome](https://askubuntu.com/questions/501702/lightdm-failed-to-start-session-user-folder-requesting-gnome)

### failed to start session
* [How To Fix Failed To Start Session At Ubuntu Login](http://sourcedigit.com/16407-how-to-fix-failed-to-start-session-at-ubuntu-login/)
* [“Failed to start session” after interrupted upgrade to 14.04](https://askubuntu.com/questions/450567/failed-to-start-session-after-interrupted-upgrade-to-14-04)
* [Failed to start session after upgrade to 14.04](https://ubuntuforums.org/showthread.php?t=2217895)
* [“Failed to start session” for main and guest accounts [duplicate]](https://askubuntu.com/questions/912621/failed-to-start-session-for-main-and-guest-accounts)

### user-session
* [ Topic: (SOLVED) LightDM Default Session and x-session-manager setup](http://vsido.org/index.php?topic=852.0)

## ioctl VT_GETSTATE: Inappropriate ioctl for device
* [How to enable display of framebuffer images (e.g. in w3m, fbi) within byobu (pts)?](https://askubuntu.com/questions/387678/how-to-enable-display-of-framebuffer-images-e-g-in-w3m-fbi-within-byobu-pts)

## [apt] GPG error “NO_PUBKEY”
* [How do I fix the GPG error “NO_PUBKEY”?](https://askubuntu.com/questions/13065/how-do-i-fix-the-gpg-error-no-pubkey)

```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys <PUBKEY>
sudo apt-get update
```