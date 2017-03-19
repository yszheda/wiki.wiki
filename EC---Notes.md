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

##  ##



