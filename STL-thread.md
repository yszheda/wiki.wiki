* [Creation of std::thread slows down main program by 50%](https://stackoverflow.com/questions/28613328/creation-of-stdthread-slows-down-main-program-by-50)
* [Why is std::async slow compared to simple detached threads?](https://stackoverflow.com/questions/37362865/why-is-stdasync-slow-compared-to-simple-detached-threads)


* [Concurrency note](https://people.cs.pitt.edu/~xianeizhang/notes/Concurrency.html)
* [MULTI-THREADED PROGRAMMING WITH C++11 - PART A](http://www.bogotobogo.com/cplusplus/multithreaded4_cplusplus11.php)

-----

* Multithreading in C++0x Series
* * [Multithreading in C++0x part 2: Starting Threads with Function Objects and Arguments](https://www.justsoftwaresolutions.co.uk/threading/multithreading-in-c++0x-part-2-function-objects-and-arguments.html)
* * [Multithreading in C++0x part 3: Starting Threads with Member Functions and Reference Arguments](https://www.justsoftwaresolutions.co.uk/threading/multithreading-in-c++0x-part-3.html)

```cpp
#include <thread>
#include <iostream>

class SayHello
{
public:
    void greeting(std::string const& message) const
    {
        std::cout<<message<<std::endl;
    }
};

int main()
{
    std::shared_ptr<SayHello> p(new SayHello);
    std::thread t(&SayHello::greeting,p,"goodbye");
    t.join();
}
```

* * [Multithreading in C++0x part 4: Protecting Shared Data](https://www.justsoftwaresolutions.co.uk/threading/multithreading-in-c++0x-part-4-protecting-shared-data.html)

```cpp
// Exception Safety and Mutexes
std::mutex m;
std::string s;

void append_with_lock_guard(std::string const& extra)
{
    std::lock_guard<std::mutex> lk(m);
    s+=extra;
}

void append_with_manual_lock(std::string const& extra)
{
    m.lock();
    try
    {
        s+=extra;
        m.unlock();
    }
    catch(...)
    {
        m.unlock();
        throw;
    }
}
```

* * [Multithreading in C++0x part 7: Locking multiple mutexes without deadlock](https://www.justsoftwaresolutions.co.uk/threading/multithreading-in-c++0x-part-7-locking-multiple-mutexes.html)

```cpp
class account
{
    std::mutex m;
    currency_value balance;
public:

    friend void transfer(account& from,account& to,
              currency_value amount)
  {
    std::lock(from.m,to.m);
    std::lock_guard<std::mutex> lock_from(from.m,std::adopt_lock);
    std::lock_guard<std::mutex> lock_to(to.m,std::adopt_lock);
    from.balance -= amount;
    to.balance += amount;
  }


  friend void transfer(account& from,account& to,
              currency_value amount)
{
    std::unique_lock<std::mutex> lock_from(from.m,std::defer_lock);
    std::unique_lock<std::mutex> lock_to(to.m,std::defer_lock);
    std::lock(lock_from,lock_to);
    from.balance -= amount;
    to.balance += amount;
}
};
```

* * [Multithreading in C++0x part 8: Futures, Promises and Asynchronous Function Calls](https://www.justsoftwaresolutions.co.uk/threading/multithreading-in-c++0x-part-8-futures-and-promises.html)

```
// Divide and Conquer using std::future

template<typename Iterator,typename Func>
void parallel_for_each(Iterator first,Iterator last,Func f)
{
    ptrdiff_t const range_length=last-first;
    if(!range_length)
        return;
    if(range_length==1)
    {
        f(*first);
        return;
    }

    Iterator const mid=first+(range_length/2);

    std::future<void> bgtask=std::async(&parallel_for_each<Iterator,Func>,
                                        first,mid,f);
    try
    {
        parallel_for_each(mid,last,f);
    }
    catch(...)
    {
        bgtask.wait();
        throw;
    }
    bgtask.get();   
}
```

```cpp
class aio
{
    class io_request
    {
        std::streambuf* is;
        unsigned read_count;
        std::promise<std::vector<char> > p;
    public:
        explicit io_request(std::streambuf& is_,unsigned count_):
            is(&is_),read_count(count_)
        {}
    
        io_request(io_request&& other):
            is(other.is),
            read_count(other.read_count),
            p(std::move(other.p))
        {}

        io_request():
            is(0),read_count(0)
        {}

        std::future<std::vector<char> > get_future()
        {
            return p.get_future();
        }

        void process()
        {
            try
            {
                std::vector<char> buffer(read_count);

                unsigned amount_read=0;
                while((amount_read != read_count) && 
                      (is->sgetc()!=std::char_traits<char>::eof()))
                {
                    amount_read+=is->sgetn(&buffer[amount_read],read_count-amount_read);
                }

                buffer.resize(amount_read);
                
                p.set_value(std::move(buffer));
            }
            catch(...)
            {
                p.set_exception(std::current_exception());
            }
        }
    };

    thread_safe_queue<io_request> request_queue;
    std::atomic_bool done;

    void io_thread()
    {
        while(!done)
        {
            io_request req=request_queue.pop();
            req.process();
        }
    }

    std::thread iot;
    
public:
    aio():
        done(false),
        iot(&aio::io_thread,this)
    {}

    std::future<std::vector<char> > queue_read(std::streambuf& is,unsigned count)
    {
        io_request req(is,count);
        std::future<std::vector<char> > f(req.get_future());
        request_queue.push(std::move(req));
        return f;
    }
    
    ~aio()
    {
        done=true;
        request_queue.push(io_request());
        iot.join();
    }
};

void do_stuff()
{}

void process_data(std::vector<char> v)
{
    for(unsigned i=0;i<v.size();++i)
    {
        std::cout<<v[i];
    }
    std::cout<<std::endl;
} 

int main()
{
    aio async_io;

    std::filebuf f;
    f.open("my_file.dat",std::ios::in | std::ios::binary);

    std::future<std::vector<char> > fv=async_io.queue_read(f,1048576);
    
    do_stuff();
    process_data(fv.get());
    
    return 0;
}
```

-----

* [Why using more threads makes it slower than using less threads](https://unix.stackexchange.com/questions/80424/why-using-more-threads-makes-it-slower-than-using-less-threads)
* [Reusing thread in loop c++](https://stackoverflow.com/questions/26516683/reusing-thread-in-loop-c)


# terminate all threads
* [C++0x thread interruption](https://stackoverflow.com/questions/2790346/c0x-thread-interruption)
* [How to interrupt a waiting C++0x thread?](https://stackoverflow.com/questions/2845704/how-to-interrupt-a-waiting-c0x-thread/2845837#2845837)
* [How do I terminate a thread in C++11?](https://stackoverflow.com/questions/12207684/how-do-i-terminate-a-thread-in-c11)
* [abort, terminate or exit?](https://stackoverflow.com/questions/2820285/abort-terminate-or-exit)
* [How to terminate a C++ std::thread?](http://www.bo-yang.net/2017/11/19/cpp-kill-detached-thread)


# `std::thread::native_handle`
* http://en.cppreference.com/w/cpp/thread/thread/native_handle
* [Obtaining thread Core affinity in C++ 11 through pthreads](https://stackoverflow.com/questions/16034448/obtaining-thread-core-affinity-in-c-11-through-pthreads)
* [How to ensure that std::thread are created in multi core?](https://stackoverflow.com/questions/15802208/how-to-ensure-that-stdthread-are-created-in-multi-core)

# `std::async`
* [Does async always use another thread/core/process in C++?](https://stackoverflow.com/questions/42951452/does-async-always-use-another-thread-core-process-in-c)
* [What is the issue with std::async?](https://stackoverflow.com/questions/12508653/what-is-the-issue-with-stdasync/27462300)
* [std::async not executing when specifying launch::async](https://stackoverflow.com/questions/21023477/stdasync-not-executing-when-specifying-launchasync)
* [std::async doesn't work asynchronously](https://stackoverflow.com/questions/44654548/stdasync-doesnt-work-asynchronously)
* [Does async(launch::async) in C++11 make thread pools obsolete for avoiding expensive thread creation?](https://stackoverflow.com/questions/14351352/does-asynclaunchasync-in-c11-make-thread-pools-obsolete-for-avoiding-expen)
* [Which std::async implementations use thread pools?](https://stackoverflow.com/questions/15666443/which-stdasync-implementations-use-thread-pools)
* [Is there an implementation of std::async which uses thread pool?](https://stackoverflow.com/questions/40806894/is-there-an-implementation-of-stdasync-which-uses-thread-pool)
* [Replacing many std::async calls by a threadpool](https://stackoverflow.com/questions/15904118/replacing-many-stdasync-calls-by-a-threadpool)

* [The promises and challenges of std::async task-based parallelism in C++11](https://eli.thegreenplace.net/2016/the-promises-and-challenges-of-stdasync-task-based-parallelism-in-c11/)
* [threads, promises, futures, async, C++](https://putridparrot.com/blog/threads-promises-futures-async-c/)

* [Broken promises–C++0x futures](https://bartoszmilewski.com/2009/03/03/broken-promises-c0x-futures/)
* [The Future of C++ Concurrency and Parallelism](https://bartoszmilewski.com/2012/05/11/the-future-of-c-concurrency-and-parallelism/)


# `std::future`
* http://en.cppreference.com/w/cpp/thread/future/wait_for
* [Get the status of a std::future](https://stackoverflow.com/questions/10890242/get-the-status-of-a-stdfuture)
```cpp
template<typename R>
  bool is_ready(std::future<R> const& f)
  { return f.wait_for(std::chrono::seconds(0)) == std::future_status::ready; }
```

* [Timer utilizing std::future](https://codereview.stackexchange.com/questions/46807/timer-utilizing-stdfuture)
* [Follow-up: Timer utilizing std::future](https://codereview.stackexchange.com/questions/47347/follow-up-timer-utilizing-stdfuture)

# `thread_local`
* [How to allocate thread local storage?](https://stackoverflow.com/questions/6021273/how-to-allocate-thread-local-storage)
* * C++11 `thread_local`

* [boost::thread_specific_ptr](http://www.boost.org/doc/libs/1_34_0/doc/html/boost/thread_specific_ptr.html)
* [How does the gcc `__thread` work?](https://stackoverflow.com/questions/32245103/how-does-the-gcc-thread-work)
* [线程本地存储TLS(Thread Local Storage)的原理和实现——分类和原理](http://www.cppblog.com/Tim/archive/2012/07/04/181018.html)

* [Cannot load any more object with static TLS](https://stackoverflow.com/questions/14892101/cannot-load-any-more-object-with-static-tls)
* [dlopen: cannot load any more object with static TLS](https://stackoverflow.com/questions/13650740/dlopen-cannot-load-any-more-object-with-static-tls)


# `this_thread`
* http://en.cppreference.com/w/cpp/thread/sleep_for

## yield vs. sleep
* http://en.cppreference.com/w/cpp/thread/yield
* [Multithreading, when to yield versus sleep](https://stackoverflow.com/questions/2668546/multithreading-when-to-yield-versus-sleep)
* [C++11 Thread waiting behaviour: std::this_thread::yield() vs. std::this_thread::sleep_for( std::chrono::milliseconds(1) )](https://stackoverflow.com/questions/17325888/c11-thread-waiting-behaviour-stdthis-threadyield-vs-stdthis-thread)
* [std::this_thread::yield() vs std::this_thread::sleep_for()?](https://stackoverflow.com/questions/11048946/stdthis-threadyield-vs-stdthis-threadsleep-for)
* [Giving up the time slice for current thread in C++ [duplicate]](https://stackoverflow.com/questions/11048657/giving-up-the-time-slice-for-current-thread-in-c)

# `std::condition_variable`
## `wait_for`
* http://en.cppreference.com/w/cpp/thread/condition_variable/wait_until
* http://en.cppreference.com/w/cpp/thread/condition_variable/wait_for
* [Stopping long-sleep threads](https://stackoverflow.com/questions/29775153/stopping-long-sleep-threads)
```cpp
struct timer_killer {
  // returns false if killed:
  template<class R, class P>
  bool wait_for( std::chrono::duration<R,P> const& time ) const {
    std::unique_lock<std::mutex> lock(m);
    return !cv.wait_for(lock, time, [&]{return terminate;});
  }
  void kill() {
    {
      std::unique_lock<std::mutex> lock(m);
      terminate=true; // should be modified inside mutex lock
    } 
    cv.notify_all(); // it is safe, and *sometimes* optimal, to do this outside the lock
  }
  // I like to explicitly delete/default special member functions:
  timer_killer() = default;
  timer_killer(timer_killer&&)=delete;
  timer_killer(timer_killer const&)=delete;
  timer_killer& operator=(timer_killer&&)=delete;
  timer_killer& operator=(timer_killer const&)=delete;
private:
  std::condition_variable cv;
  mutable std::mutex m;
  bool terminate = false;
};
```
* http://coliru.stacked-crooked.com/a/66f8b2ee5f9d55e8

* [C++11 : How to Stop or Terminate a Thread](http://thispointer.com/c11-how-to-stop-or-terminate-a-thread/)
* [What is a valid way to stop a std::thread by an external signal?](https://stackoverflow.com/questions/34665619/what-is-a-valid-way-to-stop-a-stdthread-by-an-external-signal)

## Spurious wakeup
* [C++ Core Guidelines: Be Aware of the Traps of Condition Variables](https://www.modernescpp.com/index.php/c-core-guidelines-be-aware-of-the-traps-of-condition-variables)
* [How does condition_variable::wait_for() deal with spurious wakeups?](https://stackoverflow.com/questions/31871267/how-does-condition-variablewait-for-deal-with-spurious-wakeups)


# `std::mutex`
* [Always declare std::mutex as mutable in C++11?](https://stackoverflow.com/questions/14131572/always-declare-stdmutex-as-mutable-in-c11)
* [Should mutexes be mutable?](https://stackoverflow.com/questions/4127333/should-mutexes-be-mutable)
* [GotW #6a Solution: Const-Correctness, Part 1](https://herbsutter.com/2013/05/24/gotw-6a-const-correctness-part-1-3/)
* https://github.com/isocpp/CppCoreGuidelines/issues/655
* [How Sutter’s Wrong About const in C++ 11](https://codecraft.co/2013/01/02/how-sutters-wrong-about-const-in-cpp-11/)




# `std::shared_mutex`
* https://en.cppreference.com/w/cpp/thread/shared_timed_mutex
* https://en.cppreference.com/w/cpp/thread/shared_mutex
* [How would you implement your own reader/writer lock in C++11?](https://stackoverflow.com/questions/12033188/how-would-you-implement-your-own-reader-writer-lock-in-c11)
* [C++11 multiple read and one write thread mutex [duplicate]](https://stackoverflow.com/questions/19915152/c11-multiple-read-and-one-write-thread-mutex)

# `std::unique_lock`

* http://www.cplusplus.com/reference/mutex/unique_lock/try_lock/
* [锁类的策略：std :: try_to_lock，std :: adopt_lock，std :: defer_lock](https://riptutorial.com/zh-CN/cplusplus/example/30439/strategies-for-lock-classes--std--try-to-lock--std--adopt-lock--std--defer-lock)
* [What's the difference between first locking and creating a lock_guard(adopt_lock) and creating a unique_lock(defer_lock) and locking?](https://stackoverflow.com/questions/27089434/whats-the-difference-between-first-locking-and-creating-a-lock-guardadopt-lock)
* http://www.cplusplus.com/reference/mutex/adopt_lock/


# thread id
* [How to get integer thread id in c++11](https://stackoverflow.com/questions/7432100/how-to-get-integer-thread-id-in-c11)
* https://en.cppreference.com/w/cpp/thread/get_id
* https://en.cppreference.com/w/cpp/thread/thread/id/hash


# `std::atomic`
* [簡介 C++11 atomic 和 memory order](https://medium.com/fcamels-notes/%E7%B0%A1%E4%BB%8B-c-11-memory-model-b3f4ed81fea6)
* [Acquire and Release Semantics](https://preshing.com/20120913/acquire-and-release-semantics/)
* [Acquire and Release Fences Don't Work the Way You'd Expect](https://preshing.com/20131125/acquire-and-release-fences-dont-work-the-way-youd-expect/)
* [The Purpose of memory_order_consume in C++11](https://preshing.com/20140709/the-purpose-of-memory_order_consume-in-cpp11/)

* [An implementation of the C11 <stdatomic.h> interface](http://stdatomic.gforge.inria.fr/)

* https://github.com/qemu/qemu/blob/master/docs/devel/atomics.txt

* [SC-DRF load/store 在各平台的實作](https://medium.com/fcamels-notes/sc-drf-load-store-%E5%9C%A8%E5%90%84%E5%B9%B3%E5%8F%B0%E7%9A%84%E5%AF%A6%E4%BD%9C-a96fe5bce4ba)
* [C/C++11 mappings to processors](https://www.cl.cam.ac.uk/~pes20/cpp/cpp0xmappings.html)

* https://github.com/pramalhe/ConcurrencyFreaks

## relaxed memory order
* [Relaxed Atomics optimizations for the Ticket Lock](http://concurrencyfreaks.blogspot.com/2014/05/relaxed-atomics-optimizations-for.html)

## std::atomic requires a trivially copyable type
* [How to use std::atomic<> effectively for non-primitive types?](https://stackoverflow.com/questions/13885617/how-to-use-stdatomic-effectively-for-non-primitive-types)
* https://cplusplus.github.io/LWG/issue3012

## `std::atomic_bool`
* [Initializing std::atomic_bool?](https://stackoverflow.com/questions/15750917/initializing-stdatomic-bool)

# `std::promise`
* [C++ std::future_error and std::future_errc](https://riptutorial.com/cplusplus/example/30288/std--future-error-and-std--future-errc)
* [Capture std::promise in a lambda C++14](https://stackoverflow.com/questions/33436336/capture-stdpromise-in-a-lambda-c14)

# active object pattern
* https://en.wikipedia.org/wiki/Active_object
* [Prefer Using Active Objects Instead of Naked Threads](https://www.drdobbs.com/parallel/prefer-using-active-objects-instead-of-n/225700095)
* [std::async analogue for specified thread](https://stackoverflow.com/questions/49507620/stdasync-analogue-for-specified-thread)


# `std::execution`
* https://en.cppreference.com/w/cpp/algorithm/execution_policy_tag
* [Difference between execution policies and when to use them](https://stackoverflow.com/questions/39954678/difference-between-execution-policies-and-when-to-use-them)
* [What's the point of std::execution::par_unseq? [duplicate]](https://stackoverflow.com/questions/43488032/whats-the-point-of-stdexecutionpar-unseq)

# Thread Pool implementation

* [A Thread Pool with C++11](http://progsch.net/wordpress/?p=81)
* https://github.com/nbsdx/ThreadPool

# Trouble shooting
## terminate called without an active exception Program received signal SIGABRT, Aborted.
* [thread terminate called without an active exception](https://stackoverflow.com/questions/6257370/thread-terminate-called-without-an-active-exception)
* [C++ terminate called without an active exception](https://stackoverflow.com/questions/7381757/c-terminate-called-without-an-active-exception)

## `boost::condition_variable_any::~condition_variable_any` Assertion failed !pthread_mutex_destroy(&internal_mutex)
* https://www.boost.org/doc/libs/1_51_0/boost/thread/pthread/condition_variable.hpp
* [boost::mutex::~mutex(): Assertion `!pthread_mutex_destroy(&m)' failed](https://stackoverflow.com/questions/7817161/boostmutexmutex-assertion-pthread-mutex-destroym-failed)


## `std::thread` pure virtual method called
* https://gcc.gnu.org/bugzilla/show_bug.cgi?id=42734
* [Why does this simple std::thread example not work?](https://stackoverflow.com/questions/6485705/why-does-this-simple-stdthread-example-not-work/6485728#6485728)
* [Raspberry Pi C++11 std::thread: pure virtual method called](https://askubuntu.com/questions/612452/raspberry-pi-c11-stdthread-pure-virtual-method-called)
* https://github.com/android-ndk/ndk/issues/151
* https://github.com/ARM-software/ComputeLibrary/issues/12
* https://gcc.gnu.org/bugzilla/show_bug.cgi?id=62100
* https://gcc.gnu.org/ml/gcc-help/2010-05/msg00029.html

## terminate called after throwing an instance of 'std::future_error'
* [std::Future_error when using std::promise](https://stackoverflow.com/questions/45649987/stdfuture-error-when-using-stdpromise)

## what(): std::future_error: No associated state