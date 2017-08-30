# C++/C QA #

## C
### Pointer
```c
// an integer
int a;
// a pointer to an integer
int* a;
// a pointer to a pointer to an integer
int** a;
// an array of 10 integers
int a[10];
// an array of 10 pointers to integers
int* a[10];
// a pointer to an array of 10 integers
int (*a)[10];
// a pointer to a function that takes an integer argument and returns an integer
int (*a)(int);
// a function that takes an integer argument and returns a pointer to an integer
int *a(int);
// an array of 10 pointers to functions that take an integer argument and return an integer
int (*a[10])(int);
```

### restrict
* https://en.wikipedia.org/wiki/Restrict
* [Restricted Pointers in C](http://www.lysator.liu.se/c/restrict.html)
* [restrict类型资格符](http://zh.cppreference.com/w/c/language/restrict)
* [Array declaration](http://en.cppreference.com/w/c/language/array)

### Character Constant
In C, the type of a character constant like 'a' is actually an int, with size of 4. In C++, the type is char, with size of 1. 

### References
http://david.tribble.com/text/cdiffs.htm

## Const ##
- C++: a const that is outside all functions has file scope (default to *internal linkage*)

- C defaults to external linkage for consts, while C++ defaults to internal linkage for consts.

- In C++, a const doesn't necessarily create storage, while in C a const always creates storage.

```c
// pointer to const
const int* p;
int const* p;
// const pointer
int * const p;
// const pointer to const
const int* const p;
int const* const p;
// const reference
const int& ref;
```

- Temporary objects are always const -> use const references as function arguments to receive temporary objects.

- static const member: compile-time constant
```
class A
{
	static const int size = 100;
	int i[size];
}
```
"enum hack" for old compiler
```
class A
{
	enum { size = 100 };
	int i[size];
}
```

- _mutable_ variable: can be changed inside a const object

## Empty Class
### Size of empty class
* http://stackoverflow.com/questions/621616/c-what-is-the-size-of-an-object-of-an-empty-class
* http://www.geeksforgeeks.org/why-is-the-size-of-an-empty-class-not-zero-in-c/
### Empty base optimization
* http://en.cppreference.com/w/cpp/language/ebo

## Pointer vs Reference

* A reference must always be initialized because the object it refers to already exists; a pointer can be initialized at any time.
* Once a reference is initialized to an object, it cannot be changed to refer to another object; a pointer can be pointed to another object at any time.
* There is no NULL references.


## Polymorphism & Virtual Functions ##

* The virtual mechanism doesn't work with the constructor and destructor.
* * If you call a virtual function inside a constructor, only the local version of the function is used.
* * If you call a virtual function inside a destructor, only the local version of the function is used.


## Operator Overloading
### Cannot be overloadded
- . (Member Access or Dot operator)

- ?: (Ternary or Conditional Operator )

- :: (Scope Resolution Operator)

- .* (Pointer-to-member Operator )

- sizeof (Object size Operator)

- typeid (Object type Operator)

### Assignment
Check self-assignment!
```cpp
class Byte
{
	unsigned char b;
public:
	Byte(unsigned char bb = 0): b(bb) {}
	Byte(const Byte& other) { this.b = other.b }
	Byte& operator=(const Byte& right)
	{
		if( this == &right )
		{
			return *this;
		}
		b = right.b;
		return *this;
	}
}
```

### Increment & Decrement ###
- prefix ++/-- : unary

- postfix ++/-- : binary
```cpp
class Byte
{
	unsigned char b;
public:
	Byte(unsigned char bb = 0): b(bb) {}
	Byte(const Byte& other) { this.b = other.b }
	Byte& operator=(const Byte& right)
	{
		if( this == &right )
		{
			return *this;
		}
		b = right.b;
		return *this;
	}
	// prefix: ++Byte
	const Byte& operator++()
	{
		b ++;
		return *this;
	}
	// postfix: Byte++
	const Byte& operator++(int)
	{
		Byte before(b);
		b ++;
		return before;
	}
}
```

### Operator Conversion
No return type!
```
class A {};
class B
{
	public:
		operator A() const { return A(); }
};
```

## Object memory layout ##
* http://stackoverflow.com/questions/1632600/memory-layout-c-objects

## virtual table ##
* https://en.wikipedia.org/wiki/Virtual_method_table

## C++ vs Java ##
1. Java runs in a virtual machine.
2. C++ natively supports unsigned arithmetic.
3. In Java, parameters are always passed by value (or, with objects, their references are passed by value). In C++, parameters can be passed by value, pointer, or by reference.
4. Java has built-in garbage collection.
5. C++ allows operator overloading.
6. C++ allows multiple inheritance of classes.

## C++ Exception ##
* [!][C++ exception handling internals](https://monoinfinito.wordpress.com/series/exception-handling-in-c/)

### Debug
In `gdb`:
```
(gdb) catch throw
```

* https://stackoverflow.com/questions/16989137/how-to-debug-c-runtime-errors
* [Find Where a C++ Exception is Thrown](http://www.digitalpeer.com/blog/find-where-a-cpp-exception-is-thrown)

# getopt #
* [C++ version of the GNU getopt function](http://www.math.utah.edu/docs/info/libg++_39.html)
* https://stackoverflow.com/questions/4007112/c-and-command-line-options
* https://coderwall.com/p/y3xnxg/using-getopt-vs-boost-in-c-to-handle-arguments

# Bit operations

## popcount
* https://stackoverflow.com/questions/14682641/count-number-of-1s-in-binary-format-of-decimal-number
* [popcount.cc](https://gist.github.com/lichray/5846992)
* [GCC has `__builtin_popcount`](https://gcc.gnu.org/onlinedocs/gcc-4.1.1/gcc/Other-Builtins.html)
* [ARM POPCOUNT](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0081b/CHDJJGAJ.html)
* https://stackoverflow.com/questions/15736602/fastest-way-to-count-number-of-1s-in-a-register-arm-assembly
* [Bug 36041 - Speed up builtin_popcountll](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=36041)
* [glibc的几个有用的处理二进制位的内置函数](http://www.cnblogs.com/nysanier/archive/2011/04/19/2020778.html)
* https://stackoverflow.com/questions/13774145/i-want-both-implementations-of-builtin-popcountll
* https://en.wikichip.org/wiki/population_count

## bit number of type
```cpp
#include <climits>   // CHAR_BIT
#include <cstddef>   // std::size_t

template <typename T>
size_t num_bits()
{
    return sizeof (T) * (CHAR_BIT);
}
```

* https://stackoverflow.com/questions/2090750/number-of-bits-in-a-data-type
* https://stackoverflow.com/questions/29285287/c-getting-size-in-bits-of-integer

## bitmask
```cpp
#include <climits>

template <typename R>
static constexpr R bitmask(unsigned int const onecount)
{
//  return (onecount != 0)
//      ? (static_cast<R>(-1) >> ((sizeof(R) * CHAR_BIT) - onecount))
//      : 0;
    return static_cast<R>(-(onecount != 0))
        & (static_cast<R>(-1) >> ((sizeof(R) * CHAR_BIT) - onecount));
}
```

* https://stackoverflow.com/questions/1392059/algorithm-to-generate-bit-mask
* https://stackoverflow.com/questions/8774567/c-macro-to-create-a-bit-mask-possible-and-have-i-found-a-gcc-bug`

# cast
## const_cast
* http://en.cppreference.com/w/cpp/language/const_cast


## random
```cpp
#include <random>
#include <iostream>

int main() {
    std::random_device rd;
    std::mt19937 mt(rd());
    std::uniform_real_distribution<double> dist(1.0, 10.0);

    for (int i=0; i<16; ++i)
        std::cout << dist(mt) << "\n";
}
```

```cpp
#include <random>
#include <iostream>
 
int main()
{
    std::random_device rd;  //Will be used to obtain a seed for the random number engine
    std::mt19937 gen(rd()); //Standard mersenne_twister_engine seeded with rd()
    std::uniform_int_distribution<> dis(1, 6);
 
    for (int n=0; n<10; ++n)
        //Use dis to transform the random unsigned int generated by gen into an int in [1, 6]
        std::cout << dis(gen) << ' ';
    std::cout << '\n';
}
```

* https://stackoverflow.com/questions/19665818/generate-random-numbers-using-c11-random-library
* http://en.cppreference.com/w/cpp/numeric/random/uniform_int_distribution
* http://en.cppreference.com/w/cpp/numeric/random
* https://stackoverflow.com/questions/5008804/generating-random-integer-from-a-range

# time measure
```cpp
#include <iostream>
#include <chrono>

template<typename TimeT = std::chrono::milliseconds>
struct measure
{
    template<typename F, typename ...Args>
    static typename TimeT::rep execution(F&& func, Args&&... args)
    {
        auto start = std::chrono::steady_clock::now();
        std::forward<decltype(func)>(func)(std::forward<Args>(args)...);
        auto duration = std::chrono::duration_cast< TimeT> 
                            (std::chrono::steady_clock::now() - start);
        return duration.count();
    }
};

int main() {
    std::cout << measure<>::execution(functor(dummy)) << std::endl;
}
```

* https://stackoverflow.com/questions/22387586/measuring-execution-time-of-a-function-in-c
* https://stackoverflow.com/questions/2808398/easily-measure-elapsed-time

# Next Power of Two

```cpp

template <typename T>
inline T nextPowerOfTwo(T x)
{
    T result = 2;
    while (result < x) {
        result <<= 1;
    }
    return result;
}
```


* https://stackoverflow.com/questions/1322510/given-an-integer-how-do-i-find-the-next-largest-power-of-two-using-bit-twiddlin
* https://stackoverflow.com/questions/466204/rounding-up-to-next-power-of-2
* https://stackoverflow.com/questions/364985/algorithm-for-finding-the-smallest-power-of-two-thats-greater-or-equal-to-a-giv


# Problem-shooting

## enum to string
* https://stackoverflow.com/questions/5093460/how-to-convert-an-enum-type-variable-to-a-string
* https://stackoverflow.com/questions/21456262/enum-to-string-in-c11
* https://stackoverflow.com/questions/28828957/enum-to-string-in-modern-c-and-future-c17-c20

## Initialize vector from c array
```cpp
int a[];
int *ptr;
int cnt;
vector v1(a, std::end(a));
vector v2(ptr, ptr+cnt);
vector v3;
v3.assign(a, std::end(a));
```

* https://stackoverflow.com/questions/2434196/how-to-initialize-stdvector-from-c-style-array
* https://stackoverflow.com/questions/26909429/stdbegin-and-stdend-not-working-with-pointers-and-reference-why
* https://stackoverflow.com/questions/22957205/how-do-you-declare-a-pointer-to-a-c11-stdarray

## redefinition of default argument
* https://stackoverflow.com/questions/6210450/the-compiler-is-complaining-about-my-default-parameters
* https://stackoverflow.com/questions/38559323/redefinition-of-default-argument
* https://stackoverflow.com/questions/35940684/error-redefinition-of-default-parameter

## Floating point exception
* https://stackoverflow.com/questions/3615476/floating-point-exception
* https://stackoverflow.com/questions/1081250/why-is-this-a-floating-point-exception
* [GCC版本问题引发的floating point exception](http://fhqdddddd.blog.163.com/blog/static/18699154201002683914623/)

## no known conversion from 'const char ' to 'std::string &'
* Use a new `typename` to deduce 'const char '
* https://stackoverflow.com/questions/12061842/template-variable-as-string-instead-of-const-char

* https://stackoverflow.com/questions/21449126/c-automatic-implicit-conversion-from-const-char-to-string
* https://stackoverflow.com/questions/5992953/c-cannot-convert-const-char-to-stdstring

## message for `cassert`
```c
assert(a == b && "A is not equal to B");
assert(("A must be equal to B", a == b));
```

* https://stackoverflow.com/questions/3767869/adding-message-to-assert
* https://stackoverflow.com/questions/3692954/add-custom-messages-in-assert
* https://stackoverflow.com/questions/43011737/is-it-better-to-include-cassert-or-assert-h
* https://stackoverflow.com/questions/18210270/what-is-the-difference-between-assert-and-static-assert
* [Assert and Constexpr in C++11](http://ericniebler.com/2014/09/27/assert-and-constexpr-in-cxx11/)

## pass 1D array as parameter
```cpp
template<size_t n> double f(double (&c)[n]);
```

* https://stackoverflow.com/questions/16505376/how-to-pass-array-to-function-template-with-reference
* https://stackoverflow.com/questions/10128159/pass-an-array-as-template-type
* https://stackoverflow.com/questions/1745942/c-template-parameter-in-array-dimension

## pass 2D array as parameter
```cpp
template <size_t rows, size_t cols>
void process_2d_array_template(int (&array)[rows][cols])
{
    std::cout << __func__ << std::endl;
    for (size_t i = 0; i < rows; ++i)
    {
        std::cout << i << ": ";
        for (size_t j = 0; j < cols; ++j)
            std::cout << array[i][j] << '\t';
        std::cout << std::endl;
    }
}
```
* https://stackoverflow.com/questions/8767166/passing-a-2d-array-to-a-c-function

## VS Error: C2064
```cpp
std::forward<decltype(func)>(func)(std::forward<Args>(args)...);
```

Error when `func` is declared as `extern "C"`

* https://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=ZH-CN&k=k(C2064)&rd=true

## template function in extern "C" function
* [Calling function template specialization using C calling conventions](https://stackoverflow.com/questions/5589381/calling-function-template-specialization-using-c-calling-conventions)
* [How to make a function with C-linkage from template?](https://stackoverflow.com/questions/26174510/how-to-make-a-function-with-c-linkage-from-template)
* [Why can't templates be within extern “C” blocks?](https://stackoverflow.com/questions/4877705/why-cant-templates-be-within-extern-c-blocks)

## linkage specification is not allowed (extern "c")
* https://stackoverflow.com/questions/20139642/c2732-linkage-specification-error

## `#pragma region`
* [MSDN: region, endregion](https://msdn.microsoft.com/en-us/library/b6xkz944.aspx)
* [今天学习C# 居然发现C++也有 Region](http://www.cppblog.com/lijiakxl/archive/2009/09/03/95181.html)