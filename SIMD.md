* [Are different mmx, sse and avx versions complementary or supersets of each other?](https://stackoverflow.com/questions/31490853/are-different-mmx-sse-and-avx-versions-complementary-or-supersets-of-each-other)

# SSE
* https://www.cs.uaf.edu/2006/fall/cs301/lecture/11_17_sse.html
* [_mm_shuffle](https://software.intel.com/en-us/forums/intel-c-compiler/topic/309988)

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