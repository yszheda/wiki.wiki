* [Are different mmx, sse and avx versions complementary or supersets of each other?](https://stackoverflow.com/questions/31490853/are-different-mmx-sse-and-avx-versions-complementary-or-supersets-of-each-other)

# SSE
![Converting to Streaming SIMD Extensions Chart](https://oup.silverchair-cdn.com/oup/backfile/Content_public/Journal/comjnl/51/6/10.1093/comjnl/bxm099/2/m_bxm09907.gif?Expires=2147483647&Signature=F-xVqgD5LrzyQPi9uKareje7TuWnLsX3dLCe18YMLT-g4Lsvf8~V6eCxnqvSKITERVKoKNnoAElPMMxEzdT-HQDB-M9TuOP7ot~ESlKE1au3ZXXtVBv6IrNvNMwL7ktoyFF5wOflttpfHiXo-6B46yht8lhLLCm9VSYACRMhpBUFqWjx5mG6WKf7bgS0G8KkTsKEO7FS6L0VubuZu86VT--svgdlXdPNEfKqc6yTsY7QhWPWN9yck6e9NW8jjWCQ3Zd-sC7OKjl3p7vhAKPX0e-LalZPPGsaUIsxRirIccAnHuHHuuGfpzxWN8BmhZ-jK5OGyfaFP6y2jnp-fM38tA__&Key-Pair-Id=APKAIE5G5CRDK6RD3PGA)

* https://www.cs.uaf.edu/2006/fall/cs301/lecture/11_17_sse.html
* [A practical guide to SSE SIMD with C++](http://sci.tuomastonteri.fi/programming/sse)

* [SSE: mind the gap!](https://fgiesen.wordpress.com/2016/04/03/sse-mind-the-gap/)

---

* [Comparisons for Streaming SIMD Extensions](http://www.csbi.mit.edu/technology/intel_cce/doc/main_cls/mergedProjects/intref_cls/common/intref_sse_comparison.htm)
* [SSE: convert __m128 to float](https://stackoverflow.com/questions/14367553/sse-convert-m128-to-float)

* https://github.com/gcc-mirror/gcc/blob/master/gcc/config/i386/smmintrin.h
* [<xmmintrin.h>: SSE instructions from C++](https://www.cs.uaf.edu/2009/fall/cs301/lecture/11_13_sse_intrinsics.html)

* [SSE SSE2 and SSE3 for GNU C++](https://stackoverflow.com/questions/661338/sse-sse2-and-sse3-for-gnu-c)
* [Software optimization resources](https://www.agner.org/optimize/)

## `__m128`
* https://gist.github.com/martin-steinegger/6601809
```
inline float get_first( const __m128 vec){return _mm_cvtss_f32(_mm_shuffle_ps(vec,vec, _MM_SHUFFLE2(0,0)));}
inline float get_second(const __m128 vec){return _mm_cvtss_f32(_mm_shuffle_ps(vec,vec, _MM_SHUFFLE2(0,1)));}
inline float get_third( const __m128 vec){return _mm_cvtss_f32(_mm_shuffle_ps(vec,vec, _MM_SHUFFLE2(1,0)));}
inline float get_fourth(const __m128 vec){return _mm_cvtss_f32(_mm_shuffle_ps(vec,vec, _MM_SHUFFLE2(1,1)));}
```
* https://stackoverflow.com/questions/14367553/sse-convert-m128-to-float
* [Correct way of storing __m128 in an array/vector, to iterate without having to load/store from/to scalar float](https://stackoverflow.com/questions/39909446/correct-way-of-storing-m128-in-an-array-vector-to-iterate-without-having-to-l)

### Check zero
* [Check whether __m128i is zero?](https://stackoverflow.com/questions/30696708/check-whether-m128i-is-zero)

* [Check XMM register for all zeroes](https://stackoverflow.com/questions/10175711/check-xmm-register-for-all-zeroes)
```
// SSE4.1
_mm_testz_si128
// SE2-compatible
inline bool isAllZeros(__m128i xmm) {
    return _mm_movemask_epi8(_mm_cmpeq_epi8(xmm, _mm_setzero_si128())) == 0xFFFF;
}
```

* [SSE Intrinsics: Fastest way to test for all 0s or 1s?](https://stackoverflow.com/questions/16017171/sse-intrinsics-fastest-way-to-test-for-all-0s-or-1s)

* [Testing equality between two __m128i variables](https://stackoverflow.com/questions/26880863/testing-equality-between-two-m128i-variables)

## Shuffle
* [_mm_shuffle](https://software.intel.com/en-us/forums/intel-c-compiler/topic/309988)

## Matrix Multiplication
* [Efficient 4x4 matrix vector multiplication with SSE: horizontal add and dot product - what's the point?](https://stackoverflow.com/questions/14967969/efficient-4x4-matrix-vector-multiplication-with-sse-horizontal-add-and-dot-prod)
```
__m128 m4x4v_colSSE(const __m128 cols[4], const __m128 v) {
  __m128 u1 = _mm_shuffle_ps(v,v, _MM_SHUFFLE(0,0,0,0));
  __m128 u2 = _mm_shuffle_ps(v,v, _MM_SHUFFLE(1,1,1,1));
  __m128 u3 = _mm_shuffle_ps(v,v, _MM_SHUFFLE(2,2,2,2));
  __m128 u4 = _mm_shuffle_ps(v,v, _MM_SHUFFLE(3,3,3,3));

  __m128 prod1 = _mm_mul_ps(u1, cols[0]);
  __m128 prod2 = _mm_mul_ps(u2, cols[1]);
  __m128 prod3 = _mm_mul_ps(u3, cols[2]);
  __m128 prod4 = _mm_mul_ps(u4, cols[3]);

  return _mm_add_ps(_mm_add_ps(prod1, prod2), _mm_add_ps(prod3, prod4));
}

__m128 m4x4v_rowSSE3(const __m128 rows[4], const __m128 v) {
  __m128 prod1 = _mm_mul_ps(rows[0], v);
  __m128 prod2 = _mm_mul_ps(rows[1], v);
  __m128 prod3 = _mm_mul_ps(rows[2], v);
  __m128 prod4 = _mm_mul_ps(rows[3], v);

  return _mm_hadd_ps(_mm_hadd_ps(prod1, prod2), _mm_hadd_ps(prod3, prod4));
}

__m128 m4x4v_rowSSE4(const __m128 rows[4], const __m128 v) {
  __m128 prod1 = _mm_dp_ps (rows[0], v, 0xFF);
  __m128 prod2 = _mm_dp_ps (rows[1], v, 0xFF);
  __m128 prod3 = _mm_dp_ps (rows[2], v, 0xFF);
  __m128 prod4 = _mm_dp_ps (rows[3], v, 0xFF);

  return _mm_shuffle_ps(_mm_movelh_ps(prod1, prod2), _mm_movelh_ps(prod3, prod4),  _MM_SHUFFLE(2, 0, 2, 0));
}  
```

* [Efficient 4x4 matrix multiplication (C vs assembly)](https://stackoverflow.com/questions/18499971/efficient-4x4-matrix-multiplication-c-vs-assembly?rq=1)

* https://gist.github.com/rygorous/4172889

## dot product
* https://www.felixcloutier.com/x86/DPPS.html
* [_mm_dp_ps](https://msdn.microsoft.com/en-us/library/bb514054(v=vs.120).aspx)
* [Dot product performance with SSE instructions](https://stackoverflow.com/questions/37879678/dot-product-performance-with-sse-instructions)
* [How to use the SSE 4.1 DPPS instruction (dot product packed single)](http://masm32.com/board/index.php?topic=2956.0)


## Macro in C / C++
* [How to detect SSE/SSE2/AVX/AVX2/AVX-512/AVX-128-FMA/KCVI availability at compile-time?](https://stackoverflow.com/questions/28939652/how-to-detect-sse-sse2-avx-avx2-avx-512-avx-128-fma-kcvi-availability-at-compile)
```
$ gcc -mavx2 -dM -E - < /dev/null | egrep "SSE|AVX" | sort
#define __AVX__ 1
#define __AVX2__ 1
#define __SSE__ 1
#define __SSE2__ 1
#define __SSE2_MATH__ 1
#define __SSE3__ 1
#define __SSE4_1__ 1
#define __SSE4_2__ 1
#define __SSE_MATH__ 1
#define __SSSE3__ 1
```


# 《Intel® 64 and IA-32 Architectures Optimization Reference Manual》
## Chap.4
### 4.2 CONSIDERATIONS FOR CODE CONVERSION TO SIMD PROGRAMMING
> To use any of the SIMD technologies optimally, you must evaluate the following situations in your code:
> * Fragments that are computationally intensive
> * Fragments that are executed often enough to have an impact on performance
> * Fragments that with little data-dependent control flow
> * Fragments that require floating-point computations
> * Fragments that can benefit from moving data 16 bytes at a time
> * Fragments of computation that can coded using fewer instructions
> * Fragments that require help in using the cache hierarchy efficiently

#### 4.2.1 Identifying Hot Spots
#### 4.2.2 Determine If Code Benefits by Conversion to SIMD Execution

### 4.4 STACK AND DATA ALIGNMENT
#### 4.4.1 Alignment and Contiguity of Data Access Patterns
##### 4.4.1.1 Using Padding to Align Data
##### 4.4.1.2 Using Arrays to Make Data Contiguous
#### 4.4.2 Stack Alignment For 128-bit SIMD Technologies
* Functions that use Streaming SIMD Extensions or Streaming SIMD Extensions 2 data need to provide a 16-byte aligned stack frame.
* `__M128*` parameters need to be aligned to 16-byte boundaries, possibly creating “holes” (due to padding) in the argument block.
#### 4.4.3 Data Alignment for MMX Technology
```
/* Make newp a pointer to a 64-bit aligned array of NUM_ELEMENTS 64-bit elements. */
double *p, *newp;
p = (double*)malloc (sizeof(double)*(NUM_ELEMENTS+1));
newp = (p+7) & (~0x7);
```
#### 4.4.4 Data Alignment for 128-bit data
##### 4.4.4.1 Compiler-Supported Alignment
###### Alignment by `F32vec4` or `__m128` Data Types
###### `__declspec(align(16))` specifications
###### Alignment by Using a UNION Structure
```
union {
float f[400];
__m128 m[100];
} buffer;
```
```
struct __declspec(align(16)) my_m128
{
float f[4];
};
```
```
class my_m128 {
union {
__m128 m;
float f[4];
};
};
```
###### Alignment by Using __m64 or DOUBLE Data

### 4.5 IMPROVING MEMORY UTILIZATION
#### 4.5.1 Data Structure Layout
> The recommended way for computing data in **AoS** format is to swizzle each set of elements to **SoA** format before processing it using SIMD technologies. Swizzling can either be done dynamically during program execution or statically when the data structures are generated.

> Note that SoA can have the disadvantage of requiring more independent memory stream references. This can require the use of more prefetches, additional address generation calculations, as well as having a greater impact on DRAM page access efficiency.

```
NumOfGroups = NumOfVertices/SIMDwidth
typedef struct{
float x[SIMDwidth];
float y[SIMDwidth];
float z[SIMDwidth];
} VerticesCoordList;
typedef struct{
int a[SIMDwidth];
int b[SIMDwidth];
int c[SIMDwidth];
. . .
} VerticesColorList;
VerticesCoordList VerticesCoord[NumOfGroups];
VerticesColorList VerticesColor[NumOfGroups];
```

The hybrid SoA approach ensures:
* Data is organized to enable more efficient vertical SIMD computation
* Simpler/less address generation than AoS
* Fewer streams, which reduces DRAM page misses
* Use of fewer prefetches, due to fewer streams
* Efficient cache line packing of data elements that are used concurrently.