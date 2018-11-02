
# BVH
* https://en.wikipedia.org/wiki/Bounding_volume_hierarchy



# AABB
* https://en.wikipedia.org/wiki/Minimum_bounding_box#Axis-aligned_minimum_bounding_box
* [What is AABB - Collision detection?](https://stackoverflow.com/questions/22512319/what-is-aabb-collision-detection)
* [AABB Collision Detection Tutorial](https://tutorialedge.net/gamedev/aabb-collision-detection-tutorial/)


# OBB
* [OBB vs OBB Collision Detection](https://gamedev.stackexchange.com/questions/25397/obb-vs-obb-collision-detection)
* https://en.wikipedia.org/wiki/Hyperplane_separation_theorem

* [How many and which axes to use for 3D OBB collision with SAT](https://gamedev.stackexchange.com/questions/44500/how-many-and-which-axes-to-use-for-3d-obb-collision-with-sat)

## SIMD for OBB intersection checking
* https://github.com/juj/MathGeoLib/blob/master/src/Geometry/OBB.h
* https://github.com/juj/MathGeoLib/blob/master/src/Geometry/OBB.cpp#L2445


# Separating Axis Theorem (SAT)
* [Collision Detection Using the Separating Axis Theorem](https://gamedevelopment.tutsplus.com/tutorials/collision-detection-using-the-separating-axis-theorem--gamedev-169)


# GPU
* https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch32.html
* https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch29.html
* https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch33.html

* https://devblogs.nvidia.com/thinking-parallel-part-ii-tree-traversal-gpu/

# Real-Time Collision Detection
## Chapter 3 A Math and Geometry Primer
### 3.8 Polyhedra
* **simplex**
* * A d-simplex is the convex hull of d+1 affinely independent points in d-dimensional space.

* **supporting point (extreme points)**
* * P is a supporting point of C if for a given direction d it holds that `$$d·P = max { d · V : V ∈ C }$$`; that is, P is a point for which `$$d·P$$` is maximal.

* **support mapping (support function)**
* * A support mapping (or support function) is a function, SC(d), associated with a convex set C that maps the direction d into a supporting point of C.

* **supporting plane**

* **separating plane**
* **separating axis**
* * For two nonintersecting convex sets, it can be shown that a separating axis (or plane) always exists.

* The surface of a polyhedron is often referred to as a 2-**manifold**.

### 3.9 Computing Convex Hulls
#### 3.9.1 Andrew’s Algorithm
#### 3.9.2 The Quickhull Algorithm
works in both 2D and 3D

### 3.10 Voronoi Regions
Given a set S of points in the plane, the Voronoi region of a point P in S is defined as the set of points in the plane closer to (or as close to) P than to any other points in S.