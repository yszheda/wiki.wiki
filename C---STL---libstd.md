* https://www.fluentcpp.com/stl/

# template
* https://github.com/wuye9036/CppTemplateTutorial


-----


# Program initialization / exit
* http://en.cppreference.com/w/cpp/language/storage_duration
* http://en.cppreference.com/w/cpp/utility/program/exit
## `std::atexit`
* http://en.cppreference.com/w/cpp/utility/program/atexit
* https://stackoverflow.com/questions/10702980/atexit-function

-----

# IO

## `istreambuf_iterator`
```
std::ifstream stream("mona-lisa.raw", std::ios::in | std::ios::binary);
std::vector<uint8_t> contents((std::istreambuf_iterator<char>(stream)), std::istreambuf_iterator<char>());
```

* [How to read a binary file into a vector of unsigned chars](https://stackoverflow.com/questions/15138353/how-to-read-a-binary-file-into-a-vector-of-unsigned-chars)
* [how to efficiently read a binary file into a vector C++](https://stackoverflow.com/questions/28707928/how-to-efficiently-read-a-binary-file-into-a-vector-c)

## `ostream_iterator`
```cpp
// ostream_iterator example
#include <iostream>     // std::cout
#include <iterator>     // std::ostream_iterator
#include <vector>       // std::vector
#include <algorithm>    // std::copy

int main () {
  std::vector<int> myvector;
  for (int i=1; i<10; ++i) myvector.push_back(i*10);

  std::ostream_iterator<int> out_it (std::cout,", ");
  std::copy ( myvector.begin(), myvector.end(), out_it );
  return 0;
}
```

* http://www.cplusplus.com/reference/iterator/ostream_iterator/

----

* [How to implode a vector of strings into a string (the elegant way)](https://stackoverflow.com/questions/5689003/how-to-implode-a-vector-of-strings-into-a-string-the-elegant-way)
* [std::vector to string with custom delimiter](https://stackoverflow.com/questions/9277906/stdvector-to-string-with-custom-delimiter)

* [Simple string joiner in modern C++](https://codereview.stackexchange.com/questions/142902/simple-string-joiner-in-modern-c)

```
template<typename InputIt>
std::string join(InputIt begin,
                 InputIt end,
                 const std::string & separator =", ",  // see 1.
                 const std::string & concluder ="")    // see 1.
{
    std::ostringstream ss;

    using value_type = typename std::iterator_traits<InputIt>::value_type;

    std::copy(begin, end, std::ostream_iterator<value_type>(ss, separator.c_str()));

    ss << concluder;
    return ss.str();
}
```

### Pitfalls

```cpp
#include <string>
#include <vector>
#include <sstream>
#include <iterator>
#include <iostream>

std::string joint_strings(
    const std::vector<std::string>& str_vector,
    const char separator = ',',
    const char concluder = ';')
{
#if 1
  std::ostringstream ss;
  auto sep = std::string(&separator);
  std::copy(
      str_vector.begin(),
      str_vector.end(),
      // std::ostream_iterator<std::string>(ss, &separator));
      // std::ostream_iterator<std::string>(ss, ","));
      std::ostream_iterator<std::string>(ss, sep.c_str()));
  ss << concluder;
  return ss.str();
#else
  std::string result;
  for (const auto& str : str_vector)
  {
    result += str + separator;
  }
  result += concluder;
  return result;
#endif
}

int main()
{
  std::vector<std::string> str_vector;
  str_vector.push_back("GrpPowerOn");
  str_vector.push_back("0");

  for (auto i = 0; i < 10; i++)
  {
    auto str = joint_strings(str_vector);
    std::cout << "size: " << str.size() << " string: " << str << std::endl;
  }

  return 0;
}
```

```
$ ./a.out                  
size: 16 string: GrpPowerOn,0,;
size: 14 string: GrpPowerOn,0,;
size: 14 string: GrpPowerOn,0,;
size: 14 string: GrpPowerOn,0,;
size: 14 string: GrpPowerOn,0,;
size: 14 string: GrpPowerOn,0,;
size: 14 string: GrpPowerOn,0,;
size: 14 string: GrpPowerOn,0,;
size: 14 string: GrpPowerOn,0,;
size: 14 string: GrpPowerOn,0,;
```
----

* [How to implode a vector of strings into a string (the elegant way)](https://stackoverflow.com/questions/5689003/how-to-implode-a-vector-of-strings-into-a-string-the-elegant-way/6334153)
* [std::vector to string with custom delimiter](https://stackoverflow.com/questions/9277906/stdvector-to-string-with-custom-delimiter)


## `streambuf`

### `rdbuf`
* https://en.cppreference.com/w/cpp/io/basic_ios/rdbuf
* http://www.cplusplus.com/reference/ios/ios/rdbuf/

### `pubsetbuf`
* http://www.cplusplus.com/reference/streambuf/streambuf/pubsetbuf/
* https://en.cppreference.com/w/cpp/io/basic_streambuf/pubsetbuf

### `sgetn`
* http://www.cplusplus.com/reference/streambuf/streambuf/sgetn/
* https://en.cppreference.com/w/cpp/io/basic_streambuf/sputn

## `std::ios::tie`
* http://www.cplusplus.com/reference/ios/ios/tie/
* [What is the meaning of writing cin.tie (false) in C++?](https://www.quora.com/What-is-the-meaning-of-writing-cin-tie-false-in-C++)
* https://en.cppreference.com/w/cpp/io/basic_istream
* [Why do we need to tie std::cin and std::cout?](https://stackoverflow.com/questions/14052627/why-do-we-need-to-tie-stdcin-and-stdcout)

## `sync_with_stdio`
* http://www.cplusplus.com/reference/ios/ios_base/sync_with_stdio/
* https://en.cppreference.com/w/cpp/io/ios_base/sync_with_stdio
* [cin.tie与sync_with_stdio加速输入输出](http://www.hankcs.com/program/cpp/cin-tie-with-sync_with_stdio-acceleration-input-and-output.html)

## `stringstream`
* http://www.cplusplus.com/reference/sstream/ostringstream/
* [What should I use instead of sscanf?](https://stackoverflow.com/questions/1033207/what-should-i-use-instead-of-sscanf)
* [C++ using std::sscanf and std::string](https://stackoverflow.com/questions/32676414/c-using-stdsscanf-and-stdstring)
* [C++: const char * to stringstream](https://stackoverflow.com/questions/5188140/c-const-char-to-stringstream)
* http://www.cplusplus.com/reference/cstdio/sscanf/

* [stringstream, string, and char* conversion confusion](https://stackoverflow.com/questions/1374468/stringstream-string-and-char-conversion-confusion)
* [Getting char* array from c++ stringstream ostringstream](https://stackoverflow.com/questions/29802574/getting-char-array-from-c-stringstream-ostringstream)


* [How do you clear a stringstream variable?](https://stackoverflow.com/questions/20731/how-do-you-clear-a-stringstream-variable)
```cpp
std::stringstream().swap(m); // swap m with a default constructed stringstream

// Workaround gcc bug of not supporting `stringstream` swap and move
m.str(std::string());
```

### `stringstream::str()`
* [std::stringstream.str() is always the same string being returned?](https://stackoverflow.com/questions/32842339/stdstringstream-str-is-always-the-same-string-being-returned)
* [What is wrong with stringstream str function?](https://stackoverflow.com/questions/22242893/what-is-wrong-with-stringstream-str-function)
* [Discover the traps when using stringstream.str()](https://www.ibm.com/developerworks/community/blogs/5894415f-be62-4bc0-81c5-3956e82276f3/entry/discover_the_traps_when_using_stringstream_str?lang=en)
* [[!] stringstream, string, and char* conversion confusion](https://stackoverflow.com/questions/1374468/stringstream-string-and-char-conversion-confusion)

### compare with `string` concatenation
* [[!] Most optimized way of concatenation in strings](https://stackoverflow.com/questions/18892281/most-optimized-way-of-concatenation-in-strings)
* [String Concatenation in C++ Done the Right Way](https://www.thecodingdelight.com/string-cplusplus/)
* [std::stringstream vs std::string for concatenating many strings](https://stackoverflow.com/questions/14741144/stdstringstream-vs-stdstring-for-concatenating-many-strings?lq=1)
* [c++ std::ostringstream vs std::string::append](https://stackoverflow.com/questions/19844858/c-stdostringstream-vs-stdstringappend)

* [[!] Compile-time string concatenation](https://akrzemi1.wordpress.com/2017/06/28/compile-time-string-concatenation/)


## `snprintf` / `vsnprintf`
* http://www.cplusplus.com/reference/cstdio/vsnprintf/
* http://www.cplusplus.com/reference/cstdio/snprintf/
* [std::string formatting like sprintf](https://stackoverflow.com/questions/2342162/stdstring-formatting-like-sprintf)

-----

# `std::string`
* [std::string to char*](https://stackoverflow.com/questions/7352099/stdstring-to-char)

* [C++ Is a std::string a container?](https://stackoverflow.com/questions/17259595/c-is-a-stdstring-a-container)

---

[How to split a string in C++](https://www.fluentcpp.com/2017/04/21/how-to-split-a-string-in-c/)

## Solution 1: Iterating on a stream
### Solution 1.1

```cpp
std::string text = "Let me split this into words";

std::istringstream iss(text);
std::vector<std::string> results(std::istream_iterator<std::string>{iss},
                                 std::istream_iterator<std::string>());
```

* Pros:
 * uses standard components only,
 * works on any stream, not just strings.
* Cons:
 * it can’t split on anything else than spaces, which can be an issue, like for parsing a CSV,
 * it can be improved in terms of performance (but until your profiling hasn’t proved this is your bottleneck, this is not a real issue),
 * arguably a lot of code for just splitting a string!

### Solution 1.2: Pimp my operator>>

```cpp
template<char delimiter>
class WordDelimitedBy : public std::string
{};

template<char delimiter>
std::istream& operator>>(std::istream& is, WordDelimitedBy<delimiter>& output)
{
   std::getline(is, output, delimiter);
   return is;
}

std::string text = "Let;me;split;this;into;words";

std::istringstream iss(text);
std::vector<std::string> results((std::istream_iterator<WordDelimitedBy<';'>>(iss)),
                                 std::istream_iterator<WordDelimitedBy<';'>>());
```

* Pros:
 * allows any delimiter specified at compile time
 * works on any stream, not just strings.
* Cons:
 * delimiter at compile-time
 * not standard, though easy to re-use,
 * still a lot of code for just splitting a string!

### 1.3: stepping away from the iterators

```cpp
std::vector<std::string> split(const std::string& s, char delimiter)
{
   std::vector<std::string> tokens;
   std::string token;
   std::istringstream tokenStream(s);
   while (std::getline(tokenStream, token, delimiter))
   {
      tokens.push_back(token);
   }
   return tokens;
}
```

* Pros:
 * very clear interface
 * works on any delimiter
 * the delimiter can be specified at runtime
* Cons:
 * not standard, though easy to re-use

## Solution 2: Using boost::split

```cpp
#include <boost/algorithm/string.hpp>

std::string text = "Let me split this into words";
std::vector<std::string> results;

// Note that contrary to the previous solution, boost::split will provide an empty string as a last element of results if the input string ends with a delimiter.
boost::split(results, text, [](char c){return c == ' ';});
```

* Pros:
 * straightforward interface,
 * allows any delimiter, even several different ones
* Cons:
 * needs access to boost
 * the interface does not output its results via its return type

## Solution 3: Using `ranges`

```cpp
std::string text = "Let me split this into words";
auto splitText = text | view::split(' ') | ranges::to<std::vector<std::string>>();
```

---

---

[How to Extract Words among Spaces in a C++ String](https://www.fluentcpp.com/2020/04/17/how-to-extract-words-among-spaces-in-a-c-string/)

```cpp
// NOTE: use `std::string_view` if we make sure not to pass a temporary string object
template <typename OutputIterator>
void extractWordViews(std::string const& s, OutputIterator out)
{
    static auto const isSpace = [](char letter){ return letter == ' '; };
    
    auto lastExaminedPosition = begin(s);
    while (lastExaminedPosition != end(s))
    {
        auto const beginWord = std::find_if_not(lastExaminedPosition, end(s), isSpace);
        auto const endWord = std::find_if(beginWord, end(s), isSpace);
        if (beginWord != endWord)
        {
//          *out = std::string(beginWord, endWord);
            *out = std::string_view(&*beginWord, std::distance(beginWord, endWord));
            ++out;
        }
        lastExaminedPosition = endWord;
    }
}
```

---


## `std::string::substr`
* https://www.cplusplus.com/reference/string/string/substr/

* [Parse (split) a string in C++ using string delimiter (standard C++)](https://stackoverflow.com/questions/14265581/parse-split-a-string-in-c-using-string-delimiter-standard-c)
* [“c++ split string by delimiter” Code Answer’s](https://www.codegrepper.com/code-examples/cpp/c%2B%2B+split+string+by+delimiter)

# `std::regex`
* https://en.cppreference.com/w/cpp/regex/syntax_option_type
## Performance
* [Benchmark of Regex Libraries](http://lh3lh3.users.sourceforge.net/reb.shtml)
* [Big Performance Improvement for std.regex](https://dlang.org/blog/2016/11/07/big-performance-improvement-for-std-regex/)
* [c++11 regex slower than python](https://stackoverflow.com/questions/14205096/c11-regex-slower-than-python)
* [Optimization techniques used by std::regex_constants::optimize](https://stackoverflow.com/questions/11592665/optimization-techniques-used-by-stdregex-constantsoptimize)
* [Does the 'o' modifier for Perl regular expressions still provide any benefit?](https://stackoverflow.com/questions/550258/does-the-o-modifier-for-perl-regular-expressions-still-provide-any-benefit)
* [[lmi] Horrible std::regex performance](https://lists.gnu.org/archive/html/lmi/2016-07/msg00010.html)

* [Compiletime build up of std::regex](https://stackoverflow.com/questions/40427152/compiletime-build-up-of-stdregex)
* [Regular Expression Matching Can Be Simple And Fast](https://swtch.com/~rsc/regexp/regexp1.html)


-----

# Container

## `std::array`
* [Why isn't std::array::size static?](https://stackoverflow.com/questions/21936507/why-isnt-stdarraysize-static)
* [creating an std::array with size calculated during run time](https://stackoverflow.com/questions/26535139/creating-an-stdarray-with-size-calculated-during-run-time)
### Pass reference to `std::array`
* https://stackoverflow.com/questions/17156282/passing-a-stdarray-of-unknown-size-to-a-function
### initialize
* [Why can't simple initialize (with braces) 2D std::array? [duplicate]](https://stackoverflow.com/questions/12844475/why-cant-simple-initialize-with-braces-2d-stdarray)

```cpp
std::array<std::array<int, 3>, 2> a2 { { { {1, 2, 3} }, { { 4, 5, 6} } } };
//                                   ^ ^ ^ ^            ^ ^
//                                   | | | |            | |
//                                   | +-|-+------------|-+
//                                   +-|-+-|------------+---- C++ class braces
//                                     |   |
//                                     +---+--- member C array braces
```

* [Initializer-list for initializing 2D std::array member](https://stackoverflow.com/questions/19756652/initializer-list-for-initializing-2d-stdarray-member)
* [Initializer list on two dimensional std::array](https://stackoverflow.com/questions/21944003/initializer-list-on-two-dimensional-stdarray)
### `std::array` of class without default ctor
* [Class with std::array of objects without default constructors](https://stackoverflow.com/questions/38255040/class-with-stdarray-of-objects-without-default-constructors)

## `std::dynarray` `valarray`
* [std::dynarray vs std::vector](https://stackoverflow.com/questions/19111028/stddynarray-vs-stdvector)
* [Any alternative to std::dynarray presently available?](https://stackoverflow.com/questions/17303902/any-alternative-to-stddynarray-presently-available)
* https://en.cppreference.com/w/cpp/numeric/valarray
* http://www.cplusplus.com/reference/valarray/valarray/
* [Runtime-sized arrays with automatic storage duration (revision 4)](http://open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3497.html)

## `std::list`
### `splice`
* https://en.cppreference.com/w/cpp/container/list/splice
* [how to append a list<T> object to another](https://stackoverflow.com/questions/1449703/how-to-append-a-listt-object-to-another)

## `std::vector`
### release
* http://en.cppreference.com/w/cpp/container/vector/shrink_to_fit
* https://stackoverflow.com/questions/10464992/c-delete-vector-objects-free-memory
* [Is shrink_to_fit the proper way of reducing the capacity a `std::vector` to its size?](https://stackoverflow.com/questions/23502291/is-shrink-to-fit-the-proper-way-of-reducing-the-capacity-a-stdvector-to-its)
### split
* [Splitting an STL vector](https://stackoverflow.com/questions/675811/splitting-an-stl-vector)
### resize for 2D vector
* [How can I resize a 2D vector of objects given the width and height?](https://stackoverflow.com/questions/15889578/how-can-i-resize-a-2d-vector-of-objects-given-the-width-and-height)

```cpp
//vector<vector<int>> M;
//int m = number of rows, n = number of columns;
M.resize(m, vector<int>(n));
```

## `std::map`
### merge
* [Merge two STL maps](https://stackoverflow.com/questions/3639741/merge-two-stl-maps)
```
targetMap.insert(sourceMap.begin(), sourceMap.end());
```
### contains key
* [How to check if std::map contains a key without doing insert?](https://stackoverflow.com/questions/3886593/how-to-check-if-stdmap-contains-a-key-without-doing-insert)
* [Check if key exists in std::map](http://www.cplusplus.com/forum/beginner/27085/)
### const / non-const key
* [What is difference between const and non const key?](https://stackoverflow.com/questions/17638154/what-is-difference-between-const-and-non-const-key)
* https://stackoverflow.com/questions/6307321/does-it-make-sense-to-make-stdmap-key-const
### `emplace`
* https://stackoverflow.com/questions/14218042/most-efficient-way-to-assign-values-to-maps
### enum class as key
* [enum class as map key](http://www.cplusplus.com/forum/general/74363/)
* [Can't use enum class as unordered_map key](https://stackoverflow.com/questions/18837857/cant-use-enum-class-as-unordered-map-key)

```cpp
struct EnumClassHash
{
    template <typename T>
    std::size_t operator()(T t) const
    {
        return static_cast<std::size_t>(t);
    }
};

enum class MyEnum {};

std::unordered_map<MyEnum, int, EnumClassHash> myMap;
```
### pointer as key
* [Pointers as keys in map C++ STL](https://stackoverflow.com/questions/25122932/pointers-as-keys-in-map-c-stl)
* [How can I create my own comparator for a map?](https://stackoverflow.com/questions/5733254/how-can-i-create-my-own-comparator-for-a-map)
* [std::maps with user-defined types as key](https://stackoverflow.com/questions/1102392/stdmaps-with-user-defined-types-as-key)

### reference `std::reference_wrapper`
* https://en.cppreference.com/w/cpp/utility/functional/reference_wrapper

* [Why are references not reseatable in C++](https://stackoverflow.com/questions/728233/why-are-references-not-reseatable-in-c)
* [How can I change the variable to which a C++ reference refers?](https://stackoverflow.com/questions/7713266/how-can-i-change-the-variable-to-which-a-c-reference-refers)
* [Why can't I make a vector of references?](https://stackoverflow.com/questions/922360/why-cant-i-make-a-vector-of-references)
* [Using std::reference_wrapper as the key in a std::map](https://stackoverflow.com/questions/9139748/using-stdreference-wrapper-as-the-key-in-a-stdmap)
* [Using an object reference as a key in std::unordered_map](https://stackoverflow.com/questions/10703852/using-an-object-reference-as-a-key-in-stdunordered-map)
* [unordered_map with reference as value](https://stackoverflow.com/questions/24719044/unordered-map-with-reference-as-value)

### change key
* [How to Modify a Key in a C++ Map or Set](https://www.fluentcpp.com/2020/05/01/how-to-change-a-key-in-a-map-or-set-in-cpp/)
* [What is the fastest way to change a key of an element inside std::map](https://stackoverflow.com/questions/5743545/what-is-the-fastest-way-to-change-a-key-of-an-element-inside-stdmap)
* https://en.cppreference.com/w/cpp/container/map/extract

## `std::multimap`
* https://en.cppreference.com/w/cpp/container/multimap
* https://en.cppreference.com/w/cpp/container/multimap/equal_range
* [Which One Is Better: Map of Vectors, or Multimap?](https://www.fluentcpp.com/2018/04/10/maps-vectors-multimap/)
* [Finding all values for a key in multimap using equals_range – Example](https://thispointer.com/finding-all-values-for-a-key-in-multimap-using-equals_range-example/)
* [which element will be returned from std::multimap::find?](https://stackoverflow.com/questions/21111951/which-element-will-be-returned-from-stdmultimapfind)

## `std::queue`
* [is std::queue thread safe with producer and multiple consumers](https://stackoverflow.com/questions/21302142/is-stdqueue-thread-safe-with-producer-and-multiple-consumers)

-----

# iterator
* [std::iterator is deprecated: Why, What It Was, and What to Use Instead](https://www.fluentcpp.com/2018/05/08/std-iterator-deprecated/)
* [How the STL inserter iterator really works](https://www.fluentcpp.com/2017/10/06/stl-inserter-iterators-work/)
* [Lower and Upper Bound Insert Iterators](https://www.fluentcpp.com/2019/12/27/lower-and-upper-bound-insert-iterators/)
* [A smart iterator for inserting into a sorted container in C++](https://www.fluentcpp.com/2017/03/17/smart-iterators-for-inserting-into-sorted-container/)
* [A smart iterator for aggregating new elements with existing ones in a map or a set](https://www.fluentcpp.com/2017/03/21/smart-iterator-aggregating-new-elements-existing-ones-map-set/)

# `std::iota`
* http://en.cppreference.com/w/cpp/algorithm/iota
* https://stackoverflow.com/questions/39923968/in-c-how-to-initialize-a-vector-with-values-1-2-n-without-a-loop?noredirect=1&lq=1

# `std::next_permutation`
* http://www.cplusplus.com/reference/algorithm/next_permutation/

# `std::numeric_limits`
```cpp
// numeric_limits example
#include <iostream>     // std::cout
#include <limits>       // std::numeric_limits

int main () {
  std::cout << std::boolalpha;
  std::cout << "Minimum value for int: " << std::numeric_limits<int>::min() << '\n';
  std::cout << "Maximum value for int: " << std::numeric_limits<int>::max() << '\n';
  std::cout << "int is signed: " << std::numeric_limits<int>::is_signed << '\n';
  std::cout << "Non-sign bits in int: " << std::numeric_limits<int>::digits << '\n';
  std::cout << "int has infinity: " << std::numeric_limits<int>::has_infinity << '\n';
  return 0;
}
```
* http://www.cplusplus.com/reference/limits/numeric_limits/
* [C++如何取得int型的最大最小值](http://www.cnblogs.com/alex4814/archive/2011/09/12/2174173.html)
* https://stackoverflow.com/questions/1732011/c-max-integer
* https://stackoverflow.com/questions/1855459/maximum-value-of-int

# `std::clamp`
```cpp
template<class T>
const T& clamp(const T& x, const T& upper, const T& lower) {
    return min(upper, max(x, lower));
}
```

* http://en.cppreference.com/w/cpp/algorithm/clamp
* https://stackoverflow.com/questions/21656574/does-anyone-happen-to-know-why-there-is-no-clamp-function-in-math-h

# `std::remove_const`
* [std::remove_cv, std::remove_const, std::remove_volatile](http://en.cppreference.com/w/cpp/types/remove_cv)
* https://stackoverflow.com/questions/15887144/stdremove-const-with-const-references

# Math

## `std::ceil`
* http://www.cplusplus.com/reference/cmath/ceil/
* [Does casting `std::floor()` and `std::ceil()` to integer type always give the correct result?](https://stackoverflow.com/questions/34996987/does-casting-stdfloor-and-stdceil-to-integer-type-always-give-the-co)

## Finite Num
* https://en.cppreference.com/w/cpp/numeric/math/isnan
* https://en.cppreference.com/w/cpp/numeric/math/isinf
* [Is it possible to read infinity or NaN values using input streams?](https://stackoverflow.com/questions/11420263/is-it-possible-to-read-infinity-or-nan-values-using-input-streams)
* https://en.cppreference.com/w/cpp/string/basic_string/stof

* [How to deal with NaN's when reading in a csv file in C++](https://stackoverflow.com/questions/3441486/how-to-deal-with-nans-when-reading-in-a-csv-file-in-c)
* [ifstream: Skip reading lines containing NaN](https://stackoverflow.com/questions/32707655/ifstream-skip-reading-lines-containing-nan)

## round
* https://en.cppreference.com/w/cpp/numeric/math/nearbyint
* https://en.cppreference.com/w/c/numeric/fenv/feround
* [How to round half to even](https://codeyarns.com/tech/2018-08-17-how-to-round-half-to-even.html)

```cpp
#include <cfenv>
#include <cmath>
std::fesetround(FE_TONEAREST); // This is the default rounding mode for std::nearbyint
std::nearbyint(3.5f); // Result is 4
std::nearbyint(4.5f); // Result is 4
```

* [How to perform round to even with floating point numbers](https://stackoverflow.com/questions/8981913/how-to-perform-round-to-even-with-floating-point-numbers)
* [Rounding to Nearest Even Number in C++](https://stackoverflow.com/questions/31464146/rounding-to-nearest-even-number-in-c)

# `std::wstring`
* [How to convert wstring into string?](https://stackoverflow.com/questions/4804298/how-to-convert-wstring-into-string)
* [How to initialize and print a std::wstring?](https://stackoverflow.com/questions/8788057/how-to-initialize-and-print-a-stdwstring)
* https://en.cppreference.com/w/cpp/locale/setlocale
* http://en.cppreference.com/w/cpp/locale/locale

# `std::max_element`
* http://en.cppreference.com/w/cpp/algorithm/max_element

# `std::copy`
* http://en.cppreference.com/w/cpp/algorithm/copy
* https://stackoverflow.com/questions/7285952/efficiency-of-stdcopy-vs-memcpy
* https://stackoverflow.com/questions/4707012/is-it-better-to-use-stdmemcpy-or-stdcopy-in-terms-to-performance

# `std::memcmp`
* https://en.cppreference.com/w/cpp/string/byte/memcmp
* [How to check whether all bytes in a memory block are zero](https://stackoverflow.com/questions/6938219/how-to-check-whether-all-bytes-in-a-memory-block-are-zero)

```
static int memvcmp(void *memory, unsigned char val, unsigned int size)
{
    unsigned char *mm = (unsigned char*)memory;
    return (*mm == val) && memcmp(mm, mm + 1, size - 1) == 0;
}
```

# `std::for_each`
* http://zh.cppreference.com/w/cpp/algorithm/for_each
* [Advantages of std::for_each over for loop](https://stackoverflow.com/questions/2047414/advantages-of-stdfor-each-over-for-loop)

# `std::begin` / `std::end`
* [Can std::begin work with array parameters and if so, how?](https://stackoverflow.com/questions/20059602/can-stdbegin-work-with-array-parameters-and-if-so-how)

# `std::transfer`
* http://en.cppreference.com/w/cpp/algorithm/transform

# `std::swap`
* [C++ trying to swap values in a vector](https://stackoverflow.com/questions/6224830/c-trying-to-swap-values-in-a-vector)
```
// assuming your vector is called v
iter_swap(v.begin() + position, v.begin() + nextPosition);
// position, nextPosition are the indices of the elements you want to swap
```

# `std::fill`
* https://en.cppreference.com/w/cpp/algorithm/fill
* [Memset an int (16 bit) array to short's max value](https://stackoverflow.com/questions/15947969/memset-an-int-16-bit-array-to-shorts-max-value)

# `std::min`
* http://en.cppreference.com/w/cpp/algorithm/min
* http://en.cppreference.com/w/cpp/algorithm/min_element

# `std::copy`
* [Is it better to use std::memcpy() or std::copy() in terms to performance?](https://stackoverflow.com/questions/4707012/is-it-better-to-use-stdmemcpy-or-stdcopy-in-terms-to-performance?answertab=votes)
* http://www.enseignement.polytechnique.fr/informatique/INF478/docs/Cpp/en/cpp/algorithm/copy.html

# `std::function`
* http://zh.cppreference.com/w/cpp/utility/functional/function

* [Template std::function as class member function C++](https://stackoverflow.com/questions/27680198/template-stdfunction-as-class-member-function-c)

## Solutions to `std::function` not equality comparable issue

* [Why is std::function not equality comparable?](https://stackoverflow.com/questions/3629835/why-is-stdfunction-not-equality-comparable/13105074#13105074)
* [std::function as callback, is unregistration possible?](https://stackoverflow.com/questions/15916175/stdfunction-as-callback-is-unregistration-possible/15935058)
* [Storing boost::function objects in a container](https://stackoverflow.com/questions/13094720/storing-boostfunction-objects-in-a-container)
* [How do I remove a C++ std: :function from a vector of std: :function within that same function?](https://www.quora.com/How-do-I-remove-a-C-std-function-from-a-vector-of-std-function-within-that-same-function)

* [remove an item from a vector of std::function](https://stackoverflow.com/questions/39633596/remove-an-item-from-a-vector-of-stdfunction)
* [How to implement remove handler in C++ event](https://stackoverflow.com/questions/8823327/how-to-implement-remove-handler-in-c-event)

* [C++ trying to get function address from a std::function](https://stackoverflow.com/questions/18039723/c-trying-to-get-function-address-from-a-stdfunction)

* [Using std::function and std::bind to store callback and handle object deletion.](https://stackoverflow.com/questions/34397819/using-stdfunction-and-stdbind-to-store-callback-and-handle-object-deletion/34400239#34400239)

-----

# Multi-thread

## `std::thread`
* [std::thread member function. Should class fields be accessed by this pointer?](https://stackoverflow.com/questions/38144297/stdthread-member-function-should-class-fields-be-accessed-by-this-pointer)
### error: no type named ‘type’ in ‘class std::result_of<std::_Mem_fn
* [c++11 Thread class how to use a class member function](https://stackoverflow.com/questions/21059115/c11-thread-class-how-to-use-a-class-member-function)
* [/usr/include/c++/4.8/functional:1697:61: error: no type named ‘type’ in ‘class std::result_of<std::_Mem_fn<void](http://www.cnblogs.com/rebot/p/6802560.html)
* [c++: error: no type named ‘type’ in ‘class std::result_of<void (*(std::unordered_map](https://stackoverflow.com/questions/28950835/c-error-no-type-named-type-in-class-stdresult-ofvoid-stdunordered)

## `std::condition_variable`
* http://en.cppreference.com/w/cpp/thread/condition_variable

## `std::mutex`
* [How can I use something like std::vector<std::mutex>?](https://stackoverflow.com/questions/16465633/how-can-i-use-something-like-stdvectorstdmutex)

## `std::call_once`
* http://en.cppreference.com/w/cpp/thread/call_once
* [How to make sure a function is only called once](https://stackoverflow.com/questions/4173384/how-to-make-sure-a-function-is-only-called-once)
* [std::call_once vs std::mutex for thread-safe initialization](https://stackoverflow.com/questions/26985370/stdcall-once-vs-stdmutex-for-thread-safe-initialization)
* [std::once_flag and std::call_once implementation](https://codereview.stackexchange.com/questions/117468/stdonce-flag-and-stdcall-once-implementation/117826)
* [Threadsafe lazy initialization: static vs std::call_once vs double checked locking](https://stackoverflow.com/questions/26013650/threadsafe-lazy-initialization-static-vs-stdcall-once-vs-double-checked-locki)
* [Initialize once_flag?](https://stackoverflow.com/questions/19992661/initialize-once-flag)


## thread safe
* [C++11 STL containers and thread safety](https://stackoverflow.com/questions/12931787/c11-stl-containers-and-thread-safety)
* [std::shared_ptr thread safety](https://stackoverflow.com/questions/14482830/stdshared-ptr-thread-safety)

-----

# (Smart) Pointer

## `std::shared_ptr`

* [Why would I std::move an std::shared_ptr?](https://stackoverflow.com/questions/41871115/why-would-i-stdmove-an-stdshared-ptr)

## `std::weak_ptr`
* [Using weak_ptr to implement the Observer pattern](https://stackoverflow.com/questions/39516416/using-weak-ptr-to-implement-the-observer-pattern)

* [GCC 4.8.4 weak_ptr::lock() 的實作](https://medium.com/fcamels-notes/gcc-4-8-4-weak-ptr-lock-%E7%9A%84%E5%AF%A6%E4%BD%9C-a37fd284dc8)
* [shared pointer 和 weak pointer](https://medium.com/fcamels-notes/shared-pointer-%E5%92%8C-weak-pointer-3dec122f348)

* [About thread-safety of weak_ptr](https://stackoverflow.com/questions/20705304/about-thread-safety-of-weak-ptr/30085310#30085310)
* [Boost weak_ptr's in a multi-threaded program to implement a resource pool](https://stackoverflow.com/questions/2160334/boost-weak-ptrs-in-a-multi-threaded-program-to-implement-a-resource-pool/2160422#2160422)

## `std::unique_ptr`
* http://en.cppreference.com/w/cpp/memory/unique_ptr
* [C++ unique_ptr and map](https://stackoverflow.com/questions/3906295/c-unique-ptr-and-map)
* [Why can I not push_back a unique_ptr into a vector?](https://stackoverflow.com/questions/3283778/why-can-i-not-push-back-a-unique-ptr-into-a-vector)
### `release` `reset`
* [Does unique_ptr::release() call the destructor?](https://stackoverflow.com/questions/25609457/does-unique-ptrrelease-call-the-destructor)
### `std::make_unique`
* http://en.cppreference.com/w/cpp/memory/unique_ptr/make_unique

## `std::ref`
* http://en.cppreference.com/w/cpp/utility/functional/ref
* http://en.cppreference.com/w/cpp/utility/functional/reference_wrapper

## `std::uintptr_t`
* http://www.cplusplus.com/reference/cstdint/
* [What is uintptr_t data type](https://stackoverflow.com/questions/1845482/what-is-uintptr-t-data-type)

-----

# `std::chrono`
* [Difference between std::system_clock and std::steady_clock?](https://stackoverflow.com/questions/13263277/difference-between-stdsystem-clock-and-stdsteady-clock)
* [Difference between steady_clock vs system_clock?](https://stackoverflow.com/questions/31552193/difference-between-steady-clock-vs-system-clock)
* [Difference between CLOCK_REALTIME and CLOCK_MONOTONIC?](https://stackoverflow.com/questions/3523442/difference-between-clock-realtime-and-clock-monotonic)
* [Measure time in Linux - time vs clock vs getrusage vs clock_gettime vs gettimeofday vs timespec_get?](https://stackoverflow.com/questions/12392278/measure-time-in-linux-time-vs-clock-vs-getrusage-vs-clock-gettime-vs-gettimeof)
* [Time Calculation on parallel programs](https://stackoverflow.com/questions/37084950/time-calculation-on-parallel-programs)
* [Is there any std::chrono thread safety guaranty even with multicore context?](https://stackoverflow.com/questions/10894504/is-there-any-stdchrono-thread-safety-guaranty-even-with-multicore-context)
* [is clock_gettime() call atomic?](https://stackoverflow.com/questions/21427284/is-clock-gettime-call-atomic)


* [C++ How do I convert a std::chrono::time_point to long and back](https://stackoverflow.com/questions/31255486/c-how-do-i-convert-a-stdchronotime-point-to-long-and-back)
* [Get chrono seconds in float](https://stackoverflow.com/questions/35486494/get-chrono-seconds-in-float)
* [How to get duration, as int milli's and float seconds from <chrono>?](https://stackoverflow.com/questions/14391327/how-to-get-duration-as-int-millis-and-float-seconds-from-chrono)

## print current time/date
* [Print system time in C++ (3 different ways)](https://www.geeksforgeeks.org/print-system-time-c-3-different-ways/)
* [How to get current time and date in C++?](https://stackoverflow.com/questions/997946/how-to-get-current-time-and-date-in-c)

```
#include <iostream>
#include <chrono>
#include <ctime>    

int main()
{
    auto start = std::chrono::system_clock::now();
    // Some computation here
    auto end = std::chrono::system_clock::now();

    std::chrono::duration<double> elapsed_seconds = end-start;
    std::time_t end_time = std::chrono::system_clock::to_time_t(end);

    std::cout << "finished computation at " << std::ctime(&end_time)
              << "elapsed time: " << elapsed_seconds.count() << "s\n";
}
```

* [fprintf and ctime without passing \n from ctime](https://stackoverflow.com/questions/9101590/fprintf-and-ctime-without-passing-n-from-ctime)

```
#include <iostream>
#include <chrono>
#include <iomanip>
using namespace std;
using namespace chrono;

// Prints UTC timestamp
void printTime() {
    time_point<system_clock> now = system_clock::now();
    time_t now_time = system_clock::to_time_t(now);

    auto gmt_time = gmtime(&now_time);
    auto timestamp = std::put_time(gmt_time, "%Y-%m-%d %H:%M:%S");
    cout << timestamp << endl;
}
```

* https://en.cppreference.com/w/cpp/chrono/c/strftime
* https://en.cppreference.com/w/cpp/io/manip/put_time
* http://www.cplusplus.com/reference/ctime/gmtime/
* https://en.cppreference.com/w/cpp/chrono/c/gmtime

# Algorithm

* [The searching <algorithm>s the STL holds secret](https://www.fluentcpp.com/2017/02/02/searching-algorithms-stl-holds-secret/)

## `std::any_of`
* https://en.cppreference.com/w/cpp/algorithm/all_any_none_of
* [Search for value in multi map](https://stackoverflow.com/questions/37758235/search-for-value-in-multi-map)

## `std::partial_sort`
* http://en.cppreference.com/w/cpp/algorithm/partial_sort
* [Use std::sort to find top N items in a std::vector](https://stackoverflow.com/questions/4391372/use-stdsort-to-find-top-n-items-in-a-stdvector)

## Filter: `std::remove` / `std::remove_if` / `std::remove_copy_if` / `std::copy_if`
* http://en.cppreference.com/w/cpp/algorithm/remove
* http://www.cplusplus.com/reference/algorithm/remove_if/
* [How to make std::vector from other vector with specific filter?](https://stackoverflow.com/questions/11028266/how-to-make-stdvector-from-other-vector-with-specific-filter)
* [Efficient way to filter out elements from std::vector](https://stackoverflow.com/questions/46236447/efficient-way-to-filter-out-elements-from-stdvector)

```cpp
// Way #1
std::remove_copy_if(
  all_items.begin(), 
  all_items.end(), 
  std::back_inserter(filter_items),
  [&bad_ids](const mystruct& item) { return std::find(bad_ids.begin(), bad_ids.end(), item.id) != bad_ids.end(); });

// Way #2
all_items.erase(
  std::remove_if(
    all_items.begin(), 
    all_items.end(), 
    [&bad_ids](const mystruct& item) { return std::find(bad_ids.begin(), bad_ids.end(), item.id) != bad_ids.end(); }), 
  all_items.end());
```

* [Filter out elements from std::vector](https://codereview.stackexchange.com/questions/175713/filter-out-elements-from-stdvector)
* [Filter std::vector of std::string's](https://stackoverflow.com/questions/13492025/filter-stdvector-of-stdstrings)
* [C++ remove_if on a vector of objects](https://stackoverflow.com/questions/7958216/c-remove-if-on-a-vector-of-objects)

# type traits
* https://en.cppreference.com/w/cpp/header/type_traits
## `std::is_pointer`
* [std::is_pointer check with universal references](https://stackoverflow.com/questions/46850769/stdis-pointer-check-with-universal-references)
## `std::is_same`
* https://en.cppreference.com/w/cpp/types/is_same
* https://stackoverflow.com/questions/874298/c-templates-that-accept-only-certain-types
## namespace
* [Check if a type is from a particular namespace](https://stackoverflow.com/questions/34974844/check-if-a-type-is-from-a-particular-namespace)

## `is_trivial`
* https://en.cppreference.com/w/cpp/types/is_trivial

## `value_type`
* [What is the use of value_type in STL containers?](https://stackoverflow.com/questions/44571362/what-is-the-use-of-value-type-in-stl-containers)
* [Declare template function to accept any container but only one contained type
](https://stackoverflow.com/questions/46485084/declare-template-function-to-accept-any-container-but-only-one-contained-type/46485265)

# `std::conditional`
* https://en.cppreference.com/w/cpp/types/conditional
* [How std::conditional works](https://stackoverflow.com/questions/44550976/how-stdconditional-works)

# `std::variant` (c++17)
* [Modern C++ Features – std::variant and std::visit](https://arne-mertz.de/2018/05/modern-c-features-stdvariant-and-stdvisit/)
* https://en.cppreference.com/w/cpp/utility/variant


# RTTI
## `typeinfo`
* https://en.cppreference.com/w/cpp/types/type_info/name
* [Strange output of std::typeid::name()](https://stackoverflow.com/questions/16396304/strange-output-of-stdtypeidname)

```
c++filt -t
```

---

# Other libs
* https://github.com/abseil/abseil-cpp

## TR
### `expected`
* https://github.com/TartanLlama/expected
* [Status of std::expected proposal?](https://www.reddit.com/r/cpp/comments/5oe74y/status_of_stdexpected_proposal/)