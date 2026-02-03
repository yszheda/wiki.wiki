https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/index.html

https://zhuanlan.zhihu.com/p/645857966

[LLVM后端开发书籍或文章整理](https://zhuanlan.zhihu.com/p/645857966)

# Tutorial
* [Writing an LLVM Backend](https://llvm.org/docs/WritingAnLLVMBackend.html)


* https://github.com/liancheng/llvm-tutorial-cn
* https://github.com/Evian-Zhang/llvm-ir-tutorial


* [Getting Started with LLVM Core Libraries（中文版）](https://getting-started-with-llvm-core-libraries-zh-cn.readthedocs.io/zh-cn/latest/)
* [LLVM 后端实践笔记 0：序](https://zhuanlan.zhihu.com/p/351848328)


* [桔里猫：用LLVM写一个芯片编译器（一）——一文读懂编译器基本概念](https://zhuanlan.zhihu.com/p/474933058)
* [桔里猫：用LLVM写一个芯片编译器（二）——从无到有需要写什么东西](https://zhuanlan.zhihu.com/p/476291741)
* [桔里猫：用LLVM写一个芯片编译器（三）——芯片的整体架构部分](https://zhuanlan.zhihu.com/p/476744166)



# 

* [ai深度学习编译器工程师需要哪些技术栈？](https://www.zhihu.com/question/532768471)
* [现在是不是编译器行业的风口时期？](https://zhuanlan.zhihu.com/p/674907063)
* [NV DLA开源项目学习分享之-2深度学习软件栈/编译器(a)](https://zhuanlan.zhihu.com/p/338817215)

# Usage

```
clang test.c -emit-llvm -c -o test.bc
# output LLVM IR
clang test.c --target=x86_64 -emit-llvm -S -c -o test.ll
# .ll -> .bc
llvm-as test.ll -o test.bc
# .bc -> .ll
llvm-dis test.bc -o test.ll
```

# GPU
## NVIDIA
### NVVM

* https://docs.nvidia.com/cuda/nvvm-ir-spec/index.html
* https://mlir.llvm.org/docs/Dialects/NVVMDialect/

### NVPTX Backend

* [NVPTX 后端用户指南](https://llvm.gnu.ac.cn/docs/NVPTXUsage.html)

# Testing
## C-Reduce / C-vise
* https://github.com/csmith-project/creduce
* https://github.com/marxin/cvise

* [Friday Q&A 2018-06-29: Debugging with C-Reduce](https://www.mikeash.com/pyblog/friday-qa-2018-06-29-debugging-with-c-reduce.html)
* [使用 C-Reduce 进行调试](https://juejin.cn/post/6844903684757782542)