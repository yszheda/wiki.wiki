* https://thoughtbot.com/upcase/videos/intro-to-ssh


* [“Add correct host key in known_hosts” / multiple ssh host keys per hostname?](https://serverfault.com/questions/321167/add-correct-host-key-in-known-hosts-multiple-ssh-host-keys-per-hostname)

# optimize login speed
* [ssh 连接很慢的解决办法](http://blog.csdn.net/ablo_zhou/article/details/5074887)
* [ssh 速度慢的问题](http://blog.csdn.net/huguohuan/article/details/6690346)
* [4 Ways to Speed Up SSH Connections in Linux](https://www.tecmint.com/speed-up-ssh-connections-in-linux/)

# login without password `ssh-copy-id`
```
ssh-copy-id user@my.server.com
```
* [How to enter ssh password using bash? [duplicate]](https://stackoverflow.com/questions/16928004/how-to-enter-ssh-password-using-bash)
* [How to automate SSH login with password?](https://serverfault.com/questions/241588/how-to-automate-ssh-login-with-password)
* [SSH免密码登录](https://my.oschina.net/aiguozhe/blog/33994)
* [Easiest way to copy ssh keys to another machine?](https://askubuntu.com/questions/4830/easiest-way-to-copy-ssh-keys-to-another-machine)

## port
```
ssh-copy-id "-p 8129 user@host"
```
* [Is it possible to run ssh-copy-id on port other than 22?](https://unix.stackexchange.com/questions/29401/is-it-possible-to-run-ssh-copy-id-on-port-other-than-22)

# embedded system
* [How to connect to ssh-server running on embedded linux without /etc/passwd?](https://unix.stackexchange.com/questions/147366/how-to-connect-to-ssh-server-running-on-embedded-linux-without-etc-passwd)
* [Adding ssh on embedded linux](https://unix.stackexchange.com/questions/43803/adding-ssh-on-embedded-linux)
* [How to check/adjust SSH server on embedded board](https://superuser.com/questions/745070/how-to-check-adjust-ssh-server-on-embedded-board)

# scp
## port
`-P`

* https://stackoverflow.com/questions/10341032/scp-with-port-number-specified

## only update
* [How to copy only new files using “scp” command?](https://unix.stackexchange.com/questions/105140/how-to-copy-only-new-files-using-scp-command)
* [scp without replacing existing files in the destination](https://unix.stackexchange.com/questions/14191/scp-without-replacing-existing-files-in-the-destination)


# X Window
* [CentOS - difference between ssh -X and startx, and starting a gui](https://superuser.com/questions/26356/centos-difference-between-ssh-x-and-startx-and-starting-a-gui/26415)
* [[SOLVED] xinit/startx through SSH?](https://bbs.archlinux.org/viewtopic.php?id=194064)
* [Startx over SSH](https://www.raspberrypi.org/forums/viewtopic.php?f=91&t=45135)
* [Startx via SSH questions.](https://www.linuxquestions.org/questions/linux-newbie-8/startx-via-ssh-questions-792751/)
* [Remote x-server with ssh -X](https://askubuntu.com/questions/175902/remote-x-server-with-ssh-x)
* [[ubuntu] startx over ssh](https://ubuntuforums.org/archive/index.php/t-1866578.html)
* [how to ssh and port forward X11](https://www.experts-exchange.com/questions/21277122/how-to-ssh-and-port-forward-X11.html)

# Run Command
* [Run / Execute Command Using SSH](https://www.cyberciti.biz/faq/unix-linux-execute-command-using-ssh/)
* [How can I run a program remotely via SSH but display locally](https://superuser.com/questions/123765/how-can-i-run-a-program-remotely-via-ssh-but-display-locally)
* [Using SSH to remotely start a process](https://serverfault.com/questions/36419/using-ssh-to-remotely-start-a-process)

## Heredoc
* [Is it possible to send a HEREDOC over ssh to a remote host from inside a script running locally?](https://unix.stackexchange.com/questions/187960/is-it-possible-to-send-a-heredoc-over-ssh-to-a-remote-host-from-inside-a-script)
* [SSH heredoc: bash prompt](https://stackoverflow.com/questions/13934280/ssh-heredoc-bash-prompt)

```
export CLIENT=me 

CMDS=$(cat <<CMD 
cd downloads/ 
read -e -p "Enter the path to the file: " FILEPATH 
echo \$FILEPATH 
eval FILEPATH="\$FILEPATH" 

echo "Downloading \$FILEPATH to $CLIENT" 
CMD 
) 

ssh localhost -t "$CMDS" 
```

# `ProxyJump` `ProxyCommand`

* [Bad owner or permissions on ssh config file](https://superuser.com/questions/1212402/bad-owner-or-permissions-on-ssh-config-file)

* [SSH ProxyCommand example: Going through one host to reach another server](https://www.cyberciti.biz/faq/linux-unix-ssh-proxycommand-passing-through-one-host-gateway-server/)

# [keystroke timing obfuscation](https://undeadly.org/cgi?action=article;sid=20230829051257)

* [Why does SSH send 100 packets per keystroke?](https://eieio.games/blog/ssh-sends-100-packets-per-keystroke/)

# SSH Tunnel

* [A Practical Guide to SSH Tunnels: Local and Remote Port Forwarding](https://labs.iximiuz.com/tutorials/ssh-tunnels)

# Trouble-shooting
## sshd re-exec requires execution with an absolute path
```
/etc/init.d/sshd restart
# or
service sshd restart
```

* [Why does sshd requires an absolute path?](https://unix.stackexchange.com/questions/109380/why-does-sshd-requires-an-absolute-path)

## cannot login with root

`/etc/ssh/sshd_config`:
```
PermitRootLogin
```

```
/etc/init.d/sshd restart
```

* [HOW DO I DISABLE SSH LOGIN FOR THE ROOT USER?](https://mediatemple.net/community/products/dv/204643810/how-do-i-disable-ssh-login-for-the-root-user)
* [How do I enable root login with ssh?](https://www.askdavetaylor.com/how_do_i_enable_root_login_with_ssh/)
* [SSH server root login](https://superuser.com/questions/1164775/ssh-server-root-login)

## key_load_public: No such file or directory
* [Can't SSH to any servers](https://serverfault.com/questions/677113/cant-ssh-to-any-servers)
* [SSH-Keygen “no such file or directory”](https://stackoverflow.com/questions/32910928/ssh-keygen-no-such-file-or-directory)
* [key_load_public: No such file or directory](https://unix.stackexchange.com/questions/296787/key-load-public-no-such-file-or-directory)
* [Force SSH Client To Use Given Private Key ( identity file )](https://www.cyberciti.biz/faq/force-ssh-client-to-use-given-private-key-identity-file/)
* [key_load_public: invalid format with scp or git clone on Ubuntu 15.10](https://askubuntu.com/questions/698997/key-load-public-invalid-format-with-scp-or-git-clone-on-ubuntu-15-10)

## ssh_exchange_identification: Connection closed by remote host
* [ [!]ssh_exchange_identification: Connection closed by remote host ](http://edoceo.com/notabene/ssh-exchange-identification)
* [ssh_exchange_identification: Connection closed by remote host under Git bash](https://stackoverflow.com/questions/10127818/ssh-exchange-identification-connection-closed-by-remote-host-under-git-bash)
* [ssh_exchange_identification: Connection closed by remote host (not using hosts.deny)](https://unix.stackexchange.com/questions/128894/ssh-exchange-identification-connection-closed-by-remote-host-not-using-hosts-d)

## Permission
* [Creating SSH keys for Gerrit and Hudson](https://stackoverflow.com/questions/3712443/creating-ssh-keys-for-gerrit-and-hudson/3712619#3712619)

## debug3: Incorrect RSA1 identifier

* [Could not load id_rsa as a RSA1 public key](https://stackoverflow.com/questions/13606363/could-not-load-id_rsa-as-a-rsa1-public-key)
* [SSH requires authentication with keys](https://unix.stackexchange.com/questions/239985/ssh-requires-authentication-with-keys)
* [SSH Public Key Authentication](https://superuser.com/questions/985031/ssh-public-key-authentication)
* [Trying to use RSA Keys to SSH into EC2, Getting: Incorrect RSA1 identifier… permission denied (public key)](https://stackoverflow.com/questions/12449626/trying-to-use-rsa-keys-to-ssh-into-ec2-getting-incorrect-rsa1-identifier-pe/15563793#15563793)
* [What's this SSH error about “incorrect RSA1 identifier” and “unspecified GSS failure”? [closed]](https://unix.stackexchange.com/questions/57637/whats-this-ssh-error-about-incorrect-rsa1-identifier-and-unspecified-gss-fai)
* [Could not load id_rsa as a RSA1 public key](https://stackoverflow.com/questions/13606363/could-not-load-id-rsa-as-a-rsa1-public-key)

## SSH Permission denied (publickey)
* https://help.github.com/articles/error-permission-denied-publickey/
* [Why do I get “Permission denied (publickey)” when trying to SSH from local Ubuntu to a Amazon EC2 server?](https://serverfault.com/questions/39733/why-do-i-get-permission-denied-publickey-when-trying-to-ssh-from-local-ubunt)
* [SSH Permission denied (publickey)](https://askubuntu.com/questions/311558/ssh-permission-denied-publickey)


* [ssh connection fails with and without rsa keys](https://askubuntu.com/questions/556440/ssh-connection-fails-with-and-without-rsa-keys)

## Bad owner or permissions on  ~/.ssh/config
```
chown $USER ~/.ssh/config
chmod 644 ~/.ssh/config
```

* [ssh returns “Bad owner or permissions on ~/.ssh/config”](https://serverfault.com/questions/253313/ssh-returns-bad-owner-or-permissions-on-ssh-config)