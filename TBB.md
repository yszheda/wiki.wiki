* https://software.intel.com/en-us/node/506153



# Comparison
* [Intel TBB vs Boost](https://stackoverflow.com/questions/7130020/intel-tbb-vs-boost)
* [pthread vs intel TBB and their relation to OpenMP?](https://stackoverflow.com/questions/14082360/pthread-vs-intel-tbb-and-their-relation-to-openmp)
* [TBB parallel_for vs std::thread](http://answers.opencv.org/question/39857/tbb-parallel_for-vs-stdthread/)
* [TBB vs. C++ 11 concurrency](https://software.intel.com/en-us/forums/intel-threading-building-blocks/topic/278721)
* [TBB equivalants in C++11](https://stackoverflow.com/questions/38798207/tbb-equivalants-in-c11)


* [Simplest TBB example](https://stackoverflow.com/questions/10607215/simplest-tbb-example/10609806#10609806)


# `parallel_for`
* [parallel_for is easier with lambdas, Intel® Threading Building Blocks](https://software.intel.com/en-us/blogs/2009/08/03/parallel_for-is-easier-with-lambdas-intel-threading-building-blocks)
* https://www.threadingbuildingblocks.org/docs/help/tbb_userguide/parallel_for.html
* [TBB基础之parallel_for](http://blog.csdn.net/zoufeiyy/article/details/1887579)


# container
* [TBB之concurrent_vector](http://blog.csdn.net/shaomingliang499/article/details/50629718)
* [Converting concurrent_vector to std::vector](https://stackoverflow.com/questions/24066261/converting-concurrent-vector-to-stdvector)


# Intel Threading Building Blocks
## Chap.1 Why Threading Building Blocks?
### Comparison with Raw Threads and MPI
> Raw threads and MPI expose the control of parallelism at its lowest level. They represent the **assembly languages of parallelism**.

### Comparison with OpenMP
> Threading Building Blocks does away with this in favor of a single, automatic, divide-and-conquer approach to scheduling. Implemented with **work stealing** (a technique for moving tasks from loaded processors to idle ones), it compares favorably to dynamic or guided scheduling, but without the problems of a centralized dealer.

## Chap.2 Thinking Parallel
## Decomposition
### Data Parallelism
* embarrassingly parallel
### Task Parallelism
* can be embarrassingly parallel
### Pipelining (Task and Data Parallelism Together)
### Mixed Solutions
* **coarse-grained** parallelism: the interactions between the tasks are infrequent
* **fine-grained** parallelism: frequent interactions



# Intel® Threading Building Blocks Tutorial
## Chap.3 Parallelizing Simple Loops
### 3.2 `parallel_for`
#### 3.2.3 Controlling Chunking
> A rule of thumb is that grainsize iterations of operator() should take at least 100,000 clock cycles to execute.

> 1. Set the grainsize parameter higher than necessary. The grainsize is specified in units of loop iterations. If you have no idea of how many clock cycles an iteration might take, start with grainsize=100,000. The rationale is that each iteration normally requires at least one clock per iteration. In most cases, step 3 will guide you to a much smaller value.
> 2. Run your algorithm.
> 3. Iteratively halve the grainsize parameter and see how much the algorithm slows down or speeds up as the value decreases.

> Tip: A general rule of thumb for parallelizing loop nests is to parallelize the outermost one possible. The reason is that each iteration of an outer loop is likely to provide a bigger grain of work than an iteration of an inner loop.

#### 3.2.4 Bandwidth and Cache Affinity

> Using `affinity_partitioner` can significantly improve performance when:
> * The computation does a few operations per data access.
> * The data acted upon by the loop fits in cache.
> * The loop, or a similar loop, is re-executed over the same data.
> * There are more than two hardware threads available. If only two threads are available, the default scheduling in Intel® TBB usually provides sufficient cache affinity.

> `affinity_partitioner` should be considered a tool, not a cure-all, when there is a **low ratio of computations to memory accesses**.

#### 3.2.5 Partitioner Summary

> `simple_partitioner` can be useful in the following situations:
> 
> * The subrange size for operator() must not exceed a limit. That might be advantageous, for example, if your operator() needs a temporary array proportional to the size of the range. With a limited subrange size, you can use an automatic variable for the array instead of having to use dynamic memory allocation.
> * A large subrange might use cache inefficiently. For example, suppose the processing of a subrange involves repeated sweeps over the same memory locations. Keeping the subrange below a limit might enable the repeated
> referenced memory locations to fit in cache.
> * You want to tune to a specific machine.

### 3.3 `parallel_reduce`
> In general, the splitting constructor does two things:
> * Copy read-only information necessary to run the loop body.
> * Initialize the reduction variable(s) to the identity element of the operation(s).

## Chap.4 Parallelizing Complex Loops
### 4.1 Cook Until Done: `parallel_do`
> There are two ways that `parallel_do` can acquire work scalably.
> * The iterators can be random-access iterators.
> * The body argument to `parallel_do`, if it takes a second argument feeder of type `parallel_do<Item>&`, can add more work by calling `feeder.add(item)`. For example, suppose processing a node in a tree is a prerequisite to processing its descendants. With `parallel_do`, after processing a node, you could use `feeder.add` to add the descendant nodes. The instance of parallel_do does not terminate until all items have been processed.


