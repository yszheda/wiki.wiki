
# Lambda #

* A closure is the runtime object created by a lambda.
* A closure class is a class from which a closure is instantiated. Each lambda causes compilers to generate a unique closure class. The statements inside a lambda become executable instructions in the member functions of its closure class.

## Item 31: Avoid default capture modes. ##
* Captures apply only to non-static local variables (including parameters) visible in the scope where the lambda is created. 