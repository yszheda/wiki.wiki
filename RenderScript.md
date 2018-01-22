* https://developer.android.com/guide/topics/renderscript/compute.html
* https://stuff.mit.edu/afs/sipb/project/android/docs/guide/topics/renderscript/compute.html


------
* [RenderScript speedup 10x when forcing default CPU implementation](https://stackoverflow.com/questions/37228427/renderscript-speedup-10x-when-forcing-default-cpu-implementation)
* [How to do correct timing of Android RenderScript code on Nvidia Shield](https://stackoverflow.com/questions/37080673/how-to-do-correct-timing-of-android-renderscript-code-on-nvidia-shield)

# NDK
* [NDK中使用RenderScript](http://blog.csdn.net/oDongFangZhiZi/article/details/71439552)
* [RenderScript使用教程（二）](http://blog.csdn.net/oDongFangZhiZi/article/details/71439552)

# floating point
`rs_fp_relaxed`

* https://stackoverflow.com/questions/26275703/how-to-programmatically-set-pragma-in-renderscript

# CNNdroid
* https://github.com/ENCP/CNNdroid
* [CNNdroid+Caffe使用攻略](http://blog.csdn.net/qq_24328101/article/details/58606686)

# Examples
* https://github.com/googlesamples/android-BasicRenderScript
* https://github.com/AlphaBoom/BlurDemo
* [Android : Simple and fast image processing with RenderScript](https://medium.com/@qhutch/android-simple-and-fast-image-processing-with-renderscript-2fa8316273e1)
* [Levels in Renderscript](https://android-developers.googleblog.com/2012/01/levels-in-renderscript.html)
## convolution
* https://github.com/mharkus/Image-Processing-Renderscript-Compute/blob/master/src/com/mlst/imageprocessing/rs/convolution.rs
* https://stackoverflow.com/questions/10090583/how-to-write-a-convolution-multiplication-in-android-renderscript
* [How to write a convolution multiplication in Android Renderscript?](http://techqa.info/programming/question/10090583/how-to-write-a-convolution-multiplication-in-android-renderscript)
* [Sharpen and blur bitmap, convolution using ScriptIntrinsicConvolve3x3](http://android-er.blogspot.sg/2015/02/sharpen-and-blur-bitmap-convolution.html)
* [ScriptIntrincisConvolve3x3: Output-Allocation float4 instead of U8_4?](https://stackoverflow.com/questions/31771281/scriptintrincisconvolve3x3-output-allocation-float4-instead-of-u8-4)
* [android::RSC::ScriptIntrinsicConvolve3x3 Class Reference](http://mobilepearls.com/labs/native-android-api/ndk/docs/renderscript/classandroid_1_1RSC_1_1ScriptIntrinsicConvolve3x3.html)
* [Java Code Examples for android.renderscript.ScriptIntrinsicConvolve3x3](http://www.programcreek.com/java-api-examples/index.php?api=android.renderscript.ScriptIntrinsicConvolve3x3)
* [android.renderscript.ScriptIntrinsicConvolve3x3](http://programtalk.com/java-api-usage-examples/android.renderscript.ScriptIntrinsicConvolve3x3/)
* https://github.com/EE202B/RenderScriptOps/blob/master/app/libs/rsKernels_jni/jni/rsConv.h
* https://github.com/thenewcircle/renderscriptimaging/blob/master/app/src/main/java/com/example/android/renderscriptimaging/image/ImageFilter.java
## rotate
* [Rotate a bitmap using render script android](https://stackoverflow.com/questions/34192748/rotate-a-bitmap-using-render-script-android)
* [Android: rotate image without loading it to memory](https://stackoverflow.com/questions/12044674/android-rotate-image-without-loading-it-to-memory)

```
#pragma version(1)
#pragma rs java_package_name(ua.kulku.rs)

rs_allocation inImage;
int inWidth;
int inHeight;

uchar4 __attribute__ ((kernel)) rotate_90_clockwise (uchar4 in, uint32_t x, uint32_t y) {
    uint32_t inX  = inWidth - 1 - y;
    uint32_t inY = x;
    const uchar4 *out = rsGetElementAt(inImage, inX, inY);
    return *out;
}

uchar4 __attribute__ ((kernel)) rotate_270_clockwise (uchar4 in, uint32_t x, uint32_t y) {
    uint32_t inX = y;
    uint32_t inY = inHeight - 1 - x;

    const uchar4 *out = rsGetElementAt(inImage, inX, inY);
    return *out;
}
```

```
import ua.kulku.rs.ScriptC_rotator;

    public Bitmap rotate(Bitmap bitmap) {
        RenderScript rs = RenderScript.create(mContext);
        ScriptC_rotator script = new ScriptC_rotator(rs);
        script.set_inWidth(bitmap.getWidth());
        script.set_inHeight(bitmap.getHeight());
        Allocation sourceAllocation = Allocation.createFromBitmap(rs, bitmap,
                Allocation.MipmapControl.MIPMAP_NONE,
                Allocation.USAGE_SCRIPT);
        bitmap.recycle();
        script.set_inImage(sourceAllocation);

        int targetHeight = bitmap.getWidth();
        int targetWidth = bitmap.getHeight();
        Bitmap.Config config = bitmap.getConfig();
        Bitmap target = Bitmap.createBitmap(targetWidth, targetHeight, config);
        final Allocation targetAllocation = Allocation.createFromBitmap(rs, target,
                Allocation.MipmapControl.MIPMAP_NONE,
                Allocation.USAGE_SCRIPT);
        script.forEach_rotate_90_clockwise(targetAllocation, targetAllocation);
        targetAllocation.copyTo(target);
        rs.destroy();
        return target;
    }
```

* [Rotate image in RenderScript](https://stackoverflow.com/questions/13361723/rotate-image-in-renderscript)

## FFT
* https://stackoverflow.com/questions/31195653/android-fourier-transform-realtime-renderscript
* https://github.com/nesl/renderScriptFFT
## blur
* [Android ProTips: Blur Images Efficiently using Renderscript](https://medium.com/google-developer-experts/android-protips-blur-images-efficiently-using-renderscript-631d5ccb16fd)
## yuv2rgb

-----------
### buildin intrinsic
* [rsYuvToRGBA](https://developer.android.com/guide/topics/renderscript/reference/rs_convert.html#android_rs:rsYuvToRGBA)

```
float4 rsYuvToRGBA_float4(uchar y, uchar u, uchar v);	
uchar4 rsYuvToRGBA_uchar4(uchar y, uchar u, uchar v);
```

* [ScriptIntrinsicYuvToRGB Document](https://developer.android.com/reference/android/support/v8/renderscript/ScriptIntrinsicYuvToRGB.html)

------------
* [android - Renderscript to convert NV12 yuv to RGB](https://stackoverflow.com/questions/43642111/android-renderscript-to-convert-nv12-yuv-to-rgb)

```
public Bitmap YUV_toRGB(byte[] yuv,int W,int H) {
        RenderScript rs = RenderScript.create(this);
        Type.Builder yuvBlder = new Type.Builder(rs, Element.U8(rs))
                .setX(W).setY(H*3/2);
        Allocation allocIn = Allocation.createTyped(rs,yuvBlder.create(),Allocation.USAGE_SCRIPT);
        Type rgbType = Type.createXY(rs, Element.RGBA_8888(rs), W, H);
        Allocation allocOut = Allocation.createTyped(rs,rgbType,Allocation.USAGE_SCRIPT);

        ScriptC_yuv2rgb scriptC_yuv2rgb = new ScriptC_yuv2rgb(rs);
        allocIn.copyFrom(yuv);
        scriptC_yuv2rgb.set_gW(W);
        scriptC_yuv2rgb.set_gH(H);
        scriptC_yuv2rgb.set_gYUV(allocIn);
        scriptC_yuv2rgb.forEach_YUV2RGB(allocOut);

        Bitmap bmp = Bitmap.createBitmap(W, H, Bitmap.Config.ARGB_8888);
        allocOut.copyTo(bmp);

        allocIn.destroy();
        scriptC_yuv2rgb.destroy();
        return bmp;
    }
```

```
#pragma version(1)
#pragma rs java_package_name(com.example.myexam)
#pragma rs_fp_relaxed

rs_allocation gYUV;
uint32_t gW;
uint32_t gH;

uchar4 __attribute__((kernel)) YUV2RGB(uint32_t x,uint32_t y)
{
    uchar yps = rsGetElementAt_uchar(gYUV, x, y);
    uchar u = rsGetElementAt_uchar(gYUV,(x & ~1),gH + (y>>1));
    uchar v = rsGetElementAt_uchar(gYUV,(x & ~1)+1,gH + (y>>1));
    uchar4 rgb = rsYuvToRGBA_uchar4(yps, u, v);
    return rgb;
}
```

------------
* https://stackoverflow.com/questions/41154500/scriptintrinsicyuvtorgb-or-yuv420-allocation-is-broken
* https://stackoverflow.com/questions/20358803/how-to-use-scriptintrinsicyuvtorgb-converting-byte-yuv-to-byte-rgba
* [人脸识别在Android端的实现](http://blog.ybbz.site/2016/09/03/face-recognition-with-android/)
* [[問題] Android 如何把 RGBA_8888的格式轉成 YUV](https://www.ptt.cc/bbs/AndroidDev/M.1384615407.A.060.html)
* [android如何使用图像作为 Allocation 脚本](http://www.itstrike.cn/Question/43b7220d-b09a-4dea-bd09-d457e5de33e1.html)
* [用 Renderscript 实现高效率的图片模糊效果](http://blog.chengyunfeng.com/?p=596)
* https://stackoverflow.com/questions/43623817/android-yuv-nv12-to-rgb-conversion-with-renderscript
* https://stackoverflow.com/questions/13509360/converting-camera-yuv-data-to-argb-with-renderscript
* [Android : Preview frame, converted from YCbCr_420_SP (NV21) format to RGB render correct picture but in green](http://www.it1me.com/it-answers?id=28798728&ttl=Android+%3A+Preview+frame%2C+converted+from+YCbCr_420_SP+(NV21)+format+to+RGB+render+correct+picture+but+in+green)

```
sp<ScriptIntrinsicYuvToRGB>
```

* http://mobilepearls.com/labs/native-android-api/ndk/docs/renderscript/classandroid_1_1RSC_1_1ScriptIntrinsicYuvToRGB.html
* https://android-developers.googleblog.com/2013/08/renderscript-intrinsics.html
* Example: https://github.com/yigalomer/Yuv2RgbRenderScript/blob/master/src/com/example/yuv2rgbrenderscript/RenderScriptHelper.java

# Trouble-shooting
* https://stackoverflow.com/questions/25082537/android-cant-load-supportv8-renderscript-in-api-17
## cannot find symbol class
* [ScriptC_“name” is not being generated after making a .rs file (in Android Studio with Gradle)](https://stackoverflow.com/questions/24939576/scriptc-name-is-not-being-generated-after-making-a-rs-file-in-android-studio)
* [Android Renderscript with Gradle](https://stackoverflow.com/questions/21836164/android-renderscript-with-gradle/21842839)
* [Can't find ScriptC_saturation in BasicRenderScript Sample](https://stackoverflow.com/questions/21854017/cant-find-scriptc-saturation-in-basicrenderscript-sample)
* [Error with renderscript on android studio 0.2.2](https://stackoverflow.com/questions/17916831/error-with-renderscript-on-android-studio-0-2-2)
## non fatal RS error, rsForEach called with null out allocations
* [rsForEach called with null out allocation](https://stackoverflow.com/questions/24282044/rsforeach-called-with-null-out-allocation)


## Unable to load BLAS lib, ONLY BNNM will be supported
* https://stackoverflow.com/questions/39902119/renderscripts-allocation-output-returns-a-black-bitmap

脚本有runtime error，建议采用`RenderScript.ContextType.DEBUG`排查：
```
RenderScript rs = RenderScript.create(context, RenderScript.ContextType.DEBUG);
```


* 缺少libblasV8.so，见[RenderScript.java源代码]( https://android.googlesource.com/platform/frameworks/support/+/4819862/v8/renderscript/java/src/android/support/v8/renderscript/RenderScript.java)
```
        // For old APIs with dlopen bug, need to load blas lib in Java first.
        // Only try load to blasV8 when the desired API level includes IntrinsicBLAS.
        if (dispatchAPI >= 23) {
            // Enable multi-input kernels only when diapatchAPI is M+.
            rs.mEnableMultiInput = true;
            try {
                System.loadLibrary("blasV8");
            } catch (UnsatisfiedLinkError e) {
                Log.v(LOG_TAG, "Unable to load BLAS lib, ONLY BNNM will be supported: " + e);
            }
        }
```

* [使用RenderScript-v8 报错的问题 couldn't find "librsjni.so"](http://blog.csdn.net/yilylong/article/details/51063861)

## Unable to load libRSSupportIO.so, USAGE_IO not supported
* [My app crashing everytime chashing when using renderscript](https://stackoverflow.com/questions/32317046/my-app-crashing-everytime-chashing-when-using-renderscript)
* [RenderScript - arm64-v8a device can't load any generated ScriptC file, “libRSSupportIO.so” not found](https://stackoverflow.com/questions/44104234/renderscript-arm64-v8a-device-cant-load-any-generated-scriptc-file-librssup)
* [buildToolsVersion 23 Couldn't load libRSSupportIO.so](https://issuetracker.google.com/issues/37069803)