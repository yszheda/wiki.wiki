* https://evanw.github.io/float-toy/
* [在线IEEE浮点二进制计算器工具](https://tooltt.com/ieee/)

* [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)
* [Precision & Performance: Floating Point and IEEE 754 Compliance for NVIDIA GPUs](http://developer.download.nvidia.com/assets/cuda/files/NVIDIA-CUDA-Floating-Point.pdf)
* [The Table Maker's Dilemma: our search for worst cases.](http://perso.ens-lyon.fr/jean-michel.muller/Intro-to-TMD.htm)
* https://en.wikipedia.org/wiki/Rounding

* https://stackoverflow.com/questions/14001910/what-is-this-denormal-data-about-c
* [CUDA Pro Tip: Flush Denormals with Confidence](https://devblogs.nvidia.com/parallelforall/cuda-pro-tip-flush-denormals-confidence/)

# FP16 BF16

* https://en.wikipedia.org/wiki/Bfloat16_floating-point_format
* [What is the difference between FP16 and BF16? Here a good explanation for you](https://medium.com/@furkangozukara/what-is-the-difference-between-fp16-and-bf16-here-a-good-explanation-for-you-d75ac7ec30fa)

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

# shift
* https://linux.die.net/man/3/ldexpf
* [Left shift Float type](https://stackoverflow.com/questions/9315539/left-shift-float-type)
* [How to perform a bitwise operation on floating point numbers](https://stackoverflow.com/questions/1723575/how-to-perform-a-bitwise-operation-on-floating-point-numbers)

# comparision
* [Comparing Floating Point Numbers, 2012 Edition](https://randomascii.wordpress.com/2012/02/25/comparing-floating-point-numbers-2012-edition/)
* [Why can't the floating point types compare by using memcmp() function?](https://stackoverflow.com/questions/25808445/why-cant-the-floating-point-types-compare-by-using-memcmp-function)
* [Is binary equality comparison of floats correct?](https://stackoverflow.com/questions/54020760/is-binary-equality-comparison-of-floats-correct)