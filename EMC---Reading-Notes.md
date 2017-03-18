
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