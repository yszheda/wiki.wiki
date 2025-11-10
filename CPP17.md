* ***[[CPP17 in Detail Notes]]***

* [What are the new features in C++17?](https://stackoverflow.com/questions/38060436/what-are-the-new-features-in-c17)
* https://github.com/changkun/modern-cpp-tutorial


# pmr
* https://en.cppreference.com/w/cpp/memory/memory_resource
* [游戏引擎开发新感觉！(6) c++17内存管理](https://zhuanlan.zhihu.com/p/96089089)

# arena
* [What is the meaning of the term arena in relation to memory?](https://stackoverflow.com/questions/12825148/what-is-the-meaning-of-the-term-arena-in-relation-to-memory)
* [Local ('Arena') Memory Allocators (part 1 of 2)](https://channel9.msdn.com/events/GoingNative/CppCon-2017/072?term=allocator&lang-en=true)
* [Local ('Arena') Memory Allocators (part 2 of 2)](https://channel9.msdn.com/events/GoingNative/CppCon-2017/055?term=allocator&lang-en=true)

# structured binding
* https://en.cppreference.com/w/cpp/language/structured_binding
* [C++17中的structured bindings](http://purecpp.org/detail?id=1313)
* [Serializing structs with C++17 structured bindings](https://playfulprogramming.blogspot.com/2016/12/serializing-structs-with-c17-structured.html)

# `std::any`
* https://en.cppreference.com/w/cpp/utility/any

* [How std::any Works](https://www.fluentcpp.com/2021/02/05/how-stdany-works/)

# `std::optional`
* https://en.cppreference.com/w/cpp/utility/optional
* [C++17 新特性之 std::optional（1）](https://zhuanlan.zhihu.com/p/64985296)
* [Best alternative to std::optional to return an optional value from a method? (using C++98/C++11/C++14)](https://stackoverflow.com/questions/36033337/best-alternative-to-stdoptional-to-return-an-optional-value-from-a-method-us)
* [C++11/14/17 std::optional with functional-style extensions](https://www.reddit.com/r/cpp/comments/787nuf/c111417_stdoptional_with_functionalstyle/)
* [GotW #90 Solution: Factories](https://herbsutter.com/2013/05/30/gotw-90-solution-factories/)

# `std::string_view`
* [C++17 - Avoid Copying with std::string_view](https://www.modernescpp.com/index.php/c-17-avoid-copying-with-std-string-view)
* [Is it possible to use std::string in a constexpr?](https://stackoverflow.com/questions/27123306/is-it-possible-to-use-stdstring-in-a-constexpr)
* [C++17中的string_view](http://purecpp.org/detail?id=1315)

---

* [A Recap on `string_view`](https://www.fluentcpp.com/2021/02/19/a-recap-on-string_view/)

## Pitfall: memory management

```cpp
std::string_view getName()
{
    auto const name = std::string{"Arthur"};
    return name;
}
```

---



# `ostream_joiner`
* https://en.cppreference.com/w/cpp/experimental/ostream_joiner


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

* [Determine if a type is an STL container at compile time](https://stackoverflow.com/questions/9407367/determine-if-a-type-is-an-stl-container-at-compile-time/31105859#31105859)

* [How can I know the C++ template is a container or a type? [duplicate]](https://stackoverflow.com/questions/38077228/how-can-i-know-the-c-template-is-a-container-or-a-type)

```cpp
#include <iostream>
#include <type_traits>
#include <vector>

template<typename ...>
using to_void = void; // maps everything to void, used in non-evaluated contexts

template<typename T, typename = void>
struct is_container : std::false_type
{};

template<typename T>
struct is_container<T,
        to_void<decltype(std::declval<T>().begin()),
                decltype(std::declval<T>().end()),
                typename T::value_type
        >> : std::true_type // will  be enabled for iterable objects
{};

template<typename T>
void f(T param, typename std::enable_if<is_container<T>::value>::type* = nullptr)
{
    std::cout << "Container\n";
}

template<typename T>
void f(T param, typename std::enable_if<std::is_fundamental<T>::value>::type* = nullptr)
{
    std::cout << "Fundamental\n";
}

template<typename T>
void f(T param, 
    typename std::enable_if<!std::is_fundamental<T>::value>::type* = nullptr, 
    typename std::enable_if<!is_container<T>::value>::type* = nullptr)
{
    std::cout << "Other\n";
}

struct Foo{};

int main()
{
    int x{};            // fundamental
    std::vector<int> v; // container
    Foo s{};    // other

    f(x);
    f(v);
    f(s);
}
```

* [c++ template class; function with arbitrary container type, how to define it?](https://stackoverflow.com/questions/7728478/c-template-class-function-with-arbitrary-container-type-how-to-define-it)

* [Template class with template container](https://stackoverflow.com/questions/16596422/template-class-with-template-container)




# `std::make_from_tuple`
* https://en.cppreference.com/w/cpp/utility/make_from_tuple
* [C++14实现c++17的make_from_tuple](http://purecpp.org/detail?id=995)

```cpp

namespace detail {
template <class T, class Tuple, std::size_t... I>
constexpr T make_from_tuple_impl( Tuple&& t, std::index_sequence<I...> )
{
    static_assert(std::is_constructible_v<T,
        decltype(std::get<I>(std::declval<Tuple>()))...>);
    return T(std::get<I>(std::forward<Tuple>(t))...);
}
} // namespace detail
 
template <class T, class Tuple>
constexpr T make_from_tuple( Tuple&& t )
{
    return detail::make_from_tuple_impl<T>(std::forward<Tuple>(t),
        std::make_index_sequence<std::tuple_size_v<std::remove_reference_t<Tuple>>>{});
}
```

# `constexpr`
* [C++17中的constexpr](http://purecpp.org/detail?id=1308)

## constexpr if

```cpp
// before C++17
template<typename T>
std::enable_if_t<std::is_integral<T>::value, std::string> to_str(T t)
{
    return std::to_string(t);
}

template<typename T>
std::enable_if_t<!std::is_integral<T>::value, std::string> to_str(T t)
{
    return t;
}
```

```cpp
// since C++17
template<typename T>
auto to_str17(T t)
{
    if constexpr(std::is_integral<T>::value)
        return std::to_string(t);
    else
        return t;
}
```

## constexpr lambda

# `std::visit`
* https://en.cppreference.com/w/cpp/utility/variant/visit
* [How To Use std::visit With Multiple Variants and Parameters](https://www.cppstories.com/2018/09/visit-variants/)

# `std::is_invocable`
* https://en.cppreference.com/w/cpp/types/is_invocable
* [C++17实现is_invokable](http://purecpp.org/detail?id=2188)

# fold expression
* [What is a good alternative to this C++17 fold expression in C++14?](https://stackoverflow.com/questions/51005897/what-is-a-good-alternative-to-this-c17-fold-expression-in-c14)

# User defined literals

---

[A Recap on User Defined Literals](https://www.fluentcpp.com/2021/10/08/a-recap-on-user-defined-literals/)

## C++11: Introduction of user defined literals

```cpp
struct MyType
{
    int value_;
};

MyType operator""_myType(unsigned long long int value)
{
    return MyType{value};
}
```

## C++14
* String literals (`std::literals::string_literals`)
* Chrono literals (`std::literals::chrono_literals`)

## C++17

* String view literals (`std::literals::string_view_literals`)

---