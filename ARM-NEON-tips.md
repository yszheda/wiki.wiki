# 2.1.10 Optimizing for vectorization

* • Short, simple loops work best (even if it means multiple loops in your code).
* • Avoid using a break statement to exit a loop.
* • Try to make the number of iterations a power of two.
* • Try to make sure the number of iterations is known to the compiler.
* • Functions called inside a loop should be inlined.
* • Using arrays with indexing vectorizes better than using pointers.
* • Indirect addressing (multiple indexing or dereferencing) does not vectorize.
* • Use the restrict keyword to tell the compiler that pointers do not reference overlapping areas of memory.

