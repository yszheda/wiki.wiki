* http://design.ros2.org/
* https://github.com/ros2/design
* http://docs.ros2.org/dashing/developer_overview.html

* https://github.com/fkromer/awesome-ros2
* https://fkromer.github.io/awesome-ros2/

* [ROS2学习参考](https://blog.csdn.net/haiyinshushe/article/details/88394176)
* http://wiki.ros.org/cn/community


# Example Projects
* https://github.com/AcutronicRobotics/MARA
* https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto

* https://github.com/ros/ros_tutorials
* https://github.com/bponsler/ros2-support
* https://github.com/ros2/examples
* https://gitlab.com/boldhearts/ros2_v4l2_camera
* https://www.stereolabs.com/docs/ros2/

# Installation
* https://index.ros.org/doc/ros2/Installation/Eloquent/Linux-Development-Setup/

# Performance
* https://github.com/nobleo/ros2_performance

* [SingleThreadedExecutor creates a high CPU overhead in ROS 2](https://discourse.ros.org/t/singlethreadedexecutor-creates-a-high-cpu-overhead-in-ros-2/10077)

* https://gitlab.com/micro-ROS/ros_tracing/ros2_tracing
* https://gitlab.com/micro-ROS/ros_tracing/ros2_perf_analysis

* [Exploring the performance of ROS2 論文閱讀](https://hackmd.io/@1IzBzEXXRsmj6-nLXZ9opw/HJiWRLwLH)
* [Latency and throughput in ROS2](https://discourse.ros.org/t/latency-and-throughput-in-ros2/4367)

* https://gitlab.com/ApexAI/performance_test/
* https://github.com/piappl/ros2_benchmarking

# intra-process communication
* https://github.com/ros2/rclcpp/pull/778
* [Dnae adas/serialized intra process communication #819](https://github.com/ros2/rclcpp/pull/819)

* [Intra_process_demo is not zero-copy if doing external communications as well #412](https://github.com/ros2/demos/issues/412)
* [[Dashing] Inter-process comms force copies in intra-process comms #912](https://github.com/ros2/rclcpp/issues/912)

* [Avoid copying AnySubscriptionCallback objects for intraprocess comms #916](https://github.com/ros2/rclcpp/pull/916)

* [Why intra-process communication isn't more efficient than standalone nodes #545](https://github.com/ros2/ros2/issues/545)
* [How to use shared-memory inter-process](https://groups.google.com/forum/#!topic/ros-sig-ng-ros/ui0uG2AAGiw)

# DDS
* [ROS on DDS](https://design.ros2.org/articles/ros_on_dds.html)
* [ROS 2 and different DDS/RTPS vendors](https://index.ros.org//doc/ros2/Concepts/DDS-and-ROS-middleware-implementations/)

* [Introduction to RPC over DDS](https://www.eprosima.com/index.php/resources-all/rpc-over-dds)
* [Difference between DDS communication and UDP/IP](https://community.rti.com/forum-topic/difference-between-dds-communication-and-udpip)

* [DDS misc / 2019-10-15](https://hackmd.io/@1IzBzEXXRsmj6-nLXZ9opw/ry7BLvkKr)
* [eBPF for ROS2 #2 / 2019-11-12](https://hackmd.io/@1IzBzEXXRsmj6-nLXZ9opw/SyxnO3voH)

* [Distributed Publish & Subscribe for IoT](https://intel.github.io/dps-for-iot/index.html)

## Design
* https://github.com/osrf/ros_dds/pull/17

* [ROS2 DDS 整體架構](https://hackmd.io/@1IzBzEXXRsmj6-nLXZ9opw/ryteg9D2B)

## Executor
* https://github.com/ros2/rclcpp/issues/491#issuecomment-420094486

## Fast RTPS
* https://eprosima-fast-rtps.readthedocs.io/en/latest/index.html

* [ZMQ vs eProsima Fast RTPS](https://www.eprosima.com/index.php/resources-all/performance/zmq-vs-eprosima-fast-rtps)

### Intra-process delivery
* https://eprosima-fast-rtps.readthedocs.io/en/latest/advanced.html#intra-process-delivery
* https://eprosima-fast-rtps.readthedocs.io/en/latest/xmlprofiles.html#library-settings

* https://github.com/eProsima/Fast-RTPS/blob/master/doc/design/intra-process.md

* [Transport Layer with Sharedmemory #312](https://github.com/eProsima/Fast-RTPS/issues/312)

## XRCE-DDS
* https://micro-xrce-dds.readthedocs.io/en/latest/index.html

* [DDS-XRCE demonstration for the Renesas RX65N MCU](https://github.com/godzilla-max/rose_sketch)
* [ros2arduino](https://github.com/ROBOTIS-GIT/ros2arduino)
* [Build Micro XRCE-DDS Agent with Raspberry Pi and send / receive Topic](https://qiita.com/lutecia16v/items/5760551dd3a7a0d3e7d3)

### discovery
* [Discovery simplified [4739] #76](https://github.com/eProsima/Micro-XRCE-DDS-Client/pull/76)
* [Problem with discovery profile #115](https://github.com/eProsima/Micro-XRCE-DDS-Client/issues/115)

## OpenDDS
* https://opendds.org/about/articles/Article-Intro.html

## QUIC
* [QUIC for robotics and other time-sensitive applications](https://mailarchive.ietf.org/arch/msg/quic/sWbK2spHjQ_G72PV59y5Te6TdoE)

## iceoryx
* https://github.com/eclipse/iceoryx
* https://github.com/ros2/rmw_iceoryx

### crash when sending big message
* [When sending big messages, the node will eventually crash due to high delays (not using loaned messages) #5](https://github.com/ros2/rmw_iceoryx/issues/5)
* https://github.com/eclipse/iceoryx/blob/master/iceoryx_posh/source/mepoo/mepoo_config.cpp#L44-L54


## remote node discovery
* [Can someone show me an example of remote node discovery using ros2 command?](https://discourse.ros.org/t/can-someone-show-me-an-example-of-remote-node-discovery-using-ros2-command)
* [How can I test Multicast UDP connectivity between two servers?](https://serverfault.com/questions/294207/how-can-i-test-multicast-udp-connectivity-between-two-servers/315564#315564)
* [ROS2 - Remote Node Setup](https://answers.ros.org/question/286788/ros2-remote-node-setup/)

# QoS
* [ROS 2 Quality of Service policies](https://design.ros2.org/articles/qos.html)
* [Use quality-of-service settings to handle lossy networks](https://index.ros.org/doc/ros2/Tutorials/Quality-of-Service/)

* [[ROS1] rospyOverviewPublishers and Subscribers](http://wiki.ros.org/rospy/Overview/Publishers%20and%20Subscribers#Choosing_a_good_queue_size)

* [Reason to set queue size of ROS publisher or subscriver to a large value](https://stackoverflow.com/questions/56444248/reason-to-set-queue-size-of-ros-publisher-or-subscriver-to-a-large-value)

# serialization
* [How to get the serialized message size/length in ROS2](https://answers.ros.org/question/303992/how-to-get-the-serialized-message-sizelength-in-ros2/)

# idl msgs
* https://github.com/ros2/common_interfaces

* [ROS2 message format should support enums #260](https://github.com/ros2/rosidl/issues/260)

```
// Current way
int16 FOO=0
int16 BAR=1
int16 value

// Proposed way
enum foo_bar { FOO, BAR }
```


* [Change Image (and other) messages to use `byte[]` rather than `uint8[]` #55](https://github.com/ros2/common_interfaces/issues/55)
* [Review primitive types #190](https://github.com/ros2/rosidl/issues/190)

---

* [image callback in python very slow #509](https://github.com/ros2/ros2/issues/509)
* [Low bandwith when using FastRTPS #81](https://github.com/ros2/rmw_fastrtps/issues/81)
* [map Arrays to numpy.ndarray() and Sequences to array.array() #35](https://github.com/ros2/rosidl_python/pull/35)

## Time
* https://github.com/geoffviola/time_prototype/blob/master/src/Time.cpp
* https://github.com/bponsler/ros2_time

## UUID
* https://github.com/ros2/unique_identifier

## type conversion
* https://github.com/ros-perception/image_pipeline/tree/ros2
* https://github.com/ros-perception/perception_pcl/tree/eloquent-devel
* https://github.com/ros-perception/vision_opencv/tree/ros2

### cv_bridge
* https://github.com/ros2/demos/blob/master/image_tools/src/cam2image.cpp#L272
* https://github.com/ros-perception/vision_opencv

### point cloud
* https://github.com/paplhjak/point_cloud_transport
* https://github.com/google/draco

* [New message format for compressed pointcloud2?](https://answers.ros.org/question/298352/new-message-format-for-compressed-pointcloud2/)


-----

# ROS2 parameters
* [Parameter API design in ROS](https://design.ros2.org/articles/ros_parameters.html)

* [Passing ROS arguments to nodes via the command-line](https://index.ros.org/doc/ros2/Tutorials/Node-arguments/)
* [Understanding ROS 2 parameters](https://index.ros.org/doc/ros2/Tutorials/Parameters/Understanding-ROS2-Parameters/)

> All parameters are dynamically reconfigurable, and built off of ROS 2 services.

* [ROS2 “Global Parameter Server” Status](https://discourse.ros.org/t/ros2-global-parameter-server-status/10114)
* [Update Parameter validation features #807](https://github.com/ros2/rclcpp/issues/807)
* [Check if ROS2 Parameters Exist with RCLCPP](https://answers.ros.org/question/307083/check-if-ros2-parameters-exist-with-rclcpp/)

* [How to launch a node with a parameter in ROS2?](https://stackoverflow.com/questions/53917469/how-to-launch-a-node-with-a-parameter-in-ros2)

* [ros2 parameter server](https://answers.ros.org/question/311186/ros2-parameter-server/)

-----

# `colcon`
## python dependencies
* [How does colcon install Python dependencies in ROS2?](https://answers.ros.org/question/343575/how-does-colcon-install-python-dependencies-in-ros2/)
* [Best practices to manage ROS2 package python dependencies](https://answers.ros.org/question/334235/best-practices-to-manage-ros2-package-python-dependencies/)
* https://github.com/ros/rosdistro/blob/master/rosdep/python.yaml

# `ament`
## Cmake option
* https://github.com/colcon/colcon-core/issues/192

```
colcon build --cmake-args -DCMAKE_VERBOSE_MAKEFILE:BOOL=ON --packages-select <package>
```

# `gdb`
* [How can I run ROS2 nodes in a debugger (e.g. gdb)?](https://answers.ros.org/question/267261/how-can-i-run-ros2-nodes-in-a-debugger-eg-gdb/)

```
ros2 run --prefix 'gdb -ex run --args' package_name executable_name
```

# `launch`
* [ROS 2 Launch System](https://design.ros2.org/articles/roslaunch.html)
* [Architecture of launch](https://github.com/ros2/launch/blob/master/launch/doc/source/architecture.rst)

## on_exit
* [How can I make ROS2 launch quit on node crash?](https://answers.ros.org/question/343727/how-can-i-make-ros2-launch-quit-on-node-crash/)

## node arguments
* [ROS2- passing arguments with launch.py file not working](https://answers.ros.org/question/309413/ros2-passing-arguments-with-launchpy-file-not-working/)
* [Selecting log level in ROS2 launch file](https://answers.ros.org/question/311471/selecting-log-level-in-ros2-launch-file/)

## parameters
* [[launch_ros] add ability to pass parameters to Node actions #117](https://github.com/ros2/launch/issues/117)

## environment
* [Add an environment variable in ExecuteProcess](https://answers.ros.org/question/318416/add-an-environment-variable-in-executeprocess/)

## respawn
* [Support for respawn in `ExecuteProcess` #287](https://github.com/ros2/launch/issues/287)

## `emulate_tty`
* [launch node can't dispaly RCLCPP_INFO infomation immediately #342](https://github.com/ros2/launch/issues/342)
* [[launch] not wiring python prints to stdout in realtime #188](https://github.com/ros2/launch/issues/188)

## ComposableNode
* [Cannot load yaml config to composable node in dashing](https://gitmemory.com/issue/ros2/rclcpp/715/497392626)
* [Cannot load yaml config to composable node in dashing #715](https://github.com/ros2/rclcpp/issues/715)
* [Can I pass in node options (e.g., IPC=true) when composing nodes using the CLI or launch files](https://answers.ros.org/question/328188/can-i-pass-in-node-options-eg-ipctrue-when-composing-nodes-using-the-cli-or-launch-files/)

```
def generate_launch_description():
    """Generate launch description with multiple components."""
    container = ComposableNodeContainer(
            node_name='my_container',
            node_namespace='',
            package='rclcpp_components',
            node_executable='component_container',
            composable_node_descriptions=[
                ComposableNode(
                    package='composition',
                    node_plugin='composition::Talker',
                    node_name='talker',
                    extra_arguments=[{'use_intra_process_comms': True}]),
                ComposableNode(
                    package='composition',
                    node_plugin='composition::Listener',
                    node_name='listener',
                    extra_arguments=[{'use_intra_process_comms': True}])
            ],
            output='screen',
    )
```

### cannot pass parameter file?
* [Cannot load yaml config to composable node in dashing #715](https://github.com/ros2/rclcpp/issues/715#issuecomment-497392626)

### LifecycleNode
* [Composable LifeCycle Node](https://answers.ros.org/question/333498/composable-lifecycle-node/)
* [Make OnStateTransition work with the new ComposableNode descriptions #41](https://github.com/ros2/launch_ros/issues/41)
* [Allow LifecycleNodes to be added to ComposableNodeContainers #139](https://github.com/ros2/launch_ros/issues/139)


## `launch.conditions`
* [ros2 optionally launch node with no arguments](https://answers.ros.org/question/314903/ros2-optionally-launch-node-with-no-arguments/)
* [ros2 access current LaunchConfiguration](https://answers.ros.org/question/322636/ros2-access-current-launchconfiguration/)

## `IncludeLaunchDescription`
* [ros2 include a launch file from a launch file](https://answers.ros.org/question/306935/ros2-include-a-launch-file-from-a-launch-file/)

## `DeclareLaunchArgument`
* [ROS2: How to pass arguments from one launch file to a child launch file](https://stackoverflow.com/questions/57696569/ros2-how-to-pass-arguments-from-one-launch-file-to-a-child-launch-file)

# log
* [Logging and logger configuration demo](https://index.ros.org/doc/ros2/Tutorials/Logging-and-logger-configuration/)

```
export RCUTILS_CONSOLE_OUTPUT_FORMAT="[{severity} {time}] [{name}]: {message} ({function_name}() at {file_name}:{line_number})"
```

* [ROS2 Logging Format](https://discourse.ros.org/t/ros2-logging-format/11549)
* [changing default logging format to include timestamp #190](https://github.com/ros2/rcutils/pull/190)
* [Set log format for test executables. #395](https://github.com/ros2/system_tests/pull/395)



# `industrial_robot_client`

* [Industrial_robot_client porting to ROS2](https://discourse.ros.org/t/industrial-robot-client-porting-to-ros2/6405)
* [Simple_message porting to ROS2](https://discourse.ros.org/t/simple-message-porting-to-ros2/6420)

* [ros-industrial/ur_modern_driver: ROS 2 Support #244](https://github.com/ros-industrial/ur_modern_driver/issues/244)


# node status monitor
* [Watchdog to monitor node status](https://answers.ros.org/question/258609/watchdog-to-monitor-node-status/)
* https://github.com/tue-robotics/node_alive
* http://wiki.ros.org/bond
* https://github.com/ros/bond_core/blob/ros2/ros2_migration_readme.md

# `ros2bag`: record data
* [Recording and playing back data](https://index.ros.org/doc/ros2/Tutorials/Ros2bag/Recording-And-Playing-Back-Data/)

# Test
* https://github.com/ros2/system_tests
* [Test Framework in ROS2](https://discourse.ros.org/t/test-framework-in-ros2/2667)


# Deployment / Packaging
## `snap`
* [How to build ROS 2 Eloquent Snaps](https://snapcraft.io/blog/how-to-build-ros-2-eloquent-snaps)
* https://snapcraft.io/docs/ros2-applications
* [Packaging your ROS project as a snap](http://wiki.ros.org/ROS/Tutorials/Packaging%20your%20ROS%20project%20as%20a%20snap)
* [Deploying ROS solution without source](https://answers.ros.org/question/264744/deploying-ros-solution-without-source/)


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

## tracetools_trace

```
Starting >>> tracetools_trace                                                                       
[0.212s] WARNING:colcon.colcon_ros.prefix_path.catkin:The path '/home/bot/Code/rviz/install' in the environment variable CMAKE_PREFIX_PATH seems to be a catkin workspace but it doesn't contain any 'local_setup.*
' files. Maybe the catkin version is not up-to-date?             
[0.212s] WARNING:colcon.colcon_ros.prefix_path.catkin:The path '/home/bot/Development/dr-ros/install_isolated' in the environment variable CMAKE_PREFIX_PATH seems to be a catkin workspace but it doesn't containa
ny 'local_setup.*' files. Maybe the catkin version is not up-to-date?
Traceback (most recent call last):trace - 0.1s]    
  File "<string>", line 1, in <module>                                                        
  File "/usr/lib/python3/dist-packages/colcon_python_setup_py/package_identification/python_setup_py.py", line 111, in get_setup_arguments
    runpy.run_path(str(setup_py))                                                         
  File "/usr/lib/python3.5/runpy.py", line 261, in run_path
    code, fname = _get_code_from_file(run_name, path_name)                                      
  File "/usr/lib/python3.5/runpy.py", line 236, in _get_code_from_file
    code = compile(f.read(), fname, 'exec')                                                                                    
  File "/home/bot/ros2_ws/src/micro-ROS/ros_tracing/ros2_tracing/tracetools_trace/setup.py", line 33
    f'trace = {package_name}.trace:main',                                                                
                                       ^
SyntaxError: invalid syntax                                                                                                                            
--- stderr: tracetools_trace                         
Traceback (most recent call last):                                                                 
  File "/usr/lib/python3/dist-packages/colcon_core/executor/__init__.py", line 91, in __call__
    rc = await self.task(*args, **kwargs)                                                                                                                                                                          
  File "/usr/lib/python3/dist-packages/colcon_core/task/__init__.py", line 92, in __call__                                                                                                                  
    return await task_method(*args, **kwargs)                                                              
  File "/usr/lib/python3/dist-packages/colcon_ros/task/ament_python/build.py", line 50, in build
    setup_py_data = get_setup_data(self.context.pkg, env)                                                                  
  File "/usr/lib/python3/dist-packages/colcon_core/task/python/__init__.py", line 20, in get_setup_data
    return dict(pkg.metadata[key](env))                                                              
  File "/usr/lib/python3/dist-packages/colcon_ros/package_identification/ros.py", line 128, in getter
    str(desc.path / 'setup.py'), env)                                                                                                                                                                              
  File "/usr/lib/python3/dist-packages/colcon_python_setup_py/package_identification/python_setup_py.py", line 209, in get_setup_arguments_with_context                      
    cmd, stdout=subprocess.PIPE, env=env, check=True)                                               
  File "/usr/lib/python3.5/subprocess.py", line 398, in run                                                                                            
    output=stdout, stderr=stderr)
subprocess.CalledProcessError: Command '['/usr/bin/python3', '-c', "import sys;sys.path.insert(0, '/usr/lib/python3');from colcon_python_setup_py.package_identification.python_setup_py import get_setup_arguments
;output = repr(get_setup_arguments('/home/bot/ros2_ws/src/micro-ROS/ros_tracing/ros2_tracing/tracetools_trace/setup.py'));sys.stdout.buffer.write(output.encode('utf-8'))"]' returned non-zero exit status 1
---
Failed   <<< tracetools_trace   [ Exited with code 1 ]

Summary: 0 packages finished [0.30s]
  1 package failed: tracetools_trace
  1 package had stderr output: tracetools_trace
Command '['/usr/bin/python3', '-c', "import sys;sys.path.insert(0, '/usr/lib/python3');from colcon_python_setup_py.package_identification.python_setup_py import get_setup_arguments;output = repr(get_setup_argume
nts('/home/bot/ros2_ws/src/micro-ROS/ros_tracing/ros2_tracing/tracetools_trace/setup.py'));sys.stdout.buffer.write(output.encode('utf-8'))"]' returned non-zero exit status 1
```
* Clear old ROS-related ENV
* <del> Upgrade Python to 3.6 </del>
  * [How to create a Python 3.6 virtual environment on Ubuntu 16.04](https://www.caseylabs.com/how-to-create-a-python-3-6-virtual-environment-on-ubuntu-16-04/)
  * [How to install Python 3.6?](https://unix.stackexchange.com/questions/332641/how-to-install-python-3-6)
  * [How to Install Python 3.6.4 on Debian 9](https://www.rosehosting.com/blog/how-to-install-python-3-6-4-on-debian-9/)
* Use ROS2 Dashing

```
cd ~
python3.6 -m venv virtualenv --without-pip
cd virtualenv/
source bin/activate
```


## vcs

```
raceback (most recent call last):
  File "/usr/bin/vcs", line 6, in <module>
    from pkg_resources import load_entry_point
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 3017, in <module>
    @_call_aside
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 3003, in _call_aside
    f(*args, **kwargs)
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 3030, in _initialize_master_working_set
    working_set = WorkingSet._build_master()
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 659, in _build_master
    ws.require(__requires__)
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 967, in require
    needed = self.resolve(parse_requirements(requirements))
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 853, in resolve
    raise DistributionNotFound(req, requirers)
pkg_resources.DistributionNotFound: The 'vcstool==0.2.4' distribution was not found and is required by the application
```

Solution:

```
$ head /usr/bin/vcs
#!/usr/bin/python3.5
```

## [pip] subprocess.CalledProcessError: Command 'lsb_release -a' returned non-zero exit status 1
* [pip is showing error 'lsb_release -a' returned non-zero exit status 1](https://stackoverflow.com/questions/44967202/pip-is-showing-error-lsb-release-a-returned-non-zero-exit-status-1?rq=1)
* https://github.com/pypa/pip/issues/4924

## colcon-core

```
colcon build --symlink-install           Traceback (most recent call last):
  File "/usr/bin/colcon", line 6, in <module>                                                                                                                                       
    from pkg_resources import load_entry_point 
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 3017, in <module>                                                                          
    @_call_aside                                   
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 3003, in _call_aside                                                                     
    f(*args, **kwargs)                                 
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 3030, in _initialize_master_working_set                                                        
    working_set = WorkingSet._build_master()   
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 659, in _build_master                                                                       
    ws.require(__requires__)                            
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 967, in require
    needed = self.resolve(parse_requirements(requirements))
  File "/usr/local/lib/python3.6/site-packages/pkg_resources/__init__.py", line 853, in resolve
    raise DistributionNotFound(req, requirers)
pkg_resources.DistributionNotFound: The 'colcon-core==0.4.3' distribution was not found and is required by the application
```

## rviz_rendering

```
--- stderr: rviz_rendering
CMake Warning at /home/bot/ros2_dashing/install/ament_cmake_gmock/share/ament_cmake_gmock/cmake/ament_add_gmock.cmake:67 (add_executable):
  Cannot generate a safe runtime search path for target
  billboard_line_test_target because files in some directories may conflict
  with libraries in implicit directories:

    runtime library [libfreetype.so.6] in /usr/lib/x86_64-linux-gnu may be hidden by files in:
      /home/bot/anaconda2/lib
    runtime library [libz.so.1] in /usr/lib/x86_64-linux-gnu may be hidden by files in:
      /home/bot/anaconda2/lib
    runtime library [libcurl.so.4] in /usr/lib/x86_64-linux-gnu may be hidden by files in:
      /home/bot/anaconda2/lib

  Some of these libraries may not be found correctly.
Call Stack (most recent call first):
  /home/bot/ros2_dashing/install/ament_cmake_gmock/share/ament_cmake_gmock/cmake/ament_add_gmock.cmake:50 (_ament_add_gmock)
  CMakeLists.txt:203 (ament_add_gmock)


CMake Warning at /home/bot/ros2_dashing/install/ament_cmake_gmock/share/ament_cmake_gmock/cmake/ament_add_gmock.cmake:67 (add_executable):
  Cannot generate a safe runtime search path for target
  movable_text_test_target because files in some directories may conflict
  with libraries in implicit directories:

    runtime library [libfreetype.so.6] in /usr/lib/x86_64-linux-gnu may be hidden by files in:
      /home/bot/anaconda2/lib
    runtime library [libz.so.1] in /usr/lib/x86_64-linux-gnu may be hidden by files in:
      /home/bot/anaconda2/lib
    runtime library [libcurl.so.4] in /usr/lib/x86_64-linux-gnu may be hidden by files in:
      /home/bot/anaconda2/lib

...


/usr/lib/x86_64-linux-gnu/libSM.so: undefined reference to `uuid_generate@UUID_1.0'
/home/bot/anaconda2/lib/libpng16.so.16: undefined reference to `inflateValidate@ZLIB_1.2.9'
/usr/lib/x86_64-linux-gnu/libSM.so: undefined reference to `uuid_unparse_lower@UUID_1.0'
collect2: error: ld returned 1 exit status
```

* Conflict versions of `libpng` (from anaconda and debian package), remove one of them.
  * https://github.com/BVLC/caffe/issues/6139

```
conda remove libpng
sudo apt-get install libpng16-16
```


## ros1_bridge

```
--- stderr: ros1_bridge                                                     
Traceback (most recent call last):                                                                                            
  File "bin/ros1_bridge_generate_factories", line 11, in <module>                    
    from ros1_bridge import generate_cpp                                               
  File "/home/bot/ros2_dashing/src/ros2/ros1_bridge/ros1_bridge/__init__.py", line 23, in <module>
    import genmsg                                                           
ImportError: No module named 'genmsg'                              
make[2]: *** [generated/get_factory.cpp] Error 1                                     
make[1]: *** [CMakeFiles/ros1_bridge.dir/all] Error 2
make: *** [all] Error 2
```

* https://github.com/ros2/ros1_bridge/blob/master/README.md#building-the-bridge-from-source

```
[0.844s] WARNING:colcon.colcon_core.package_selection:ignoring unknown package 'ros1_bridge' in --packages-select
                     
Summary: 0 packages finished [1.18s]
[1.527s] WARNING:colcon.colcon_ros.prefix_path.catkin:The path '/home/bot/Development/dr-ros/install_isolated' in the environment variable CMAKE_PREFIX_PATH seems to be a catkin workspace but it doesn't contain any 'local_setup.*' files. Maybe the catkin version is not up-to-date?
```

## rqt

```
Could not import "pyqt" bindings of qt_gui_cpp library - so C++ plugins will not be available:
Traceback (most recent call last):                                                                           
  File "/home/bot/ros2_dashing/install/qt_gui_cpp/lib/python3.5/site-packages/qt_gui_cpp/cpp_binding_helper.py", line 43, in <module>
    from . import libqt_gui_cpp_sip                                                        
ImportError: /usr/lib/x86_64-linux-gnu/libQt5Core.so.5: version `Qt_5.9' not found (required by /home/bot/ros2_dashing/install/qt_gui_cpp/lib/python3.5/site-packages/qt_gui_cpp/libqt_gui_cpp_sip.so)
                                                                                       
RosPluginProvider.load(rqt_gui_py/RosPyPluginProvider) exception raised in __builtin__.__import__(rqt_gui_py.ros_py_plugin_provider, [RosPyPluginProvider]):
Traceback (most recent call last):                                                         
  File "/home/bot/ros2_dashing/build/rqt_gui/src/rqt_gui/ros_plugin_provider.py", line 81, in load
    attributes['module_name'], fromlist=[attributes['class_from_class_type']], level=0)      
ImportError: No module named 'rqt_gui_py'                                                  
                                                                                               
RecursivePluginProvider.discover() loading plugin "rqt_gui_py/RosPyPluginProvider" failed:
Traceback (most recent call last):                                                     
  File "/home/bot/ros2_dashing/install/qt_gui/lib/python3.5/site-packages/qt_gui/recursive_plugin_provider.py", line 60, in discover
    instance = self._plugin_provider.load(plugin_descriptor.plugin_id(), None)
  File "/home/bot/ros2_dashing/build/rqt_gui/src/rqt_gui/ros_plugin_provider.py", line 91, in load
    raise e
  File "/home/bot/ros2_dashing/build/rqt_gui/src/rqt_gui/ros_plugin_provider.py", line 81, in load
    attributes['module_name'], fromlist=[attributes['class_from_class_type']], level=0)
ImportError: No module named 'rqt_gui_py'
```

## rqt_gui

```
Traceback (most recent call last):
  File "/home/bot/ros2_dashing/install/rqt_console/lib/rqt_console/rqt_console", line 5, in <module>
    from rqt_gui.main import Main
ImportError: No module named 'rqt_gui'
```

## `ros2 run`: No executable found
* https://github.com/ros2/demos/issues/100
* [[ros2] ros2 run [package] [executable] cannot find executable](https://answers.ros.org/question/280127/ros2-ros2-run-package-executable-cannot-find-executable/)
* [ROS2: Cannot run my Python script, “No executable found” error](https://discourse.ros.org/t/ros2-cannot-run-my-python-script-no-executable-found-error/3912/2)

## combine Python & C++
* [ros2: C++ and Python in same package. Is it possible?](https://answers.ros.org/question/298740/ros2-c-and-python-in-same-package-is-it-possible/)

## [xrce dds] can't find ros2 topic

* [Topic and Service name mapping to DDS](http://design.ros2.org/articles/topic_and_service_names.html)

| ROS Subsystem | Prefix |
| -- | -- |
| ROS Topics	| rt |
| ROS Service Request | rq |
| ROS Service Response | rr |
| ROS Service	| rs |
| ROS Parameter	| rp |
| ROS Action	| ra |

* https://github.com/eProsima/Micro-XRCE-DDS/issues/4
* https://github.com/eProsima/Fast-RTPS/issues/232

## `Could not determine the type for the passed topic`

## local network
* [Restrict DDS middleware network traffic to localhost #798](https://github.com/ros2/ros2/issues/798)

`ROS_LOCALHOST_ONLY`

## [ERROR] [launch]: Caught exception in launch (see debug for traceback): __init__() missing 1 required keyword-only argument: 'node_name'

* [ros2 launchfiles: how to launch nodes that are in the same executable?](https://answers.ros.org/question/334549/ros2-launchfiles-how-to-launch-nodes-that-are-in-the-same-executable/)

## [`ros2 launch`] AttributeError: 'NoneType' object has no attribute 'complete'

## `what():  goal_handle attempted invalid transition from state EXECUTING with event CANCELED`
* https://github.com/ros-planning/navigation2/issues/911
* https://github.com/ros-planning/navigation2/pull/918

## [parameters] rclcpp::exceptions::ParameterAlreadyDeclaredException Parameter has already been declared

```cpp
  rclcpp::NodeOptions options;
  options.allow_undeclared_parameters(true);
```

```
terminate called after throwing an instance of 'rclcpp::exceptions::ParameterAlreadyDeclaredException'
what():  parameter '' has already been declared      
Aborted (core dumped)
```

* [Can't set initial parameters when allowing undeclared #730](https://github.com/ros2/rclcpp/issues/730)

## [parameters] Received invalid sequence number. Ignoring...
* [Setting parameters with AsyncParametersClient fails #8](https://github.com/tocinc/rmw_coredx/issues/8)

> this only happens when I run two of the same node simultaneously and send parameters to that node name. (I wasn't doing that intentionally.)

## kill node
* [How to kill nodes in ROS2?](https://answers.ros.org/question/323329/how-to-kill-nodes-in-ros2/)

```
ros2 lifecycle set <nodename> shutdown
```

* [lucasw/ros2.md](https://gist.github.com/lucasw/76a903f98bce3179da6282baf9021f30)

```
kill -9 $(pgrep -f "`which ros2` launch")
```

## [action] Executing action client but nothing is ready

* https://github.com/ros2/rclcpp/pull/594#discussion_r349225802

## [action] `ClientGoalHandle::async_result()`
* [rclcpp_action: async_send_goal makes the goal handle available to caller before making it result aware #955](https://github.com/ros2/rclcpp/issues/955)
* https://github.com/ros2/rclcpp/pull/1120

## [action] UnknownGoalHandleError

```
terminate called after throwing an instance of 'rclcpp_action::exceptions::UnknownGoalHandleError'                                            
[singulation_app-5]   what():  Goal handle is not known to this client.
```