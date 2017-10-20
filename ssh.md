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