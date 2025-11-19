# C/C++ QA #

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

### volatile
* https://en.wikipedia.org/wiki/Volatile_(computer_programming)
* [the volatile keyword in C language? ](https://stackoverflow.com/questions/5822386/the-volatile-keyword-in-c-language)
* [Why is volatile needed in C?](https://stackoverflow.com/questions/246127/why-is-volatile-needed-in-c)
* [Realistic usage of the C99 'restrict' keyword?](https://stackoverflow.com/questions/745870/realistic-usage-of-the-c99-restrict-keyword)
* [Is there a practical use for a `volatile restrict` pointer?](https://stackoverflow.com/questions/8989243/is-there-a-practical-use-for-a-volatile-restrict-pointer)

### Character Constant
In C, the type of a character constant like 'a' is actually an int, with size of 4. In C++, the type is char, with size of 1. 

### References
http://david.tribble.com/text/cdiffs.htm

### C23

* [C23 is Finished: Here is What is on the Menu](https://thephd.dev/c23-is-coming-here-is-what-is-on-the-menu)
* [C23 Unpacked: 10 Modern Features Every C Programmer Needs in 2025](https://medium.com/@muruganantham52524/c23-unpacked-10-modern-features-every-c-programmer-needs-in-2025-4d61f7a2aa9f)

---

* [Giving C a superpower: custom header file (safe_c.h)](https://hwisnu.bearblog.dev/giving-c-a-superpower-custom-header-file-safe_ch/) 

#### The Memory Management Beast: Slain with Smart Pointers (C++ feature)

```cpp
// The magic behind CLEANUP: zero overhead, maximum safety
#if defined(__STDC_VERSION__) && __STDC_VERSION__ >= 202311L
#define CLEANUP(func) [[cleanup(func)]]
#else
#define CLEANUP(func) __attribute__((cleanup(func)))
#endif

// The UniquePtr machinery: a struct + automatic cleanup
typedef struct {
    void* ptr;
    void (*deleter)(void*);
} UniquePtr;

#define AUTO_UNIQUE_PTR(name, ptr, deleter) \
    UniquePtr name CLEANUP(unique_ptr_cleanup) = UNIQUE_PTR_INIT(ptr, deleter)

static inline void unique_ptr_cleanup(UniquePtr* uptr) {
    if (uptr && uptr->ptr && uptr->deleter) {
        uptr->deleter(uptr->ptr);
        uptr->ptr = NULL;
    }
}

// The SharedPtr machinery: reference counting without the boilerplate
typedef struct {
    void* ptr;
    void (*deleter)(void*);
    size_t* ref_count;
} SharedPtr;

#define AUTO_SHARED_PTR(name) \
    SharedPtr name CLEANUP(shared_ptr_cleanup) = {.ptr = NULL, .deleter = NULL, .ref_count = NULL}

static inline void shared_ptr_cleanup(SharedPtr* sptr) {
    shared_ptr_delete(sptr); // Decrement and free if last reference
}
```

#### The Buffer Overflow Beast: Contained with Vectors and Views (C++ feature)
#### Views: Look, Don't Touch (or `malloc`) - C++ feature
#### The Error-Handling `goto` Beast: Replaced with Results (Rust feature) and RAII (C++ feature)

```cpp
// The Result type machinery: tagged unions for success/failure
typedef enum { RESULT_OK, RESULT_ERROR } ResultStatus;

#define DEFINE_RESULT_TYPE(name, value_type, error_type) \
    typedef struct { \
        ResultStatus status; \
        union { \
            value_type value; \
            error_type error; \
        }; \
    } Result##name;
```

#### The Assumption Beast: Challenged with Contracts and Safe Strings
#### Concurrency: Mutexes That Unlock Themselves (Rust feature)

---

#### `[[cleanup]]`

* [Cleanup Attribute in C](https://omeranson.github.io/blog/2022/06/12/cleanup-attribute-in-C)
* [A good and idiomatic way to use GCC and clang __attribute__((cleanup)) and pointer declarations](https://stackoverflow.com/questions/34574933/a-good-and-idiomatic-way-to-use-gcc-and-clang-attribute-cleanup-and-point)

## `extern "C"`
* [Where is the best place to put the #ifdef __cplusplus extern “C” { #endif](https://stackoverflow.com/questions/16087451/where-is-the-best-place-to-put-the-ifdef-cplusplus-extern-c-endif/)
* [Using “extern C” on non function call related declarations](https://stackoverflow.com/questions/38175100/using-extern-c-on-non-function-call-related-declarations)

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

### Class default member functions
* [Why does the address operator come as a default member of C++ class and what is it?](https://stackoverflow.com/questions/27183046/why-does-the-address-operator-come-as-a-default-member-of-c-class-and-what-is)

## member initialization list
* [Constructors and member initializer lists](http://en.cppreference.com/w/cpp/language/initializer_list)
* https://stackoverflow.com/questions/926752/why-should-i-prefer-to-use-member-initialization-list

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

# multiple inheritance

---

* https://isocpp.org/wiki/faq/multiple-inheritance

What are some disciplines for using multiple inheritance?

> * M.I. rule of thumb #1: Use inheritance only if doing so will remove `if` / `switch` statements from the caller code.
>   * inheritance is not for code-reuse.
>   * the primary purpose for inheritance is dynamic binding, and that is for flexibility.
>   * Composition is for code reuse, inheritance is for flexibility.
> * M.I. rule of thumb #2: Try especially hard to use [ABC](https://isocpp.org/wiki/faq/abcs)s when you use MI.
>   * this rule of thumb tends to push people toward inheritance-for-interface-substitutability, which is always safe, and away from inheritance-just-to-help-me-write-less-code-in-my-derived-class, which is often (not always) unsafe.
> * M.I. rule of thumb #3: Consider the “bridge” pattern or nested generalization as possible alternatives to multiple inheritance.


---

# getopt #
* [C++ version of the GNU getopt function](http://www.math.utah.edu/docs/info/libg++_39.html)
* https://stackoverflow.com/questions/4007112/c-and-command-line-options
* https://coderwall.com/p/y3xnxg/using-getopt-vs-boost-in-c-to-handle-arguments



# cast
## `const_cast`
* http://en.cppreference.com/w/cpp/language/const_cast

## `dynamic_cast`
* [dynamic_cast from “void *”](https://stackoverflow.com/questions/4131091/dynamic-cast-from-void)

# Preprocessor
* https://gcc.gnu.org/onlinedocs/cpp/Macros.html
* https://www.cprogramming.com/tutorial/cpreprocessor.html
## `##`
* [## macro operator](https://www.cprogramming.com/reference/preprocessor/token-pasting-operator.html)
* [C/C++ macro parameter containing dot (member access operator)](https://stackoverflow.com/questions/58346036/c-c-macro-parameter-containing-dot-member-access-operator)

* [How do I concatenate two macros with a dot between them without inserting spaces?](https://stackoverflow.com/questions/14396139/how-do-i-concatenate-two-macros-with-a-dot-between-them-without-inserting-spaces)

```c++
#define FUNC func
#define IN _i8
#define OUT _u8
#define CONCAT(A, B) CONCAT_(A, B)
#define CONCAT_(A, B) A##B
#define FUNC_NAME CONCAT(CONCAT(FUNC, IN), OUT)
```

## compile-time print macro
* [Conveniently Declaring Compile-Time Strings in C++](https://stackoverflow.com/questions/15858141/conveniently-declaring-compile-time-strings-in-c)
* [C++ Get name of type in template](https://stackoverflow.com/questions/1055452/c-get-name-of-type-in-template)
* [How do I show the value of a #define at compile-time?](https://stackoverflow.com/questions/1562074/how-do-i-show-the-value-of-a-define-at-compile-time)

* [How to print macro name in c or c++](https://stackoverflow.com/questions/16608696/how-to-print-macro-name-in-c-or-c)
## `__FILE__`
* [__FILE__ macro shows full path](https://stackoverflow.com/questions/8487986/file-macro-shows-full-path)

```c
#include <string.h>

#define __FILENAME__ (strrchr(__FILE__, '/') ? strrchr(__FILE__, '/') + 1 : __FILE__)
```



* [[CMake] __FILE__ relative path](https://cmake.org/pipermail/cmake/2011-December/048281.html)
* [CMake: Convert relative path to absolute path, with build directory as current directory](https://stackoverflow.com/questions/39027269/cmake-convert-relative-path-to-absolute-path-with-build-directory-as-current-d)
* [Getting base name of the source file at compile time](https://stackoverflow.com/questions/237542/getting-base-name-of-the-source-file-at-compile-time)
* [How do I use __FILE__ and __LINE__ as default parameters in a constructor in c++?](https://stackoverflow.com/questions/11497438/how-do-i-use-file-and-line-as-default-parameters-in-a-constructor-in-c/11497549#11497549)

## `__PRETTY_FUNCTION__` `__FUNCTION__`
* [6.50 Function Names as Strings](https://gcc.gnu.org/onlinedocs/gcc/Function-Names.html)
* https://www.boost.org/doc/libs/1_58_0/boost/current_function.hpp

* [What's the difference between __PRETTY_FUNCTION__, __FUNCTION__, __func__?](https://stackoverflow.com/questions/4384765/whats-the-difference-between-pretty-function-function-func)

## OS-specified macros
* [How to check if the current operating system is Windows, Linux, or OSX?](https://stackoverflow.com/questions/3898778/how-to-check-if-the-current-operating-system-is-windows-linux-or-osx)
* [Which Cross Platform Preprocessor Defines? (__WIN32__ or __WIN32 or WIN32 )?](https://stackoverflow.com/questions/2989810/which-cross-platform-preprocessor-defines-win32-or-win32-or-win32)
* [用宏区分操作系统和编译器](http://www.itfuns.com/589.html)
* [Macros for GCC/G++ to differentiate Linux and Mac OSX?](https://stackoverflow.com/questions/2565979/macros-for-gcc-g-to-differentiate-linux-and-mac-osx)

```
$ touch dummy.hxx
$ cpp -dM ./dummy.hxx
#define __DBL_MIN_EXP__ (-1021)
#define __FLT_MIN__ 1.17549435e-38F
#define __CHAR_BIT__ 8
#define __WCHAR_MAX__ 2147483647
#define __DBL_DENORM_MIN__ 4.9406564584124654e-324
#define __FLT_EVAL_METHOD__ 0
#define __DBL_MIN_10_EXP__ (-307)
#define __FINITE_MATH_ONLY__ 0
#define __SHRT_MAX__ 32767
#define __LDBL_MAX__ 1.18973149535723176502e+4932L
#define __UINTMAX_TYPE__ long unsigned int
#define __linux 1
#define __unix 1
#define __linux__ 1
...
```

## `__VA_ARGS__`

* [How to count the number of arguments passed to a function that accepts a variable number of arguments?](https://stackoverflow.com/questions/4421681/how-to-count-the-number-of-arguments-passed-to-a-function-that-accepts-a-variabl)
* [C++ preprocessor __VA_ARGS__ number of arguments](https://stackoverflow.com/questions/2124339/c-preprocessor-va-args-number-of-arguments)

```
#define VARIADIC_SIZE(...) std::tuple_size<decltype(std::make_tuple(__VA_ARGS__))>::value
```

# binary compatible
* https://lvc.github.io/abi-compliance-checker/

* [KDE Wiki: Policies/Binary Compatibility Issues With C++](https://community.kde.org/Policies/Binary_Compatibility_Issues_With_C++)

* https://www.reddit.com/r/cpp/comments/90noeh/c_binary_compatible_api_abi/
* [How does adding a private member variable break C++ ABI compatibility?](https://stackoverflow.com/questions/7699259/how-does-adding-a-private-member-variable-break-c-abi-compatibility)
* [How to design a C++ API for binary compatible extensibility](https://stackoverflow.com/questions/1774911/how-to-design-a-c-api-for-binary-compatible-extensibility)

# reflection

* [How can I add reflection to a C++ application?](https://stackoverflow.com/questions/41453/how-can-i-add-reflection-to-a-c-application)
* [如何优雅的实现C++编译期静态反射](https://zhuanlan.zhihu.com/p/165993590)
* [C++ Reflection in under 100 lines of code](https://pfultz2.com/blog/2012/07/31/reflection-in-under-100-lines/)

## create object by class name

* [Is there a way to instantiate objects from a string holding their class name?](https://stackoverflow.com/questions/582331/is-there-a-way-to-instantiate-objects-from-a-string-holding-their-class-name)

* [Instantiating classes by name with factory pattern](https://stackoverflow.com/questions/1832003/instantiating-classes-by-name-with-factory-pattern)

```cpp
template<class Interface, class KeyT=std::string>
struct Factory {
    typedef KeyT Key;
    typedef std::auto_ptr<Interface> Type;
    typedef Type (*Creator)();

    bool define(Key const& key, Creator v) {
        // Define key -> v relationship, return whether this is a new key.
        return _registry.insert(typename Registry::value_type(key, v)).second;
    }
    Type create(Key const& key) {
        typename Registry::const_iterator i = _registry.find(key);
        if (i == _registry.end()) {
            throw std::invalid_argument(std::string(__PRETTY_FUNCTION__) +
                                        ": key not registered");
        }
        else return i->second();
    }

    template<class Base, class Actual>
    static
    std::auto_ptr<Base> create_func() {
        return std::auto_ptr<Base>(new Actual());
    }

private:
    typedef std::map<Key, Creator> Registry;
    Registry _registry;
};
```

* [Somehow register my classes in a list](https://stackoverflow.com/questions/1691473/somehow-register-my-classes-in-a-list/1691506#1691506)
* [Thread: how to convert a string to a class name ?](https://forums.codeguru.com/showthread.php?479589-how-to-convert-a-string-to-a-class-name)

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

```cpp
#ifndef NDEBUG
#   define ASSERT(condition, message) \
    do { \
        if (! (condition)) { \
            std::cerr << "Assertion `" #condition "` failed in " << __FILE__ \
                      << " line " << __LINE__ << ": " << message << std::endl; \
            std::terminate(); \
        } \
    } while (false)
#else
#   define ASSERT(condition, message) do { } while (false)
#endif
```

* https://stackoverflow.com/questions/3767869/adding-message-to-assert
* https://stackoverflow.com/questions/3692954/add-custom-messages-in-assert
* https://stackoverflow.com/questions/43011737/is-it-better-to-include-cassert-or-assert-h
* https://stackoverflow.com/questions/18210270/what-is-the-difference-between-assert-and-static-assert
* [Assert and Constexpr in C++11](http://ericniebler.com/2014/09/27/assert-and-constexpr-in-cxx11/)

### `NDEBUG`
* [_DEBUG vs NDEBUG](https://stackoverflow.com/questions/2290509/debug-vs-ndebug)
* [Where does the -DNDEBUG normally come from?](https://stackoverflow.com/questions/1878645/where-does-the-dndebug-normally-come-from)
* [When does GCC define NDEBUG? [duplicate]](https://stackoverflow.com/questions/3167161/when-does-gcc-define-ndebug)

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

## namespace function: unresolved external symbol
* http://www.ficksworkshop.com/blog/post/exporting-functions-and-namespaces
* [error LNK2019: unresolved external symbol](https://www.daniweb.com/programming/software-development/threads/313690/error-lnk2019-unresolved-external-symbol)
* [Unresolved external symbol on used defined namespace](https://cboard.cprogramming.com/cplusplus-programming/115412-unresolved-external-symbol-used-defined-namespace.html)

## multiple definition of template specialization
* put specialized implementation into .cpp rather then header file

* [multiple definition of template specialization when using different objects](https://stackoverflow.com/questions/4445654/multiple-definition-of-template-specialization-when-using-different-objects)


## there are no arguments to 'memcpy' that depend on a template parameter, so a declaration of 'memcpy' must be available
* gcc取消头文件多层关联，需加入头文件声明，参考：https://gcc.gnu.org/onlinedocs/gcc/Name-lookup.html
* [linux编译中error: no arguments depend on a template parameter, declaration of * must 解决](http://www.aichengxu.com/linux/6767960.htm)
* [GCC compile error : declaration of ‘strlen’ must be available](https://stackoverflow.com/questions/1629503/gcc-compile-error-declaration-of-strlen-must-be-available)
* [There are no arguments that depend on a template parameter](https://stackoverflow.com/questions/9941987/there-are-no-arguments-that-depend-on-a-template-parameter)

## hide private function in header
* pImpl idiom: [Avoiding declaring private functions in class header files (C++)](https://stackoverflow.com/questions/5665471/avoiding-declaring-private-functions-in-class-header-files-c)

## Use unique_ptr in pImpl
* [How do I use unique_ptr for pimpl?](https://stackoverflow.com/questions/9020372/how-do-i-use-unique-ptr-for-pimpl)
* [How to implement the pimpl idiom by using unique_ptr](https://www.fluentcpp.com/2017/09/22/make-pimpl-using-unique_ptr/)

## 'to_string' is not a member of 'std'
* ['to_string' is not a member of 'std' [duplicate]](https://stackoverflow.com/questions/22173912/to-string-is-not-a-member-of-std)
* [to_string is not a member of std, says g++ (mingw)](https://stackoverflow.com/questions/12975341/to-string-is-not-a-member-of-std-says-g-mingw)
```cpp
#include <string>
#include <sstream>

template <typename T> std::string to_string(const T& n)
{
    std::ostringstream stm;
    stm << n;
    return stm.str();
}
```

## terminate called after throwing an instance of 'std::system_error' what(): Enable multithreading to use std::thread: Operation not permitted
* [C++ Threads, std::system_error - operation not permitted? [duplicate]](https://stackoverflow.com/questions/17274032/c-threads-stdsystem-error-operation-not-permitted)
```
-pthread
```

## malloc(): memory corruption:

## ‘itoa’ was not declared in this scope

* [itoa not declared in this scope](https://www.experts-exchange.com/questions/25881812/itoa-not-declared-in-this-scope.html)

```c
sprintf(aval,"%d",ival);
```

* [error: `itoa` was not declared in this scope](https://stackoverflow.com/questions/6462938/error-itoa-was-not-declared-in-this-scope)
* [Error:‘itoa’ was not declared in this scope [duplicate]](https://stackoverflow.com/questions/11063413/error-itoa-was-not-declared-in-this-scope)

## ‘std::stringstream’ has no member named ‘swap’
* [Move or swap a stringstream](https://stackoverflow.com/questions/27152263/move-or-swap-a-stringstream)
* [C++ compiler does not recognize std::stringstream::swap](https://stackoverflow.com/questions/24429441/c-compiler-does-not-recognize-stdstringstreamswap)

## Explicit specialization in non-namespace scope
* [Explicit specialization in non-namespace scope [duplicate]](https://stackoverflow.com/questions/3052579/explicit-specialization-in-non-namespace-scope)
* [Explicit template specialization cannot have a storage class - member method specialization](https://stackoverflow.com/questions/29041775/explicit-template-specialization-cannot-have-a-storage-class-member-method-spe)
* [C++ 嵌套类类模板特化 error: explicit specialization？](https://www.zhihu.com/question/54468727)

## print `int64_t` in C
* [How to print a int64_t type in C](https://stackoverflow.com/questions/9225567/how-to-print-a-int64-t-type-in-c)

```c
#include <inttypes.h>

int64_t t;
printf("%" PRId64 "\n", t);

uint64_t i;
printf("%" PRIu64 "\n", i);
```

## call of overloaded ‘abs(const value_type&)’ is ambiguous

```cpp
#include <cmath>
#include <cstdlib>
```

* [Ambiguous overload call to abs(double)](https://stackoverflow.com/questions/1374037/ambiguous-overload-call-to-absdouble)
* [How to fix “error: call to 'abs' is ambiguous”](https://stackoverflow.com/questions/56978365/how-to-fix-error-call-to-abs-is-ambiguous)
* [g++ error: call of overloaded 'abs(unsigned int)' is ambiguous](https://stackoverflow.com/questions/50301469/g-error-call-of-overloaded-absunsigned-int-is-ambiguous)

## warning: ISO C++11 requires at least one argument for the "..." in a variadic macro
* ['ISO C99 requires at least one argument for the “…” in a variadic macro' When specifically using c11 and -Wno-variadic-macros](https://stackoverflow.com/questions/43991106/iso-c99-requires-at-least-one-argument-for-the-in-a-variadic-macro-when)
* [Variadic macros with 0 arguments in C99](https://stackoverflow.com/questions/3576396/variadic-macros-with-0-arguments-in-c99)
* [Variadic macro warning](https://stackoverflow.com/questions/43435497/variadic-macro-warning)
* https://gcc.gnu.org/onlinedocs/gcc/Variadic-Macros.html
* [Standard alternative to GCC's ##__VA_ARGS__ trick?](https://stackoverflow.com/questions/5588855/standard-alternative-to-gccs-va-args-trick)
* [Variadic macros with zero arguments](https://stackoverflow.com/questions/5891221/variadic-macros-with-zero-arguments)
* [Variadic macro with no arguments for its variadic parameter](https://stackoverflow.com/questions/16767901/variadic-macro-with-no-arguments-for-its-variadic-parameter)
* [Bug 44317 - ,##__VA_ARGS__ comma not eaten with -std=c++0x](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=44317)
* [Comma omission and comma deletion](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0306r4.html)

## error: ‘__closure’ is not a constant expression
* [Why is this nested lambda not considered constexpr?](https://stackoverflow.com/questions/43665610/why-is-this-nested-lambda-not-considered-constexpr)

## sYSMALLOc: Assertion

```
malloc.c:3096: sYSMALLOc: Assertion `(old_top == (((mbinptr) (((char *)
&((av)->bins[((1) - 1) * 2])) - __builtin_offsetof (struct malloc_chunk, fd))))
&& old_size == 0) || ((unsigned long) (old_size) >= (unsigned long)
((((__builtin_offsetof (struct malloc_chunk, fd_nextsize))
+((2 * (sizeof(size_t))) - 1)) & ~((2 * (sizeof(size_t))) - 1)))
&& ((old_top)->size & 0x1) && ((unsigned long)old_end & pagemask) == 0)' failed.
```

* [C Sysmalloc assertion failure](https://stackoverflow.com/questions/31936229/c-sysmalloc-assertion-failure)
* [Why do I get a C malloc assertion failure?](https://stackoverflow.com/questions/2987207/why-do-i-get-a-c-malloc-assertion-failure)

## call to function 'operator<<' that is neither visible in the template definition nor found by argument-dependent lookup
* https://clang.llvm.org/compatibility.html#dep_lookup
* [Argument-dependent lookup](https://en.cppreference.com/w/cpp/language/adl)
* [Template definition can't find my function](https://stackoverflow.com/questions/12598991/template-definition-cant-find-my-function)
* [C++: Function Lookup in Templates](https://alexanderlobov.net/posts/2019-07-08-function-lookup-in-templates/)

## inheritance of nested classes
* [nested class inherits from nested class](https://stackoverflow.com/questions/12462781/nested-class-inherits-from-nested-class)

## template friend class in template class
* [Class template with template class friend, what's really going on here?](https://stackoverflow.com/questions/8967521/class-template-with-template-class-friend-whats-really-going-on-here)

## source type is not polymorphic
* [Getting "source type is not polymorphic" when trying to use dynamic_cast](https://stackoverflow.com/questions/15114093/getting-source-type-is-not-polymorphic-when-trying-to-use-dynamic-cast)

## Template std::function as class member function
* [Template std::function as class member function C++](https://stackoverflow.com/questions/27680198/template-stdfunction-as-class-member-function-c)

## inspect private member
* [private-members-access.cpp](https://gist.github.com/10110111/4ad0fd5a092200e454fa06f09963e63d#file-private-members-access-cpp)
* [Access to private members: Safer nastiness.](http://bloglitb.blogspot.com/2011/12/access-to-private-members-safer.html)
* [Access to private members. That's easy!](http://bloglitb.blogspot.com/2010/07/access-to-private-members-thats-easy.html)

## C default arguments
* [C default arguments](https://stackoverflow.com/questions/1472138/c-default-arguments)

```c
void f_impl(int a, float b) {
  printf("%d %g\n", a, b);
}

#define f_impl(...) f_macro(__VA_ARGS__, 3.7)
#define f_macro(a, b, ...) f_impl(a, b)
```

## right shift by large constant
* [Is right shift undefined behavior if the count is larger than the width of the type?](https://stackoverflow.com/questions/18918256/is-right-shift-undefined-behavior-if-the-count-is-larger-than-the-width-of-the-t)

## `float_t` / `double_t` vs `float` / `double`
* https://en.cppreference.com/w/c/numeric/math/float_t.html
* [What's the point of float_t and when should it be used?](https://stackoverflow.com/questions/5390011/whats-the-point-of-float-t-and-when-should-it-be-used)