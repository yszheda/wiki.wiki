##  Item 15: Provide access to raw resources in resource-managing classes. ##
## Item 16: Use the same form in corresponding uses of new and delete. ##
> When you employ a new expression (i.e., dynamic creation of an object via a use of
> new ), two things happen. First, memory is allocated (via a function named operator
> new —see Items 49(See 16.1) and 51(See 16.3)). Second, one or more constructors are
> called for that memory. When you employ a delete expression (i.e., use delete ), two
> other things happen: one or more destructors are called for the memory, then the
> memory is deallocated (via a function named operator delete—see Item 51(See
> 16.3)). The big question for delete is this: how many objects reside in the memory
> being deleted? The answer to that determines how many destructors must be called.

对数组应用typedef会造成使用何种delete的困惑。

## Item 17: Store newed objects in smart pointers in standalone statements. ##

Meyers很喜欢举的例子，smart pointer的创建需要保证原子性，但创建语句写在传实参时，compiler的out-of-order优化会破坏这种原子性，从而破坏smart pointer所要确保的RAII。

# Designs and Declarations #

## Item 18: Make interfaces easy to use correctly and hard to use incorrectly ##
* Ways to facilitate correct use include consistency in interfaces and behavioral compatibility with built- in types.
* Ways to prevent errors include creating new types, restricting operations on types, constraining object values, and eliminating client resource management responsibilities.

shared_ptr可以调用各自DLL的deleter，从而解决cross DLL问题。

## Item 19: Treat class design as type design ##

## Item 20: Prefer pass-by-reference-to-const to pass-by-value ##

> Passing parameters by reference also avoids the slicing problem. When a derived class
> object is passed (by value) as a base class object, the base class copy constructor is
> called, and the specialized features that make the obje ct behave like a derived class
> object are "sliced" off. 

> references are typically implemented as pointers, so passing something by reference usually means really
> passing a pointer. As a result, if you have an object of a built- in type (e.g., an int ), it's
> often more efficient to pass it by value than by reference. For built- in types, then, when
> you have a choice between pass-by- value and pass-by-reference-to- const , it's not
> unreasonable to choose pass-by- value. This same advice applies to iterators and
> function objects in the STL, because, by convention, they are designed to be passed by
> value. 

##  Item 21: Don't try to return a reference when you must return an object ##

* 不返回reference的原因：
* * a reference is just a name, a name for some existing object. （无法确保reference对应的object在函数调用前就已创建好->在函数内生成->两种方式，create on stack/heap）
* * 返回函数内stack对象的reference是典型memory leak
* * 返回函数内heap对象的reference无法确保被正确释放
* * 返回函数内static对象的reference会使需要不同结果副本的逻辑出错，还有线程安全问题

> Never return a pointer or reference to a local stack object, a refere nce to a
> heap-allocated object, or a pointer or reference to a local static object if there is
> a chance that more than one such object will be needed. (Item 4(See 9.4)
> provides an example of a design where returning a reference to a local static is
> reasonable, at least in single-threaded environments.)




