# Integer Compression
## FastPFor

* [Understanding FastPFor](https://ayende.com/blog/199523-C/integer-compression-understanding-fastpfor)
* [NEON Delta Coding](https://github.com/ashtonsix/perf-portfolio/tree/main/delta#neon-delta-coding)

Reverse transformation (prefix sum)

```c
// vectorised Hillis–Steele scan
while (pCurr < pEnd) {
  __m128i a0 = _mm_loadu_si128(pCurr);
  __m128i a1 = _mm_add_epi32(_mm_slli_si128(a0, 8), a0);
  __m128i a2 = _mm_add_epi32(_mm_slli_si128(a1, 4), a1);
  a0 = _mm_add_epi32(a2, runningCount);
  runningCount = _mm_shuffle_epi32(a0, 0xFF);
  _mm_storeu_si128(pCurr++, a0);
}
```