# PTX

* [从PTX到SASS：编译器视角](https://zhuanlan.zhihu.com/p/707409842)

# SASS

---

* [CUDA微架构与指令集（3）-SASS指令集分类](https://zhuanlan.zhihu.com/p/163865260)

## predicate

> branch在出现divergence的时候，内部也有一个mask，表明当前这个thread是否active，但是用户不能直接修改这个mask。PTX中可以通过warp vote或是load特殊寄存器`%lanemask_*`之类的方法获得当前warp内的mask情况。

## Opcode 和 Opcode Modifier
### Float指令

> 没有直接的除法指令。浮点除法开销很大，`x/y`的近似算法是用`x * rcp(y)`来算的。精确算法一般是需要`rcp(y)`得到初值后，进行多步迭代。所以浮点数除法是比较慢的操作。

### Integer指令

> 逻辑操作指令：现在多数逻辑操作都用3输入逻辑指令`LOP3`来实现，它支持三输入的任意按位逻辑操作。

* https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#logic-and-shift-instructions-lop3

> 整数乘法的实现。通用的32bit乘法或乘加，除了Maxwell和Pascal中用的是`XMAD`，Kepler和Volta、Turing、Ampere都是用`IMAD`。但是很多地址计算中有这种模式：`d=a*Stride+c`，在Stride是2的幂次时，可以用移位和加法来实现。这正是`LEA`指令的工作模式。Turing的`IMAD`和`LEA`分属不同的dispatch port，两者可以独立发射。因此这是一个可能增加ILP的小优化。

> Turing的`IMAD`是个挺神奇的指令。大量的情况下会用来做`MOV`操作，比如`IMAD.MOV.U32 R1, RZ, RZ, R0; `的作用就相当于`MOV R1, R0;`。那好处在哪呢？这个应该与Turing把Float32与普通ALU的dispatch port分开有关，`IMAD`用的也是float32的pipe，所以可以与MOV的发射错开，这个到聊指令发射逻辑的时候再细讲。`IMAD`还有带shift的模式，如`IMAD.SHL.U32 R0, R0, 0x10, RZ ;`，还有`IMAD.WIDE`可以用64bit数做第三操作数，等等。

### 格式转换指令

### 数据移动指令

> warp shuffle指令`SHFL`。warp内如果需要进行数据交换，第一要想到的就是这个指令。它支持多种交换模式，对其他warp没有依赖，因而在一些场景下有很大的用处。其中一个典型应用是做warp内的reduction，比如scan（或者叫prefix sum）之类。有兴趣的读者可以看看cuda sample里shfl_scan这个例子。

### Predicate操作指令

### 内存操作指令

### 跳转和分支指令

### Uniform DataPath指令

## Operand 和 Operand Modifier

* GPR
* Predicate Register
* Constant memory
* Immediate
* Uniform Register和Uniform Predicate
* 地址操作数

---

* [CUDA微架构与指令集（4）-指令发射与warp调度](https://zhuanlan.zhihu.com/p/166180054)

## Control codes

* https://github.com/NervanaSystems/maxas/wiki/Control-Codes

### Register Reuse Cache

### Wait Dependency Barrier

### Read Dependency Barrier

### Write Dependency Barrier

### Yield Hint Flag

如果Yield，就表示下一个cycle会优先发射其他warp的指令。

### Stall Count

---

* [CUDA微架构与指令集（5）-Independent Thread Scheduling](https://zhuanlan.zhihu.com/p/186192189)


---


---

* [NVidia GPU指令集架构-浮点运算](https://zhuanlan.zhihu.com/p/695667044)

> NVidia指令集中没有提供满足IEEE标准的除法指令，而是通过低精度的特殊函数单元提供的MUFU.RCP倒数能力结合泰勒展开利用FADD、FMUL、FFMA指令进行高阶修正得到，这些高阶修正算法可以通过分析SASS指令得到，如normal数的除法的5阶Taylor修正大概如下

```
MUFU.RCP R8, R5 ;                                   /* 0x0000000500087308 */                                                                                      /* 0x000e220000001000 */
FADD.FTZ R10, -R5, -RZ ;                            /* 0x800000ff050a7221 */
FFMA R3, R8, R10, 1 ;                               /* 0x3f80000008037423 */
FFMA R12, R8, R3, R8 ;                              /* 0x00000003080c7223 */
FFMA R3, R7, R12, RZ ;                              /* 0x0000000c07037223 */
FFMA R8, R10, R3, R7 ;                              /* 0x000000030a087223 */
FFMA R11, R12, R8, R3 ;                             /* 0x000000080c0b7223 */
FFMA R7, R10, R11, R7 ;                             /* 0x0000000b0a077223 */
FFMA R3, R12, R7, R11 ;                             /* 0x000000070c037223 */
```

---


# Compute Cache
* [CUDA Pro Tip: Understand Fat Binaries and JIT Caching](https://devblogs.nvidia.com/cuda-pro-tip-understand-fat-binaries-jit-caching/)
* [NVIDIA Cache by NVIDIA](http://shouldicleanit.com/apps/nvidia-cache)

# Instructions
## FMAD

* [FMAD on CUDA](https://codeyarns.com/2012/05/12/fmad-on-cuda/)
* https://stackoverflow.com/questions/12011708/fmad-false-gives-good-performance

## PRMT

* https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#data-movement-and-conversion-instructions-prmt
* [When is the (default-variant) PTX instruction `prmt` useful?](https://stackoverflow.com/questions/60263413/when-is-the-default-variant-ptx-instruction-prmt-useful)

## LDMATRIX

* [cuda的ldmatrix指令的详细解释](https://zhuanlan.zhihu.com/p/697228676)
* [tensorcore中ldmatrix指令的优势是什么？](https://www.zhihu.com/question/600927104/answer/3029266372)