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

