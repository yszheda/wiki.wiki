* http://eigen.tuxfamily.org/index.php?title=FAQ#Vectorization
* [Writing efficient matrix product expressions](http://eigen.tuxfamily.org/dox/TopicWritingEfficientProductExpression.html)
* https://eigen.tuxfamily.org/dox/TopicLazyEvaluation.html
* https://eigen.tuxfamily.org/dox/group__TopicAliasing.html

* http://eigen.tuxfamily.org/index.php?title=Benchmark


# Performance
* [Performance question](https://forum.kde.org/viewtopic.php?f=74&t=90618)

# `EIGEN_STACK_ALLOCATION_LIMIT`
* [segment fault in "Eigen::internal::gemm_pack_rhs" when call MatrixXd multiplication on a memory limited 32 bit platform](https://eigen.tuxfamily.narkive.com/PRh9ZT0X/segment-fault-in-eigen-internal-gemm-pack-rhs-when-call-matrixxd-multiplication-on-a-memory-limited-)

* https://eigen.tuxfamily.org/dox/TopicPreprocessorDirectives.html

* [Eigen::Map'd matrix from raw buffer gives OBJECT_ALLOCATED_ON_STACK_IS_TOO_BIG](https://stackoverflow.com/questions/54738495/eigenmapd-matrix-from-raw-buffer-gives-object-allocated-on-stack-is-too-big/54743133#54743133)

# `EIGEN_GEMM_TO_COEFFBASED_THRESHOLD`
* [Call Eigen GEMM over externally allocated data](https://stackoverflow.com/questions/51043842/call-eigen-gemm-over-externally-allocated-data)
* https://eigen.tuxfamily.org/dox-devel/GeneralProduct_8h_source.html
* [Call Eigen GEMM over externally allocated data](https://stackoverflow.com/questions/51043842/call-eigen-gemm-over-externally-allocated-data/51046832)


# Trouble-shooting
## gemm crash in qpOASES
* [Exception throw when using Armadillo and qpOASES](https://stackoverflow.com/questions/30709042/exception-throw-when-using-armadillo-and-qpoases)

`make_linux.mk`:

```
REPLACE_LINALG = 0 
```