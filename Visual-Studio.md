# MSBuild
* [透過 MSBuild 在 Visual Studio Code 編輯/執行 C/C++](https://kw0006667.wordpress.com/2017/01/31/%E9%80%8F%E9%81%8E-msbuild-%E5%9C%A8-visual-studio-code-%E7%B7%A8%E8%BC%AF%E5%9F%B7%E8%A1%8C-cc/)
* [演练：从头开始创建 MSBuild 项目文件](https://msdn.microsoft.com/zh-cn/library/dd576348.aspx)
* [演练：使用 MSBuild](https://msdn.microsoft.com/zh-cn/library/dd393573.aspx)
* https://stackoverflow.com/questions/498106/how-do-i-compile-a-visual-studio-project-from-the-command-line

# Debug
* [How do you use the Immediate Window in Visual Studio?](https://stackoverflow.com/questions/794255/how-do-you-use-the-immediate-window-in-visual-studio)

# Profile
* [Beginners Guide to Performance Profiling](https://msdn.microsoft.com/en-us/library/ms182372.aspx)
* [使用Profiler分析程序性能](http://blog.zhaojie.me/2009/12/profiler-sampling.html)
* [使用Visual Studio Profiler分析程序性能](http://blog.csdn.net/huyiyang2010/article/details/5935522)

# macro
* [Visual Studio - Where to define custom path macros?](https://stackoverflow.com/questions/4710084/visual-studio-where-to-define-custom-path-macros)
## `_DEBUG`
* https://stackoverflow.com/questions/2290509/debug-vs-ndebug

# `#pragma region`
* [MSDN: region, endregion](https://msdn.microsoft.com/en-us/library/b6xkz944.aspx)
* [今天学习C# 居然发现C++也有 Region](http://www.cppblog.com/lijiakxl/archive/2009/09/03/95181.html)

# Trouble-shooting
## C4430
* [Compiler Warning C4430](https://msdn.microsoft.com/en-us/library/ms173696.aspx)
* [缺少类型说明符 - 假定为 int。注意: C++ 不支持默认 int---->解决方法](http://blog.csdn.net/aa4790139/article/details/8235823)
## VS Error: C2064
```cpp
std::forward<decltype(func)>(func)(std::forward<Args>(args)...);
```

Error when `func` is declared as `extern "C"`

* https://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=ZH-CN&k=k(C2064)&rd=true

### template function in extern "C" function
* [Calling function template specialization using C calling conventions](https://stackoverflow.com/questions/5589381/calling-function-template-specialization-using-c-calling-conventions)
* [How to make a function with C-linkage from template?](https://stackoverflow.com/questions/26174510/how-to-make-a-function-with-c-linkage-from-template)
* [Why can't templates be within extern “C” blocks?](https://stackoverflow.com/questions/4877705/why-cant-templates-be-within-extern-c-blocks)

### linkage specification is not allowed (extern "c")
* https://stackoverflow.com/questions/20139642/c2732-linkage-specification-error

## fatal error LNK1104: cannot open file
Turn off anti-virus process.

* [LINK : fatal error LNK1104: cannot open file 'D:\…\MyProj.exe'](https://stackoverflow.com/questions/3906404/link-fatal-error-lnk1104-cannot-open-file-d-myproj-exe)
* [Where is the toggle to turn on Application Experience Service?](https://social.msdn.microsoft.com/Forums/windowsdesktop/en-US/6c125c71-a98c-446d-8c36-bda898477a92/where-is-the-toggle-to-turn-on-application-experience-service?forum=windowsgeneraldevelopmentissues)
* [How to: Debug .NET Framework Source](https://msdn.microsoft.com/en-us/library/cc667410.aspx)