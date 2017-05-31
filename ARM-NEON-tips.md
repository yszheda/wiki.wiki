# Chap.2 Compiling NEON Instructions

## 2.1.10 Optimizing for vectorization

* • Short, simple loops work best (even if it means multiple loops in your code).
* • Avoid using a break statement to exit a loop.
* • Try to make the number of iterations a power of two.
* • Try to make sure the number of iterations is known to the compiler.
* • Functions called inside a loop should be inlined.
* • Using arrays with indexing vectorizes better than using pointers.
* • Indirect addressing (multiple indexing or dereferencing) does not vectorize.
* • Use the restrict keyword to tell the compiler that pointers do not reference overlapping areas of memory.

### Indicate knowledge of number of loop iterations
### Avoid loop-carried dependencies
### Use the restrict keyword
### Avoid conditions inside loops
### Use suitable data types
* NEON does not support double-precision floating-point.
* NEON technology supports 64-bit integers only for certain operations, so avoid using long long variables where possible.
* NEON technology includes a group of instructions that can perform **structured load and store** operations. These instructions can only be used for vectorized access to data structures where **all members are of the same size**.
#### Floating-point vectorization
Some floating-point operations are not vectorized by default because vectorizing can change the order of the operations. If the algorithm does not require this level of precision, use:

* `armcc`: `--fpmode=fast`
* `gcc`: `-ffast-math`

The NEON unit always operates in Flush-to-Zero mode, making it non-compliant with IEEE 754.

* `--fpmode=std`
* `--fpmode=ieee_full`


## 2.8 Writing code to imply SIMD
### Writing loops to imply SIMD

```c
for (...) { outbuffer[i].r = ...; }
for (...) { outbuffer[i].g = ...; }
for (...) { outbuffer[i].b = ...; }


// Prefered way
for (...) {
    outbuffer[i].r = ...;
    outbuffer[i].g = ...;
    outbuffer[i].b = ...;
}
```

### Tell the compiler where to unroll inner loops
```c
#pragma unroll (n)
```

### Write structures to imply SIMD
* The NEON load instructions can load unaligned structures.
* NEON structure load instructions require that all items in the structure are the same length. 

# Chap.3 NEON Instruction Set Architecture
## 3.2 Instruction syntax
* ` VHADD` can be used to calculate the mean of two inputs.

# Chap.4 NEON Intrinsics
