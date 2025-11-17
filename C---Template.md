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
