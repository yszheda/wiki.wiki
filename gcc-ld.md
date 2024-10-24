* [Program Library HOWTO](http://tldp.org/HOWTO/Program-Library-HOWTO/shared-libraries.html)
* https://wiki.gentoo.org/wiki/GCC_optimization

* [Recommended compiler and linker flags for GCC](https://developers.redhat.com/blog/2018/03/21/compiler-and-linker-flags-gcc/)

# `-rpath`
* https://gcc.gnu.org/faq.html#rpath
* [How to specify preference of library path?](https://stackoverflow.com/questions/2726993/how-to-specify-preference-of-library-path)

# `-l`
## specified version library
* [How can I force linking with a static library when a shared library of same name is present](https://stackoverflow.com/questions/4500158/how-can-i-force-linking-with-a-static-library-when-a-shared-library-of-same-name)
* [How do you link to a specific version of a shared library in GCC](https://stackoverflow.com/questions/828053/how-do-you-link-to-a-specific-version-of-a-shared-library-in-gcc)

# `-fpermissive`
* https://stackoverflow.com/questions/8843818/what-does-the-fpermissive-flag-do
* https://stackoverflow.com/questions/10932479/in-gcc-how-to-mute-the-fpermissive-warning

# `-fno-rtti`
* [-fno-rtti -fno-exceptions](http://blog.csdn.net/fyfcauc/article/details/39496621)
* [When can compiling c++ without RTTI cause problems?](https://stackoverflow.com/questions/4486609/when-can-compiling-c-without-rtti-cause-problems)


# `--ffast-math`
* [What does gcc's ffast-math actually do?](https://stackoverflow.com/questions/7420665/what-does-gccs-ffast-math-actually-do?rq=1)
* [gcc, simd intrinsics and fast-math concepts](https://stackoverflow.com/questions/4966489/gcc-simd-intrinsics-and-fast-math-concepts?rq=1)

# `-ffp-contract`
* https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html
* [Is floating point expression contraction allowed in C++?](https://stackoverflow.com/questions/49278125/is-floating-point-expression-contraction-allowed-in-c?noredirect=1&lq=1)
* [Difference in gcc -ffp-contract options](https://stackoverflow.com/questions/43352510/difference-in-gcc-ffp-contract-options)
* https://github.com/facebook/hhvm/issues/7594

# `-fPIC`
* [Compilation fails with “relocation R_X86_64_32 against `.rodata.str1.8' can not be used when making a shared object”](https://stackoverflow.com/questions/19364969/compilation-fails-with-relocation-r-x86-64-32-against-rodata-str1-8-can-not)
* [getting error “recompile with -fPIC”](https://superuser.com/questions/557884/getting-error-recompile-with-fpic)
* [how to recompile with -fPIC](https://stackoverflow.com/questions/13812185/how-to-recompile-with-fpic)

# `-rdynamic`
* [How would a loaded library function call a symbol in the main application?](https://stackoverflow.com/questions/392416/how-would-a-loaded-library-function-call-a-symbol-in-the-main-application)


# `-march`
* [gcc Manual: 3.17.16 Intel 386 and AMD x86-64 Options](https://gcc.gnu.org/onlinedocs/gcc-4.8.5/gcc/i386-and-x86-64-Options.html#i386-and-x86-64-Options)

* [How to see which flags -march=native will activate?](https://stackoverflow.com/questions/5470257/how-to-see-which-flags-march-native-will-activate)
```
gcc -march=native -Q --help=target ...
```

```
gcc -march=native -E -v - </dev/null 2>&1 | grep cc1
```

```
gcc -march=native -Q --help=target | grep march
```


* [GCC的参数-march=native是如何获取cpu类型和指令集的？](https://www.zhihu.com/question/20429157)
* https://en.wikipedia.org/wiki/CPUID
* http://www.felixcloutier.com/x86/CPUID.html

* [GCC -march-native slows down threaded code](https://stackoverflow.com/questions/40411390/gcc-march-native-slows-down-threaded-code)

* [C/C++ tip: How to detect the processor type using compiler predefined macros](http://nadeausoftware.com/articles/2012/02/c_c_tip_how_detect_processor_type_using_compiler_predefined_macros)


# `-soname`
* [What is the 'soname' option for building shared libraries for?](https://stackoverflow.com/questions/12637841/what-is-the-soname-option-for-building-shared-libraries-for)
* [How does linker find shared library without SONAME](https://stackoverflow.com/questions/4071962/how-does-linker-find-shared-library-without-soname)


# `--as-needed`
* https://people.debian.org/~vorlon/dependency-hell/

* [Weak-linking vs “--as-needed”](https://stackoverflow.com/questions/44967115/weak-linking-vs-as-needed)
* [Project:Quality Assurance/As-needed](https://wiki.gentoo.org/wiki/Project:Quality_Assurance/As-needed)

```
(in this case libm is considered before the object files and discarded independently from the content of the two.)
$ gcc -Wl,--as-needed -lm someunit1.o someunit2.o -o program

(this is the correct linking order to get libm linked only if needed.)
$ gcc -Wl,--as-needed someunit1.o someunit2.o -lm -o program
```

* [Why ––as–needed doesn’t work as expected for your libraries on your autotools project](https://sigquit.wordpress.com/2011/02/16/why-asneeded-doesnt-work-as-expected-for-your-libraries-on-your-autotools-project/)
* https://www.wireshark.org/lists/wireshark-dev/201601/msg00122.html
* https://stackoverflow.com/questions/11055569/linking-with-dynamic-library-with-dependencies

* `--allow-shlib-undefined`: [linker --as-needed flag not pruning libraries](https://stackoverflow.com/questions/23550638/linker-as-needed-flag-not-pruning-libraries)
* [Why am I getting a gcc “undefined reference” error trying to create shared objects?](https://stackoverflow.com/questions/8140494/why-am-i-getting-a-gcc-undefined-reference-error-trying-to-create-shared-objec)


* [Relationship between –as-needed and –no-undefined – Part 1: what do they do?](https://flameeyes.blog/2008/11/19/relationship-between-as-needed-and-no-undefined-part-1-what-do-they-do/)
* [A softer –as-needed](https://flameeyes.blog/2009/02/07/a-softer-as-needed/)

IMPORTANT!
* [Wiki » Overlinking issues in packaging](https://wiki.mageia.org/en/Overlinking_issues_in_packaging)
* [Wiki » Underlinking issues in packaging](https://wiki.mageia.org/en/Underlinking_issues_in_packaging)

* [openmandriva wiki: Underlinking](https://wiki.openmandriva.org/en/Underlinking)
* [openmandriva wiki: Underlinking issues in packaging](https://wiki.openmandriva.org/en/Underlinking_issues_in_packaging)
* [Overlinking issues in packaging](https://wiki.openmandriva.org/en/Overlinking_issues_in_packaging)


* [possible freetype transition; improved library handling needed for all C/C++ packages](https://lists.debian.org/debian-devel-announce/2005/11/msg00016.html)


# `-Wl,--no-undefined` / `-Wl,-z,defs`
* [Recommended compiler and linker flags for GCC](https://developers.redhat.com/blog/2018/03/21/compiler-and-linker-flags-gcc/)

# `-Wpedantic`
* https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html
* [g++ compiling C++11 using -Wpedantic option: Is there an option to disable only the warning about unnamed structs?](https://stackoverflow.com/questions/24114740/g-compiling-c11-using-wpedantic-option-is-there-an-option-to-disable-only)

# `-save-temps`
* https://renenyffenegger.ch/notes/development/languages/C-C-plus-plus/GCC/options/save-temps/index
* [gcc with parameters "-S -save-temps" puts intermediate files in current directory](https://stackoverflow.com/questions/2165079/gcc-with-parameters-s-save-temps-puts-intermediate-files-in-current-director)

# `-Winconsistent-missing-override` / `-Wsuggest-override`
* [xcode 7 how to suppress warning "overrides a member function but is not marked 'override'"](https://stackoverflow.com/questions/32626171/xcode-7-how-to-suppress-warning-overrides-a-member-function-but-is-not-marked)
* [[Bug 84695](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=84695) - Missed opportunity to issue warning about override [-Winconsistent-missing-override]](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=84695)
* [Requiring virtual function overrides to use override keyword](https://stackoverflow.com/questions/29145476/requiring-virtual-function-overrides-to-use-override-keyword)
* https://clang.llvm.org/extra/clang-tidy/checks/modernize/use-override.html

# [clang] `-Wrange-loop-analysis` `-Wrange-loop-construct` `-Wrange-loop-bind-reference`
* https://clang.llvm.org/docs/DiagnosticsReference.html#wrange-loop-analysis
* [-Wrange-loop-analysis](https://huixie90.github.io/wrange-loop-analysis/)
* [Why does Clang’s -Wrange-loop-analysis warn at a for loop with a std::string_view variable? Isn’t std::string_view a reference?](https://stackoverflow.com/questions/71665376/why-does-clang-s-wrange-loop-analysis-warn-at-a-for-loop-with-a-stdstring-vie)
* [What is clang's 'range-loop-analysis' diagnostic about?](https://stackoverflow.com/questions/50066139/what-is-clangs-range-loop-analysis-diagnostic-about)
* [-Wrange-loop-bind-reference and auto&&](https://quuxplusone.github.io/blog/2020/08/26/wrange-loop-analysis/)

## Trouble-shooting: undefined reference
* https://bugs.gentoo.org/234710
* https://github.com/dealii/dealii/issues/1889
* https://github.com/awslabs/pidgin-chime/issues/23
* [UNDEFINED REFERENCE TO “FUNCTION NAME”](https://blog.cryptomilk.org/2009/08/24/undefined-reference-to-function/)
* https://sft.its.cern.ch/jira/browse/ROOT-3934


-------

# `__cpuinit`
* [significance of __cpuinit and modpost warnings related to it](https://stackoverflow.com/questions/19655538/significance-of-cpuinit-and-modpost-warnings-related-to-it)

# `__PRETTY_FUNCTION__`
* [What's the difference between __PRETTY_FUNCTION__, __FUNCTION__, __func__?](https://stackoverflow.com/questions/4384765/whats-the-difference-between-pretty-function-function-func)

# GCC Inline Assembly
* https://gcc.gnu.org/onlinedocs/gcc/Extended-Asm.html

# Trouble-shooting
## cstdlib : fatal error: stdlib.h: No such file or directory
* [-isystem on a system include directory causes errors](https://stackoverflow.com/questions/37218953/isystem-on-a-system-include-directory-causes-errors)

* https://github.com/machinekit/QtQuickVcp/issues/278
* https://github.com/OxfordSKA/OSKAR/issues/10
* [75:15: fatal error: stdlib.h: No such file or directory #include_next <stdlib.h>](https://stackoverflow.com/questions/51350998/7515-fatal-error-stdlib-h-no-such-file-or-directory-include-next-stdlib-h)