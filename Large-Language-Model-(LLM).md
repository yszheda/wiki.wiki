* [LLM Knowledge Base](https://promptmetheus.com/resources/llm-knowledge-base)
* ***[["A History of Large Language Models" Notes]]***

---

# Courses
* https://github.com/peremartra/Large-Language-Model-Notebooks-Course
* https://github.com/Lordog/dive-into-llms

* [[Standford][CS336][Spring 2026] Language Modeling from Scratch](https://cs336.stanford.edu/)
* [[Princeton][Fall 2025][COS 597A] Efficient Systems for Foundation Models](https://tridao.me/cos597a/)
* [[CMU] Deep Learning Systems: Algorithms and Implementation](https://dlsyscourse.org/)
* [[CMU][15-779] Advanced Topics in Machine Learning Systems (LLM Edition)](https://www.cs.cmu.edu/~zhihaoj2/15-779/)

# Models

https://kipp.ly/transformer-taxonomy/

https://kipp.ly/transformer-inference-arithmetic/

## Autoregressive Model

* [Autoregressive Model](https://gregorygundersen.com/blog/2022/01/06/autoregressive-model/)

## Transformer

* [(modern pytorch) The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/)
* [The Annotated Transformer](https://nlp.seas.harvard.edu/2018/04/03/attention.html)

* https://github.com/huggingface/transformers

* [Transformer: A Novel Neural Network Architecture for Language Understanding](https://ai.googleblog.com/2017/08/transformer-novel-neural-network.html)
* [The Illustrated Transformer](http://jalammar.github.io/illustrated-transformer/)
* [Transformer模型详解（图解最完整版）](https://zhuanlan.zhihu.com/p/338817680)
* [详解Transformer （Attention Is All You Need）](https://zhuanlan.zhihu.com/p/48508221)

* [The Annotated Transformer](http://nlp.seas.harvard.edu/2018/04/03/attention.html)
* [Introduction to Attention Mechanism](https://erdem.pl/2021/05/introduction-to-attention-mechanism)
* [The Transformer Attention Mechanism](https://machinelearningmastery.com/the-transformer-attention-mechanism/)

---

* [Transformers Explained Visually - Overview of Functionality](https://ketanhdoshi.github.io/Transformers-Overview/)
* [Transformers Explained Visually - How it works, step-by-step](https://ketanhdoshi.github.io/Transformers-Arch/)
* [Transformers Explained Visually - Multi-head Attention, deep dive](https://ketanhdoshi.github.io/Transformers-Attention/)

---

---

* [Understanding and Coding Self-Attention, Multi-Head Attention, Causal-Attention, and Cross-Attention in LLMs](https://magazine.sebastianraschka.com/p/understanding-and-coding-self-attention)

---


* [分析transformer模型的参数量、计算量、中间激活、KV cache](https://zhuanlan.zhihu.com/p/624740065)

* [为什么现在的LLM都是Decoder-only的架构？](https://kexue.fm/archives/9529)

### Position Encoding
* [Transformer中的position encoding](https://zhuanlan.zhihu.com/p/166244505)
* [如何理解Transformer论文中的positional encoding，和三角函数有什么关系？](https://www.zhihu.com/question/347678607)

### Multi-head Attention

* [BERT 可解释性-从"头"说起](https://zhuanlan.zhihu.com/p/148729018)

* [为什么Transformer 需要进行 Multi-head Attention？](https://www.zhihu.com/question/341222779)

* [Multi-Head-Attention的作用到底是什么](https://zhuanlan.zhihu.com/p/626820422)

###  (MHA / MQA / GQA / MLA)


| Method | KV-Cache Storage | K/V Sharing? | VRAM Savings | Head Diversity |
| -- | -- | -- | -- | -- |
| MHA | Store hh copies | Independent per Head | Low (Baseline) | High |
| MQA | Store 1 copy | Fully Shared K/V | High | Lower |
| GQA | Store gg copies | Shared by groups | Moderate | Fairly High |


* [理解Attention:从起源到MHA,MQA和GQA](https://zhuanlan.zhihu.com/p/686149289)

---

* [Learn and Code MHA, MQA, and GQA: A Guide to Efficient Attention Mechanisms in Transformers](https://medium.com/@r9644360/learn-and-code-mha-mqa-and-gqa-a-guide-to-efficient-attention-mechanisms-in-transformers-ff621fe76680)

#### Multi-Head Attention (MHA)
* Query & Key & Value: `[batch_size, num_heads, seq_len, head_dim]`

#### Multi-Query Attention (MQA)
* Query: `[batch_size, num_heads, seq_len, head_dim]`
* Key & Value: `[batch_size, 1, seq_len, head_dim]`

#### Grouped Query Attention (GQA)
* Query: `[batch_size, num_heads, seq_len, head_dim]`
* Key & Value: `[batch_size, 1, seq_len, group_num * head_dim]`

---


#### Multi-head Latent Attention (MLA)

<img width="1550" height="858" alt="image" src="https://github.com/user-attachments/assets/c254a245-7cc3-4d28-a45c-98917f30a0a7" />

* [MHA vs MQA vs GQA vs MLA](https://medium.com/@zaiinn440/mha-vs-mqa-vs-gqa-vs-mla-c6cf8285bbec)

* [缓存与效果的极限拉扯：从MHA、MQA、GQA到MLA](https://spaces.ac.cn/archives/10091)

* https://github.com/preacher-1/MLA_tutorial/blob/main/mla.ipynb

* [结合Deepseek代码探讨MLA的改进及收益](https://huggingface.co/blog/Junrulu/mla-codebased-analysis)
* [flashinfer: feat: support MLA decode #551](https://github.com/flashinfer-ai/flashinfer/pull/551)

---

##### [MLA: Redefining KV-Cache Through Low-Rank Projections and On-Demand Decompression](https://huggingface.co/blog/NormalUhr/mla-explanation)

###### 3. The MLA Core: Low-Rank Projections and On-Demand Reconstruction (Without RoPE)

$$
c_i \= x_i W_c (W_c \in \mathbb{R}^{d_c \times d_c}）
$$

$$
k_i^{(s)} = c_i W_{kc}^{(s)}
\implies
q_t^{(s)} k_i^{(s)\top}
= \big(x_t W_q^{(s)}\big)
\big(c_i W_{kc}^{(s)}\big)^\top
$$

$$
(x_t W_q^{(s)})(c_i W_{kc}^{(s)})^\top
= x_t \big(W_q^{(s)} W_{kc}^{(s)\top}\big) c_i^\top
= x_t W_{\text{merged}}^{(s)} c_i^\top
$$

If $c_i$ is $d_c$-dimensional, with $d_c \ll h \times d_k$, then the KV-Cache cost transitions from $h \times d_k$ down to $d_c$.

###### 5. The RoPE Challenge: Why Add a “Position Sticker”?

To preserve the rotation property $R_m R_n^\top = R_{m-n}$, MLA splits each Key (and similarly Query) into two parts:

$$
k_i^{(s)}
= \underbrace{(c_i W_{kc}^{(s)})}_{\text{compressed portion}}
\oplus
\underbrace{(x_i W_{kr} R_i)}_{\text{positional portion}},
$$

###### 6. The Comprehensive Benefits of MLA: Storage Innovation, Flexible Retrieval, and Spatial-Temporal Fidelity

Pros:
* Storage
* Computation: With on-demand decompression, Key/Value are reconstructed only when necessary—this can be further optimized by merging them into Query.
* Position: preserves temporal/spatial information without forcing the entire K space to be stored separately.

###### 7. From an Engineering Angle: Key Considerations

####### 7.1 Balancing VRAM and Speed

####### 7.2 Tuning RoPE Dimensions

When splitting K into a low-rank zone ($c_i$) vs. RoPE zone, if the RoPE dimension is too small, extremely long contexts may not get enough positional signal. Conversely, if it’s too large, MLA’s compression advantages diminish.

####### 7.3 Numerical Stability and Precision

---

### Sliding Window Attention (SWA)

### Deepseek Sparse Attention (DSA)

<img width="1456" height="1550" alt="image" src="https://github.com/user-attachments/assets/d0f87da2-9d96-49f0-8d13-b213e5bcffa6" />


## swin-transformer
* https://github.com/microsoft/Swin-Transformer

## llama
* [Llama 2详解](https://zhuanlan.zhihu.com/p/649756898)

## Deepseek

* [首次披露！DeepSeek V3 发布软硬一体协同训练论文，公开“降成本”秘诀](https://www.leiphone.com/category/academic/BLw59oIzaEoOTEBb.html)

* [DeepSpeed ZeRO3 的内部实现](https://zhuanlan.zhihu.com/p/693589686)

* [探索一个关于deepspeed zero3的认知误区](https://zhuanlan.zhihu.com/p/20115278338)

* [【解读】DeepSeek-R1：RL前真的不需要SFT了吗???](https://zhuanlan.zhihu.com/p/19623772462)
* [再深挖DeepSeek-R1: Reward is Enough](https://zhuanlan.zhihu.com/p/20053834500)

* [Examining DeepSeek-V3 Python source code](https://www.softwarelitigationconsulting.com/examining-deepseek-r1-python-code-with-google-gemini-2-0-flash-experimental/)

* [Deepseek v3 技术报告万字硬核解读](https://zhuanlan.zhihu.com/p/16323685381)
* [[Deepseek v3技术报告学习] 1.MLA](https://zhuanlan.zhihu.com/p/15761955155)
* [[Deepseek v3技术报告学习] 2.MoE结构及MoE的负载均衡](https://zhuanlan.zhihu.com/p/15797610465)
* [[Deepseek v3技术报告学习] 3. Multi-Token Prediction](https://zhuanlan.zhihu.com/p/15823898951)
* [[Deepseek v3技术报告学习] 4.GRPO](https://zhuanlan.zhihu.com/p/15922703850)
* [DeepSeek-V3 关键点解读-架构篇](https://zhuanlan.zhihu.com/p/15057106396)
* [DeepSeek-V3 高效训练关键技术分析](https://mp.weixin.qq.com/s?__biz=MzIzOTU0NTQ0MA==&mid=2247545593&idx=1&sn=e4d7c64e78101641689739d80d08f836)

* [Understanding Reasoning LLMs —— Methods and Strategies for Building and Refining Reasoning Models](https://magazine.sebastianraschka.com/p/understanding-reasoning-llms)

* [图解DeepSeek-R1大模型—推理型大语言模型（LLM）的训练秘密](https://mp.weixin.qq.com/s?__biz=MzkxMDQxMjM4MQ==&mid=2247491024&idx=1&sn=efd02a9fecc1a10d60a924a2e0864118&chksm=c0fa94f72a7edac51c6257b0d4af83803ff9c3c89b482c294453697dacbd19a918c88cab641c&mpshare=1&scene=1&srcid=0207bLaU1LEjOahqgI1rnSX6&sharer_shareinfo=848280be615c22150b968e3f52c66b5d)

* [HAI-LLM：高效且轻量的大模型训练工具](https://www.high-flyer.cn/en/blog/hai-llm/)

### Group Relative Policy Optimization (GRPO)
* [详解DeepSeek-R1核心强化学习算法：GRPO](https://zhuanlan.zhihu.com/p/21046265072)
* [DeepSeek背后的数学：深入解析GRPO](https://mp.weixin.qq.com/s/1dYT5BjgIXyjUmTm8SNtZw)

## Speech to text (STT) Models
* [We Tested 10 Speech-to-Text Models — Here's What to Know When Choosing STT for Voice Applications](https://www.willowtreeapps.com/craft/10-speech-to-text-models-tested)
### whisper
* https://github.com/openai/whisper

## Video
### X3D: Expanding Architectures for Efficient Video Recognition
* https://arxiv.org/abs/2004.04730

# Mixture of Experts (MOE)

Cons of MOE:
* More parameters without increasing compute.
* Higher model throughput and lower latency (for a given quality target).
* More efficient for distributed training.


* [[huggingface] 混合专家模型 (MoE) 详解](https://huggingface.co/blog/zh/moe)
* [混合专家模型 (MoE) 到底是什么？看完这篇，你也能讲明白！](https://mp.weixin.qq.com/s?__biz=MjM5Njc0MjIwMA==&mid=2649830322&idx=1&sn=e6aefca006f2b581750d4f7207dfda22)

* [从代码角度学习和彻底理解 DeepSeek MLA 算法](https://bruceyuan.com/post/hands-on-deepseek-mla.html)
* [LLM MOE的进化之路，从普通简化 MOE，到 sparse moe，再到 deepseek 使用的 share_expert sparse moe](https://bruceyuan.com/llms-zero-to-hero/the-way-of-moe-model-evolution.html)

* [大模型工程师面经 | MoE混合专家模型核心要点总结](https://geeknb.com/27809.html)
* [一本读懂大模型MoE混合专家模型原理](https://geeknb.com/27815.html)

## MOE Math
* [MoE环游记：1、从几何意义出发](https://kexue.fm/archives/10699)

## MOE Optimization
### Batched Linear Layer = Block-Sparse MatMul

<img width="100%" alt="WXWorkCapture_17683808152349" src="https://github.com/user-attachments/assets/b7905bb4-8e7f-4b40-a24a-c8b260d94709" />
<img width="990" height="545" alt="WXWorkCapture_17683808327343" src="https://github.com/user-attachments/assets/86e379b3-2dec-4ca1-ad3d-2a86c5de5733" />




# Frameworks

## llama.cpp
* https://github.com/ggerganov/llama.cpp

* [llama.cpp源码解析--CUDA流程版本](https://zhuanlan.zhihu.com/p/665027154)
* [笔记：Llama.cpp 代码浅析（一）：并行机制与KVCache](https://zhuanlan.zhihu.com/p/670515231)
* [笔记：Llama.cpp 代码浅析（二）](https://zhuanlan.zhihu.com/p/671761052)
* [笔记：Llama.cpp 代码浅析（三）：计算开销](https://zhuanlan.zhihu.com/p/672289691)

## llama2.c
* https://github.com/karpathy/llama2.c

# Parallelism
* https://huggingface.co/docs/transformers/main/perf_train_gpu_many
* [Paradigms of Parallelism](https://colossalai.org/docs/concepts/paradigms_of_parallelism/)

* [模型并行的变种](https://zhuanlan.zhihu.com/p/428117575)

# Finetuning

---

[The Continual Learning Problem](https://jessylin.com/2025/10/20/continual-learning/)

## Generalization vs. Integration

* Generalization: given a piece of data (user feedback, a piece of experience, etc.), what update should we do to learn the “important bits” from that data?
* Forgetting/Integration: given a piece of data, how do we integrate it with what we already know?

## The Design Space

* Targeted updates: touches only the minimal set of parameters needed to learn a particular data point
* High capacity: scales to large amounts of new information for lifelong learning
* Adaptive integration: learns how to partition and organize information based on the input—overwriting when needed, transferring skills between tasks when helpful, etc.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/327b0728-0173-4635-b8af-be97370581c9" />

### In-context learning (ICL)

[context rot](https://research.trychroma.com/context-rot)

### RAG

### Finetuning with replay

* continually replay old data to avoid forgetting
* Cons: replay isn’t a scalable solution to true lifelong learning

### Parameter-efficient finetuning (PEFT): LoRA, adapters, prefix tuning, Cartridges

### MoEs/modular experts


---

# Representation Engineering
* [Representation Engineering: A Top-Down Approach to AI Transparency](https://arxiv.org/abs/2310.01405)
* [Representation Engineering Mistral-7B an Acid Trip](https://vgel.me/posts/representation-engineering/)
