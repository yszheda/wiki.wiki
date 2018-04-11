* [Creation of std::thread slows down main program by 50%](https://stackoverflow.com/questions/28613328/creation-of-stdthread-slows-down-main-program-by-50)
* [Why is std::async slow compared to simple detached threads?](https://stackoverflow.com/questions/37362865/why-is-stdasync-slow-compared-to-simple-detached-threads)


* [A Thread Pool with C++11](http://progsch.net/wordpress/?p=81)

* [Concurrency note](https://people.cs.pitt.edu/~xianeizhang/notes/Concurrency.html)
* [MULTI-THREADED PROGRAMMING WITH C++11 - PART A](http://www.bogotobogo.com/cplusplus/multithreaded4_cplusplus11.php)

-----
* [Why using more threads makes it slower than using less threads](https://unix.stackexchange.com/questions/80424/why-using-more-threads-makes-it-slower-than-using-less-threads)
* [Reusing thread in loop c++](https://stackoverflow.com/questions/26516683/reusing-thread-in-loop-c)


# `std::thread::native_handle`
* http://en.cppreference.com/w/cpp/thread/thread/native_handle
* [Obtaining thread Core affinity in C++ 11 through pthreads](https://stackoverflow.com/questions/16034448/obtaining-thread-core-affinity-in-c-11-through-pthreads)
* [How to ensure that std::thread are created in multi core?](https://stackoverflow.com/questions/15802208/how-to-ensure-that-stdthread-are-created-in-multi-core)


# `std::future`
* http://en.cppreference.com/w/cpp/thread/future/wait_for
* [Get the status of a std::future](https://stackoverflow.com/questions/10890242/get-the-status-of-a-stdfuture)
```cpp
template<typename R>
  bool is_ready(std::future<R> const& f)
  { return f.wait_for(std::chrono::seconds(0)) == std::future_status::ready; }
```


# `thread_local`
* [How to allocate thread local storage?](https://stackoverflow.com/questions/6021273/how-to-allocate-thread-local-storage)
* [boost::thread_specific_ptr](http://www.boost.org/doc/libs/1_34_0/doc/html/boost/thread_specific_ptr.html)
* [How does the gcc `__thread` work?](https://stackoverflow.com/questions/32245103/how-does-the-gcc-thread-work)
* [线程本地存储TLS(Thread Local Storage)的原理和实现——分类和原理](http://www.cppblog.com/Tim/archive/2012/07/04/181018.html)

# `this_thread`
* http://en.cppreference.com/w/cpp/thread/sleep_for
* http://en.cppreference.com/w/cpp/thread/yield
* [Multithreading, when to yield versus sleep](https://stackoverflow.com/questions/2668546/multithreading-when-to-yield-versus-sleep)


# Trouble shooting
## terminate called without an active exception Program received signal SIGABRT, Aborted.
* [thread terminate called without an active exception](https://stackoverflow.com/questions/6257370/thread-terminate-called-without-an-active-exception)
* [C++ terminate called without an active exception](https://stackoverflow.com/questions/7381757/c-terminate-called-without-an-active-exception)