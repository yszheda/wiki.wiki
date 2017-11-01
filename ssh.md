* [“Add correct host key in known_hosts” / multiple ssh host keys per hostname?](https://serverfault.com/questions/321167/add-correct-host-key-in-known-hosts-multiple-ssh-host-keys-per-hostname)

# login without password
* [SSH免密码登录](https://my.oschina.net/aiguozhe/blog/33994)

# embedded system
* [How to connect to ssh-server running on embedded linux without /etc/passwd?](https://unix.stackexchange.com/questions/147366/how-to-connect-to-ssh-server-running-on-embedded-linux-without-etc-passwd)
* [Adding ssh on embedded linux](https://unix.stackexchange.com/questions/43803/adding-ssh-on-embedded-linux)
* [How to check/adjust SSH server on embedded board](https://superuser.com/questions/745070/how-to-check-adjust-ssh-server-on-embedded-board)

# scp
## port
`-P`

* https://stackoverflow.com/questions/10341032/scp-with-port-number-specified

# Trouble-shooting
## sshd re-exec requires execution with an absolute path
```
/etc/init.d/sshd restart
# or
service sshd restart
```

* [Why does sshd requires an absolute path?](https://unix.stackexchange.com/questions/109380/why-does-sshd-requires-an-absolute-path)

## cannot login with root
* [HOW DO I DISABLE SSH LOGIN FOR THE ROOT USER?](https://mediatemple.net/community/products/dv/204643810/how-do-i-disable-ssh-login-for-the-root-user)
* [How do I enable root login with ssh?](https://www.askdavetaylor.com/how_do_i_enable_root_login_with_ssh/)
* [SSH server root login](https://superuser.com/questions/1164775/ssh-server-root-login)

## key_load_public: No such file or directory
* [Can't SSH to any servers](https://serverfault.com/questions/677113/cant-ssh-to-any-servers)
* [SSH-Keygen “no such file or directory”](https://stackoverflow.com/questions/32910928/ssh-keygen-no-such-file-or-directory)
* [key_load_public: No such file or directory](https://unix.stackexchange.com/questions/296787/key-load-public-no-such-file-or-directory)
* [Force SSH Client To Use Given Private Key ( identity file )](https://www.cyberciti.biz/faq/force-ssh-client-to-use-given-private-key-identity-file/)

## ssh_exchange_identification: Connection closed by remote host
* [ [!]ssh_exchange_identification: Connection closed by remote host ](http://edoceo.com/notabene/ssh-exchange-identification)