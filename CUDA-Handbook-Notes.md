# Chap. 12 Reduction
## Overview
## Two-Pass Reduction

> When writing warp synchronous code, the `volatile` keyword must be used for the pointers into shared memory. Otherwise, the compiler may introduce optimizations that change the order of memory operations and the code will not work correctly.

## Single-Pass Reduction

The `__threadfence()` causes all threads in the block to wait until any pending memory transactions have been posted to device memory. When `__threadfence()` is executed, writes to global memory are visible to all threads, not just the calling thread or threads in the block.

## Reduction with Atomics
## Arbitrary Block Sizes
## Reduction Using Arbitrary Data Types

```cpp
template<class T>
struct SharedMemory
{
    __device__ inline operator       T*()
    {
        extern __shared__ int __smem[];
        return (T*) (void *) __smem;
    }
    __device__ inline operator const T*() const
    {
        extern __shared__ int __smem[];
        return (T*) (void *) __smem;
    }
};
```

> a specialization of the `SharedMemory` template must be declared; otherwise, the compiler will generate the following error:

> ```
> Error: Unaligned memory accesses not supported
> ```

我个人喜欢的方式：

```cpp
extern __shared__ int __smemInt[];
extern __shared__ T __smemT[];
```

## Predicate Reduction

**WARP-LEVEL PRIMITIVES**

```cpp
int __ballot( int p );
```

`__ballot()` evaluates a condition for all threads in the warp and returns a 32-bit word, where each bit gives the condition for the corresponding thread in the warp. Since `__ballot()` broadcasts its result to every thread in the warp, it is effectively a reduction across the warp.

See [Warp Vote Functions](http://docs.nvidia.com/cuda/cuda-c-programming-guide/#warp-vote-functions)

```cpp
int __popc( int i );
```

`__popc` returns the number of set bits in the input word.

```cpp
int __syncthreads_count( int p );
```

`__syncthreads_count` waits until all warps in the threadblock have arrived, then broad- casts to all threads in the block the number of threads for which the input condition was true. (SM 2.0)

## Warp Reduction with Shuffle

> Kepler added shuffle instructions that enable data interchange between threads within a warp without staging the data through shared memory. Although these instructions execute with the same latency as shared memory, they have the benefit of doing the exchange without performing both a read and a write, and they can reduce shared memory usage.

# Chap. 13 Scan

**Scan / prefix scan / prefix sum / parallel prefix sum** is used as a building block for:
* • Radix sort
* • Quick sort
* • Stream compaction and stream splitting 
* • Sparse matrix-vector multiplication
* • Minimum spanning tree construction
* • Computation of summed area tables

## Overview

prefix dependency

Blelloch's two-pass algorithm

```
upsweep(a, N)
for d from 0 to (lg N) - 1
    in parallel for i from 0 to N - 1 by 2^(d+1)
        a[i + 2^(d+1) - 1] += a[i + 2^(d-1)]
```

```
downsweep(a, N)
    a[N - 1] = 0
    for d from (lg N) - 1 downto 0
        in parallel for i from 0 to N - 1 by 2^(d+1)
            t := a[i + 2^d - 1]
            a[i + 2^d - 1] = a[i + 2^(d+1) - 1]
            a[i + 2^(d+1) - 1] += t
```

## Scan and Circuit Design

* Brent-Kung circuit
* Sklansky (minimum-depth) circuit
* Kogge-Stone circuit

## CUDA Implementations

### Scan-then-fan (recursive)

// TODO

### Reduce-then-scan (recursive)

// TODO

### Two-level reduce-then-scan

## Warp Scans
warp scan modeled on the Kogge-Stone circuit (work-inefficient)

// TODO

## Stream Compaction

// TODO

# Chap. 14 N-Body





