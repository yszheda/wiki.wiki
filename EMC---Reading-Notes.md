# SmartPtr #

* Prefer unique_ptr to auto_ptr:

> C++98 didn’t have move semantics. As a workaround, std::auto_ptr co-opted its copy operations for moves. This led to surprising code (copying a std::auto_ptr sets it to null!) and frustrating usage restrictions (e.g., it’s not possible to store std::auto_ptrs in containers).

## Item 18: Use std::unique_ptr for exclusive-ownership resource management. ##


# Lambda #

* A closure is the runtime object created by a lambda.
* A closure class is a class from which a closure is instantiated. Each lambda causes compilers to generate a unique closure class. The statements inside a lambda become executable instructions in the member functions of its closure class.

## Item 31: Avoid default capture modes. ##
* Captures apply only to non-static local variables (including parameters) visible in the scope where the lambda is created.

## Item 32: Use init capture to move objects into closures. ##

```c++
// C++14

std::vector<double> data;
...
auto func = [data = std::move(data)] { /* uses of data */ };
```

```c++
// C++11 emulation
// of init capture

std::vector<double> data;
...
auto func =
  std::bind(
    [](const std::vector<double>& data) { /* uses of data */ },
    std::move(data)
);
```

* [?]By default, the operator() member function inside the closure class generated from a lambda is const. That has the effect of rendering all data members in the closure const within the body of the lambda. The move-constructed copy of data inside the bind object is not const, however, so to prevent that copy of data from being modi‐ fied inside the lambda, the lambda’s parameter is declared reference-to-const. 

```cpp
// C++11 emulation
// of init capture
// for mutable lambda std::move(data)

auto func =
std::bind(                               
[](std::vector<double>& data) mutable
{ /* uses of data */ },
);
```

* It’s not possible to move-construct an object into a C++11 closure, but it is possible to move-construct an object into a C++11 bind object.
* Emulating move-capture in C++11 consists of move-constructing an object into a bind object, then passing the move-constructed object to the lambda by reference.
* Because the lifetime of the bind object is the same as that of the closure, it’s possible to treat objects in the bind object as if they were in the closure.

## Item 34: Prefer lambdas to std::bind. ##

[My Conclusions]
* `std::bind`: parameter evaluation在bind调用时做，而非binded functor被调用时做
* `std::bind` requires specifying the overloaded function.
* lambda更易incline

----
* std::bind always copies its arguments, but callers can achieve the effect of having an argument stored by reference by applying std::ref to it.
* all arguments passed to bind objects are passed by reference, because the function call operator for such objects uses perfect forwarding.