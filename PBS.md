* https://github.com/adaptivecomputing/torque
* http://www.adaptivecomputing.com/support/documentation-index/

---------
* [Running a Job on HPC using PBS](https://hpcc.usc.edu/support/documentation/running-a-job-on-the-hpcc-cluster-using-pbs/)
* [How to create a two node cluster for Ubuntu 12.04?](https://askubuntu.com/questions/418829/how-to-create-a-two-node-cluster-for-ubuntu-12-04)
* [PORTABLE BATCH SYSTEM (PBS) MINI-HOWTO](http://dcwww.camd.dtu.dk/pbs.html)
* [Differences/Advantages of SLURM vs. TORQUE?](https://www.reddit.com/r/HPC/comments/5go1vr/differencesadvantages_of_slurm_vs_torque/)
* [Torque安装部署方法](http://blog.csdn.net/jiayanhui2877/article/details/8230441)
* [[转载]PBS torque安装经验。](http://blog.sciencenet.cn/blog-548899-720364.html)
* https://linux.die.net/man/1/qsub-torque
* [Submitting a Batch Job in PBS](https://docs.loni.org/wiki/Submitting_a_Batch_Job_in_PBS)
* [Transitioning to SLURM from Moab/Torque](https://sites.google.com/a/case.edu/hpc-upgraded-cluster/slurm-cluster-commands)

# GPU
* [[!] Setting up Torque (PBS) for GPU job scheduling](https://gehrcke.de/2013/09/setting-up-torque-pbs-for-gpu-job-scheduling/)
* http://docs.adaptivecomputing.com/torque/4-0-2/Content/topics/3-nodes/NVIDIAGPGPUs.htm
* [Chapter N Accelerators](http://docs.adaptivecomputing.com/torque/6-1-1/adminGuide/Content/topics/moabWorkloadManager/topics/accelerators/acceleratorsOverview.htm)
* http://docs.adaptivecomputing.com/torque/6-1-1/adminGuide/help.htm#topics/moabWorkloadManager/topics/accelerators/nvidiaGpus.htm
* http://docs.adaptivecomputing.com/torque/6-1-1/adminGuide/help.htm#topics/moabWorkloadManager/topics/accelerators/schedulingGpus.htm
* http://docs.adaptivecomputing.com/torque/6-1-1/adminGuide/help.htm#topics/moabWorkloadManager/topics/accelerators/gpuMetrics.html

# Trouble shooting
## could not get host address

`/etc/hosts`. Check:
```
hostname -f
```


* [Torque unable to determine local server hostname](https://stackoverflow.com/questions/15955392/torque-unable-to-determine-local-server-hostname)

## Jobs keep queueing
* [Common Reasons Why Jobs Won't Start](https://www.nas.nasa.gov/hecc/support/kb/Common-Reasons-Why-Jobs-Wont-Start_198.html)
* [作业提交后一直等待，所有节点不知为什么都成 停机 状态（state = down）](http://muchong.com/html/201203/4303154_2.html#pcomment)