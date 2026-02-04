* https://github.com/jacobkimmel/pytorch_modelsize
* https://github.com/Oldpan/Pytorch-Memory-Utils

# [PyTorch 2: Faster Machine Learning Through Dynamic Python Bytecode Transformation and Graph Compilation](https://docs.pytorch.org/assets/pytorch2-2.pdf)

## 3. TorchDynamo Design and Implementation

<img width="803" height="639" alt="WXWorkCapture_17701090977293" src="https://github.com/user-attachments/assets/c09be754-f36e-48ce-ba9a-d8d119c89919" />

## 5. Dynamic Shapes
### 5.1 Symbolic Shape Guards

>  unlike a fully symbolic system which might capture both branches of a conditional, we always pick one branch and _specialize_ our trace under the assumption that this trace will only be reused when the assumptions hold. To do this, we maintain a _size hint_ for every symbolic size saying what its concrete value was on the first input that triggered the just-in-time compilation.

### 5.2 Optimizing Dynamic Shapes Reasoning

### 5.3 Hint-Free (Unbacked) Symbolic Integers

# Aten

* [PyTorch ATen Tensor库：架构、运算与调度机制深度解析](https://mp.weixin.qq.com/s/JpjZtzTCTBF2r65KZTLjkQ)