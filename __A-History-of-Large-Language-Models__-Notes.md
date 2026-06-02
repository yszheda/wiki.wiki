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
