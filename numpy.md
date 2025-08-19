
* [How to identify numpy types in python?](https://stackoverflow.com/questions/12569452/how-to-identify-numpy-types-in-python)

```python
isinstance(y, (np.ndarray, np.generic) )
```

* [python矩阵转换为一维数组](http://blog.csdn.net/lql0716/article/details/52595590)
* [numpy教程：数组操作](http://blog.csdn.net/pipisorry/article/details/39496831)
* [Python Numpy的数组array和矩阵matrix](http://blog.csdn.net/zhihaoma/article/details/51002742)

* [Numpy I/O: convert % percentage to float between 0 and 1](https://stackoverflow.com/questions/38585336/numpy-i-o-convert-percentage-to-float-between-0-and-1)

```python
convertfunc = lambda x: float(x.strip(b"%"))/100
b = np.genfromtxt(io.BytesIO(data.encode()), names = names, delimiter = ",", converters = {1:convertfunc})
```


# `numpy.vectorize`

* [Most efficient way to map function over numpy array](https://stackoverflow.com/questions/35215161/most-efficient-way-to-map-function-over-numpy-array)
* [Calling a lambda with a numpy array](https://stackoverflow.com/questions/42920602/calling-a-lambda-with-a-numpy-array)

# correlation
* [Correlation in Python](https://benalexkeen.com/correlation-in-python/)
* https://matplotlib.org/3.1.0/api/_as_gen/matplotlib.pyplot.xcorr.html
* [Plot correlation matrix using pandas](https://stackoverflow.com/questions/29432629/plot-correlation-matrix-using-pandas)

# print numpy array

* https://numpy.org/doc/stable/reference/generated/numpy.set_printoptions.html

* [How to print the full NumPy array, without truncation?](https://stackoverflow.com/questions/1987694/how-to-print-the-full-numpy-array-without-truncation)

```python
import sys
import numpy
numpy.set_printoptions(threshold=sys.maxsize)
```

* [Print an integer array as hexadecimal numbers](https://stackoverflow.com/questions/9448029/print-an-integer-array-as-hexadecimal-numbers)

```python
import numpy as np
np.set_printoptions(formatter={'int':hex})
```

* [How to set max output width in numpy?](https://stackoverflow.com/questions/37149933/how-to-set-max-output-width-in-numpy)

```python
import numpy as np
np.set_printoptions(edgeitems=3)
```

* [Suppress Scientific Notation in Numpy When Creating Array From Nested List](https://stackoverflow.com/questions/9777783/suppress-scientific-notation-in-numpy-when-creating-array-from-nested-list)

```python
np.set_printoptions(suppress=True)
```

# save / load
* [numpy.fromfile](https://numpy.org/doc/stable/reference/generated/numpy.fromfile.html)

```python
np.save(fname, x)
np.load(fname + '.npy')
```

* [How to convert a binary file to a numpy file?](https://stackoverflow.com/questions/42156900/how-to-convert-a-binary-file-to-a-numpy-file)
* [How do i save a numpy tensor to a file](https://stackoverflow.com/questions/64733224/how-do-i-save-a-numpy-tensor-to-a-file)

# round

**numpy.round is round half to even (IEEE 754)**

* [Rounding to nearest int with numpy.rint() not consistent for .5](https://stackoverflow.com/questions/28617841/rounding-to-nearest-int-with-numpy-rint-not-consistent-for-5)
* [Round number to nearest integer](https://stackoverflow.com/questions/31818050/round-number-to-nearest-integer)
* [How to properly round-up half float numbers?](https://stackoverflow.com/questions/33019698/how-to-properly-round-up-half-float-numbers/33019948#33019948)
* [Error "TypeError: type numpy.ndarray doesn't define __round__ method"](https://stackoverflow.com/questions/41319292/error-typeerror-type-numpy-ndarray-doesnt-define-round-method)
* [Round number to nearest integer](https://stackoverflow.com/questions/31818050/round-number-to-nearest-integer)

```python
import numpy as np

def round_half_up(x):
    round_lambda = lambda z: (int(z > 0) - int(z < 0)) * int(abs(z) + 0.5)
    if isinstance(x, (np.ndarray, np.generic)):
        return np.vectorize(round_lambda)(x)
    else:
        return round_lambda(x)
```

# n-dime to 1-dim
* [From ND to 1D arrays](https://stackoverflow.com/questions/13730468/from-nd-to-1d-arrays)

1. [np.ravel](https://docs.scipy.org/doc/numpy/reference/generated/numpy.ravel.html): returns view, if possible
1. [np.reshape(-1)](https://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.reshape.html): returns view, if possible
1. [np.flatten](https://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.flatten.html): returns copy
1. [np.flat](https://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.flat.html): returns [numpy.flatiter](https://docs.scipy.org/doc/numpy/reference/generated/numpy.flatiter.html). similar to [iterable](https://docs.python.org/3/glossary.html#term-iterable)

# `argwhere`
* [How to use np.arwhere with multiple conditions?](https://stackoverflow.com/questions/54838422/how-to-use-np-arwhere-with-multiple-conditions)

# float16
* [Decimal to binary Half-Precision IEEE 754 in Python](https://stackoverflow.com/questions/33451800/decimal-to-binary-half-precision-ieee-754-in-python)
* [Convert 16 bit hex value to FP16 in Python?](https://stackoverflow.com/questions/73480640/convert-16-bit-hex-value-to-fp16-in-python)

# bfloat16

https://github.com/jax-ml/ml_dtypes 

```python
from ml_dtypes import bfloat16
import numpy as np
input = np.fromfile('input0.bin', dtype=bfloat16)
```

# torch tensor to numpy array
* [Pytorch tensor to numpy array](https://stackoverflow.com/questions/49768306/pytorch-tensor-to-numpy-array)

```python
np_arr = torch_tensor.detach().cpu().numpy()
```