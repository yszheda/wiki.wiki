

<!-- toc -->

- [check NEON support](#check-neon-support)
- [reorder op](#reorder-op)
- [intrinsics](#intrinsics)
- [assembly](#assembly)
  * [junk at end of line, first unrecognized character is](#junk-at-end-of-line-first-unrecognized-character-is)
- [debug](#debug)
- [optimization](#optimization)
  * [dual issue](#dual-issue)
- [VFP vs. NEON](#vfp-vs-neon)
- [performance measure](#performance-measure)
  * [timing](#timing)
- [Tools](#tools)
- [OpenCL](#opencl)
- [References](#references)
- [Samples](#samples)
  * [Gaussian Blur](#gaussian-blur)
  * [rgb yuv](#rgb-yuv)
    + [原理](#%E5%8E%9F%E7%90%86)
    + [Implementation](#implementation)
      - [OpenCV](#opencv)

<!-- tocstop -->

# check NEON support
* https://stackoverflow.com/questions/26701262/how-to-check-the-existence-of-neon-on-arm

> * On Android NDK use  #include <cpu-features.h> with (android_getCpuFamily() == ANDROID_CPU_FAMILY_ARM) && (android_getCpuFeatures() & ANDROID_CPU_ARM_FEATURE_NEON). Note this is for 32 bit ARM. ARM 64 bit has different flags but the idea is the same. See the sources/docs.
> * On Linux, if available use #include <sys/auxv.h> and  #include <asm/hwcap.h> with getauxval(AT_HWCAP) & HWCAP_NEON.

# ARM64
* [Getting to know ARM64 NEON](https://neondsp.wordpress.com/2013/12/01/getting-to-know-arm64-neon/)
* [AARCH64 ARMV8 NEON的变动](https://my.oschina.net/rinehart/blog/354523)

# reorder op
* https://stackoverflow.com/questions/2616274/how-do-i-reorder-vector-data-using-arm-neon-intrinsics
* https://community.arm.com/processors/b/blog/posts/coding-for-neon---part-5-rearranging-vectors
* [How to shuffle bits and Check high bit value using Neon Intrinsics?](https://community.arm.com/tools/f/discussions/560/how-to-shuffle-bits-and-check-high-bit-value-using-neon-intrinsics)
* https://stackoverflow.com/questions/37106500/neon-sse-and-interleaving-loads-vs-shuffles

# intrinsics
* [How to use the multiply and accumulate intrinsics in ARM Cortex-a8?](https://stackoverflow.com/questions/3240440/how-to-use-the-multiply-and-accumulate-intrinsics-in-arm-cortex-a8)
* https://stackoverflow.com/questions/5717011/neon-optimization-using-intrinsics

# assembly
* [ARM GCC Inline Assembler Cookbook](http://www.ethernut.de/en/documents/arm-inline-asm.html)
* [gcc: 6.45.2 Extended Asm - Assembler Instructions with C Expression Operands](https://gcc.gnu.org/onlinedocs/gcc/Extended-Asm.html)
* [GCC内嵌汇编](https://dirtysalt.github.io/gcc-asm.html)
* [GCC-Inline-Assembly-HOWTO](https://www.ibiblio.org/gferg/ldp/GCC-Inline-Assembly-HOWTO.html)

## junk at end of line, first unrecognized character is
* [cross compile (arm-none-eabi-as) arm assembly error “junk at end of line /” or undefined symbol](https://stackoverflow.com/questions/3975278/cross-compile-arm-none-eabi-as-arm-assembly-error-junk-at-end-of-line-or-u)
* https://stackoverflow.com/questions/31375991/how-to-address-errors-from-gcc-cross-compiler-for-arm7-target

# debug

* [VIP: Debugging an ARM assembly (Neon extension)](https://stackoverflow.com/questions/29934786/debugging-an-arm-assembly-neon-extension)
* https://stackoverflow.com/questions/9830732/arm-neon-debugging-for-android-ndk

Use `BRK` to set break point in assembly code. See the documents of `BRK`:
* http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0802a/BRK.html
* http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0801c/pge1427897654274.html


# optimization
* [ARM-NEON memory hazards](http://hardwarebug.org/2008/12/31/arm-neon-memory-hazards/)
* [Maximum optimization of element wise multiplication via ARM NEON assembly](https://stackoverflow.com/questions/12777483/maximum-optimization-of-element-wise-multiplication-via-arm-neon-assembly)
* [ARM NEON Optimization no faster than C++ Pointer Implementation](https://stackoverflow.com/questions/37353984/arm-neon-optimization-no-faster-than-c-pointer-implementation)
* [[VIP!] C++ Tips for code optimization on ARM devices](https://stackoverflow.com/questions/10800372/c-tips-for-code-optimization-on-arm-devices)
* [Looking for a low impact c++ profiler](https://stackoverflow.com/questions/10433971/looking-for-a-low-impact-c-profiler)
## dual issue
* [ARM and NEON can work in parallel?](https://stackoverflow.com/questions/12277484/arm-and-neon-can-work-in-parallel/12285295#12285295)
* [[VIP!] 从一个复数点积算法看NEON的汇编优化](https://community.arm.com/cn/b/blog/posts/neon-assemble-optimization-2013)
* https://stackoverflow.com/questions/31766844/neon-and-arm-assembly-optimization

# VFP vs. NEON
* [ARM Cortex-A8: Whats the difference between VFP and NEON](https://stackoverflow.com/questions/4097034/arm-cortex-a8-whats-the-difference-between-vfp-and-neon)

# performance measure
* https://stackoverflow.com/questions/6383826/how-to-measure-arm-performance
* [VIP] https://stackoverflow.com/questions/3247373/how-to-measure-program-execution-time-in-arm-cortex-a8-processor
## timing
* [ARM: 3.4.1. Instruction timing tables](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.ddi0409g/BCGEBCEI.html)
* [Neon instruction timing/latency](https://community.arm.com/tools/f/discussions/757/neon-instruction-timing-latency)
* https://stackoverflow.com/questions/24093457/regarding-arm-instruction-timing
* https://stackoverflow.com/questions/32719767/cycles-per-instruction-in-delay-loop-on-arm/32720724

* get clock cycle:
* * https://stackoverflow.com/questions/44437204/how-to-profile-number-of-cycles-stalled-between-two-instructions-in-arm-neon
* * [[VIP]Compute clock cycle count on ARM Cortex-a8 BeagleBone Black](https://stackoverflow.com/questions/34081183/compute-clock-cycle-count-on-arm-cortex-a8-beaglebone-black/34139020#34139020)
* * [[VIP]How to measure program execution time in ARM Cortex-A8 processor?](https://stackoverflow.com/questions/3247373/how-to-measure-program-execution-time-in-arm-cortex-a8-processor)
* * [[SOLVED] Cortex-A9 cycle counter access](https://archlinuxarm.org/forum/viewtopic.php?f=23&t=3291)
* * https://stackoverflow.com/questions/32374599/mcr-and-mrc-does-not-exist-on-aarch64
* * Build Kernel Module
* * * [How do you create a loadable kernel module for Android?](https://stackoverflow.com/questions/6282669/how-do-you-create-a-loadable-kernel-module-for-android)
* * * [Android-Build-Kernel-Modules-HOWTO.txt](https://github.com/marco-pratesi/android/blob/master/HOWTOs/Android-Build-Kernel-Modules-HOWTO.txt)

# Tools
* http://szeged.github.io/nevada/
* http://pulsar.webshaker.net/ccc/index.php

# OpenCL
* [OpenCL with ARM NEON (without Mali GPU) available?](https://stackoverflow.com/questions/37152212/opencl-with-arm-neon-without-mali-gpu-available)
* [is it possible to execute OpenCL code on ARM CPU (Cortex-a7) using the Mali OpenCL SDK?](https://stackoverflow.com/questions/25263497/is-it-possible-to-execute-opencl-code-on-arm-cpu-cortex-a7-using-the-mali-open)

# References
* https://community.arm.com/tags/neon
* [An Introduction to ARM NEON](http://peterdn.com/post/an-introduction-to-ARM-NEON.aspx)
* https://stackoverflow.com/questions/2851421/is-there-a-good-reference-for-arm-neon-intrinsics
* https://stackoverflow.com/questions/28547697/coding-for-arm-neon-how-to-start
* [关于Android NDK的10个技巧](https://community.arm.com/cn/b/blog/posts/android-ndk-10)

# Samples
## Gaussian Blur
* https://stackoverflow.com/questions/17486025/fast-gaussian-blur-image-filter-with-arm-neon

## rgb <-> yuv
### 原理
* https://en.wikipedia.org/wiki/YUV
* [[转载]图像中YUV420格式解析](http://blog.sciencenet.cn/blog-347232-508778.html)
* [Planar YUV420 data layout](https://stackoverflow.com/questions/27822017/planar-yuv420-data-layout)
### Implementation
* http://wss.co.uk/pinknoise/yuv2rgb/
* [Fastest YUV420P to RGBA conversion on iOS using the CPU](https://stackoverflow.com/questions/11267693/fastest-yuv420p-to-rgba-conversion-on-ios-using-the-cpu/11271701#11271701)
* [Github andrechen/yuv2rgb](https://github.com/andrechen/yuv2rgb)
* [YUV转RGB（NV21-ARGB）的Neon优化代码](http://blog.csdn.net/jxt1234and2010/article/details/46620001)
* [neon指令进行yuv420到rgb24转换效率](http://blog.csdn.net/alien75/article/details/7377179)
* [ARM平台YUV转RGB888](http://blog.csdn.net/novawl/article/details/5606777)

* [YUV / RGB 格式及快速转换算法](http://general.blog.51cto.com/927298/294891)
* [[转]RGB与YUV转换](http://www.cppblog.com/shaker/archive/2010/03/26/110607.html)

* https://github.com/opencv/opencv/blob/1304ad1e128ee002b1e158bca0355dea737d1760/3rdparty/libwebp/dsp/yuv.c
* https://github.com/opencv/opencv/blob/1304ad1e128ee002b1e158bca0355dea737d1760/3rdparty/libwebp/dsp/dsp.h
* https://github.com/opencv/opencv/blob/1304ad1e128ee002b1e158bca0355dea737d1760/3rdparty/libwebp/dsp/upsampling_neon.c

* [OpenCV4Android › YUV colorspace conversion using NEON intrinsics](https://groups.google.com/forum/#!msg/android-opencv/SYwlgTfBO0c/iPH7t22OZGEJ)

* [neon优化的yuv420转rgb24汇编代码，iOS/Android可用](http://www.mingjianhua.com/post/neon%E4%BC%98%E5%8C%96%E7%9A%84yuv420%E8%BD%ACrgb24%E6%B1%87%E7%BC%96%E4%BB%A3%E7%A0%81.html)



```c
void yuv420sp_to_rgb_fast_asm(const unsigned char* yuv420sp, int w, int h, unsigned char* rgb)

{

    const unsigned char* yptr = yuv420sp;

    const unsigned char* vuptr = yuv420sp + w * h;



    int8x8_t _v128 = vdup_n_s8(128);

    int8x8_t _v90 = vdup_n_s8(90);

    int8x8_t _v46 = vdup_n_s8(46);

    int8x8_t _v22 = vdup_n_s8(22);

    int8x8_t _v113 = vdup_n_s8(113);



    for (int y=0; y<h; y+=2)

    {

        const unsigned char* yptr0 = yptr;

        const unsigned char* yptr1 = yptr + w;

        unsigned char* rgb0 = rgb;

        unsigned char* rgb1 = rgb + w*3;



#if __ARM_NEON

        int nn = w >> 3;

        int remain = w - (nn << 3);

#else

        int remain = w;

#endif // __ARM_NEON



#if __ARM_NEON

#if __aarch64__

        for (; nn>0; nn--)

        {

            int16x8_t _yy0 = vreinterpretq_s16_u16(vshll_n_u8(vld1_u8(yptr0), 6));

            int16x8_t _yy1 = vreinterpretq_s16_u16(vshll_n_u8(vld1_u8(yptr1), 6));



            int8x8_t _vvuu = vsub_s8(vreinterpret_s8_u8(vld1_u8(vuptr)), _v128);

            int8x8x2_t _vvvvuuuu = vtrn_s8(_vvuu, _vvuu);

            int8x8_t _vv = _vvvvuuuu.val[0];

            int8x8_t _uu = _vvvvuuuu.val[1];



            int16x8_t _r0 = vmlal_s8(_yy0, _vv, _v90);

            int16x8_t _g0 = vmlsl_s8(_yy0, _vv, _v46);

            _g0 = vmlsl_s8(_g0, _uu, _v22);

            int16x8_t _b0 = vmlal_s8(_yy0, _uu, _v113);



            int16x8_t _r1 = vmlal_s8(_yy1, _vv, _v90);

            int16x8_t _g1 = vmlsl_s8(_yy1, _vv, _v46);

            _g1 = vmlsl_s8(_g1, _uu, _v22);

            int16x8_t _b1 = vmlal_s8(_yy1, _uu, _v113);



            uint8x8x3_t _rgb0;

            _rgb0.val[0] = vqshrun_n_s16(_r0, 6);

            _rgb0.val[1] = vqshrun_n_s16(_g0, 6);

            _rgb0.val[2] = vqshrun_n_s16(_b0, 6);



            uint8x8x3_t _rgb1;

            _rgb1.val[0] = vqshrun_n_s16(_r1, 6);

            _rgb1.val[1] = vqshrun_n_s16(_g1, 6);

            _rgb1.val[2] = vqshrun_n_s16(_b1, 6);



            vst3_u8(rgb0, _rgb0);

            vst3_u8(rgb1, _rgb1);



            yptr0 += 8;

            yptr1 += 8;

            vuptr += 8;

            rgb0 += 24;

            rgb1 += 24;

        }

#else

        if (nn > 0)

        {

        asm volatile(

            "pld        [%3, #128]          \n"

            "vld1.u8    {d2}, [%3]!         \n"

            "vsub.s8    d2, d2, %12         \n"

            "0:                             \n"

            "pld        [%1, #128]          \n"

            "vld1.u8    {d0}, [%1]!         \n"

            "pld        [%2, #128]          \n"

            "vld1.u8    {d1}, [%2]!         \n"

            "vshll.u8   q2, d0, #6          \n"

            "vorr       d3, d2, d2          \n"

            "vshll.u8   q3, d1, #6          \n"

            "vorr       q9, q2, q2          \n"

            "vtrn.s8    d2, d3              \n"

            "vorr       q11, q3, q3         \n"

            "vmlsl.s8   q9, d2, %14         \n"

            "vorr       q8, q2, q2          \n"

            "vmlsl.s8   q11, d2, %14        \n"

            "vorr       q10, q3, q3         \n"

            "vmlal.s8   q8, d2, %13         \n"

            "vmlal.s8   q2, d3, %16         \n"

            "vmlal.s8   q10, d2, %13        \n"

            "vmlsl.s8   q9, d3, %15         \n"

            "vmlal.s8   q3, d3, %16         \n"

            "vmlsl.s8   q11, d3, %15        \n"

            "vqshrun.s16 d24, q8, #6        \n"

            "vqshrun.s16 d26, q2, #6        \n"

            "vqshrun.s16 d4, q10, #6        \n"

            "vqshrun.s16 d25, q9, #6        \n"

            "vqshrun.s16 d6, q3, #6         \n"

            "vqshrun.s16 d5, q11, #6        \n"

            "pld        [%3, #128]          \n"

            "vld1.u8    {d2}, [%3]!         \n"

            "subs       %0, #1              \n"

            "vst3.u8    {d24-d26}, [%4]!    \n"

            "vsub.s8    d2, d2, %12         \n"

            "vst3.u8    {d4-d6}, [%5]!      \n"

            "bne        0b                  \n"

            "sub        %3, #8              \n"

            : "=r"(nn),     // %0

              "=r"(yptr0),  // %1

              "=r"(yptr1),  // %2

              "=r"(vuptr),  // %3

              "=r"(rgb0),   // %4

              "=r"(rgb1)    // %5

            : "0"(nn),

              "1"(yptr0),

              "2"(yptr1),

              "3"(vuptr),

              "4"(rgb0),

              "5"(rgb1),

              "w"(_v128),   // %12

              "w"(_v90),    // %13

              "w"(_v46),    // %14

              "w"(_v22),    // %15

              "w"(_v113)    // %16

            : "cc", "memory", "q0", "q1", "q2", "q3", "q8", "q9", "q10", "q11", "q12", "d26"

        );

        }

#endif // __aarch64__

#endif // __ARM_NEON



        for (; remain>0; remain--)

        {

            // R = 1.164 * yy + 1.596 * vv

            // G = 1.164 * yy - 0.813 * vv - 0.391 * uu

            // B = 1.164 * yy              + 2.018 * uu



            // R = Y + (1.370705 * (V-128))

            // G = Y - (0.698001 * (V-128)) - (0.337633 * (U-128))

            // B = Y + (1.732446 * (U-128))



            // R = ((Y << 6) + 87.72512 * (V-128)) >> 6

            // G = ((Y << 6) - 44.672064 * (V-128) - 21.608512 * (U-128)) >> 6

            // B = ((Y << 6) + 110.876544 * (U-128)) >> 6



            // R = ((Y << 6) + 90 * (V-128)) >> 6

            // G = ((Y << 6) - 46 * (V-128) - 22 * (U-128)) >> 6

            // B = ((Y << 6) + 113 * (U-128)) >> 6



            // R = (yy + 90 * vv) >> 6

            // G = (yy - 46 * vv - 22 * uu) >> 6

            // B = (yy + 113 * uu) >> 6



            int v = vuptr[0] - 128;

            int u = vuptr[1] - 128;



            int ruv = 90 * v;

            int guv = -46 * v + -22 * u;

            int buv = 113 * u;



            int y00 = yptr0[0] << 6;

            rgb0[0] = cv::saturate_cast<uchar>((y00 + ruv) >> 6);

            rgb0[1] = cv::saturate_cast<uchar>((y00 + guv) >> 6);

            rgb0[2] = cv::saturate_cast<uchar>((y00 + buv) >> 6);



            int y01 = yptr0[1] << 6;

            rgb0[3] = cv::saturate_cast<uchar>((y01 + ruv) >> 6);

            rgb0[4] = cv::saturate_cast<uchar>((y01 + guv) >> 6);

            rgb0[5] = cv::saturate_cast<uchar>((y01 + buv) >> 6);



            int y10 = yptr1[0] << 6;

            rgb1[0] = cv::saturate_cast<uchar>((y10 + ruv) >> 6);

            rgb1[1] = cv::saturate_cast<uchar>((y10 + guv) >> 6);

            rgb1[2] = cv::saturate_cast<uchar>((y10 + buv) >> 6);



            int y11 = yptr1[1] << 6;

            rgb1[3] = cv::saturate_cast<uchar>((y11 + ruv) >> 6);

            rgb1[4] = cv::saturate_cast<uchar>((y11 + guv) >> 6);

            rgb1[5] = cv::saturate_cast<uchar>((y11 + buv) >> 6);



            yptr0 += 2;

            yptr1 += 2;

            vuptr += 2;

            rgb0 += 6;

            rgb1 += 6;

        }



        yptr += 2*w;

        rgb += 2*3*w;

    }

}
```


#### OpenCV
```cpp
#if CV_NEON

template <>
struct RGB2YCrCb_f<float>
{
    typedef float channel_type;

    RGB2YCrCb_f(int _srccn, int _blueIdx, bool _isCrCb) :
        srccn(_srccn), blueIdx(_blueIdx), isCrCb(_isCrCb)
    {
        static const float coeffs_crb[] = { R2YF, G2YF, B2YF, YCRF, YCBF };
        static const float coeffs_yuv[] = { R2YF, G2YF, B2YF, R2VF, B2UF };
        memcpy(coeffs, isCrCb ? coeffs_crb : coeffs_yuv, 5*sizeof(coeffs[0]));
        if(blueIdx==0)
            std::swap(coeffs[0], coeffs[2]);

        v_c0 = vdupq_n_f32(coeffs[0]);
        v_c1 = vdupq_n_f32(coeffs[1]);
        v_c2 = vdupq_n_f32(coeffs[2]);
        v_c3 = vdupq_n_f32(coeffs[3]);
        v_c4 = vdupq_n_f32(coeffs[4]);
        v_delta = vdupq_n_f32(ColorChannel<float>::half());
    }

    void operator()(const float * src, float * dst, int n) const
    {
        int scn = srccn, bidx = blueIdx, i = 0;
        int yuvOrder = !isCrCb; //1 if YUV, 0 if YCrCb
        const float delta = ColorChannel<float>::half();
        float C0 = coeffs[0], C1 = coeffs[1], C2 = coeffs[2], C3 = coeffs[3], C4 = coeffs[4];
        n *= 3;

        if (scn == 3)
            for ( ; i <= n - 12; i += 12, src += 12)
            {
                float32x4x3_t v_src = vld3q_f32(src), v_dst;
                v_dst.val[0] = vmlaq_f32(vmlaq_f32(vmulq_f32(v_src.val[0], v_c0), v_src.val[1], v_c1), v_src.val[2], v_c2);
                v_dst.val[1+yuvOrder] = vmlaq_f32(v_delta, vsubq_f32(v_src.val[bidx^2], v_dst.val[0]), v_c3);
                v_dst.val[2-yuvOrder] = vmlaq_f32(v_delta, vsubq_f32(v_src.val[bidx], v_dst.val[0]), v_c4);

                vst3q_f32(dst + i, v_dst);
            }
        else
            for ( ; i <= n - 12; i += 12, src += 16)
            {
                float32x4x4_t v_src = vld4q_f32(src);
                float32x4x3_t v_dst;
                v_dst.val[0] = vmlaq_f32(vmlaq_f32(vmulq_f32(v_src.val[0], v_c0), v_src.val[1], v_c1), v_src.val[2], v_c2);
                v_dst.val[1+yuvOrder] = vmlaq_f32(v_delta, vsubq_f32(v_src.val[bidx^2], v_dst.val[0]), v_c3);
                v_dst.val[2-yuvOrder] = vmlaq_f32(v_delta, vsubq_f32(v_src.val[bidx], v_dst.val[0]), v_c4);

                vst3q_f32(dst + i, v_dst);
            }

        for ( ; i < n; i += 3, src += scn)
        {
            float Y = src[0]*C0 + src[1]*C1 + src[2]*C2;
            float Cr = (src[bidx^2] - Y)*C3 + delta;
            float Cb = (src[bidx] - Y)*C4 + delta;
            dst[i] = Y; dst[i+1+yuvOrder] = Cr; dst[i+2-yuvOrder] = Cb;
        }
    }
    int srccn, blueIdx;
    bool isCrCb;
    float coeffs[5];
    float32x4_t v_c0, v_c1, v_c2, v_c3, v_c4, v_delta;
};

#if CV_NEON

template <>
struct RGB2YCrCb_i<uchar>
{
    typedef uchar channel_type;

    RGB2YCrCb_i(int _srccn, int _blueIdx, bool _isCrCb)
        : srccn(_srccn), blueIdx(_blueIdx), isCrCb(_isCrCb)
    {
        static const int coeffs_crb[] = { R2Y, G2Y, B2Y, YCRI, YCBI };
        static const int coeffs_yuv[] = { R2Y, G2Y, B2Y, R2VI, B2UI };
        memcpy(coeffs, isCrCb ? coeffs_crb : coeffs_yuv, 5*sizeof(coeffs[0]));
        if (blueIdx==0)
            std::swap(coeffs[0], coeffs[2]);

        v_c0 = vdup_n_s16(coeffs[0]);
        v_c1 = vdup_n_s16(coeffs[1]);
        v_c2 = vdup_n_s16(coeffs[2]);
        v_c3 = vdupq_n_s32(coeffs[3]);
        v_c4 = vdupq_n_s32(coeffs[4]);
        v_delta = vdupq_n_s32(ColorChannel<uchar>::half()*(1 << yuv_shift));
        v_delta2 = vdupq_n_s32(1 << (yuv_shift - 1));
    }

    void operator()(const uchar * src, uchar * dst, int n) const
    {
        int scn = srccn, bidx = blueIdx, i = 0;
        int yuvOrder = !isCrCb; //1 if YUV, 0 if YCrCb
        int C0 = coeffs[0], C1 = coeffs[1], C2 = coeffs[2], C3 = coeffs[3], C4 = coeffs[4];
        int delta = ColorChannel<uchar>::half()*(1 << yuv_shift);
        n *= 3;

        for ( ; i <= n - 24; i += 24, src += scn * 8)
        {
            uint8x8x3_t v_dst;
            int16x8x3_t v_src16;

            if (scn == 3)
            {
                uint8x8x3_t v_src = vld3_u8(src);
                v_src16.val[0] = vreinterpretq_s16_u16(vmovl_u8(v_src.val[0]));
                v_src16.val[1] = vreinterpretq_s16_u16(vmovl_u8(v_src.val[1]));
                v_src16.val[2] = vreinterpretq_s16_u16(vmovl_u8(v_src.val[2]));
            }
            else
            {
                uint8x8x4_t v_src = vld4_u8(src);
                v_src16.val[0] = vreinterpretq_s16_u16(vmovl_u8(v_src.val[0]));
                v_src16.val[1] = vreinterpretq_s16_u16(vmovl_u8(v_src.val[1]));
                v_src16.val[2] = vreinterpretq_s16_u16(vmovl_u8(v_src.val[2]));
            }

            int16x4x3_t v_src0;
            v_src0.val[0] = vget_low_s16(v_src16.val[0]);
            v_src0.val[1] = vget_low_s16(v_src16.val[1]);
            v_src0.val[2] = vget_low_s16(v_src16.val[2]);

            int32x4_t v_Y0 = vmlal_s16(vmlal_s16(vmull_s16(v_src0.val[0], v_c0), v_src0.val[1], v_c1), v_src0.val[2], v_c2);
            v_Y0 = vshrq_n_s32(vaddq_s32(v_Y0, v_delta2), yuv_shift);
            int32x4_t v_Cr0 = vmlaq_s32(v_delta, vsubq_s32(vmovl_s16(v_src0.val[bidx^2]), v_Y0), v_c3);
            v_Cr0 = vshrq_n_s32(vaddq_s32(v_Cr0, v_delta2), yuv_shift);
            int32x4_t v_Cb0 = vmlaq_s32(v_delta, vsubq_s32(vmovl_s16(v_src0.val[bidx]), v_Y0), v_c4);
            v_Cb0 = vshrq_n_s32(vaddq_s32(v_Cb0, v_delta2), yuv_shift);

            v_src0.val[0] = vget_high_s16(v_src16.val[0]);
            v_src0.val[1] = vget_high_s16(v_src16.val[1]);
            v_src0.val[2] = vget_high_s16(v_src16.val[2]);

            int32x4_t v_Y1 = vmlal_s16(vmlal_s16(vmull_s16(v_src0.val[0], v_c0), v_src0.val[1], v_c1), v_src0.val[2], v_c2);
            v_Y1 = vshrq_n_s32(vaddq_s32(v_Y1, v_delta2), yuv_shift);
            int32x4_t v_Cr1 = vmlaq_s32(v_delta, vsubq_s32(vmovl_s16(v_src0.val[bidx^2]), v_Y1), v_c3);
            v_Cr1 = vshrq_n_s32(vaddq_s32(v_Cr1, v_delta2), yuv_shift);
            int32x4_t v_Cb1 = vmlaq_s32(v_delta, vsubq_s32(vmovl_s16(v_src0.val[bidx]), v_Y1), v_c4);
            v_Cb1 = vshrq_n_s32(vaddq_s32(v_Cb1, v_delta2), yuv_shift);

            v_dst.val[0] = vqmovun_s16(vcombine_s16(vqmovn_s32(v_Y0), vqmovn_s32(v_Y1)));
            v_dst.val[1+yuvOrder] = vqmovun_s16(vcombine_s16(vqmovn_s32(v_Cr0), vqmovn_s32(v_Cr1)));
            v_dst.val[2-yuvOrder] = vqmovun_s16(vcombine_s16(vqmovn_s32(v_Cb0), vqmovn_s32(v_Cb1)));

            vst3_u8(dst + i, v_dst);
        }

        for ( ; i < n; i += 3, src += scn)
        {
            int Y = CV_DESCALE(src[0]*C0 + src[1]*C1 + src[2]*C2, yuv_shift);
            int Cr = CV_DESCALE((src[bidx^2] - Y)*C3 + delta, yuv_shift);
            int Cb = CV_DESCALE((src[bidx] - Y)*C4 + delta, yuv_shift);
            dst[i] = saturate_cast<uchar>(Y);
            dst[i+1+yuvOrder] = saturate_cast<uchar>(Cr);
            dst[i+2-yuvOrder] = saturate_cast<uchar>(Cb);
        }
    }
    int srccn, blueIdx, coeffs[5];
    bool isCrCb;
    int16x4_t v_c0, v_c1, v_c2;
    int32x4_t v_c3, v_c4, v_delta, v_delta2;
};

template <>
struct RGB2YCrCb_i<ushort>
{
    typedef ushort channel_type;

    RGB2YCrCb_i(int _srccn, int _blueIdx, bool _isCrCb)
        : srccn(_srccn), blueIdx(_blueIdx), isCrCb(_isCrCb)
    {
        static const int coeffs_crb[] = { R2Y, G2Y, B2Y, YCRI, YCBI };
        static const int coeffs_yuv[] = { R2Y, G2Y, B2Y, R2VI, B2UI };
        memcpy(coeffs, isCrCb ? coeffs_crb : coeffs_yuv, 5*sizeof(coeffs[0]));
        if (blueIdx==0)
            std::swap(coeffs[0], coeffs[2]);

        v_c0 = vdupq_n_s32(coeffs[0]);
        v_c1 = vdupq_n_s32(coeffs[1]);
        v_c2 = vdupq_n_s32(coeffs[2]);
        v_c3 = vdupq_n_s32(coeffs[3]);
        v_c4 = vdupq_n_s32(coeffs[4]);
        v_delta = vdupq_n_s32(ColorChannel<ushort>::half()*(1 << yuv_shift));
        v_delta2 = vdupq_n_s32(1 << (yuv_shift - 1));
    }

    void operator()(const ushort * src, ushort * dst, int n) const
    {
        int scn = srccn, bidx = blueIdx, i = 0;
        int yuvOrder = !isCrCb; //1 if YUV, 0 if YCrCb
        int C0 = coeffs[0], C1 = coeffs[1], C2 = coeffs[2], C3 = coeffs[3], C4 = coeffs[4];
        int delta = ColorChannel<ushort>::half()*(1 << yuv_shift);
        n *= 3;

        for ( ; i <= n - 24; i += 24, src += scn * 8)
        {
            uint16x8x3_t v_src, v_dst;
            int32x4x3_t v_src0;

            if (scn == 3)
                v_src = vld3q_u16(src);
            else
            {
                uint16x8x4_t v_src_ = vld4q_u16(src);
                v_src.val[0] = v_src_.val[0];
                v_src.val[1] = v_src_.val[1];
                v_src.val[2] = v_src_.val[2];
            }

            v_src0.val[0] = vreinterpretq_s32_u32(vmovl_u16(vget_low_u16(v_src.val[0])));
            v_src0.val[1] = vreinterpretq_s32_u32(vmovl_u16(vget_low_u16(v_src.val[1])));
            v_src0.val[2] = vreinterpretq_s32_u32(vmovl_u16(vget_low_u16(v_src.val[2])));

            int32x4_t v_Y0 = vmlaq_s32(vmlaq_s32(vmulq_s32(v_src0.val[0], v_c0), v_src0.val[1], v_c1), v_src0.val[2], v_c2);
            v_Y0 = vshrq_n_s32(vaddq_s32(v_Y0, v_delta2), yuv_shift);
            int32x4_t v_Cr0 = vmlaq_s32(v_delta, vsubq_s32(v_src0.val[bidx^2], v_Y0), v_c3);
            v_Cr0 = vshrq_n_s32(vaddq_s32(v_Cr0, v_delta2), yuv_shift);
            int32x4_t v_Cb0 = vmlaq_s32(v_delta, vsubq_s32(v_src0.val[bidx], v_Y0), v_c4);
            v_Cb0 = vshrq_n_s32(vaddq_s32(v_Cb0, v_delta2), yuv_shift);

            v_src0.val[0] = vreinterpretq_s32_u32(vmovl_u16(vget_high_u16(v_src.val[0])));
            v_src0.val[1] = vreinterpretq_s32_u32(vmovl_u16(vget_high_u16(v_src.val[1])));
            v_src0.val[2] = vreinterpretq_s32_u32(vmovl_u16(vget_high_u16(v_src.val[2])));

            int32x4_t v_Y1 = vmlaq_s32(vmlaq_s32(vmulq_s32(v_src0.val[0], v_c0), v_src0.val[1], v_c1), v_src0.val[2], v_c2);
            v_Y1 = vshrq_n_s32(vaddq_s32(v_Y1, v_delta2), yuv_shift);
            int32x4_t v_Cr1 = vmlaq_s32(v_delta, vsubq_s32(v_src0.val[bidx^2], v_Y1), v_c3);
            v_Cr1 = vshrq_n_s32(vaddq_s32(v_Cr1, v_delta2), yuv_shift);
            int32x4_t v_Cb1 = vmlaq_s32(v_delta, vsubq_s32(v_src0.val[bidx], v_Y1), v_c4);
            v_Cb1 = vshrq_n_s32(vaddq_s32(v_Cb1, v_delta2), yuv_shift);

            v_dst.val[0] = vcombine_u16(vqmovun_s32(v_Y0), vqmovun_s32(v_Y1));
            v_dst.val[1+yuvOrder] = vcombine_u16(vqmovun_s32(v_Cr0), vqmovun_s32(v_Cr1));
            v_dst.val[2-yuvOrder] = vcombine_u16(vqmovun_s32(v_Cb0), vqmovun_s32(v_Cb1));

            vst3q_u16(dst + i, v_dst);
        }

        for ( ; i <= n - 12; i += 12, src += scn * 4)
        {
            uint16x4x3_t v_dst;
            int32x4x3_t v_src0;

            if (scn == 3)
            {
                uint16x4x3_t v_src = vld3_u16(src);
                v_src0.val[0] = vreinterpretq_s32_u32(vmovl_u16(v_src.val[0]));
                v_src0.val[1] = vreinterpretq_s32_u32(vmovl_u16(v_src.val[1]));
                v_src0.val[2] = vreinterpretq_s32_u32(vmovl_u16(v_src.val[2]));
            }
            else
            {
                uint16x4x4_t v_src = vld4_u16(src);
                v_src0.val[0] = vreinterpretq_s32_u32(vmovl_u16(v_src.val[0]));
                v_src0.val[1] = vreinterpretq_s32_u32(vmovl_u16(v_src.val[1]));
                v_src0.val[2] = vreinterpretq_s32_u32(vmovl_u16(v_src.val[2]));
            }

            int32x4_t v_Y = vmlaq_s32(vmlaq_s32(vmulq_s32(v_src0.val[0], v_c0), v_src0.val[1], v_c1), v_src0.val[2], v_c2);
            v_Y = vshrq_n_s32(vaddq_s32(v_Y, v_delta2), yuv_shift);
            int32x4_t v_Cr = vmlaq_s32(v_delta, vsubq_s32(v_src0.val[bidx^2], v_Y), v_c3);
            v_Cr = vshrq_n_s32(vaddq_s32(v_Cr, v_delta2), yuv_shift);
            int32x4_t v_Cb = vmlaq_s32(v_delta, vsubq_s32(v_src0.val[bidx], v_Y), v_c4);
            v_Cb = vshrq_n_s32(vaddq_s32(v_Cb, v_delta2), yuv_shift);

            v_dst.val[0] = vqmovun_s32(v_Y);
            v_dst.val[1+yuvOrder] = vqmovun_s32(v_Cr);
            v_dst.val[2-yuvOrder] = vqmovun_s32(v_Cb);

            vst3_u16(dst + i, v_dst);
        }

        for ( ; i < n; i += 3, src += scn)
        {
            int Y = CV_DESCALE(src[0]*C0 + src[1]*C1 + src[2]*C2, yuv_shift);
            int Cr = CV_DESCALE((src[bidx^2] - Y)*C3 + delta, yuv_shift);
            int Cb = CV_DESCALE((src[bidx] - Y)*C4 + delta, yuv_shift);
            dst[i] = saturate_cast<ushort>(Y);
            dst[i+1+yuvOrder] = saturate_cast<ushort>(Cr);
            dst[i+2-yuvOrder] = saturate_cast<ushort>(Cb);
        }
    }
    int srccn, blueIdx, coeffs[5];
    bool isCrCb;
    int32x4_t v_c0, v_c1, v_c2, v_c3, v_c4, v_delta, v_delta2;
};
```