# Error Handling

```c
#define CHECK(call) { \
 cudaError_t err; \
 if ( (err = (call)) != cudaSuccess) { \
 fprintf(stderr, "Got error %s at %s:%d\n", cudaGetErrorString(err), \
 __FILE__, __LINE__); \
 exit(1); \
 } \
}
```

```c
template< typename T >
void check(T result, char const *const func, const char *const file, int const line)
{
    if (result)
    {
        fprintf(stderr, "CUDA error at %s:%d code=%d(%s) \"%s\" \n",
                file, line, static_cast<unsigned int>(result), _cudaGetErrorEnum(result), func);
        DEVICE_RESET
        // Make sure we call CUDA Device Reset before exiting
        exit(EXIT_FAILURE);
    }
}

#ifdef __DRIVER_TYPES_H__
// This will output the proper CUDA error strings in the event that a CUDA host call returns an error
#define checkCudaErrors(val)           check ( (val), #val, __FILE__, __LINE__ )

// This will output the proper error string when calling cudaGetLastError
#define getLastCudaError(msg)      __getLastCudaError (msg, __FILE__, __LINE__)

inline void __getLastCudaError(const char *errorMessage, const char *file, const int line)
{
    cudaError_t err = cudaGetLastError();

    if (cudaSuccess != err)
    {
        fprintf(stderr, "%s(%i) : getLastCudaError() CUDA error : %s : (%d) %s.\n",
                file, line, errorMessage, (int)err, cudaGetErrorString(err));
        DEVICE_RESET
        exit(EXIT_FAILURE);
    }
}
#endif
```

* [CUDA编程中的错误处理](http://notes.maxwi.com/2017/03/29/cuda-error-handle/)

* [How to debug kernel throwing an exception?](https://devtalk.nvidia.com/default/topic/545591/how-to-debug-kernel-throwing-an-exception-/)
* [Error handling in CUDA kernels](https://devtalk.nvidia.com/default/topic/495403/error-handling-in-cuda-kernels/)
```cpp
// Macro to catch CUDA errors in kernel launches
#define CHECK_LAUNCH_ERROR()                                          \
do {                                                                  \
    /* Check synchronous errors, i.e. pre-launch */                   \
    cudaError_t err = cudaGetLastError();                             \
    if (cudaSuccess != err) {                                         \
        fprintf (stderr, "Cuda error in file '%s' in line %i : %s.\n",\
                 __FILE__, __LINE__, cudaGetErrorString(err) );       \
        exit(EXIT_FAILURE);                                           \
    }                                                                 \
    /* Check asynchronous errors, i.e. kernel failed (ULF) */         \
    err = cudaThreadSynchronize();                                    \
    if (cudaSuccess != err) {                                         \
        fprintf (stderr, "Cuda error in file '%s' in line %i : %s.\n",\
                 __FILE__, __LINE__, cudaGetErrorString( err) );      \
        exit(EXIT_FAILURE);                                           \
    }                                                                 \
} while (0)
```

* [How to do error checking in CUDA](https://codeyarns.com/2011/03/02/how-to-do-error-checking-in-cuda/)

```cpp
// Define this to turn on error checking
#define CUDA_ERROR_CHECK

#define CudaSafeCall( err ) __cudaSafeCall( err, __FILE__, __LINE__ )
#define CudaCheckError()    __cudaCheckError( __FILE__, __LINE__ )

inline void __cudaSafeCall( cudaError err, const char *file, const int line )
{
#ifdef CUDA_ERROR_CHECK
    if ( cudaSuccess != err )
    {
        fprintf( stderr, "cudaSafeCall() failed at %s:%i : %s\n",
                 file, line, cudaGetErrorString( err ) );
        exit( -1 );
    }
#endif

    return;
}

inline void __cudaCheckError( const char *file, const int line )
{
#ifdef CUDA_ERROR_CHECK
    cudaError err = cudaGetLastError();
    if ( cudaSuccess != err )
    {
        fprintf( stderr, "cudaCheckError() failed at %s:%i : %s\n",
                 file, line, cudaGetErrorString( err ) );
        exit( -1 );
    }

    // More careful checking. However, this will affect performance.
    // Comment away if needed.
    err = cudaDeviceSynchronize();
    if( cudaSuccess != err )
    {
        fprintf( stderr, "cudaCheckError() with sync failed at %s:%i : %s\n",
                 file, line, cudaGetErrorString( err ) );
        exit( -1 );
    }
#endif

    return;
}
```

* [CUDA::Minimal and Error Handling](http://blogs.perl.org/users/david_mertens/2011/07/cudaminimal-and-error-handling.html)

---
* [How to Query Device Properties and Handle Errors in CUDA C/C++](https://devblogs.nvidia.com/parallelforall/how-query-device-properties-and-handle-errors-cuda-cc/)

```cpp
saxpy<<<(N+255)/256, 256>>>(N, 2.0, d_x, d_y);
cudaError_t errSync  = cudaGetLastError();
cudaError_t errAsync = cudaDeviceSynchronize();
if (errSync != cudaSuccess) 
  printf("Sync kernel error: %s\n", cudaGetErrorString(errSync);
if (errAsync != cudaSuccess)
  printf("Async kernel error: %s\n", cudaGetErrorString(errAsync);
```

# Timer
```cpp
#ifndef __GPU_TIMER_H__
#define __GPU_TIMER_H__

struct GpuTimer
{
      cudaEvent_t start;
      cudaEvent_t stop;

      GpuTimer()
      {
            cudaEventCreate(&start);
            cudaEventCreate(&stop);
      }

      ~GpuTimer()
      {
            cudaEventDestroy(start);
            cudaEventDestroy(stop);
      }

      void Start()
      {
            cudaEventRecord(start, 0);
      }

      void Stop()
      {
            cudaEventRecord(stop, 0);
      }

      float Elapsed()
      {
            float elapsed;
            cudaEventSynchronize(stop);
            cudaEventElapsedTime(&elapsed, start, stop);
            return elapsed;
      }
};

#endif  /* __GPU_TIMER_H__ */
```

* https://stackoverflow.com/questions/7876624/timing-cuda-operations
* https://github.com/thrust/thrust/blob/master/examples/include/timer.h

# Smart Pointer
* [Bringing CUDA into the year 2011: C++11 smart pointers with CUDA, CUB, nccl, streams, and CUDA Unified Memory Management with CUB and CUBLAS](https://ernestyalumni.wordpress.com/2017/09/28/bringing-cuda-into-the-year-2011-c11-smart-pointers-with-cuda-cub-nccl-streams-and-cuda-unified-memory-management-with-cub-and-cublas/#more-747)

* [Is there a CUDA smart pointer?](https://stackoverflow.com/questions/16509414/is-there-a-cuda-smart-pointer)
* https://github.com/dzitkowskik/CUDA-smart-pointers
* [Use of unique_ptr and cudaMalloc](https://stackoverflow.com/questions/47383386/use-of-unique-ptr-and-cudamalloc)
* https://github.com/BaderLab/ecuda/blob/master/include/ecuda/ptr/unique_ptr.hpp

```cpp
#include <cuda.h>
#include <cuda_runtime.h>

#define CUDA_CHECK(call) \
    do { \
        cudaError_t error; \
        if ((error = (call)) != cudaSuccess) {\
            fprintf(stderr, "CUDA error %s at %s:%d\n", cudaGetErrorString(error), __FILE__, __LINE__); \
            exit(1); \
        } \
    } while (0)


template <typename T, typename Deleter>
using unique_ptr_temp = std::unique_ptr<T, Deleter>;

// template <typename T>
// void device_ptr_deleter(T* ptr)
// {
//     CUDA_CHECK(cudaFree(ptr));
// }
//
// template <typename T>
// void host_ptr_deleter(T* ptr)
// {
//     CUDA_CHECK(cudaFreeHost(ptr));
// }

template <typename T>
struct device_ptr_deleter {
    void operator()(T* ptr) {
        CUDA_CHECK(cudaFree(ptr));
    }
};

template <typename T>
struct host_ptr_deleter {
    void operator()(T* ptr) {
        CUDA_CHECK(cudaFreeHost(ptr));
    }
};

template <typename T>
// using unique_ptr_device = unique_ptr_temp<T, decltype(device_ptr_deleter<T>)>;
// using unique_ptr_device = std::unique_ptr<T[], decltype(device_ptr_deleter<T>)>;
using unique_ptr_device = std::unique_ptr<T[], device_ptr_deleter<T>>;

template <typename T>
// using unique_ptr_host = unique_ptr_temp<T, decltype(host_ptr_deleter<T>)>;
// using unique_ptr_host = std::unique_ptr<T[], decltype(host_ptr_deleter<T>)>;
using unique_ptr_host = std::unique_ptr<T[], host_ptr_deleter<T>>;
```

# Interesting repos
* https://github.com/NervanaSystems/maxas
* https://github.com/jkehne/cuda-malloc-hook
* https://github.com/jkehne/GPUswap
* https://github.com/canonizer/libgpuvm