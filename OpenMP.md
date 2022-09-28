* https://computing.llnl.gov/tutorials/openMP/

* [OpenMP set_num_threads() is not working](https://stackoverflow.com/questions/11095309/openmp-set-num-threads-is-not-working)
* [omp parallel vs. omp parallel for](https://stackoverflow.com/questions/1448318/omp-parallel-vs-omp-parallel-for)

* [Is it possible to use OpenMP library with Android NDK?](https://stackoverflow.com/questions/6375028/is-it-possible-to-use-openmp-library-with-android-ndk)

# version
* [How to check the version of OpenMP on Linux](https://stackoverflow.com/questions/1304363/how-to-check-the-version-of-openmp-on-linux)


# Ranged for
* [How do I parallelize a for loop through a C++ std::list using OpenMP?](https://stackoverflow.com/questions/8691459/how-do-i-parallelize-a-for-loop-through-a-c-stdlist-using-openmp)
* [Using OpenMP with C++11 range-based for loops?](https://stackoverflow.com/questions/17848521/using-openmp-with-c11-range-based-for-loops)

```
#pragma omp parallel
{
   #pragma omp single
   {
      for (auto x : stl_container)
      {
         #pragma omp task
         {
            // Do something with x, e.g.
            compute(x);
         }
      }
   }
}
```

* [Parallel for loop in openmp](https://stackoverflow.com/questions/11773115/parallel-for-loop-in-openmp)

# cancel
* [How to process return in OpenMP parallel code?](https://stackoverflow.com/questions/41886513/how-to-process-return-in-openmp-parallel-code)
* [breaking out of structured block in openmp](https://stackoverflow.com/questions/15858499/breaking-out-of-structured-block-in-openmp)
* [`#pragma omp cancel`](https://www.ibm.com/support/knowledgecenter/en/SSXVZZ_16.1.0/com.ibm.xlcpp161.lelinux.doc/compiler_ref/prag_omp_cancel.html)
* [OpenMP: Cancel and cancellation points](http://jakascorner.com/blog/2016/08/omp-cancel.html)

# reduction
* [openmp parallel for loop with two or more reductions](https://stackoverflow.com/questions/9388167/openmp-parallel-for-loop-with-two-or-more-reductions)

```
#include <iostream>
#include <cmath>

int main(){
    double sum_i = 0, max_i = -1;
    #pragma omp parallel for reduction(+:sum_i) reduction(max:max_i)
    for (int i=0; i<5000; i++){
        sum_i += i;
        if (i > max_i)
            max_i = i;
    }
    std::cout << "Sum = " << sum_i << std::endl;
    std::cout << "Max = " << max_i << std::endl;
    return 0;
}
```

* [OpenMP topic: Reductions](http://pages.tacc.utexas.edu/~eijkhout/pcse/html/omp-reduction.html)

## custom reduction
* [Openmp and reduction on std::vector?](https://stackoverflow.com/questions/43168661/openmp-and-reduction-on-stdvector)
* [OpenMP for loop with std::vector and scalar variable with reduction](https://stackoverflow.com/questions/38422224/openmp-for-loop-with-stdvector-and-scalar-variable-with-reduction/38457159)
* [private variables vs reduction in OMP](https://stackoverflow.com/questions/49278188/private-variables-vs-reduction-in-omp)
* [Iterate over unordered_map in parallel for, without auxiliary container for keys [duplicate]](https://stackoverflow.com/questions/49806358/iterate-over-unordered-map-in-parallel-for-without-auxiliary-container-for-keys?noredirect=1&lq=1)
* [OpenMP/__gnu_parallel for an unordered_map](https://stackoverflow.com/questions/26034642/openmp-gnu-parallel-for-an-unordered-map)

# nested loop
* [How does OpenMP handle nested loops?](https://stackoverflow.com/questions/13357065/how-does-openmp-handle-nested-loops)
* [Programming Parallel Computers - Chapter 3: Multithreading with OpenMP](https://ppc.cs.aalto.fi/ch3/nested/)
* [OpenMP API User's Guide - Chapter 2: Nested Parallelism](https://docs.oracle.com/cd/E19059-01/stud.10/819-0501/2_nested.html)

# CMake
* https://cliutils.gitlab.io/modern-cmake/chapters/packages/OpenMP.html
* https://cmake.org/cmake/help/v3.17/module/FindOpenMP.html

* [How to set linker flags for OpenMP in CMake's try_compile function](https://stackoverflow.com/questions/12399422/how-to-set-linker-flags-for-openmp-in-cmakes-try-compile-function)
* [CMake cannot find OpenMP](https://stackoverflow.com/questions/17633513/cmake-cannot-find-openmp)
* [Specify OpenMP to GCC](https://stackoverflow.com/questions/6351961/specify-openmp-to-gcc)
* [Is this explicit linking against OpenMP::OpenMP_CXX still necessary with this CMake linking command?](https://stackoverflow.com/questions/62475273/is-this-explicit-linking-against-openmpopenmp-cxx-still-necessary-with-this-cm)

# `_OPENMP`
* [Ignore OpenMP on machine that does not have it](https://stackoverflow.com/questions/1300180/ignore-openmp-on-machine-that-does-not-have-it)

```
#if defined(_OPENMP)
   #pragma omp ...
#endif
```

* [What preprocessor define does -fopenmp provide?](https://stackoverflow.com/questions/30803126/what-preprocessor-define-does-fopenmp-provide)

```
diff <(cpp -dM -fopenmp </dev/null) <(cpp -dM </dev/null)
```

* [How to tell if OpenMP is working?](https://stackoverflow.com/questions/10481623/how-to-tell-if-openmp-is-working)


# Thread Pool
* [Performance with thread pooling in OpenMP](https://software.intel.com/en-us/forums/intel-moderncode-for-parallel-architectures/topic/624017)
* [Advanced OpenMP](https://www.linuxjournal.com/content/advanced-openmp)

# Profile

* [How to profile OpenMP bottlenecks](https://stackoverflow.com/questions/7181078/how-to-profile-openmp-bottlenecks)
* [How can I profile C++ code running in Linux?](https://stackoverflow.com/questions/375913/how-can-i-profile-c-code-running-in-linux/378024#378024)

* [为什么服务器linux下用openmp结果比单线程还要慢?](https://www.zhihu.com/question/23772041/answer/71541130)
* [为什么用OpenMP并行计算会出现比单线程还要慢？该怎样正确使用OpenMP？](https://www.zhihu.com/question/23556249/answer/24957538)

* [mac上安装gcc不支持openmp，如何让他支持？](https://www.zhihu.com/question/25739758/answer/44293283)

* [A whirlwind tour of Arm MAP's new OpenMP profiling capabilities](https://community.arm.com/tools/hpc/b/hpc/posts/profiling-openmp-allinea-map-50)

# Environment Variables
* [Environment variables for OpenMP](https://www.ibm.com/support/knowledgecenter/SSLTBW_2.2.0/com.ibm.zos.v2r2.cbcux01/ruomprun.htm)
* [2.25. OpenMP Environment Variables](http://docs.cray.com/books/S-2179-52/html-S-2179-52/z1050587246oswald.html)

## `OMP_NUM_THREADS`

## `OMP_THREAD_LIMIT`

# Trouble-shooting
## `-lgomp`
* https://grasswiki.osgeo.org/wiki/OpenMP
* [Difference between linking OpenMP with -fopenmp and -lgompg-0](https://stackoverflow.com/questions/22938238/difference-between-linking-openmp-with-fopenmp-and-lgomp)