# Chap.1 Introduction
### 1.1.2 APIs in C++
1. Headers
2. Libraries
3. Documentation

> Tip: An API is a logical interface to a software component that hides the internal details required to implement it.

## 1.2 WHAT’S DIFFERENT ABOUT API DESIGN?
* An API is an interface designed for developers
* Multiple applications can share the same API.
* You must strive for backward compatibility whenever you change an API.
* Due to the backward compatibility requirement, it is critical to have a change control process in place.
* APIs tend to live for a long time.
* The need for good documentation is paramount when writing an API, particularly if you do not provide the source code for your implementation.
* The need for automated testing is similarly very high.

> Tip: An API describes software used by other engineers to build their applications. As such, it must be well-designed, documented, regression tested, and stable between releases.

## 1.3 WHY SHOULD YOU USE APIs?
### 1.3.1 More Robust Code
// TODO

# Chap.2 Qualities
## 2.1 MODEL THE PROBLEM DOMAIN
### 2.1.1 Provide a Good Abstraction
### 2.1.2 Model the Key Objects
## 2.2 HIDE IMPLEMENTATION DETAILS
### 2.2.1 Physical Hiding: Declaration versus Definition
> Tip: A declaration introduces the name and type of a symbol to the compiler. A definition provides the full details for that symbol, be it a function body or a region of memory.
> Tip: Physical hiding means storing internal details in a separate file (.cpp) from the public interface (.h).
### 2.2.2 Logical Hiding: Encapsulation
> Tip: Encapsulation is the process of separating the public interface of an API from its underlying implementation.
> Tip: Logical hiding means using the C ++ language features of protected and private to restrict access to internal details.
### 2.2.3 Hide Member Variables
### 2.2.4 Hide Implementation Methods
> Tip: Never return non-const pointers or references to private data members. This breaks encapsulation.
> Tip: Prefer declaring private functionality as static functions within the .cpp file rather than exposing them in public headers as private methods. (Using the Pimpl idiom is even better though.)
### 2.2.5 Hide Implementation Classes
## 2.3 MINIMALLY COMPLETE
### 2.3.1 Don’t Overpromise
> Tip: When in doubt, leave it out! Minimize the number of public classes and functions in your API.
### 2.3.2 Add Virtual Functions Judiciously
potential pitfalls:
* You can implement seemingly innocuous changes to your base classes that have a detrimental
impact on your clients. “fragile base class problem”
* Your clients may use your API in ways that you never intended or imagined. This can result in the call graph for your API executing code that you do not control and that may produce unexpected behavior.
* Clients may extend your API in incorrect or error-prone ways.
* Overridden functions may break the internal integrity of your class.

**Herb Sutter: Non-Virtual Interface idiom (NVI)**

> Tip: Avoid declaring functions as overridable (virtual) until you have a valid and compelling need to do so.
### 2.3.3 Convenience APIs
> Tip: Add convenience APIs as separate modules or libraries that sit on top of your minimal core API.
## 2.4 EASY TO USE
### 2.4.1 Discoverable
A discoverable API is one where users are able to work out how to use the API on their own, without any accompanying explanation or documentation.
### 2.4.2 Difficult to Misuse
> Tip: Prefer enums to booleans to improve code readability.
> Tip: Avoid functions with multiple parameters of the same type.
### 2.4.3 Consistent
> Tip: Use consistent function naming and parameter ordering.
* static polymorphism
### 2.4.4 Orthogonal
> Tip: An orthogonal API means that functions do not have side effects.
1. Reduce redundancy. Ensure that the same information is not represented in more than one way. There should be a single authoritative source for each piece of knowledge.
2. Increase independence. Ensure that there is no overlapping of meaning in the concepts that are exposed. Any overlapping concepts should be decomposed into their basal components.
### 2.4.5 Robust Resource Allocation
> Tip: Return a dynamically allocated object using a smart pointer if the client is responsible for deallocating it.
* RAII (Resource Acquisition Is Initialization)
> Tip: Think of resource allocation and deallocation as object construction and destruction.
### 2.4.6 Platform Independent
> Tip: Never put platform-specific `#if` or `#ifdef` statements into your public APIs. It exposes implementation details and makes your API appear different on different platforms.
## 2.5 LOOSELY COUPLED
* **Coupling**. A measure of the strength of interconnection between software components, that is, the degree to which each component depends on other components in the system.
* **Cohesion**. A measure of how coherent or strongly related the various functions of a single software component are.
> Tip: Good APIs exhibit loose coupling and high cohesion.
### 2.5.1 Coupling by Name Only
> Tip: Use a forward declaration for a class unless you actually need to `#include` its full definition.
### 2.5.2 Reducing Class Coupling
> Scott Meyers recommends that whenever you have a choice, you should prefer declaring a function as a non-member non-friend function rather than as a member function.
> Tip: Prefer using non-member non-friend functions instead of member functions to reduce coupling.
### 2.5.3 Intentional Redundancy
> Tip: Data redundancy can sometimes be justified to reduce coupling between classes.
### 2.5.4 Manager Classes
### 2.5.5 Callbacks, Observers, and Notifications
## 2.6 STABLE, DOCUMENTED, AND TESTED

# Chap. 3 Patterns
### 3.2.3 Singleton versus Dependency Injection
Dependency injection is a technique where an object is passed into a class (injected) instead of having the class create and store the object itself.
### 3.2.4 Singleton versus Monostate
> Tip: Consider using Monostate instead of Singleton if you don’t need lazy initialization of global data or if you want the singular nature of the class to be transparent.

## 3.4 API WRAPPING PATTERNS
### 3.4.1 The Proxy Pattern
* a single class in the proxy API maps to a single class in the original API
* This pattern is often implemented by making the proxy class store a copy of, or more likely a pointer to, the original class.
* An alternative solution is to augment this approach by using an abstract interface that is shared by both the proxy and original APIs. This is done to try and better keep the two APIs synchronized, although it requires you to be able to modify the original API.

```cpp

```


> Tip: A Proxy provides an interface that forwards function calls to another interface of the same form.

> A Proxy pattern is useful to modify the behavior of the `Original` class while still preserving its interface. This is particularly useful if the `Original` class is in a third-party library and hence not easily modifiable directly.
1. Implement lazy instantiation of the `Original` object.
2. Implement access control to the `Original` object.
3. Support debug or “dry run” modes.
4. Make the `Original` class be thread safe.
5. Support resource sharing. **Flyweight pattern**, where multiple objects share the same underlying data to minimize memory footprint.
  * https://en.wikipedia.org/wiki/Flyweight_pattern
  * [Flyweight Design Pattern](https://www.geeksforgeeks.org/flyweight-design-pattern/)
  * [Design Patterns - Flyweight Pattern](https://www.tutorialspoint.com/design_pattern/flyweight_pattern)
6. Protect against future changes in the `Original` class.

### 3.4.2 The Adapter Pattern