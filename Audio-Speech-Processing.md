# ASR
## Research
### [Flavors of Moonshine: Tiny Specialized ASR Models for Edge Devices](https://arxiv.org/abs/2509.02523)

## Projects
### [moonshine-ai/moonshine: Fast and accurate automatic speech recognition (ASR) for edge devices](https://github.com/moonshine-ai/moonshine)


# TTS

## Research

### van den Oord et al., 2016. [WaveNet: A Generative Model for Raw Audio](https://arxiv.org/abs/1609.03499)
### Mehri et al., 2016. [SampleRNN: An Unconditional End-to-End Neural Audio Generation Model](https://arxiv.org/abs/1612.07837)
### van den Oord et al., 2017. [Parallel WaveNet: Fast High-Fidelity Speech Synthesis](https://arxiv.org/abs/1711.10433)
### Kumar et al., 2019. [MelGAN: Generative Adversarial Networks for Conditional Waveform Synthesis](https://arxiv.org/abs/1910.06711)
### Kong et al., 2020. [HiFi-GAN: Generative Adversarial Networks for Efficient and High Fidelity Speech Synthesis](https://arxiv.org/abs/2010.05646)
### Lakhotia et al., 2021. [On Generative Spoken Language Modeling from Raw Audio](https://arxiv.org/abs/2102.01192)
### Zeghidour et al., 2021. [SoundStream: An End-to-End Neural Audio Codec](https://arxiv.org/abs/2107.03312)
### Défossez et al., 2022. [High Fidelity Neural Audio Compression](https://arxiv.org/abs/2210.13438)
### Chen et al., 2021. [WavLM: Large-Scale Self-Supervised Pre-Training for Full Stack Speech Processing](https://arxiv.org/abs/2110.13900)
### Défossez et al., 2024. [Moshi: a speech-text foundation model for real-time dialogue](https://arxiv.org/abs/2410.00037)
### Dieleman, 2025. [Generative modelling in latent space](https://sander.ai/2025/04/15/latents.html)
### Peng et al., 2025. [VibeVoice Technical Report](https://arxiv.org/abs/2508.19205)
### Rouard et al., 2025. [Continuous Audio Language Models](https://arxiv.org/abs/2509.06926)

### [Qwen3-Omni: Natively Omni-Modal Foundation Models!](https://qwen.ai/blog?id=fdfbaf2907a36b7659a470c77fb135e381302028)

### [Neural audio codecs: how to get audio into LLMs](https://kyutai.org/codec-explainer)
#### Sample by sample

* ["μ-law algorithm"](https://en.wikipedia.org/wiki/%CE%9C-law_algorithm)

#### Autoencoders with vector quantization (VQ-VAE)

```
x = get_batch()
z = encoder(x)

z_quantized = to_nearest_cluster(z)     # 👈
x_reconstructed = decoder(z_quantized)  # 👈

loss = reconstruction_loss(x, x_reconstructed)
```

```
x = get_batch()
z = encoder(x)

residual = z - to_nearest_cluster(z)
# .detach() means "forget that this needs a gradient"
z_quantized = z - residual.detach()
x_reconstructed = decoder(z_quantized)

loss = reconstruction_loss(x, x_reconstructed)
```

#### Residual vector quantization

```
def rvq_quantize(z):
    residual = z
    codes = []

    for level in range(levels):
        quantized, cluster_i = to_nearest_cluster(level, residual)
        residual -= quantized
        codes.append(cluster_i)

    return codes
```

#### Now let’s tokenize audio

```
audio = get_batch()                         # [B, T]
z = encoder(audio)                          # [B, T/128, 32]

# Combine the batch and time dimensions
z = rearrange(                              # [B*T/128, 32]
    z, "b t_emb d -> (b t_emb) d"
)

codes = rvq_quantize(z)           # integers, [B*T/128, levels]
z_quantized = codes_to_embeddings(codes)    # [B*T/128, 32]
z_quantized = rearrange(                    # [B, T/128, 32]
    z_quantized, "(b t_emb) d -> b t_emb d"
)

audio_reconstructed = decoder(z_quantized)  # [B, T]
```


#### Semantic tokens

### [LFM2-Audio: An End-to-End Audio Foundation Model](https://www.liquid.ai/blog/lfm2-audio-an-end-to-end-audio-foundation-model)

### [MisoTTS](https://www.misolabs.ai/blog/miso-tts-8b)

## Projects

### [FunAudioLLM/CosyVoice: Multi-lingual large voice generation model, providing inference, training and deployment full-stack ability.](https://github.com/FunAudioLLM/CosyVoice)

* [CosyVoice 3: Towards In-the-wild Speech Generation via Scaling-up and Post-training](https://funaudiollm.github.io/cosyvoice3/)

### [stepfun-ai/Step-Audio2: Step-Audio 2 is an end-to-end multi-modal large language model designed for industry-strength audio understanding and speech conversation.](https://github.com/stepfun-ai/Step-Audio2)

### [XiaomiMiMo/MiMo-Audio: Audio Language Models are Few-Shot Learners](https://github.com/XiaomiMiMo/MiMo-Audio)

* https://xiaomimimo.github.io/MiMo-Audio-Demo/

### [liquid-audio: Liquid Audio - Speech-to-Speech audio models by Liquid AI](https://github.com/Liquid4All/liquid-audio)

* http://www.liquid.ai/

### [neutts-air: On-device TTS model by Neuphonic](https://github.com/neuphonic/neutts-air)

### [cjpais/Handy: A free, open source, and extensible speech-to-text application that works completely offline.](https://github.com/cjpais/Handy)
* https://handy.computer/

### [samuel-vitorino/sopro: A lightweight text-to-speech model with zero-shot voice cloning](https://github.com/samuel-vitorino/sopro)
* https://huggingface.co/samuel-vitorino/sopro

### [kyutai-labs/pocket-tts: A TTS that fits in your CPU (and pocket)](https://github.com/kyutai-labs/pocket-tts)

### [OpenVoiceStream: Native-engine streaming ASR + TTS for edge dialogue.](https://github.com/suharvest/openvoicestream)