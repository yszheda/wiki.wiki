* [Memory access is O(N^[1/3])](https://vitalik.eth.limo/general/2025/10/05/memory13.html)

# Flame Graph
* [Memory Leak (and Growth) Flame Graphs](http://www.brendangregg.com/FlameGraphs/memoryflamegraphs.html)
## `brk()` syscall
`brk()` syscall sets the program break point: the end of the heap segment (aka the process data segment). `brk()` isn't called by the application directly, but rather the user-level allocator which provides the `malloc()` / `free()` interface. Such allocators typically don't give memory back the OS, keeping freed memory as a cache for future allocations. And so, `brk()` is typically for growth only (not shrinks).

What brk() tracing can tell us is the code paths that lead to heap expansion. This could be either:
* A memory growth code path
* A memory leak code path
* An innocent application code path, that happened to spill-over the current heap size
* Asynchronous allocator code path, that grew the application in response to diminishing free space


## `mmap()` syscall
The `mmap()` syscall may be explicitly used by the application for loading data files or creating working segments, especially during initialization and application start. In this context, we're interested in creeping application growth, which may occur via `mmap()` if the allocator uses it instead of `brk()`. glibc does this for larger allocations, which can be returned to the system using `munmap()`.

Unlike `brk()`, `mmap()` calls don't necessarily mean growth, as they may be freed shortly after using `munmap()`. And so tracing `mmap()` may show many new mappings, but most or all of them are neither growth nor leaks. If your system has frequent short-lived processes (eg, doing a software build), the `mmap()`s as part of process initialization can flood the trace.

# ***[[What every programmer should know about memory]]***

* [What every programmer should know about memory, Part 1](https://lwn.net/Articles/250967/)
* https://github.com/121786404/C_Memory

# Profile
* [Profiling heap usage](http://goog-perftools.sourceforge.net/doc/heap_profiler.html)

# SRAM DRAM

* [深入内存/主存：解剖DRAM存储器](https://zhuanlan.zhihu.com/p/561501585)
* [SRAM与SDRAM的区别](http://www.cnblogs.com/spartan/archive/2011/05/06/2038747.html)
* [DRAM核心设计的新旧存取技术差异](http://www.eepw.com.cn/article/201711/371352.htm)

## [Rowhammer](https://en.wikipedia.org/wiki/Row_hammer)

* [Sabotaging AI models with GPUHammer](https://www.zach.be/p/sabotaging-ai-models-with-gpuhammer)

# Page

* [What are memory mapped page and anonymous page?](https://stackoverflow.com/questions/13024087/what-are-memory-mapped-page-and-anonymous-page)

# Working Set
* [Working Set Size Estimation](http://www.brendangregg.com/wss.html)

# UMA & NUMA

## [Uniform Memory Access (UMA) vs Non-uniform Memory Access (NUMA)](https://www.geeksforgeeks.org/computer-organization-architecture/difference-between-uniform-memory-access-uma-and-non-uniform-memory-access-numa/)

* UMA
  * Pros:
    * Easy to Implement
    * Low Latency
    * Low Cost
  * Cons:
    * Limited Scalability
    * Limited Bandwidth
    * Limited Memory Capacity
* NUMA
  * Pros:
    * Improved performance
    * Scalability
    * Reduced memory contention
  * Cons:
    * Complexity
    * Higher cost
    * Performance variability

Feature | UMA (Uniform Memory Access) | NUMA (Non-Uniform Memory Access)
-- | -- | --
Memory Access Time | Same (uniform) for all processors | Varies depending on memory location
Memory Controller | Single shared memory controller | Multiple memory controllers (one per node)
Performance | Slower for large systems due to contention | Faster and scalable for large systems
Bandwidth | Limited | Higher due to distributed memory
Scalability | Low | High
Architecture Usage | General-purpose and time-sharing systems | High-performance and parallel systems
Interconnection | Bus-based (Single, Multiple, Crossbar) | Hierarchical/Tree-based interconnect
Memory Organization | Centralized memory | Distributed memory
Examples | Sun Starfire, Compaq Alpha Server, HP V Series | Cray, TC-2000, BBN systems

---

## The 2016 NUMA Deep Dive Series

### [NUMA Deep Dive Part 1: From UMA to NUMA](https://frankdenneman.ai/2016-07-07-numa-deep-dive-part-1-uma-numa/)

To improve scalability and performance three critical changes are made to the shared-memory multiprocessors architecture;
* Non-Uniform Memory Access organization
* Point-to-Point interconnect topology
* Scalable cache coherence solutions

Non-interleaved enabled NUMA = SUMA
<img width="750" height="236" alt="image" src="https://github.com/user-attachments/assets/920172f1-176c-4913-85d7-5b66dc654f39" />

### [NUMA Deep Dive Part 2: System Architecture](https://frankdenneman.ai/2016-07-08-numa-deep-dive-part-2-system-architecture/)

### [NUMA Deep Dive Part 3: Cache Coherency](https://frankdenneman.ai/2016-07-11-numa-deep-dive-part-3-cache-coherency/)


# [Architecting AI Infrastructure](https://frankdenneman.ai/ai-infrastructure/)
# [Understanding AI Memory](https://frankdenneman.ai/understanding-ai-memory/)
