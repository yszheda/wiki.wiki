* [Beej's Guide to Network Programming](http://beej.us/guide/bgnet/html/)
* [Beej's Guide to Network Programming 简体中文版](http://beej-zhcn.netdpi.net/)

* [Socket programming](https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_72/rzab6/rzab6soxoverview.htm)

# `select`
* [linux C++ socket select loop](https://stackoverflow.com/questions/25888914/linux-c-socket-select-loop)
* [Why does FD_ISSET return true after select()](https://stackoverflow.com/questions/14485517/why-does-fd-isset-return-true-after-select)

# `poll`
* [Using poll() instead of select()](https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_74/rzab6/poll.htm)

* https://linux.die.net/man/2/poll

---

* [Multiplexed I/0 with poll()](https://sites.google.com/site/rajboston1051/select/select-and-poll)
* [Multiplexed I/0 with poll()](https://www.linuxtoday.com/blog/multiplexed-i0-with-poll.html)

## The Problem with select()

```
int select(int numfd, fd_set * readfds, fd_set * writefds,
           fd_set * exceptfds, struct timeval * tv);
```

> The performance of `select()` is directly related to the value of the file descriptors being monitored. No other Linux system call depends on file descriptors' values. (The number of file descriptors monitored would be a more natural characteristic for performance to depend on.) As a specific example of this, `select()` performs very poorly once the file descriptors get large.

> If `fd_set` were actually enlarged, each `fd_set` structure would measure at least 12K in size! Needless to say, handling `fd_set` structures of that size would have a noticeable performance impact!


```
int poll(struct pollfd *ufds, unsigned int nfds, int timeout);

struct pollfd {
    int fd;          /* file descriptor */
    short events;    /* requested events */
    short revents;   /* returned events */
};
```

> The number of `struct pollfd` items passed to it is going to have an effect on performance, which is reasonable, since the amount of work the system call is doing is directly related to the number of items in that array. However, the value of the individual file descriptors has no effect. This is a major win for `poll()` over `select()`.

> The other advantage to `poll()` is that the largest file descriptor it can handle is limited by the size of an `int`, not by the size of another structure (such as an `fd_set`). This lets `poll()` work with Linux kernels that allow hundreds of thousands of file descriptors per process, which is extremely useful in some cases.

## Pipes

> Linux considers writing to a pipe with no readers a pretty serious matter, since data could get lost. Rather then let a process blithely ignore error codes from `write()` and go about its business, Linux sends the process a signal called `SIGPIPE`. Unless the process has specifically asked to handle the `SIGPIPE` signal, Linux kills the process. The `Broken pipe` message is from the shell, which is telling you that the process died because of a broken pipe.

---