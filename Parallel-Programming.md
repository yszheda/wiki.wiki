# “Big Ideas”
* Scale “out”, not “up”
* * Scale out: add more computers
* * Scale up: more powerful computer
* Move processing to the data
* * Cluster have limited bandwidth
* Process data sequentially, avoid random access
* * Seeks are expensive, disk throughput is reasonable
* Seamless scalability
* * From the mythical man-month to the tradable machine-hour

# Parallel Programming Model
* Shared Memory
* * Pros: easy for data sharing and communication
* * Cons: synchronization problem
* Distributed Memory
* * Pros: easy for programming
* * Cons: communication cost
* SPMD: Single Program Multiple Data
* * programs have the necessary logic programmed into them to allow different tasks to branch or conditionally execute only parts of the program they are designed to execute
* MPMD: Multiple Program Multiple Data
* * Separate programs written for each processors
* * Processes spawn from the master process


* Pthread: shared memory, MPMD
* MPI: distributed memory, SPMD

# MPI

## Synchronous vs. blocking
* From the view of the pair of communicated processes
* * Synchronous communication --- sending and receiving data occurs simultaneously
* * Asynchronous communication --- sending and receiving data occurs non-simultaneously
* From the view of individual function call
* * Blocking --- has been used to describe routines that do not return until the transfer is completed
* * Non-blocking --- has been used to describe routines that return whether or not the message had been received
* Synchronous vs. blocking:
* * Synchronous comm.  commonly implemented by blocking call
* * Synchronous comm. intrinsically performs two action:  Transfer Data & Synchronize Processes

## Asynchronous/Non-Blocking Message Passing
* How message-passing routines can return before the message transfer has been completed?
* * Generally, a message buffer needed between source and destination to hold message
* * Message buffer is a memory space at the sender and/or receiver side
* * For send routine, once the local actions have been completed and the message is safely on its way, the process can continue with subsequent work

# OpenMP
Fork-Join model: the master thread forks a specified number of slave threads and divides task among them


# Partitioning & Divide-And-Conquer Strategies

## Examples
### Bucket Sort
### N-Body
#### Barnes-Hut Algorithm
* http://en.wikipedia.org/wiki/Barnes-Hut_simulation
* http://arborjs.org/docs/barnes-hut
* http://beltoforion.de/barnes_hut/barnes_hut_en.html
#### Orthogonal Recursive Bisection Method

# Pipelined Computation
## Examples
### Insertion Sort
### Prime Number Generation
每个node比较是否是当前prime的倍数
### Linear Equation Solver


# Synchronous Computation
## Barrier Implementations
* Counter Implementation: 同步节点数
* Tree Implementation
* Butterfly Implementation

### Counter Barrier Implementation
Counter-based barrier often have two phases:
* Arrival phase: a process enters arrival phase and does not leave this phase until all processes have arrived in this phase
* Departure phase: Processes are released after moving to the departure phase

## Deadlock
A set of blocked processes each holding some resources and waiting to acquire a resource held by another process in the set

### Necessary Conditions for Deadlock
* **Mutual exclusion**: only 1 process at a time can use a resource
* **Hold & Wait**: a process holding some resources and is waiting for another resource
* **No preemption**: a resource can be only released by a process voluntarily
* **Circular wait**: there exists a set {P0, P1, ..., Pn} of waiting processes such that P0 -> P1 -> P2 -> ...  -> Pn -> P0

**All four conditions must hold for possible deadlock!**

### Handling Deadlocks
* Ensure the system will never enter a deadlock state
* * deadlock prevention: ensure that at least one of the 4 necessary conditions cannot hold
* * deadlock avoidance: dynamically examines the resource-allocation state before allocation
* Allow to enter a deadlock state and then recover
* * deadlock detection
* * deadlock recovery
* Ignore the problem and pretend that deadlocks never occur in the system
* * used by most operating systems, including UNIX.

## Examples
* Prefix Sum
* System of Linear Equations
* Heat Distribution

// TODO


# Load-Balancing & Termination Detection
## Load-Balancing
### Static Load-Balancing
### Dynamic Load Balancing
Approaches
* Centralized Work Pool
* Decentralized Work Pool
* Fully Distributed Work Pool
## Distributed Termination Detection
Termination at time t, must satisfy:
* Application-specific local termination conditions exist throughout the collection of processes
* There are no messages in transit between processes

// TODO
* Single-Pass Ring Termination Algorithm
* Dual-Pass Ring Termination Algorithm

# Sorting
## Parallel Bubble Sort: pipeline
* Sequential: O(n^2)
* Parallel: O(2n)
## Merge Sort
* Sequential: O(nlogn)
* Parallel: O(2n)
## Quick Sort
* Sequential: O(nlogn)
* Parallel: O(2n)
## Bitonic Mergesort
* 两个序列，一个升序，一个降序。
* O(logn * logn)
### Characteristic of Botonic Sequence
对相应元素做compare-and-exchange，仍得到Botonic Sequence，且其中一个Botonic Sequence的元素都小于另一个Botonic Sequence的的元素。
## Rank Sort
## Counting Sort
* If the numbers are integers and the range is known, Coding the rank sort algorithm to reduce the sequential time from O(n^2) to O(n) 
* Use array c[] to count the histogram of values
* Complexity:
* * Sequential: O(n + m)
* * Parallel with n processors: O(logn)

