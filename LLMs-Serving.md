
# transformer performance optimization

* [Mastering LLM Techniques: Inference Optimization](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/)

* [A guide to LLM inference and performance](https://www.baseten.co/blog/llm-transformer-inference-guide/)

* [LLM inference speed of light](https://zeux.io/2024/03/15/llm-inference-sol/)

## KV cache
* [大模型推理加速：看图学KV Cache](https://zhuanlan.zhihu.com/p/662498827)

* [LLM Inference Series: 3. KV caching explained](https://medium.com/@plienhar/llm-inference-series-3-kv-caching-unveiled-048152e461c8)
* [LLM Inference Series: 4. KV caching, a deeper look](https://medium.com/@plienhar/llm-inference-series-4-kv-caching-a-deeper-look-4ba9a77746c8)

### [Understanding and Coding the KV Cache in LLMs from Scratch](https://magazine.sebastianraschka.com/p/coding-the-kv-cache-in-llms)
#### Optimizing the KV Cache Implementation
##### Common Pitfalls When Scaling the Cache
* Memory fragmentation and repeated allocations
* Linear growth in memory usage

##### Tip 1: Pre-allocate Memory
##### Tip 2: Truncate Cache via Sliding Window


### Speculative KV Cache

* [Speculative KV coding: losslessly compressing KV cache by up to ~4× using a predictor model](https://fergusfinn.com/blog/kv-entropy-coder/)

## Continuous Batching

Pros:
* Handle early-finished and late-arrived requests more efficiently
* Higher GPU utilization

* [Orca: A Distributed Serving System for Transformer-Based Generative Models. OSDI’22](https://www.usenix.org/system/files/osdi22-yu.pdf)
* [How continuous batching enables 23x throughput in LLM inference while reducing p50 latency](https://www.anyscale.com/blog/continuous-batching-llm-inference)

## FasterTransformer

* https://github.com/NVIDIA/FasterTransformer
* [NVIDIA BERT推理解决方案Faster Transformer开源啦](https://mp.weixin.qq.com/s/77mh--Z2dUbz6sTncNZIYA)
* [英伟达Fastertransformer源码解读](https://zhuanlan.zhihu.com/p/79528308)

* https://github.com/bytedance/effective_transformer

## Flash Attention

* https://github.com/Dao-AILab/flash-attention

* [Flash Attention论文解读](https://fancyerii.github.io/2023/10/23/flashattention/)

* [FlashAttention算法之美：极简推导版](https://zhuanlan.zhihu.com/p/4264163756)
* [The Log-Sum-Exp Trick](https://gregorygundersen.com/blog/2020/02/09/log-sum-exp/)

### FA2 (FlashAttention-2)

#### [TODO!] [A Case Study in CUDA Kernel Fusion: Implementing FlashAttention-2 on NVIDIA Hopper Architecture using the CUTLASS Library](https://research.colfax-intl.com/wp-content/uploads/2023/12/colfax-flashattention.pdf)

##### 2. Standard Attention and Flash (Memory-aware) Attention

<img width="943" height="475" alt="WXWorkCapture_17697617027619" src="https://github.com/user-attachments/assets/9d11f69a-efcb-454a-9034-bc0cf607778e" />

<img width="916" height="458" alt="WXWorkCapture_17697617742194" src="https://github.com/user-attachments/assets/69e94713-add8-4539-a7f4-aa59d3bdd58e" />

##### 4. Layout Transformations

#### [Delivering 1 PFLOP/s of Performance with FP8 FlashAttention-2](https://research.colfax-intl.com/adding-fp8-to-flashattention/)

### FA4 (FlashAttention-4)

* [We reverse-engineered Flash Attention 4](https://modal.com/blog/reverse-engineer-flash-attention-4)

## Flash Decoding
* [大模型推理加速之Flash Decoding：更小子任务提升并行度](https://zhuanlan.zhihu.com/p/664264445)
* [大模型推理加速之FlashDecoding++：野生Flash抵达战场](https://zhuanlan.zhihu.com/p/665361668)

## PagedAttention (vLLM)

* [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)

* [zzk again：PageAttention代码走读](https://zhuanlan.zhihu.com/p/668736097)
* [SiriusNEO：LLM 高速推理框架 vLLM 源代码分析 / vLLM Source Code Analysis](https://zhuanlan.zhihu.com/p/641999400)
* [vLLM皇冠上的明珠：深入浅出理解PagedAttention CUDA实现](https://zhuanlan.zhihu.com/p/673284781)

## RadixAttention (SGLang)



## NanoFlow
* https://arxiv.org/abs/2408.12757
* [NanoFlow：当 LLM推理框架优化进入深水区](https://zhuanlan.zhihu.com/p/19187838229)


# Speculative Decoding
## Model-based speculative decoding
### SpecInfer: Tree-based Speculative Inference & Verification
## Model-free speculative decoding
### SuffixDecoding: Two-Tier Suffix Tree Speculation