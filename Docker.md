# document
* https://yeasy.gitbooks.io/docker_practice
* https://github.com/widuu/chinese_docker
* https://docs.docker.com
* https://joshhu.gitbooks.io/docker_theory_install/content/index.html
* https://joshhu.gitbooks.io/dockercommands/content/
* http://yuedu.baidu.com/ebook/d817967416fc700abb68fca1

# Internal
* https://www.opencontainers.org/

* [dockerd vs docker-containerd vs docker-runc vs docker-containerd-ctr vs docker-containerd-shim](https://stackoverflow.com/questions/46649592/dockerd-vs-docker-containerd-vs-docker-runc-vs-docker-containerd-ctr-vs-docker-c)

* [Docker, Containerd & Standalone Runtimes — Here’s What You Should Know](https://hackernoon.com/docker-containerd-standalone-runtimes-heres-what-you-should-know-b834ef155426)

* [WHAT IS CONTAINERD ?](https://blog.docker.com/2017/08/what-is-containerd-runtime/)
* [Docker、Containerd、RunC...：你应该知道的所有](https://www.infoq.cn/article/2017%2F02%2FDocker-Containerd-RunC)





# file copy #
* http://blog.e3rp4y.me/2014/05/23/copy-file-from-host-to-docker/
* http://xiaorui.cc/2015/04/12/docker%E5%AE%B9%E5%99%A8%E5%92%8C%E4%B8%BB%E6%9C%BA%E5%A6%82%E4%BD%95%E4%BA%92%E7%9B%B8%E6%8B%B7%E8%B4%9D%E4%BC%A0%E8%BE%93%E6%96%87%E4%BB%B6/



# network #
* https://yeasy.gitbooks.io/docker_practice/content/network/port_mapping.html
* https://github.com/widuu/chinese_docker/blob/master/userguide/dockerlinks.md
* http://stackoverflow.com/questions/23810845/i-cant-get-docker-containers-to-access-the-internet
* http://memoryboxes.github.io/blog/2014/12/08/dockerzhong-de-wang-luo/

## tcpdump ##
* http://jerrygamblin.com/2016/05/28/a-docker-container-to-capture-all-traffic-from-host/

# nester #
* https://github.com/jpetazzo/nsenter/issues/25

# linux namespace #
* https://blog.yadutaf.fr/2013/12/22/introduction-to-linux-namespaces-part-1-uts/
* http://blog.lucode.net/linux/intro-Linux-namespace-1.html
* http://crosbymichael.com/creating-containers-part-1.html
* http://unix.stackexchange.com/questions/183717/whats-a-uts-namespace

# Save vs. Export
* Save: persist an image (not a container)
* Export: persist a container (not an image)
* [Difference between save and export in Docker](http://tuhrig.de/difference-between-save-and-export-in-docker/)
* [What is the difference between save and export in Docker?](https://stackoverflow.com/questions/22655867/what-is-the-difference-between-save-and-export-in-docker)
* [Docker image vs container](https://stackoverflow.com/questions/23735149/docker-image-vs-container)

```
docker commit <container-id> <image-name>
```

# Commit
* https://docs.docker.com/engine/reference/commandline/commit/


# Change `/var/lib/docker` folder
* [How to move docker's default /var/lib/docker to another directory on Ubuntu/Debian Linux](https://linuxconfig.org/how-to-move-docker-s-default-var-lib-docker-to-another-directory-on-ubuntu-debian-linux)
* [How To Change Docker Data Folder Configuration](https://medium.com/@ibrahimgunduz34/how-to-change-docker-data-folder-configuration-33d372669056)

# log
* [Where is the Docker daemon log?](https://stackoverflow.com/questions/30969435/where-is-the-docker-daemon-log)

```
sudo journalctl -fu docker.service
```

# chown #
* http://chenxiaoyu.org/2014/12/26/docker-volume-chown.html

# daemon #
* http://stackoverflow.com/questions/26137834/starting-docker-as-daemon-on-ubuntu

# locale #
* https://blogs.oracle.com/sakshijain/entry/the_problem_of_setting_locale
* http://blog.csdn.net/evils798/article/details/8092864
* https://github.com/abevoelker/docker-ubuntu-locale
* http://jaredmarkell.com/docker-and-locales/
* http://stackoverflow.com/questions/28405902/how-to-set-the-locale-inside-a-docker-container

# continue / pause #
* http://stackoverflow.com/questions/21928691/how-to-continue-a-docker-which-is-exited
* http://stackoverflow.com/questions/16047960/can-i-suspend-and-then-resume-docker-container

# ssh #
* http://stackoverflow.com/questions/18136389/using-ssh-keys-inside-docker-container
* https://hub.docker.com/r/pocesar/docker-git-deploy/~/dockerfile/
* [Dockerize an SSH service](https://docs.docker.com/engine/examples/running_ssh_service/)

# Clean containers / images
* [How to remove old Docker containers](https://stackoverflow.com/questions/17236796/how-to-remove-old-docker-containers)

```
docker container prune
```

```
docker system prune
```


# inspect #
* https://docs.docker.com/engine/reference/commandline/inspect/
* https://golang.org/pkg/text/template/
* http://stackoverflow.com/questions/30646242/docker-inspect-format-retrieve-port-mapping
* http://stackoverflow.com/questions/30342796/how-to-get-env-variable-when-doing-docker-inspect/30353018#30353018

# mem / cpu limit #
* https://docs.docker.com/engine/reference/run/
* http://dl528888.blog.51cto.com/2382721/1659972

# gc #
* https://github.com/spotify/docker-gc

# signal #
* http://stackoverflow.com/questions/30775628/docker-how-to-send-a-signal-from-one-running-container-to-another-one
* http://stackoverflow.com/questions/25687131/how-to-send-signal-to-program-run-in-a-docker-container
* http://jpetazzo.github.io/2014/06/23/docker-ssh-considered-evil/
* https://docs.docker.com/engine/reference/commandline/kill/

# etcd #
* https://yeasy.gitbooks.io/docker_practice/content/etcd/etcdctl.html
* [!]https://segmentfault.com/a/1190000000730186

# GUI / TUI
* [Can you run GUI apps in a docker container?](https://stackoverflow.com/questions/16296753/can-you-run-gui-apps-in-a-docker-container)
* [Docker Containers on the Desktop](https://blog.jessfraz.com/post/docker-containers-on-the-desktop/)


# `docker-compose`
## uses an image, skipping
* [uses an image, skipping (docker-compose)](https://stackoverflow.com/questions/47615495/uses-an-image-skipping-docker-compose)

```
docker-compose up
```

```
docker-compose up --force-recreate
```

# Image
## nginx
* https://www.digitalocean.com/community/tutorials/how-to-run-nginx-in-a-docker-container-on-ubuntu-14-04

## openresty
* https://github.com/ficusio/openresty
* https://hub.docker.com/r/ficusio/openresty/
* http://sinle.me/2016/01/24/%E8%AE%B0%E5%BD%95%E7%94%A8Docker%E5%88%9B%E5%BB%BA%E4%B8%80%E6%95%B4%E5%A5%97%20php7+lumen+mysql5.7+openresty%20%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83/
* https://joway.wang/posts/docker/2016-06-11-OpenResty%E6%8A%98%E8%85%BE%E5%B0%8F%E8%AE%B0.html

## windows
* https://stefanscherer.github.io/run-linux-and-windows-containers-on-windows-10/
* https://www.infoq.com/news/2016/10/windows-server-2016-docker
* http://www.cnblogs.com/kubishishu/p/5450720.html
* https://msdn.microsoft.com/virtualization/windowscontainers/containers_welcome
* https://msdn.microsoft.com/en-us/virtualization/windowscontainers/deployment/system_requirements
* https://forums.docker.com/t/unknown-blob-when-pulling-microsoft-nanoserver/20291/4
* https://hub.docker.com/r/microsoft/nanoserver/

## redis
* http://dockone.io/article/180
* https://docs.docker.com/engine/examples/running_redis_service/
* http://stackoverflow.com/questions/21723691/using-redis-and-mysql-with-docker-container
* http://debugo.com/containerized-mysql-redis/

* https://segmentfault.com/a/1190000004353368
* http://www.lxy520.net/2015/10/20/docker/

* https://github.com/Grokzen/docker-redis-cluster
* https://github.com/AliyunContainerService/redis-cluster
* https://github.com/dockerfile/redis

## octopress
* http://stackoverflow.com/questions/32560047/dockerization-of-octopress-with-alpine-linux

## android dev
* https://hub.docker.com/r/ksoichiro/android/~/dockerfile/
* https://github.com/bitrise-docker/bitrise-base/blob/master/Dockerfile
* https://github.com/bitrise-docker/android/blob/master/Dockerfile
* https://github.com/bitrise-docker/android-ndk/blob/master/Dockerfile

## mac
* http://stackoverflow.com/questions/35969414/couldnt-connect-to-docker-daemon-on-mac-os-x
* https://docs.docker.com/docker-for-mac/

# Trouble-shooting #
## shm: device or resource busy ##
* http://niusmallnan.com/2016/12/27/docker-device-resource-busy/
## net/http: TLS handshake timeout
* https://stackoverflow.com/questions/41070528/docker-push-net-http-tls-handshake-timeout
## `ifconfig` not found
* https://serverfault.com/questions/613528/why-isnt-ifconfig-available-in-ubuntu-docker-container
## /bin/sh: 1: source: not found #
* http://stackoverflow.com/questions/20635472/using-the-run-instruction-in-a-dockerfile-with-source-does-not-work
* http://stackoverflow.com/questions/13702425/source-command-not-found-in-sh-shell
## luarocks in Alpine
* https://hub.docker.com/r/anibali/lua/
* https://hub.docker.com/r/zot24/openresty-luarocks/
## pip
* [Can't install pip packages inside a docker container with Ubuntu](https://stackoverflow.com/questions/28668180/cant-install-pip-packages-inside-a-docker-container-with-ubuntu)
## unable to prepare context: unable to evaluate symlinks in context path
* [linux docker 安装 unable to prepare context: unable to evaluate symlinks in Docker](http://chuichuige.iteye.com/blog/2407284)
## Permission denied mounting host directory
* host path每一级目录需要x权限

## `source`
* [How to .bashrc for root in Docker](https://stackoverflow.com/questions/37284667/how-to-bashrc-for-root-in-docker/37286648)
* https://github.com/docker/for-linux/issues/395
* [Difference between environment in Dockerfile RUN and interactive shell on a running container?](https://stackoverflow.com/questions/29021704/difference-between-environment-in-dockerfile-run-and-interactive-shell-on-a-runn)
* [$BASH_ENV does not seem to be sourced](https://github.com/circleci/circleci-docs/issues/1650)
* [Sourcing $BASH_ENV in an Alpine docker image](https://discuss.circleci.com/t/sourcing-bash-env-in-an-alpine-docker-image/20084)
* [Why are environment variables different with `bash -c`](https://serverfault.com/questions/816709/why-are-environment-variables-different-with-bash-c)

## ptrace Operation not permitted docker
`--cap-add=SYS_PTRACE`

* [gdb in docker container returns “ptrace: Operation not permitted.”](https://stackoverflow.com/questions/42029834/gdb-in-docker-container-returns-ptrace-operation-not-permitted)

```
docker run --cap-add=SYS_PTRACE --security-opt seccomp=unconfined
```