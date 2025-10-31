# Frontend Parser
* [LL and LR Parsing Demystified](https://blog.reverberate.org/2013/07/ll-and-lr-parsing-demystified.html)

# Optimization

## (N)RVO
* [Move or Named Return Value Optimization (NRVO)?](https://stackoverflow.com/questions/6233879/move-or-named-return-value-optimization-nrvo)
* https://en.cppreference.com/w/cpp/language/copy_elision
* [Return value optimizations](https://www.fluentcpp.com/2016/11/28/return-value-optimizations/)
* https://docs.microsoft.com/en-us/cpp/build/reference/o1-o2-minimize-size-maximize-speed?view=vs-2017

* [Understanding when not to std::move in C++](https://developers.redhat.com/blog/2019/04/12/understanding-when-not-to-stdmove-in-c/)

## LTCG (Link-time Code Generation)

---

* [Under The Hood: Link-time Code Generation](https://msdn.microsoft.com/en-us/library/bb985904.aspx)
### The Normal Build Process
backend compiler: boundary conditions and lack of knowledge 

*  An example of a boundary condition is when one function calls another function in a different source file.
Because the compiler has limited knowledge of what the other function looks like, it has to rely on calling conventions to ensure it's called correctly. 
While the use of calling conventions ensures a certain level of safety, they also potentially add to the amount of code generated. To ensure that the calling conventions are adhered to, the code generator may need to add additional instructions that might not be absolutely necessary.

*  Another example of when lack of knowledge hinders the optimizer occurs with function inlining.

### Link-time Code Generation

> When the linker is invoked with IL-based OBJ files, it calls COM methods in the back end (C2.DLL) to generate the final, processor-specific code. When the linker invokes the back end, it gives the back end all of the IL from all the OBJs (as well as any pregenerated code like you might find in a .LIB file.) Because the code generator now has almost perfect knowledge of the code, it can be much more aggressive when it optimizes. 
>
> It's worth noting that the neither the linker nor the compiler back end got significantly smarter here. The major work in implementing LTCG was the juggling required to allow the back end to be called from either the front end or from the linker. The linker also was smartened up so that it could work with a combination of IL-based OBJ files and normal OBJ and LIB files already containing actual code.


---

* https://docs.microsoft.com/en-us/cpp/build/reference/ltcg-link-time-code-generation?view=vs-2017
* [What are the pros + cons of Link-Time Code Generation? (VS 2005)](https://stackoverflow.com/questions/288691/what-are-the-pros-cons-of-link-time-code-generation-vs-2005)

## peephole superoptimizer

https://www.cse.iitm.ac.in/~krishna/courses/2022/odd-cs6013/BansalAikenASPLOS06.pdf

# JIT
* https://github.com/herumi/xbyak

---

* [Look ma, I wrote a new JIT compiler for PostgreSQL](https://www.pinaraf.info/2024/03/look-ma-i-wrote-a-new-jit-compiler-for-postgresql/)
* [JIT: so you want to be faster than an interpreter on modern CPUs…](https://www.pinaraf.info/2025/10/jit-so-you-want-to-be-faster-than-an-interpreter-on-modern-cpus/)

```
// Most interpreters will operate on an intermediate representation, using opcodes instead of directly executing from an AST or similar.
step = steps[0]
while 1:
  switch step.opcode:
    case A:
      // code for opcode A
    case B:
      // code for opcode B
    case C:
      // code for opcode C
    ...
  step++
```

```
// “computed gotos” technique
step = steps[0]
goto step->label;
OPCODE_A:
  // code for opcode A
  step++; goto step->label;
OPCODE_B:
  // code for opcode B
  step++; goto step->label;
OPCODE_C:
  // code for opcode C
  step++; goto step->label;
...
```

---