# variadic template #
* https://en.wikipedia.org/wiki/Variadic_template
* https://xenakios.wordpress.com/2014/01/16/c11-the-three-dots-that-is-variadic-templates-part/
* http://stackoverflow.com/questions/1657883/variable-number-of-arguments-in-c
* http://stackoverflow.com/questions/39792417/what-does-this-three-dots-means-in-c
* [!]https://monoinfinito.wordpress.com/category/programming/c/c0x/
* [Variadic templates in C++](http://eli.thegreenplace.net/2014/variadic-templates-in-c/)

* [C++17中的Fold Expression](http://purecpp.org/detail?id=1289)

## variadic function `va_start`, `va_end`, `va_list`, `va_arg` ##
* http://stackoverflow.com/questions/16337459/undefined-number-of-arguments-in-c#16337614
* http://stackoverflow.com/questions/20901811/function-with-three-dots-argument

# CRTP (curiously recurring template pattern) #
* https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern
* [What is the curiously recurring template pattern (CRTP)?](http://stackoverflow.com/questions/4173254/what-is-the-curiously-recurring-template-pattern-crtp)
* [Curiously Recurring Template Pattern (CRTP), AutoLists and C++](http://stackoverflow.com/questions/15149884/curiously-recurring-template-pattern-crtp-autolists-and-c)

# SFINAE
* https://stackoverflow.com/questions/12726954/how-can-i-partially-specialize-a-class-template-for-all-enums
* https://stackoverflow.com/questions/1619993/template-specialization-for-enum
* [Template SFINAE & type-traits](http://shaharmike.com/cpp/sfinae/)
## enum & template
* https://stackoverflow.com/questions/1528374/how-can-i-extend-a-lexical-cast-to-support-enumerated-types/1528436#1528436
* https://stackoverflow.com/questions/4238710/specializing-template-for-enum
* https://stackoverflow.com/questions/4543720/is-it-possible-to-specialize-a-template-using-a-member-enum
* https://stackoverflow.com/questions/22721201/specializations-only-for-c-template-function-with-enum-non-type-template-param
## `enable_if`
* http://www.enseignement.polytechnique.fr/informatique/INF478/docs/Cpp/en/cpp/types/enable_if.html
* [(Partially) specializing a non-type template parameter of dependent type](https://stackoverflow.com/questions/22486386/partially-specializing-a-non-type-template-parameter-of-dependent-type/22486607)
* [std::enable_if to conditionally compile a member function](https://stackoverflow.com/questions/6972368/stdenable-if-to-conditionally-compile-a-member-function)

* [Check if a template parameter is some type of chrono::duration](https://stackoverflow.com/questions/41850985/check-if-a-template-parameter-is-some-type-of-chronoduration)

```cpp
template<class T>
struct is_duration : std::false_type {};

template<class Rep, class Period>
struct is_duration<std::chrono::duration<Rep, Period>> : std::true_type {};
```

* [boost::enable_if_c error: is not a valid type for a template non-type parameter](https://stackoverflow.com/questions/34886353/boostenable-if-c-error-is-not-a-valid-type-for-a-template-non-type-parameter)

* [How to use std::enable_if with a condition which itself depends on another condition?](https://stackoverflow.com/questions/29111250/how-to-use-stdenable-if-with-a-condition-which-itself-depends-on-another-condi)
* [Best way to handle multiple conditions for conditional compilation](https://stackoverflow.com/questions/47043769/best-way-to-handle-multiple-conditions-for-conditional-compilation)
* [std::enable_if with multiple or-conditions](https://stackoverflow.com/questions/68774638/stdenable-if-with-multiple-or-conditions)

## check member in class

* https://en.wikibooks.org/wiki/More_C++_Idioms/Member_Detector

* [Substitution failure is not an error, part II](https://cpptalk.wordpress.com/2009/09/12/substitution-failure-is-not-an-error-2/)

* [How to detect whether there is a specific member variable in class?](https://stackoverflow.com/questions/1005476/how-to-detect-whether-there-is-a-specific-member-variable-in-class)

```c++
#include <type_traits>

template <typename T, typename = int>
struct HasX : std::false_type { };

template <typename T>
struct HasX <T, decltype((void) T::x, 0)> : std::true_type { };
```

```c++
template<typename T> struct HasX { 
    struct Fallback { int x; }; // introduce member name "x"
    struct Derived : T, Fallback { };

    template<typename C, C> struct ChT; 

    template<typename C> static char (&f(ChT<int Fallback::*, &C::x>*))[1]; 
    template<typename C> static char (&f(...))[2]; 

    static bool const value = sizeof(f<Derived>(0)) == 2;
}; 

struct A { int x; };
struct B { int X; };

int main() { 
    std::cout << HasX<A>::value << std::endl; // 1
    std::cout << HasX<B>::value << std::endl; // 0
}
```

```c++
// C++20
bool has_x(const auto &obj) {
    if constexpr (requires {obj.x;}) {
      return true;
    } else
      return false;
}
```

* [How to detect whether there is a specific PRIVATE member variable in class?](https://stackoverflow.com/questions/64139547/how-to-detect-whether-there-is-a-specific-private-member-variable-in-class)

```c++
class foo
 { int x; };

struct bar
 { };

struct check_x_helper
 { int x; };

template <typename T>
struct check_x : public T, check_x_helper
 {
   template <typename U = check_x, typename = decltype(U::x)>
   static constexpr std::false_type check (int);

   static constexpr std::true_type check (long);

   using type = decltype(check(0));

   static constexpr auto value = type::value;
 };
```

* [Detect existence of private member](https://stackoverflow.com/questions/32566579/detect-existence-of-private-member)

```c++
namespace detail {
    struct P {typedef int member;};
    template <typename U>
    struct test_for_member : U, P
    {
        template <typename T=test_for_member, typename = typename T::member>
        static std::false_type test(int);
        static std::true_type test(float);
    };
}
template <typename T>
using test_for_member =
  std::integral_constant<bool, decltype(detail::test_for_member<T>::test(0)){}>;
```

* [Templated check for the existence of a class member function?](https://stackoverflow.com/questions/257288/templated-check-for-the-existence-of-a-class-member-function)

* [How to check if a member name (variable or function) exists in a class, with or without specifying type?](https://stackoverflow.com/questions/36079170/how-to-check-if-a-member-name-variable-or-function-exists-in-a-class-with-or)
* https://en.cppreference.com/w/cpp/experimental/is_detected

* [check if member exists using enable_if](https://stackoverflow.com/questions/13786888/check-if-member-exists-using-enable-if)

# `.template`
* [Leading typename, “dot template,” and why they are necessary.](https://makecleanandmake.com/2015/07/20/leading-typename-dot-template-and-why-they-are-necessary/)
* [When do we need a .template construct](https://stackoverflow.com/questions/3499101/when-do-we-need-a-template-construct)

# extern template
* https://isocpp.org/wiki/faq/cpp11-language-templates
* [What's the right way to specialize a template when using “extern template”?](https://stackoverflow.com/questions/5356269/whats-the-right-way-to-specialize-a-template-when-using-extern-template)
* [A quick intro to extern templates](http://blog.bitwigglers.org/extern-templates/)
* [Reduce Compilation Times With extern template](https://arne-mertz.de/2019/02/extern-template-reduce-compile-times/)
* [Explicit template instantiation: reusability and modularity](https://daniele77.github.io/general/2019/05/03/explicit-instantiation-reusability-modularity.html)

* https://github.com/flexible-collision-library/fcl/pull/165
* [C++ *-inl.h files](https://drake.mit.edu/cxx_inl.html)

# Copy elision
* https://en.cppreference.com/w/cpp/language/copy_elision
* https://en.wikipedia.org/wiki/Copy_elision

# `auto`
* https://en.cppreference.com/w/cpp/language/auto
## `decltype(auto)`
* [C++14尝鲜：decltype 和 decltype(auto)](https://blog.csdn.net/zwvista/article/details/54571821)
* [What are some uses of decltype(auto)?](https://stackoverflow.com/questions/24109737/what-are-some-uses-of-decltypeauto)

```cpp
int i;
auto x3a = i;                  // decltype(x3a) is int
decltype(auto) x3d = i;        // decltype(x3d) is int
auto x4a = (i);                // decltype(x4a) is int
decltype(auto) x4d = (i);      // decltype(x4d) is int&
```

* [auto return type not deducing reference](https://stackoverflow.com/questions/56429977/auto-return-type-not-deducing-reference)
* [DAY 8：Modern C++ 要角，老語言回春的關鍵，談 auto/decltype，卷二](https://ithelp.ithome.com.tw/articles/10214680)


# lambda
## recursive
cannot use `auto`
```
error: use of ‘get_factorial’ before deduction of ‘auto’
```

* https://stackoverflow.com/questions/14531993/can-lambda-functions-be-recursive
* https://stackoverflow.com/questions/2067988/recursive-lambda-functions-in-c11

# STL
* [What's New in the C++11 Standard Template Library?](https://www.quantstart.com/articles/Whats-New-in-the-C11-Standard-Template-Library)

# `std::integral_constant`

* https://en.cppreference.com/w/cpp/types/integral_constant

# `std::tie`
* https://en.cppreference.com/w/cpp/utility/tuple/tie

# smart ptr
* [GotW #91 Solution: Smart Pointer Parameters](https://herbsutter.com/2013/06/05/gotw-91-solution-smart-pointer-parameters/)

* [Top 10 dumb mistakes to avoid with C++ 11 smart pointers](https://www.acodersjourney.com/top-10-dumb-mistakes-avoid-c-11-smart-pointers/)

* https://stackoverflow.com/questions/11277249/how-to-pass-stdunique-ptr-around
* https://stackoverflow.com/questions/9699333/passing-unique-ptr-to-functions
* https://stackoverflow.com/questions/31135178/c-array-of-char-using-unique-ptr
* https://stackoverflow.com/questions/37875781/unique-ptr-to-char-conversion


* [shared_ptr to an array : should it be used?](https://stackoverflow.com/questions/13061979/shared-ptr-to-an-array-should-it-be-used)
* [shared_ptr to an array](https://stackoverflow.com/questions/44950439/shared-ptr-to-an-array)
```cpp
td::shared_ptr<int> sp( new int[10], std::default_delete<int[]>() );
```
* [shared_ptr<> to an array custom deleter (with make_shared)](https://stackoverflow.com/questions/44986083/shared-ptr-to-an-array-custom-deleter-with-make-shared)


* [std::make_unique causes big slowdown?](https://stackoverflow.com/questions/49818536/stdmake-unique-causes-big-slowdown)
* [Does C++11 unique_ptr and shared_ptr able to convert to each other's type?](https://stackoverflow.com/questions/37884728/does-c11-unique-ptr-and-shared-ptr-able-to-convert-to-each-others-type)

## function parameter
* [GotW #91 Solution: Smart Pointer Parameters](https://herbsutter.com/2013/06/05/gotw-91-solution-smart-pointer-parameters/)
* [C++ Core Guidelines: Passing Smart Pointers](https://www.modernescpp.com/index.php/c-core-guidelines-passing-smart-pointer)

* https://channel9.msdn.com/Shows/Going+Deep/C-and-Beyond-2011-Scott-Andrei-and-Herb-Ask-Us-Anything#time=04m34s

* [Passing std::shared_ptr to Constructors](https://stackoverflow.com/questions/12002480/passing-stdshared-ptr-to-constructors/12002668#12002668)
* [Should we pass a shared_ptr by reference or by value?](https://stackoverflow.com/questions/3310737/should-we-pass-a-shared-ptr-by-reference-or-by-value/8741626)
* [C++ - passing references to std::shared_ptr or boost::shared_ptr](https://stackoverflow.com/questions/327573/c-passing-references-to-stdshared-ptr-or-boostshared-ptr/8844924#8844924)


## `shared_ptr` alias ctor
* [What is shared_ptr's aliasing constructor for?](https://stackoverflow.com/questions/27109379/what-is-shared-ptrs-aliasing-constructor-for)
* http://www.cplusplus.com/reference/memory/shared_ptr/shared_ptr/
* https://www.codesynthesis.com/~boris/blog/2012/04/25/shared-ptr-aliasing-constructor/

## custom deleter

* [How do I use a custom deleter with a std::unique_ptr member?](https://stackoverflow.com/questions/19053351/how-do-i-use-a-custom-deleter-with-a-stdunique-ptr-member)
* [Using custom deleter with std::shared_ptr](https://stackoverflow.com/questions/12340810/using-custom-deleter-with-stdshared-ptr)
* [Shared pointer with deleter](https://stackoverflow.com/questions/31530324/shared-pointer-with-deleter)

### error: too many arguments for class template "std::shared_ptr"
* [std::shared_ptr passing the deletor](https://stackoverflow.com/questions/18632978/stdshared-ptr-passing-the-deletor)

### error: static assertion failed with "constructed with null function pointer deleter"
* [unique_ptr is not getting init with default deleter](https://stackoverflow.com/questions/17906325/unique-ptr-is-not-getting-init-with-default-deleter)

# type traits
* https://en.cppreference.com/w/cpp/types/remove_cvref
* https://en.cppreference.com/w/cpp/types/remove_reference

* [Type trait for strings](https://stackoverflow.com/questions/8097534/type-trait-for-strings)

## `std::decay`

* https://en.cppreference.com/w/cpp/types/decay
* [What is std::decay and when it should be used?](https://stackoverflow.com/questions/25732386/what-is-stddecay-and-when-it-should-be-used)

## `std::is_class`
* https://en.cppreference.com/w/cpp/types/is_class

```c++
namespace detail {
template <class T>
std::integral_constant<bool, !std::is_union<T>::value> test(int T::*);
 
template <class>
std::false_type test(...);
}
 
template <class T>
struct is_class : decltype(detail::test<T>(nullptr))
{};
}
 
template <class T>
struct is_class : decltype(detail::test<T>(nullptr))
{};
```

* https://www.enseignement.polytechnique.fr/informatique/INF478/docs/Cpp/en/cpp/types/is_class.html

```c++
namespace detail {
    template <class T> char test(int T::*);
    struct two { char c[2]; };
    template <class T> two test(...);
}
 
template <class T>
struct is_class : std::integral_constant<bool, sizeof(detail::test<T>(0))==1
                                            && !std::is_union<T>::value> {};
```


-----

# thread
* https://github.com/forhappy/Cplusplus-Concurrency-In-Practice
* [std::thread::join](http://en.cppreference.com/w/cpp/thread/thread/join)
* [C++11 multithreading tutorial](https://solarianprogrammer.com/2011/12/16/cpp-11-thread-tutorial/)
* http://thispointer.com/category/c/c-11/c11-threads/
* [Multi-Threaded Programming: C++11](http://www.bogotobogo.com/cplusplus/multithreaded4_cplusplus11.php)

* [What does std::thread.join() do?](https://stackoverflow.com/questions/15148057/what-does-stdthread-join-do)
* [C++并发实战2：thread::join和thread::detach](http://blog.csdn.net/liuxuejiang158blog/article/details/17068723)
* [(Not) using std::thread](https://akrzemi1.wordpress.com/2012/11/14/not-using-stdthread/)

* [std::async function template](http://www.stdthread.co.uk/doc/headers/future/async.html)
* http://zh.cppreference.com/w/cpp/thread/async
* [（原创）用C++11的std::async代替线程的创建](http://www.cnblogs.com/qicosmos/p/3534211.html)

# `constexpr`
* [Is it possible to use std::string in a constexpr?](https://stackoverflow.com/questions/27123306/is-it-possible-to-use-stdstring-in-a-constexpr)

```cpp
constexpr char constString[] = "constString";

constexpr auto constString = "constString";

// C++17
constexpr std::string_view sv = "hello, world";
```
## ODR
* [The One Definition Rule in C++11 and C++14: Constant Expressions and Inline Functions](https://www.codeproject.com/Articles/762413/The-One-Definition-Rule-in-Cplusplus-and-Cplusplus)

* [Undefined reference error for static constexpr member](https://stackoverflow.com/questions/40690260/undefined-reference-error-for-static-constexpr-member)
* [use of constexpr in header file](https://stackoverflow.com/questions/50488831/use-of-constexpr-in-header-file)
* https://isocpp.org/blog/2018/05/quick-q-use-of-constexpr-in-header-file
* [C++ Linker Error With Class static constexpr](https://stackoverflow.com/questions/8452952/c-linker-error-with-class-static-constexpr/8452990)
* [static constexpr class members are required to have a definition #788](https://github.com/fmtlib/fmt/issues/788)
* [constexpr and ODR](https://stackoverflow.com/questions/17139005/constexpr-and-odr)
* [Linker error for constexpr static member variable in gcc and clang](https://stackoverflow.com/questions/43193749/linker-error-for-constexpr-static-member-variable-in-gcc-and-clang)
* [Undefined reference error for static constexpr member](https://stackoverflow.com/questions/40690260/undefined-reference-error-for-static-constexpr-member?noredirect=1&lq=1)
* [C++ - Breaking The Rules With Inline Variables and Functions](https://pabloariasal.github.io/2019/02/28/cpp-inlining/)

* [static const in c++ class: undefined reference](https://stackoverflow.com/questions/16957458/static-const-in-c-class-undefined-reference/)
* [Undefined reference to static constexpr char[]](https://stackoverflow.com/questions/8016780/undefined-reference-to-static-constexpr-char)

# attribute specifier sequence
* https://en.cppreference.com/w/cpp/language/attributes
* https://en.cppreference.com/w/cpp/language/attributes/deprecated
* [C++ mark as deprecated](https://stackoverflow.com/questions/295120/c-mark-as-deprecated)
* [Marking as deprecated in C++14](https://josephmansfield.uk/articles/marking-deprecated-c++14.html)
## attribute ignored in declaration deprecated














