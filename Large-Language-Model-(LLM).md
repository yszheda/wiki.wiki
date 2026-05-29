* [LLM Knowledge Base](https://promptmetheus.com/resources/llm-knowledge-base)

---

# [A History of Large Language Models](https://gregorygundersen.com/blog/2025/10/01/large-language-models/)

## Distributed representations

### Markov assumption / N-gram model

$$
p(w_{1:T}) = \prod_{t=1}^{T} p(w_t \mid w_{1:t-1}) \approx \prod_{t=1}^{T} p(w_t \mid w_{t-N+1:t-1})
$$

<img alt="WXWorkCapture_1761812513863" src="https://github.com/user-attachments/assets/1bdb07b9-eeff-4243-affa-48e9d497609b" />

### A neural probabilistic language model [(Bengio et al., 2003)](https://gregorygundersen.com/blog/2025/10/01/large-language-models/#bengio2003neural)

Goal: learn a good model $f_{\Theta}$ of natural language s.t.

$$
p(w_t \mid w_{1:t-1}) \approx f_{\Theta}(w_{t-1}, \dots, w_{t-N})
$$

-->

Learn $\Theta := {C,\Omega}$

$$
f_{\Theta}(w_{t-1}, \dots, w_{t-N}) = g_{\Omega}(c_{I(w_{t-1})}, \dots, c_{I(w_{t-N})})
$$

## Autoregressive framework

Find

$$
\Theta^\star = \arg\max_{\Theta} \{ \sum_{t=1}^{T} \log g_{\Omega}\left( c_{I(w_{t-N})}, \dots, c_{I(w_{t-1})} \right) \}
$$

to maximizing the log likelihood

* [generative models](https://gregorygundersen.com/blog/2018/06/13/probabilistic-ml/)
* In statistics, an autoregressive model is any model where a variable is predicted using its own previous values.

## The breakthrough


## Shallow log-linear models

Bengio’s model did not support variable-length inputs $=>$ the input sequence could be only a fixed number of $N$ words, each represented as an $D$-dimensional embedding.

$$
x_t := \begin{bmatrix} c_{I(w_{t-1})} \\
\vdots \\
c_{I(w_{t-N+1})} \end{bmatrix}.
$$


$$
\begin{cases} 
g_{\Omega}(x_t) = y_t := b + Wx_t + U\tanh(z_t) \\
z_t := d + Hx_t 
\end{cases}
$$

where:
* Input $x_t=Q_tC$ is $D$-dimension embedding, $C$ is context vector of $N$ words, $Q_t \in \mathbb{R}^{N \times V}$
* Output $y_t \in \mathbb{R}^{V}$
* Hidden state vector $z_t \in \mathbb{R}^{H}$
* $W \in \mathbb{R}^{V \times ND}$
* $U \in \mathbb{R}^{V \times H}$

Computational complexity:

$$
\underbrace{Q_C}_{N \times D} + \underbrace{Wx_t}_{V \times ND} + \underbrace{U\tanh(z_t)}_{V \times H} + \underbrace{Hx_t}_{H \times ND} 
$$

The dominating term is $VH$.

$$
p(w_t \mid w_{t-N:t-1}) = \frac{\exp(y_t)}{\sum_{i=1}^{V} \exp(y_i)}.
$$

To reduce computational complexity:

1. hierarchical softmax
  * negative sampling
1. remove $U\tanh(z_t)$ $=>$ reducing the model to a simple linear operation: a dot product. $=>$ model is log-linear on the features.


word2vec models:
* continuous bag-of-words model
* continuous skip-gram model (skip-gram)

<img width="728" height="365" alt="WXWorkCapture_17618137895412" src="https://github.com/user-attachments/assets/105a5643-190b-4922-b6bd-22eda4f746ec" />

1. negative sampling

## Emergent linguistic regularities

## Long-range dependencies

* Problem: modeling long-range dependencies without an explicit context window
* Solution: sequence-to-sequence models / sequence transduction models / transduction models / transducers

* RNNs do not limit the size of the input context window

## Adaptive context

<img width="726" height="626" alt="WXWorkCapture_17618178525152" src="https://github.com/user-attachments/assets/f32fac22-17d5-495c-9a38-f781c846e294" />

## Types of attention

<img width="719" height="282" alt="WXWorkCapture_17618178739000" src="https://github.com/user-attachments/assets/52abc354-4b06-4b38-87ab-5c6485e63f6a" />

### dot-product attention, general attention, and additive attention

### terminology

in Bahdanau’s RNN encoder–decoder:
* the decoder’s hidden states $s_i$ are the queries
* the encoder’s hidden states $h_j$ are the keys
* the encoder’s hidden states are also the values, since the context vector $c_i$ is a weighted combination of these encoder hidden states.

* cross-attention: attention where the queries come from one set and the keys and values come from a different set
* self-attention: when the queries, keys, and values all come from the same set of variables

## The transformer

<img width="694" height="422" alt="WXWorkCapture_17618168067067" src="https://github.com/user-attachments/assets/3b869d0c-826a-4d8b-a5cd-fd2d50e2ef54" />


* [The annotated transformer](https://nlp.seas.harvard.edu/annotated-transformer/)

## Generative pre-training

## Alignment

reinforcement learning with human feedback (RLHF)

<img width="707" height="490" alt="WXWorkCapture_17618177952835" src="https://github.com/user-attachments/assets/7878c44f-443b-466a-bfe6-92c26aa2cefe" />

---

# Courses
* https://github.com/peremartra/Large-Language-Model-Notebooks-Course
* https://github.com/Lordog/dive-into-llms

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
