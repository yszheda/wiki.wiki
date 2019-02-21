* https://github.com/NVIDIA/nvidia-docker
* https://github.com/NVIDIA/libnvidia-container
* https://github.com/NVIDIA/nvidia-container-runtime

# References

* [Enabling GPUs in the Container Runtime Ecosystem](https://devblogs.nvidia.com/gpu-containers-runtime/)

* [NVIDIA Docker: GPU Server Application Deployment Made Easy](https://devblogs.nvidia.com/parallelforall/nvidia-docker-gpu-server-application-deployment-made-easy/)

```
$ docker inspect -f '{{index .Config.Labels "com.nvidia.volumes.needed"}}' nvidia/cuda
nvidia_driver
$ docker inspect -f '{{index .Config.Labels "com.nvidia.cuda.version"}}' nvidia/cuda
7.5
```

* [nvidia-docker vs nvidia-container-runtime #815](https://github.com/NVIDIA/nvidia-docker/issues/815)
* https://developer.nvidia.com/nvidia-container-runtime
* [深入理解 nvidia-docker2.0](https://www.opsdev.cn/post/nvidia-container-runtime.html)
* [nvidia-docker2在kubernetes上实践](https://www.opsdev.cn/post/nvidia-docker2.html)


# Install
* [Using GPU from a docker container?](https://stackoverflow.com/questions/25185405/using-gpu-from-a-docker-container)
* [Brainiarc7/nvidia-docker2-deploy-ubuntu-16.04LTS.md](https://gist.github.com/Brainiarc7/a8ab5f89494d053003454efc3be2d2ef)
* https://github.com/gw0/docker-debian-cuda/
* [使用nvidia-docker2](https://zhuanlan.zhihu.com/p/37519492)

# Trouble-shooting
## dial unix /var/lib/nvidia-docker/nvidia-docker.sock: connect: no such file or directory
查`/var/log/upstart/nvidia-docker.log`，发现是localhost没被正确解析：
```
/usr/bin/nvidia-docker-plugin | 2017/10/10 17:29:40 Loading NVIDIA unified memory
/usr/bin/nvidia-docker-plugin | 2017/10/10 17:29:40 Loading NVIDIA management library
/usr/bin/nvidia-docker-plugin | 2017/10/10 17:29:40 Discovering GPU devices
/usr/bin/nvidia-docker-plugin | 2017/10/10 17:29:44 Provisioning volumes at /var/lib/nvidia-docker/volumes
/usr/bin/nvidia-docker-plugin | 2017/10/10 17:29:44 Serving plugin API at /var/lib/nvidia-docker
/usr/bin/nvidia-docker-plugin | 2017/10/10 17:29:44 Serving remote API at localhost:3476
/usr/bin/nvidia-docker-plugin | 2017/10/10 17:29:45 Error: listen tcp: lookup localhost on 8.8.8.8:53: no such host
```

* https://github.com/NVIDIA/nvidia-docker/issues/105
* https://stackoverflow.com/questions/25372781/docker-error-var-run-docker-sock-no-such-file-or-directory

## nvcc not found
Use **devel** version
* [cuda 8.0 in docker: nvcc not found](https://devtalk.nvidia.com/default/topic/1016258/cuda-8-0-in-docker-nvcc-not-found/?offset=1)

## Failed to initialize NVML: Unknown Error
Set `NVIDIA_VISIBLE_DEVICES`

* https://github.com/NVIDIA/nvidia-docker/issues/786

## mount error: file creation failed: /var/lib/docker/overlay2/xxx/merged/usr/bin/nvidia-smi: file exists
Should not install nvidia driver inside the Docker image.

* https://github.com/NVIDIA/nvidia-docker/issues/748
* https://github.com/NVIDIA/nvidia-container-runtime/issues/44
* https://github.com/NVIDIA/nvidia-docker/issues/825
* https://github.com/NVIDIA/nvidia-docker/issues/588

## No CUDA inside container
`-e NVIDIA_DRIVER_CAPABILITIES=compute,utility`