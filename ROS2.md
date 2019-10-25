# Installation
* https://index.ros.org/doc/ros2/Installation/Eloquent/Linux-Development-Setup/

# Trouble-shooting
## ERROR: the following packages/stacks could not have their rosdep keys resolved to system dependencies:

```
ERROR: the following packages/stacks could not have their rosdep keys resolved
to system dependencies:
ros2doctor: No definition of [python3-ifcfg] for OS version [xenial]
rviz_assimp_vendor: No definition of [assimp] for OS version [xenial]
ament_clang_tidy: No definition of [clang-tidy] for OS version [xenial]
```

Solved: `rosdep install --from-paths src --ignore-src --rosdistro eloquent -y --skip-keys "console_bridge fastcdr fastrtps libopensplice67 libopensplice69 rti-connext-dds-5.3.1 urdfdom_headers"  -y --os=debian:stretch`