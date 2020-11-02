# variadic template #
* https://en.wikipedia.org/wiki/Variadic_template
* https://xenakios.wordpress.com/2014/01/16/c11-the-three-dots-that-is-variadic-templates-part/
* http://stackoverflow.com/questions/1657883/variable-number-of-arguments-in-c
* http://stackoverflow.com/questions/39792417/what-does-this-three-dots-means-in-c
* [!]https://monoinfinito.wordpress.com/category/programming/c/c0x/
* [Variadic templates in C++](http://eli.thegreenplace.net/2014/variadic-templates-in-c/)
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

# `std::void_t`

* https://en.cppreference.com/w/cpp/types/void_t

```
// primary template handles types that do not support pre-increment:
template< class, class = void >
struct has_pre_increment_member : std::false_type { };
// specialization recognizes types that do support pre-increment:
template< class T >
struct has_pre_increment_member<T,
           std::void_t<decltype( ++std::declval<T&>() )>
       > : std::true_type { };
```

* [How to write a type trait `is_container` or `is_vector`?](https://stackoverflow.com/questions/12042824/how-to-write-a-type-trait-is-container-or-is-vector)

```cpp
template<typename T, typename _ = void>
struct is_container : std::false_type {};

template<typename... Ts>
struct is_container_helper {};

template<typename T>
struct is_container<
        T,
        std::conditional_t<
            false,
            is_container_helper<
                typename T::value_type,
                typename T::size_type,
                typename T::allocator_type,
                typename T::iterator,
                typename T::const_iterator,
                decltype(std::declval<T>().size()),
                decltype(std::declval<T>().begin()),
                decltype(std::declval<T>().end()),
                decltype(std::declval<T>().cbegin()),
                decltype(std::declval<T>().cend())
                >,
            void
            >
        > : public std::true_type {};
```

* [c++ template class; function with arbitrary container type, how to define it?](https://stackoverflow.com/questions/7728478/c-template-class-function-with-arbitrary-container-type-how-to-define-it)

* [Template class with template container](https://stackoverflow.com/questions/16596422/template-class-with-template-container)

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

* [What is std::decay and when it should be used?](https://stackoverflow.com/questions/25732386/what-is-stddecay-and-when-it-should-be-used)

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