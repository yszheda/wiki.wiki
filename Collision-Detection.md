* [Are collision detection always O(n^2)?](https://gamedev.stackexchange.com/questions/57470/are-collision-detection-always-on2)
* [Best way to detect 3D collisions?](https://www.reddit.com/r/opengl/comments/12ndhg/best_way_to_detect_3d_collisions/)

# References

* [jbruce's thesis: Real-Time Robot Motion Planning in Dynamic Environments](http://www.cs.cmu.edu/~jbruce/thesis/)

* [Recent Advances in Real-Time Collision and Proximity Computations for Games and Simulations](https://sglab.kaist.ac.kr/~sungeui/collision_tutorial/)

* http://graphics.stanford.edu/~jgao/collision-detection.html

* [Physically Based Rendering:From Theory To Implementation](http://www.pbr-book.org)

* https://github.com/tianxiao/Recent-Advances-in-Real-Time-Collision-and-Proximity-Computations-for-Games-and-Simulations-

* https://www.scss.tcd.ie/John.Dingliana/cs7057/index-2010.html

# BVH
* https://en.wikipedia.org/wiki/Bounding_volume_hierarchy
* [Collision Detection (Advanced Methods in Computer Graphics) Part 5](http://what-when-how.com/advanced-methods-in-computer-graphics/collision-detection-advanced-methods-in-computer-graphics-part-5/)

* [Balancing Dynamic Trees](https://box2d.org/2014/08/balancing-dynamic-trees/)

## split
* [How to create awesome accelerators: The Surface Area Heuristic](https://medium.com/@bromanz/how-to-create-awesome-accelerators-the-surface-area-heuristic-e14b5dec6160)


# AABB
* https://en.wikipedia.org/wiki/Minimum_bounding_box#Axis-aligned_minimum_bounding_box
* [What is AABB - Collision detection?](https://stackoverflow.com/questions/22512319/what-is-aabb-collision-detection)
* [AABB Collision Detection Tutorial](https://tutorialedge.net/gamedev/aabb-collision-detection-tutorial/)

* [Math for Game Developers: Dynamic Bounding Volume Hierarchies](https://www.gdcvault.com/play/1026269/Math-for-Game-Developers-Dynamic)

# AABB and ray
* [most efficient AABB vs Ray collision algorithms](https://gamedev.stackexchange.com/questions/18436/most-efficient-aabb-vs-ray-collision-algorithms)



# OBB
* [OBB vs OBB Collision Detection](https://gamedev.stackexchange.com/questions/25397/obb-vs-obb-collision-detection)
* https://en.wikipedia.org/wiki/Hyperplane_separation_theorem

* [How many and which axes to use for 3D OBB collision with SAT](https://gamedev.stackexchange.com/questions/44500/how-many-and-which-axes-to-use-for-3d-obb-collision-with-sat)

## SIMD for OBB intersection checking
* https://github.com/juj/MathGeoLib/blob/master/src/Geometry/OBB.h
* https://github.com/juj/MathGeoLib/blob/master/src/Geometry/OBB.cpp#L2445


# Separating Axis Theorem (SAT)
* [Collision Detection Using the Separating Axis Theorem](https://gamedevelopment.tutsplus.com/tutorials/collision-detection-using-the-separating-axis-theorem--gamedev-169)

* http://realtimecollisiondetection.net/files/levine_swept_sat.txt

# Morton code
* https://en.wikipedia.org/wiki/Z-order_curve
* [Morton encoding/decoding through bit interleaving: Implementations](https://www.forceflow.be/2013/10/07/morton-encodingdecoding-through-bit-interleaving-implementations/)


# Broad Phase
* [Let's talk about broad phase](http://podgorskiy.com/spblog/40/lets-talk-about-broad-phase)
* [In 2D, how do I efficiently find the nearest object to a point?](https://gamedev.stackexchange.com/questions/14373/in-2d-how-do-i-efficiently-find-the-nearest-object-to-a-point)
* [Broad And Narrow Phase Collision Detection Systems](https://ianqvist.blogspot.com/2010/07/broad-and-narrow-phase-collision.html)
* https://github.com/mattleibow/jitterphysics/wiki/Sweep-and-Prune
* https://pybullet.org/Bullet/phpBB3/viewtopic.php?t=1645

## Dynamic AABB Tree
* [AABB Trees for Collision Detection](https://goharsha.com/blog/aabb-trees-for-collision-detection/)
* [Game Physics: Broadphase – Dynamic AABB Tree](http://allenchou.net/2014/02/game-physics-broadphase-dynamic-aabb-tree/)

## Sweep and Prune
* https://github.com/mattleibow/jitterphysics/wiki/Sweep-and-Prune
* https://github.com/podgorskiy/BroadPhase/tree/Optimized
* [Sweep and Prune optimizations for colliding classes?](https://pybullet.org/Bullet/phpBB3/viewtopic.php?t=328)

# Narrow Phase
* [Help with choosing narrowphase CD algorithm](https://pybullet.org/Bullet/phpBB3/viewtopic.php?t=4715)
## Expanding Polytope Algorithm (EPA)
* [EPA (Expanding Polytope Algorithm)](http://www.dyn4j.org/2010/05/epa-expanding-polytope-algorithm/)
* [I'm implementing the Expanding Polytope Algorithm, and I am unsure how to deduce the contact points from a point on the minkowski difference](https://stackoverflow.com/questions/31764305/im-implementing-the-expanding-polytope-algorithm-and-i-am-unsure-how-to-deduce)

# concave
* [Algorithms for collision detection between concave polygons](https://stackoverflow.com/questions/20529899/algorithms-for-collision-detection-between-concave-polygons)


# Continuous Collision Detection
* [Continuous Physics Engine's Collision Detection Techniques](https://stackoverflow.com/questions/8281964/continuous-physics-engines-collision-detection-techniques)
* [Continuous Collision Detection (Background Information)](https://digitalrune.github.io/DigitalRune-Documentation/html/138fc8fe-c536-40e0-af6b-0fb7e8eb9623.htm)
* http://graphics.ewha.ac.kr/CATCH/


# multi-thread
* https://pybullet.org/Bullet/phpBB3/viewtopic.php?f=9&t=10232

# GPU
* [GPU Gems 3: Chapter 32. Broad-Phase Collision Detection with CUDA](https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch32.html)
* [GPU Gems 3: Chapter 29. Real-Time Rigid Body Simulation on GPUs](https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch29.html)
* [GPU Gems 3: Chapter 33. LCP Algorithms for Collision Detection Using CUDA](https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch33.html)

* http://gamma.cs.unc.edu/gplanner/

* https://devblogs.nvidia.com/thinking-parallel-part-ii-tree-traversal-gpu/

* [GJK on GPU or any other good algorithms?](https://pybullet.org/Bullet/phpBB3/viewtopic.php?t=5951)

* [Tips for writing 3D Collision detection with opengl](https://gamedev.stackexchange.com/questions/13736/tips-for-writing-3d-collision-detection-with-opengl)

## occlusion query
* [GPU Gems 2: Chapter 29. Efficient Occlusion Culling](https://developer.nvidia.com/gpugems/GPUGems/gpugems_ch29.html)
* [GPU Gems 2: Chapter 6. Hardware Occlusion Queries Made Useful](https://developer.nvidia.com/gpugems/GPUGems2/gpugems2_chapter06.html)


* [Collision Detection with Occlusion Queries Redux](http://kometbomb.net/2008/07/23/collision-detection-with-occlusion-queries-redux/)
* [Pixel perfect collision detection using GPU occlusion queries](https://blogs.msdn.microsoft.com/shawnhar/2008/12/31/pixel-perfect-collision-detection-using-gpu-occlusion-queries/)
* https://www.khronos.org/opengl/wiki/Query_Object

* [The insanity that is OpenGL Occlusion Queries](https://vertostudio.com/gamedev/?p=177)
* [How do Occlusion Queries work?](https://www.reddit.com/r/opengl/comments/1pv8qe/how_do_occlusion_queries_work/)

* https://github.com/nvpro-samples/gl_occlusion_culling

* https://www.khronos.org/registry/OpenGL/extensions/ARB/ARB_occlusion_query.txt

-----

# Collision Detection Algorithms for Motion Planning

## 1 Introduction
* 1) to find a lower time bound for the first collision
* 2) to reduce the pairs of primitives within objects susceptible of interfering
* 3) to cut down the number of object pairs to be considered for interference.

## 2 Interference detection

* Constructive Solid Geometry (CSG)

* Hierarchical volume representations
 * Object partition hierarchies: “S-bounds”
 * Space partition hierarchies
   * octree
   * binary space partition tree

### 2.2 Basic interference tests

* Convex polyhedra
* One convex and one one non-convex
* Non-convex polyhedra: Decomposition into convex parts
* Non-convex polyhedra: Direct approach

> First, check if the edge endpoints are on opposite sides of the face plane. If so, check if the intersection point between the edge and the face plane is located inside the face by simply casting a ray from this point and determining how many times the ray intersects the polygon. Then, if this number is odd, the intersection does exists (odd-parity rule).

## 3 Collision detection
### 3.1 Four main approaches
#### Multiple interference detection
The simplest way to tackle collision detection consists in sampling the trajectories followed by the objects and repeatedly applying a static interference test.

* adaptive sampling

Since the closest points between two objects lie always in their boundaries, it is usual practice to resort to boundary representations (B-rep) when following a multiple interference detection approach.

#### Swept volume interference
sufficient, but not a necessary condition

#### Extrusion in 4D space
* extruded volume

> The intersection of two extruded volumes is a necessary and sufficient condition for the occurrence of a collision between the corresponding objects as they move along their respective trajectories.

#### Trajectory parameterization

### 3.2 Strategies for space and time bounding
#### Distance computation for collision time bounding
* spherical cones
* spherical planes
##### The geometric approach

* incremental distance algorithm

##### The optimization approach

##### Orientation-based pruning
##### Prioritizing collision pairs

## 4 Collision detection in motion planning
### 4.1 Global planners
### 4.2 Incremental planners
### 4.3 Local planners

-----

# Libraries
* http://gamma.cs.unc.edu/research/collision/packages.html
* https://github.com/jslee02/awesome-collision-detection

## fcl
* https://github.com/humanoid-path-planner/hpp-fcl


## Bullet3
* [Bullet’s Collision Algorithm](https://andysomogyi.github.io/mechanica/bullet.html)

## PhysX
* [Best Practices Guide](https://docs.nvidia.com/gameworks/content/gameworkslibrary/physx/guide/Manual/BestPractices.html)
* [FAQ: PhysX Tips and Tricks](https://www.nvidia.com/object/physx_tips.html)
* http://physxinfo.com/wiki/PhysX_SDK_3.x

* [Dissociation between collision detection and the phiscs solver #8](https://github.com/NVIDIAGameWorks/PhysX-3.4/issues/8)
* http://www.codercorner.com/blog/

## Flex
* [【深入浅出 Nvidia FleX】(1) Position Based Dynamics](https://zhuanlan.zhihu.com/p/48737753)


## HPCCD
https://sglab.kaist.ac.kr/HPCCD/

## octomap

* http://octomap.github.io/

* [SLAM拾萃(1)：octomap](http://www.cnblogs.com/gaoxiang12/p/5041142.html)
* [使用 MoveIt进行运动规划](http://blog.exbot.net/archives/2908)

### visualization
* https://github.com/OctoMap/octomap_msgs
* https://github.com/OctoMap/octomap_msgs/issues/4
* https://github.com/OctoMap/octomap_rviz_plugins/issues/10

* [how to create octomap_masgs for octomap_rviz_plugins](https://answers.ros.org/question/203240/how-to-create-octomap_masgs-for-octomap_rviz_plugins/)
* [how to visualize 3d Map in RViz using Octomap ?](https://answers.ros.org/question/271044/how-to-visualize-3d-map-in-rviz-using-octomap/)

* http://wiki.ros.org/octomap_server
* https://github.com/OctoMap/octomap_mapping/blob/kinetic-devel/octomap_server/src/OctomapServer.cpp

#### Trouble-shooting

```
PluginlibFactory: The plugin for class 'octomap_rviz_plugin/OccupancyGrid' failed to load.  Error: According to the loaded plugin descriptions the class octomap_rviz_plugin/OccupancyGrid with base class type rviz::Display does not exist.
```
* source the setup script.