* [Are different mmx, sse and avx versions complementary or supersets of each other?](https://stackoverflow.com/questions/31490853/are-different-mmx-sse-and-avx-versions-complementary-or-supersets-of-each-other)

# SSE
* https://www.cs.uaf.edu/2006/fall/cs301/lecture/11_17_sse.html
* [A practical guide to SSE SIMD with C++](http://sci.tuomastonteri.fi/programming/sse)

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