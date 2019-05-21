  * ***[[EC Notes]]***
  * ***[[ESTL Notes]]***
  * ***[[C GotW]]***


-----
* https://github.com/lefticus/cppbestpractices

-----

# ABI
* https://wiki.osdev.org/Calling_Global_Constructors
* https://gcc.gnu.org/onlinedocs/gccint/Initialization.html
* https://wiki.osdev.org/C++

* https://itanium-cxx-abi.github.io/cxx-abi/

# Exception

-----

* [C++ exception handling internals](https://monoinfinito.wordpress.com/series/exception-handling-in-c/)

> CFI (call frame information)

> LSDA (language specific data area)

> if we use the nothrow specifier (or the empty throw specifier) then the compiler can omit the `gcc_except_table` for this method.

> * `__cxa_throw` / `__cxa_allocate_exception` will create an exception and forward it to a lower-level unwind library by calling `_Unwind_RaiseException`
> * Unwind will use CFI to know which functions are on the stack (ie to know how to start the stack unwinding)
> * Each function has have an LSDA (language specific data area) part, added into something called “.gcc_except_table”
> * Unwind will try to locate a landing pad for the exception:
>   * Unwind will call the personality function with the action _UA_SEARCH_PHASE and a context pointing to the current stack frame.
>   * The personality function will check if the current stack frame can handle the exception being thrown by analyzing the LSDA.
>   * If the exception can be handled it will return _URC_HANDLER_FOUND.
>   * If the exception can not be handled it will return _URC_CONTINUE_UNWIND and Unwind will then try the next stack frame.
> * If no landing pad was found, the default exception handler will be called (normally std::terminate).
> * If a landing pad was found:
>  * Unwind will iterate the stack again, calling the personality function with the action _UA_CLEANUP_PHASE.
>  * The personality function will check if it can handle the current exception again:
>  * If this frame can’t handle the exception it will then run a cleanup function described by the LSDA and tell Unwind to continue with the next frame (this is actually a very important step: the cleanup function will run the destructor of all the objects allocated in this stack frame!)
>  * If this frame can handle the exception, don’t run any cleanup code: tell Unwind we want to resume execution on this landing pad.


* https://en.wikipedia.org/wiki/LEB128

-----

* https://github.com/nicolasbrailo/cpp_exception_handling_abi

* [CFI support for GNU assembler (GAS)](http://www.logix.cz/michal/devel/gas-cfi/)