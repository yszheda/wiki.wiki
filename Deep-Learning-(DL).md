* http://www.thinkface.cn/

# Tool
* [network definition visualization](http://ethereon.github.io/netscope/)

# Backpropagation

---

[Yes you should understand backprop](https://karpathy.medium.com/yes-you-should-understand-backprop-e2f06eab496b)

## Vanishing gradients on sigmoids

if you’re using `sigmoid`s or `tanh` non-linearities in your network and you understand backpropagation you should always be nervous about making sure that the initialization doesn’t cause them to be fully saturated.

```
z = 1/(1 + np.exp(-np.dot(W, x))) # forward pass
dx = np.dot(W.T, z*(1-z)) # backward pass: local gradient for x
dW = np.outer(z*(1-z), x) # backward pass: local gradient for W
```

<img width="710" height="282" alt="WXWorkCapture_17625031285135" src="https://github.com/user-attachments/assets/44681105-9422-412a-982f-4e0d3d81266f" />

## Dying ReLUs

```
z = np.maximum(0, np.dot(W, x)) # forward pass
dW = np.outer(z > 0, x) # backward pass: local gradient for W
```

<img width="697" height="291" alt="WXWorkCapture_1762503237564" src="https://github.com/user-attachments/assets/02d2c02d-d9aa-4f0c-94f6-6eb2ebe109cd" />

## Exploding gradients in RNNs / LSTMs

<img width="720" height="263" alt="image" src="https://github.com/user-attachments/assets/5de26852-21ed-4fc7-bb0c-ed3ad6264eb8" />

---

# Performance Metrics (e.g. FLOPS)
* [FLOPS与GOPS：各平台及神经网络算力算量调研](https://www.twblogs.net/a/5c2e0023bd9eee35b21c47aa/zh-cn)
* [玩转 FLOPS – ARM 如何测量 GPU 计算性能](https://community.arm.com/cn/b/blog/posts/flops-arm-gpu)
* [how to calculate a net's FLOPs in CNN](https://stackoverflow.com/questions/43490555/how-to-calculate-a-nets-flops-in-cnn)
* https://github.com/Lyken17/pytorch-OpCounter
* https://github.com/1adrianb/pytorch-estimate-flops
* [How to understand / calculate FLOPs of the neural network model?](https://stats.stackexchange.com/questions/291843/how-to-understand-calculate-flops-of-the-neural-network-model)

# Accuracy Metrics
* [【YOLO学习】召回率（Recall），精确率（Precision），平均正确率（Average_precision(AP) ），交除并（Intersection-over-Union（IoU））](http://lib.csdn.net/article/deeplearning/57869)
* [Evaluation Metrics for Machine Learning - Accuracy, Precision, Recall, and F1 Defined](https://pathmind.com/wiki/accuracy-precision-recall-f1)
* [Intersection over Union (IoU) for object detection](https://www.pyimagesearch.com/2016/11/07/intersection-over-union-iou-for-object-detection/)

## smooth L1 loss
* [损失函数：L1 loss, L2 loss, smooth L1 loss](https://zhuanlan.zhihu.com/p/48426076)
* [请问faster rcnn和ssd 中为什么用smooth l1 loss，和l2有什么区别？](https://www.zhihu.com/question/58200555)

# NMS
* [NMS——非极大值抑制](http://blog.csdn.net/shuzfan/article/details/52711706)

# Operators (OP)

## Normalization
* [一文弄懂Batch Norm / Layer Norm / Instance Norm / Group Norm 归一化方法](https://blog.csdn.net/qq_36560894/article/details/115017087)

![](https://img-blog.csdnimg.cn/20210319221042880.png)

* [Instance Normalisation vs Batch normalisation](https://stackoverflow.com/questions/45463778/instance-normalisation-vs-batch-normalisation)

* [模型优化之Layer Normalization](https://zhuanlan.zhihu.com/p/54530247)
* [【基础算法】六问透彻理解BN(Batch Normalization）](https://zhuanlan.zhihu.com/p/93643523)

* [从几何视角来理解模型参数的初始化策略](https://kexue.fm/archives/7180)
* [BN究竟起了什么作用？一个闭门造车的分析](https://kexue.fm/archives/6992)
* [浅谈Transformer的初始化、参数化与标准化](https://kexue.fm/archives/8620)

### LayerNorm
* [为什么Pre Norm的效果不如Post Norm？](https://kexue.fm/archives/9009)

* [ops(1)：LayerNorm 算子的 CUDA 实现与优化](https://zhuanlan.zhihu.com/p/694974164)

* [CUDA优化之LayerNorm性能优化实践](https://zhuanlan.zhihu.com/p/443026261)

#### welford algorithm

* https://en.wikipedia.org/wiki/Algorithms_for_calculating_variance
* [Calculating Variance: Welford's Algorithm vs NumPy](https://natural-blogarithm.com/post/variance-welford-vs-numpy/)

### DeepNorm

* [[细读经典]DeepNet - 1000 layer Transformers](https://zhuanlan.zhihu.com/p/476571784)

### RMSNorm

* [Making RMSNorm really fast](https://veitner.bearblog.dev/making-rmsnorm-really-fast/)

## RNN
* https://en.wikipedia.org/wiki/Recurrent_neural_network
* https://stanford.edu/~shervine/teaching/cs-230/cheatsheet-recurrent-neural-networks
* [Understanding RNN and LSTM](https://towardsdatascience.com/understanding-rnn-and-lstm-f7cdf6dfc14e)

* [Illustrated Guide to LSTM’s and GRU’s: A step by step explanation](https://towardsdatascience.com/illustrated-guide-to-lstms-and-gru-s-a-step-by-step-explanation-44e9eb85bf21)

* [RNN 的梯度消失问题](https://zhuanlan.zhihu.com/p/44163528)

* [Optimizing Recurrent Neural Networks in cuDNN 5](https://developer.nvidia.com/blog/optimizing-recurrent-neural-networks-cudnn-5/)

## LSTM
* [谷歌大脑科学家亲解 LSTM：一个关于“遗忘”与“记忆”的故事](https://www.leiphone.com/news/201701/UIlrDBnwiqoQUbqB.html)
* [LSTM模型与前向反向传播算法](http://www.cnblogs.com/pinard/p/6519110.html)
* https://developer.nvidia.com/discover/lstm

## ROI Pooling / ROI Align
* [Understanding Region of Interest (RoI Pooling)](https://erdem.pl/2020/02/understanding-region-of-interest-ro-i-pooling)
* [Understanding Region of Interest - Part 2 (RoI Align)](https://erdem.pl/2020/02/understanding-region-of-interest-part-2-ro-i-align)
* [图解RoI Align & RoI Warp](https://zhuanlan.zhihu.com/p/269443392)
* [图解 RoIPooling、RoIAlign 和 RoIWarp](https://zhuanlan.zhihu.com/p/273587749)

* onnx实现
  * https://github.com/microsoft/onnxruntime/blob/master/onnxruntime/core/providers/cpu/object_detection/roialign.cc
* tensorflow实现
  * https://github.com/tensorpack/tensorpack/blob/6d5ba6a970710eaaa14b89d24aace179eb8ee1af/examples/FasterRCNN/model.py#L301
  * https://github.com/longcw/RoIAlign.pytorch/blob/master/roi_align/roi_align.py

* [Region of interest pooling explained](https://blog.deepsense.ai/region-of-interest-pooling-explained/)
* [Faster RCNN原理篇（二）——RoIPooling和RoIAlign的学习和理解](https://blog.csdn.net/weixin_42782150/article/details/110946903)
* [【摘记】ROI Pooling and ROI Align](https://www.pianshen.com/article/31151187981/)

## RROI Pooling
* https://github.com/mjq11302010044/RRPN/blob/master/caffe-fast-rcnn/src/caffe/layers/rotate_roi_pooling_layer.cpp
* https://github.com/mjq11302010044/RRPN/blob/master/caffe-fast-rcnn/src/caffe/layers/rotate_roi_pooling_layer.cu

## RROI Align
* https://github.com/mjq11302010044/RRPN/blob/master/caffe-fast-rcnn/src/caffe/layers/rotate_roi_align_layer.cu

* [Image segmentation with Mask R-CNN](https://medium.com/@jonathan_hui/image-segmentation-with-mask-r-cnn-ebe6d793272)

* https://github.com/facebookresearch/Detectron
* https://github.com/ShaoqingRen/faster_rcnn

## Resize
* https://github.com/onnx/onnx/blob/master/docs/Operators.md#Resize
* [是什么引起了各个框架 Resize 操作的结果不同？——来自 ONNX 的标准化尝试](https://zhuanlan.zhihu.com/p/107761106)
* https://github.com/onnx/onnx/pull/3026
* https://github.com/onnx/onnx/blob/master/onnx/backend/test/case/node/resize.py

## Softmax
* [人脸识别中Softmax-based Loss的演化史](https://zhuanlan.zhihu.com/p/76391405)

### Online Softmax
* https://github.com/NVIDIA/online-softmax

* [Online Softmax 真的不难理解](https://zhuanlan.zhihu.com/p/11656282335)

### Softmax Optimization
* [如何实现一个高效的Softmax CUDA kernel？——OneFlow 性能优化分享](https://zhuanlan.zhihu.com/p/341059988)
* [【CUDA编程】OneFlow Softmax 算子源码解读之WarpSoftmax](https://zhuanlan.zhihu.com/p/646994689)
* [【CUDA编程】OneFlow Softmax算子源码解读之BlockSoftmax](https://zhuanlan.zhihu.com/p/646998408)

* [CUDA 学习笔记 - 优化 Softmax](https://zhuanlan.zhihu.com/p/704789263)
* [CUDA--softmax算子实现及优化](https://zhuanlan.zhihu.com/p/11209931475)

* https://github.com/Tongkaio/CUDA_Kernel_Samples

* [softmax kernel优化(从naive版本到Online Softmax)](https://zhuanlan.zhihu.com/p/1924161955540767460)
* https://github.com/SzymonOzog/FastSoftmax

#### approximation by grouping
* [[1609.04309] Efficient softmax approximation for GPUs](https://arxiv.org/abs/1609.04309)
* [GPU上的高效Softmax近似](https://zhuanlan.zhihu.com/p/335029049)

## ScatterND
* http://www.xavierdupre.fr/app/mlprodict/helpsphinx/onnxops/onnx__ScatterND.html
* [[TOPI][CUDA] “scatter_nd”’ has a very poor performance on CUDA backend (>1000x slower than hand-written cuda code)](https://discuss.tvm.apache.org/t/topi-cuda-scatter-nd-has-a-very-poor-performance-on-cuda-backend-1000x-slower-than-hand-written-cuda-code/10426)
* [[技术干货] 【昇腾众智】RetinaFace_ResNet50模型的910训练+310推理](https://bbs.huaweicloud.com/forum/thread-154070-1-1.html)

## Einsum
* https://github.com/onnx/onnx/blob/main/docs/Operators.md#Einsum
* [矩阵操作万能函数 einsum 详细解析（通法教你如何看懂并写出einsum表达式）](https://blog.csdn.net/zhaohongfei_358/article/details/125273126)

* [Einsum is All you Need - Einstein Summation in Deep Learning](https://rockt.github.io/2018/04/30/einsum)
* [Understanding NumPy's einsum](https://stackoverflow.com/questions/26089893/understanding-numpys-einsum)

## Activation
* [LLM activate function激活函数的进化之路，从 ReLU，GELU 到 swishGLU](https://bruceyuan.com/llms-zero-to-hero/activate-function-from-relu-gelu-to-swishglu.html)

## OP Fusion
* [关于fusion（算子合并）的一些总结](https://zhuanlan.zhihu.com/p/561627225)
* [Deep Dive into Kernel Fusion: Accelerating Inference in Llama V2](https://ai.lefebvre-sarrut.eu/2023/07/20/deep-dive-into-kernel-fusion-accelerating-inference-in-llama-v2/)

---

# Networks

## Feedforward neural network
* [Feedforward neural network](https://en.wikipedia.org/wiki/Feedforward_neural_network)
* [What is a Feed Forward Neural Network?](https://deepai.org/machine-learning-glossary-and-terms/feed-forward-neural-network)
* [Deep Learning (Part 1) - Feedforward neural networks (FNN)](https://training.galaxyproject.org/training-material/topics/statistics/tutorials/FNN/tutorial.html)

## mtcnn
* [人脸检测——MTCNN](http://blog.csdn.net/u014696921/article/details/65446250)
* https://github.com/Seanlinx/mtcnn
* https://github.com/kpzhang93/MTCNN_face_detection_alignment
* [MTCNN人脸及特征点检测---代码应用详解（基于ncnn架构）](http://blog.csdn.net/fuwenyan/article/details/77573755)

### FDDB
* https://github.com/hualitlc/MTCNN-on-FDDB-Dataset
* https://github.com/itlab-vision/FDDB/tree/master/fddb_evaluate

## Object Detection

### Faster-RCNN
* [Object Detection and Classification using R-CNNs](https://www.telesens.co/2018/03/11/object-detection-and-classification-using-r-cnns/)
* [一文读懂Faster RCNN](https://zhuanlan.zhihu.com/p/31426458)

### Yolo
#### Yolo v3

* https://github.com/tanluren/yolov3-channel-and-layer-pruning
* [How to Implement a YOLO (v3) Object Detector from Scratch in PyTorch: Part 1](https://www.kdnuggets.com/2018/05/implement-yolo-v3-object-detector-pytorch-part-1.html)
* [How to implement a YOLO (v3) object detector from scratch in PyTorch: Part 2](https://blog.paperspace.com/how-to-implement-a-yolo-v3-object-detector-from-scratch-in-pytorch-part-2/)
* [How to implement a YOLO (v3) object detector from scratch in PyTorch: Part 3](https://blog.paperspace.com/how-to-implement-a-yolo-v3-object-detector-from-scratch-in-pytorch-part-3/)

* [YOLOV3剪枝源码阅读---模型部署加速](https://www.jianshu.com/p/d2d0d230eb74)
* [YOLOV3算法详解](https://www.cnblogs.com/ywheunji/p/10809695.html)
* [万字长文，用代码的思想讲解Yolo3算法实现原理，Visdrone数据集和自己制作数据集两种方式在Pytorch训练Yolo模型](https://cloud.tencent.com/developer/news/679140)

#### YOLOv12

* https://docs.ultralytics.com/models/yolo12/#key-features
* https://github.com/sunsmarterjie/yolov12

#### YOLOv13

* https://arxiv.org/abs/2506.17733

## Image Segmentation

### Mask-RCNN
* [令人拍案称奇的Mask RCNN](https://zhuanlan.zhihu.com/p/37998710)
* [A Brief History of CNNs in Image Segmentation: From R-CNN to Mask R-CNN](https://blog.athelas.com/a-brief-history-of-cnns-in-image-segmentation-from-r-cnn-to-mask-r-cnn-34ea83205de4)

* [ROI-pooling and ROI-align](https://medium.com/@steve101777/roi-pooling-and-roi-align-dd13bfece1df)
* [Region of interest pooling explained	](https://deepsense.ai/region-of-interest-pooling-explained/)
* [How does ROTAlign work in Mask-RCNN?](https://www.quora.com/How-does-ROTAlign-work-in-Mask-RCNN)
* [How to calculate feature map after applying ROI Align, as explained in Mask RCNN Paper?](https://stackoverflow.com/questions/49827532/how-to-calculate-feature-map-after-applying-roi-align-as-explained-in-mask-rcnn)
* https://github.com/matterport/Mask_RCNN/issues/128

* https://github.com/yangxue0827/R-DFPN_FPN_Tensorflow/blob/master/libs/rotation/rbbox_overlaps_kernel.cu

* [Position Detection and Direction Prediction for Arbitrary-Oriented Ships via Multitask Rotation Region Convolutional Neural Network](https://arxiv.org/abs/1806.04828)

### PointRend
* [Ross、何恺明等人提出PointRend：渲染思路做图像分割，显著提升Mask R-CNN性能](https://zhuanlan.zhihu.com/p/98507264)
* [PointRend: Image Segmentation as Rendering](https://www.reddit.com/r/MachineLearning/comments/ecrzsk/pointrend_image_segmentation_as_rendering/)


## DCN
* [论文阅读：DCNv1：Deformable Convolutional Networks](https://zhuanlan.zhihu.com/p/93336768)

## Darknet
* [darknet yolo v2 训练自己的数据](http://blog.csdn.net/q6324266/article/details/54375452)

## language
### DFCNN-CTC
* [【ASR】基于DFCNN-CTC模型的语音识别系统（二）](https://mp.weixin.qq.com/s/0zen3ItKmDLt5rTUbF37Mg)

---

## Point cloud segmentation
### dgcnn (Dynamic Graph CNN for Learning on Point Clouds)
* https://github.com/WangYueFt/dgcnn


# Environment Setup
* [GPU深度学习环境搭建之软件篇](https://zhuanlan.zhihu.com/p/26393710)


# Frameworks

## Mini-Caffe
* https://github.com/luoyetx/mini-caffe
* [【C++版】采用mini-caffe框架实现的人脸对齐源码下载，mini-caffe框架介绍](http://www.thinkface.cn/thread-4567-1-1.html)

## ncnn
* [Ubuntu16.04---腾讯NCNN框架入门到应用](http://blog.csdn.net/Best_Coder/article/details/76201275)

## Mobile
* [F-CNN：用FPGA框架训练卷积神经网络](http://www.ssdfans.com/?p=6171)

## SeetaFace
* https://github.com/seetaface/SeetaFaceEngine
* [【开源】SEETAFACE开源人脸识别引擎！｜XTECHER要闻](http://www.anyv.net/index.php/article-722650)
* [Jetson ARM SeetaFace编译](http://www.cnblogs.com/makefile/p/6084784.html)
