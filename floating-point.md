* https://evanw.github.io/float-toy/
* [在线IEEE浮点二进制计算器工具](https://tooltt.com/ieee/)

* [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html)

* [Floating point from scratch: Hard Mode](https://essenceia.github.io/projects/floating_dragon/)

* [Precision & Performance: Floating Point and IEEE 754 Compliance for NVIDIA GPUs](http://developer.download.nvidia.com/assets/cuda/files/NVIDIA-CUDA-Floating-Point.pdf)
* [The Table Maker's Dilemma: our search for worst cases.](http://perso.ens-lyon.fr/jean-michel.muller/Intro-to-TMD.htm)
* https://en.wikipedia.org/wiki/Rounding

* https://stackoverflow.com/questions/14001910/what-is-this-denormal-data-about-c
* [CUDA Pro Tip: Flush Denormals with Confidence](https://devblogs.nvidia.com/parallelforall/cuda-pro-tip-flush-denormals-confidence/)

* [Bitwise conversion of doubles using only floating-point multiplication and addition](https://dougallj.wordpress.com/2020/05/10/bitwise-conversion-of-doubles-using-only-floating-point-multiplication-and-addition/)

# FP16 BF16

* https://en.wikipedia.org/wiki/Bfloat16_floating-point_format
* [What is the difference between FP16 and BF16? Here a good explanation for you](https://medium.com/@furkangozukara/what-is-the-difference-between-fp16-and-bf16-here-a-good-explanation-for-you-d75ac7ec30fa)

# FP4

* [4-bit floating point FP4](https://www.johndcook.com/blog/2026/04/17/fp4/)
* [Gaussian distributed weights for LLMs](https://www.johndcook.com/blog/2026/04/18/qlora/)

# GPU
* [Hopper架构FP22累加器探究](https://zhuanlan.zhihu.com/p/1920571577222824057)
* [从Ampere新特性TF32聊GPU浮点运算](https://zhuanlan.zhihu.com/p/339515688)

# shift
* https://linux.die.net/man/3/ldexpf
* [Left shift Float type](https://stackoverflow.com/questions/9315539/left-shift-float-type)
* [How to perform a bitwise operation on floating point numbers](https://stackoverflow.com/questions/1723575/how-to-perform-a-bitwise-operation-on-floating-point-numbers)

# comparison

* [Comparing Floating Point Numbers, 2012 Edition](https://randomascii.wordpress.com/2012/02/25/comparing-floating-point-numbers-2012-edition/)
* [Why can't the floating point types compare by using memcmp() function?](https://stackoverflow.com/questions/25808445/why-cant-the-floating-point-types-compare-by-using-memcmp-function)
* [Is binary equality comparison of floats correct?](https://stackoverflow.com/questions/54020760/is-binary-equality-comparison-of-floats-correct)

# numerical stability / precision
* [SGEMM-cube：昇腾910A用FP16 Cube单元模拟 FP32 GEMM 实现 22 位尾数精度恢复，77%理论峰值！](https://mp.weixin.qq.com/s?__biz=MjM5NDczOTA4NQ==&mid=2447890912&idx=1&sn=9bd135756aa33bd195fa42099bd6e840&poc_token=HD-JpWijE1ANBb30R9oPq4-UZIvd8wUzYcwhOpfp)

---

* [Defeating Nondeterminism in LLM Inference](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/)

## When are atomic adds needed?

Although concurrent atomic adds do make a kernel nondeterministic, atomic adds are not necessary for the vast majority of kernels. In fact, in the typical forward pass of an LLM, there is usually not a single atomic add present.

## Batch invariance and “determinism”

Matmul implementations are not “batch-invariant”.

## How do we make kernels batch-invariant?
### Batch-invariant RMSNorm

reduction order for each element must be fixed regardless of the batch-size of the kernel.

### Batch-invariant matrix multiplication

[Split-K Matmul](https://github.com/NVIDIA/cutlass/blob/main/media/docs/cpp/efficient_gemm.md#parallelized-reductions) (most needed when both M and N are small) breaks batch invariance.

### Batch-invariant attention

1. we now reduce over the feature dimension and sequence dimension.
1. attention must deal with a variety of inference optimizations that affect how sequences get processed (chunked prefill, prefix caching, etc.).

* To achieve determinism in LLM inference our numerics must be invariant to both how many requests are processed at once and how each request gets sliced up in the inference engine.
* In order to achieve “batch invariance”, it’s necessary that the reduction order for a given token does not depend on how many other tokens from its sequence are being simultaneously processed.
* To achieve batch invariance, we must adopt a “fixed split-size” strategy. In other words, instead of fixing the # of splits, we fix the size of each split and then end up with a varying number of splits.

---

## Kahan summation algorithm
* https://en.wikipedia.org/wiki/Kahan_summation_algorithm
* https://rosettacode.org/wiki/Kahan_summation
* [Binary floating point summation accurate to full precision (Python recipe)](https://code.activestate.com/recipes/393090-binary-floating-point-summation-accurate-to-full-p/)
* [Kahan 求和](https://oi-wiki.org/misc/kahan-summation/)