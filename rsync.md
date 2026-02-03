* [HOWTO - Using rsync to move a mountain of data](https://www.linux.com/blog/howto-using-rsync-move-mountain-data)
* [Linux下同步工具inotify+rsync使用详解](https://segmentfault.com/a/1190000002427568)

-----
* [rsync 同步文件重复拷贝问题](http://kodango.com/rsync-always-copy-files)
* [linux rsync 同步文件夹](http://wocclyl.blog.163.com/blog/static/4622350420109195222541/)
* [Ignore existing files or update only newer files with rsync](https://www.electrictoolbox.com/rsync-ignore-existing-update-newer/)
* [force rsync to overwrite files at destination even if they're newer](https://unix.stackexchange.com/questions/79678/force-rsync-to-overwrite-files-at-destination-even-if-theyre-newer)

* [Rsync (Remote Sync): 10 Practical Examples of Rsync Command in Linux](https://www.tecmint.com/rsync-local-remote-file-synchronization-commands/)
* [rsync同步时，删除目标目录比源目录多余文件的方法（--delete）](http://www.cnblogs.com/kevingrace/p/5766139.html)
* [What are the differences between the rsync delete options?](https://superuser.com/questions/156664/what-are-the-differences-between-the-rsync-delete-options)

# port
```
rsync -avreH --progress 'ssh -p Port' root@remoteip:/remotepath/ /localpath/
```

* [Rsync使用非ssh默认端口从远程服务器同步文件到本地](http://blog.csdn.net/donglynn/article/details/53997163)
* [rsync 端口更换(默认873)](http://www.jb51.net/article/18557.htm)

# `--remove-source-files`
* [RSYNC Does Not Delete Source Directories](https://superuser.com/questions/676671/rsync-does-not-delete-source-directories)

```
rsync -av --ignore-existing --remove-source-files source/ destination/ && \
rsync -av --delete `mktemp -d`/ source/ 
```

* [How to delete empty source directories when moving folders with rsync?](https://serverfault.com/questions/384110/how-to-delete-empty-source-directories-when-moving-folders-with-rsync)
* [Linux / Unix rsync: Delete Source File After Transfer](https://www.cyberciti.biz/faq/linux-unix-bsd-appleosx-rsync-delete-file-after-transfer/)
* [Move files and delete directories with rsync?](https://unix.stackexchange.com/questions/78375/move-files-and-delete-directories-with-rsync)
* [rsync delete files on sending side after transfer](https://stackoverflow.com/questions/24801243/rsync-delete-files-on-sending-side-after-transfer)

# filter
* [Complex includes/excludes with rsync](https://serverfault.com/questions/150269/complex-includes-excludes-with-rsync)
* [Using Rsync filter to include/exclude files](https://stackoverflow.com/questions/35364075/using-rsync-filter-to-include-exclude-files)
* [How to use Rsync to copy only specific subdirectories (same names in several directories)](https://stackoverflow.com/questions/15687755/how-to-use-rsync-to-copy-only-specific-subdirectories-same-names-in-several-dir)
* [How to copy all folders that contain a specific file](https://askubuntu.com/questions/988267/how-to-copy-all-folders-that-contain-a-specific-file)
* [rsync filter file rules for subpath](https://serverfault.com/questions/414358/rsync-filter-file-rules-for-subpath)
* [Rsync filter: copying one pattern only](https://unix.stackexchange.com/questions/2161/rsync-filter-copying-one-pattern-only)

# `--files-from`
* [How to rsync only a specific list of files?](https://stackoverflow.com/questions/16647476/how-to-rsync-only-a-specific-list-of-files)

# `--link-dest`

* [Time Machine-style Backups with rsync](https://samuelhewitt.com/blog/2018-06-05-time-machine-style-backups-with-rsync)

# Optimize
* [rsync的几种优化应用方案](http://blog.csdn.net/onlyforcloud/article/details/46971101)
* [rsync速度优化](http://www.huilog.com/?p=592)
* [rsync配置及优化](http://www.th7.cn/system/lin/201703/207610.shtml)
* [Optimizing rsync for transferring huge files quickly](https://serverfault.com/questions/386657/optimizing-rsync-for-transferring-huge-files-quickly)
* [Maximizing rsync performance and throughput - directly-connected gigabit servers](https://serverfault.com/questions/590230/maximizing-rsync-performance-and-throughput-directly-connected-gigabit-servers)
* [rsync增量传输大文件优化技巧](https://yq.aliyun.com/ziliao/65742)

----
* [How to troubleshoot latency between 2 linux hosts](https://serverfault.com/questions/445077/how-to-troubleshoot-latency-between-2-linux-hosts/445087#445087)


# Security
* [rsync配置安全优化](https://www.linuxea.com/968.html)

# Trouble-shooting
## rsync: connection unexpectedly closed (0 bytes received so far)

## mkstemp failed Operation not permitted
* [Rsync: mkstemp failed Operation not permitted](https://www.ixsystems.com/community/threads/rsync-mkstemp-failed-operation-not-permitted.43269/)
* [rsync to ftp - Operation not supported (95)](http://jotschi.de/2012/04/17/rsync-to-ftp-operation-not-supported-95/)

```
# mkdir -p /var/tmp/rsync
# rsync -rav --temp-dir=/var/tmp/rsync /tmp/somedata .
```

## Windows
* [How to use rsync from Windows PC to remote Linux server?](https://superuser.com/questions/300263/how-to-use-rsync-from-windows-pc-to-remote-linux-server)
* [Why hasn't rsync caught on in the Windows world? [closed]](https://serverfault.com/questions/35336/why-hasnt-rsync-caught-on-in-the-windows-world)

## protocol version mismatch -- is your shell clean?
* [protocol version mismatch -- is your shell clean?](https://serverfault.com/questions/267154/protocol-version-mismatch-is-your-shell-clean)