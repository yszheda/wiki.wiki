# Part 1 - The Language Features
## 1. Fixes and Deprecation
### Fixes
#### New `auto` rules for direct-list-initialisation

For the direct initialisation, C++17 introduces new rules:
* For a braced-init-list with only a single element, auto deduction will deduce from that entry;
* For a braced-init-list with more than one element, auto deduction will be ill-formed.

```cpp
auto x1 = { 1, 2 }; // decltype(x1) is std::initializer_list<int>
auto x2 = { 1, 2.0 }; // error: cannot deduce element type
auto x3{ 1, 2 }; // error: not a single element
auto x4 = { 3 }; // decltype(x4) is std::initializer_list<int>
auto x5{ 3 }; // decltype(x5) is int
```

#### `static_assert` With no Message
#### Different `begin` and `end` Types in Range-Based For Loop

## 2. Language Clarification
### Stricter Expression Evaluation Order

> Now, with C++17, function chaining will work as expected when they contain inner expressions,
> i.e., they are evaluated from left to right:
> In an expression:
> 
> `a(expA).b(expB).c(expC)`
> 
> expA is evaluated before calling b.

the following expressions are evaluated in the order a, then b:
1. a.b
2. a->b
3. a->*b
4. a(b1, b2, b3) // b1, b2, b3 - in any order
5. b @= a // '@' means any operator
6. a[b]
7. a << b
8. a >> b

* [ES.43: Avoid expressions with undefined order of evaluation](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Res-order)
* [ES.44: Don’t depend on order of evaluation of function arguments](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es44-dont-depend-on-order-of-evaluation-of-function-arguments)

