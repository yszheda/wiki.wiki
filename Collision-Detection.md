# References
* [jbruce's thesis: Real-Time Robot Motion Planning in Dynamic Environments](http://www.cs.cmu.edu/~jbruce/thesis/)


# BVH
* https://en.wikipedia.org/wiki/Bounding_volume_hierarchy
* [Collision Detection (Advanced Methods in Computer Graphics) Part 5](http://what-when-how.com/advanced-methods-in-computer-graphics/collision-detection-advanced-methods-in-computer-graphics-part-5/)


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


# Expanding Polytope Algorithm (EPA)
* [EPA (Expanding Polytope Algorithm)](http://www.dyn4j.org/2010/05/epa-expanding-polytope-algorithm/)
* [I'm implementing the Expanding Polytope Algorithm, and I am unsure how to deduce the contact points from a point on the minkowski difference](https://stackoverflow.com/questions/31764305/im-implementing-the-expanding-polytope-algorithm-and-i-am-unsure-how-to-deduce)


# Broad Phase
* [Let's talk about broad phase](http://podgorskiy.com/spblog/40/lets-talk-about-broad-phase)


# GPU
* [GPU Gems 3: Chapter 32. Broad-Phase Collision Detection with CUDA](https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch32.html)
* [GPU Gems 3: Chapter 29. Real-Time Rigid Body Simulation on GPUs](https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch29.html)
* [GPU Gems 3: Chapter 33. LCP Algorithms for Collision Detection Using CUDA](https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch33.html)

* https://devblogs.nvidia.com/thinking-parallel-part-ii-tree-traversal-gpu/


# Libraries
## Bullet3
* [Bullet’s Collision Algorithm](https://andysomogyi.github.io/mechanica/bullet.html)


-----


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
Given a set _S_ of points in the plane, the Voronoi region of a point _P_ in _S_ is defined as the set of points in the plane closer to (or as close to) _P_ than to any other points in _S_.

### 3.11 Minkowski Sum and Difference
* The Minkowski difference is important from a collision detection perspective because two point sets A and B collide (that is, have one or more points in common) if and only if their Minkowski difference C (C = A - B) contains the origin.
* computing the minimum distance between A and B is equivalent to computing the minimum distance between C and the origin.

* The Minkowski difference of two objects is also sometimes referred to as the _translational configuration space obstacle_ (or TCSO). Queries on the TCSO are said to be performed in _configuration space_.

## Chapter 4 Bounding Volumes
### 4.1 Desirable BV Characteristics
Desirable properties for bounding volumes include:
* ● Inexpensive intersection tests
* ● Tight fitting
* ● Inexpensive to compute
* ● Easy to rotate and transform
* ● Use little memory

### 4.2 Axis-aligned Bounding Boxes (AABBs)
#### 4.2.1 AABB-AABB Intersection
#### 4.2.2 Computing and Updating AABBs
For updating or reconstructing the AABB, there are four common strategies:
* ● Utilizing a fixed-size loose AABB that always encloses the object
* ● Computing a tight dynamic reconstruction from the original point set
* ● Computing a tight dynamic reconstruction using hill climbing
* ● Computing an approximate dynamic reconstruction from the rotated AABB
#### 4.2.3 AABB from the Object Bounding Sphere
#### 4.2.4 AABB Reconstructed from Original Point Set
#### 4.2.5 AABB from Hill-climbing Vertices of the Object Representation
#### 4.2.6 AABB Recomputed from Rotated AABB

### 4.3 Spheres
#### 4.3.1 Sphere-sphere Intersection
#### 4.3.2 Computing a Bounding Sphere
#### 4.3.3 Bounding Sphere from Direction of Maximum Spread
principal component analysis (PCA)
#### 4.3.4 Bounding Sphere Through Iterative Refinement
#### 4.3.5 The Minimum Bounding Sphere
Welzl’s algorithm

### 4.4 Oriented Bounding Boxes (OBBs)
#### 4.4.2 Making the Separating-axis Test Robust
#### 4.4.3 Computing a Tight OBB
// TODO
#### 4.4.4 Optimizing PCA-based OBBs
// TODO
#### 4.4.5 Brute-force OBB Fitting

### 4.5 Sphere-swept Volumes (SSVs)
* sphere-swept points (SSPs): spheres
* sphere-swept lines (SSLs): capsules (capped cylinders or spherocylinders)
* sphere-swept rectangles (SSRs): lozenges
#### 4.5.1 Sphere-swept Volume Intersection
#### 4.5.2 Computing Sphere-swept Bounding Volumes

### 4.6 Halfspace Intersection Volumes
#### 4.6.1 Kay–Kajiya Slab-based Volumes
#### 4.6.2 Discrete-orientation Polytopes (k-DOPs)
discrete-orientation polytopes (k-DOPs) or fixed-direction hulls (FDHs)

> The largest drawback to k-DOPs is that even if the volumes are rarely colliding the k-DOPs must still be updated, or “tumbled.”

> In general, k-DOPs perform best when there are few dynamic objects being tested against many static objects (few k-DOPs have to update) or when the same object is involved in several tests (the cost of updating the k-DOP is amortized over the tests).

#### 4.6.3 k-DOP–k-DOP Overlap Test
#### 4.6.4 Computing and Realigning k-DOPs

method of alternating projection (MAP)
#### 4.6.5 Approximate Convex Hull Intersection Tests

## Chapter 5 Basic Primitive Tests
### 5.1 Closest-point Computations
#### 5.1.1 Closest Point on Plane to Point
#### 5.1.2 Closest Point on Line Segment to Point
##### 5.1.2.1 Distance of Point to Segment
#### 5.1.3 Closest Point on AABB to Point
##### 5.1.3.1 Distance of Point to AABB
#### 5.1.4 Closest Point on OBB to Point
##### 5.1.4.1 Distance of Point to OBB
##### 5.1.4.2 Closest Point on 3D Rectangle to Point
#### 5.1.5 Closest Point on Triangle to Point
// TODO

### 5.2 Testing Primitives
#### 5.2.1 Separating-axis Test
* separating hyperplane theorem: given two convex sets A and B, either the two sets are intersecting or there exists a separating hyperplane P such that A is on one side of P and B is on the other.

For two general polytopes with the same number of faces (F) and edges (E) there are 2F + E^2 potential separating axes.
* ● Axes parallel to face normals of object A
* ● Axes parallel to face normals of object B
* ● Axes parallel to the vectors resulting from the cross products of all edges in A with all edges in B
##### 5.2.1.1 Robustness of the Separating-axis Test

#### 5.2.2 Testing Sphere Against Plane
// TODO


## Chapter 6 Bounding Volume Hierarchies
### 6.1 Hierarchy Design Issues

### 6.2 Building Strategies for Hierarchy Construction

### 6.3 Hierarchy Traversal
#### 6.3.1 Descent Rules
#### 6.3.2 Generic Informed Depth-first Traversal
#### 6.3.3 Simultaneous Depth-first Traversal
#### 6.3.4 Optimized Leaf-direct Depth-first Traversal

### 6.4 Sample Bounding Volume Hierarchies
#### 6.4.1 OBB Trees
> It can also be shown that hierarchies of OBBs converge quadratically to match the bounded geometry, whereas AABBs and spheres converge only linearly.
#### 6.4.2 AABB Trees and BoxTrees

### 6.5 Merging Bounding Volumes

### 6.6 Efficient Tree Representation and Traversal

### 6.7 Improved Queries Through Caching
* positive (meaning it helps in more quickly detecting that the two objects are colliding)
* negative (meaning it aids in determining the separation of the two objects)
* witnesses: Specific pieces of information that can help quickly answer decision problems
#### 6.7.1 Surface Caching: Caching Intersecting Primitives
* shared cache: a global cache that contains any number of pair entries
* distributed cache: a local cache wherein the primitives are stored within the objects themselves
#### 6.7.2 Front Tracking
front of the tree serves as witness to the disjointedness of the two objects