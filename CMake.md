* [CMake使用简介(for Linux)](http://blog.sina.com.cn/s/blog_602f87700102vdji.html)
* https://github.com/ttroy50/cmake-examples
* [CMake 入门实战](http://www.hahack.com/codes/cmake/)
* [CMAKE的使用](http://www.cnblogs.com/lidabo/p/3974305.html)

* [Effective Modern CMake](https://gist.github.com/mbinna/c61dbb39bca0e4fb7d1f73b0d66a4fd1)
* [More Modern CMake](https://hsf-training.github.io/hsf-training-cmake-webpage/)
* [It's Time To Do CMake Right](https://pabloariasal.github.io/2018/02/19/its-time-to-do-cmake-right/)
* [An Introduction to Modern CMake](https://cliutils.gitlab.io/modern-cmake/)

# compiler

* [How to specify a compiler in CMake?](https://stackoverflow.com/questions/45933732/how-to-specify-a-compiler-in-cmake)
* [How do you set CMAKE_C_COMPILER and CMAKE_CXX_COMPILER for building Assimp for iOS?](https://stackoverflow.com/questions/11588855/how-do-you-set-cmake-c-compiler-and-cmake-cxx-compiler-for-building-assimp-for-i)
* [How to find compiler path automatically in cmake?](https://stackoverflow.com/questions/56230175/how-to-find-compiler-path-automatically-in-cmake)

```
set(CMAKE_C_COMPILER "gcc")
set(CMAKE_CXX_COMPILER "g++")
```

* [How can I make CMake use GCC instead of Clang on Mac OS X?](https://stackoverflow.com/questions/24380456/how-can-i-make-cmake-use-gcc-instead-of-clang-on-mac-os-x)

指定从某一路径中寻找toolchain
```
set(TOOLCHAIN_ROOT "/opt/hisi-linux/x86-arm/arm-hisiv300-linux/bin/")
set(CMAKE_PROGRAM_PATH "/opt/hisi-linux/x86-arm/arm-hisiv300-linux/bin/")
set(GNU_MACHINE "arm-hisiv300-linux-uclibcgnueabi" CACHE STRING "GNU compiler triple")
# set(CMAKE_C_COMPILER  "${TOOLCHAIN_ROOT}${GNU_MACHINE}-gcc")
# set(CMAKE_CXX_COMPILER  "${TOOLCHAIN_ROOT}${GNU_MACHINE}-g++")
# set(CMAKE_LINKER  "${TOOLCHAIN_ROOT}${GNU_MACHINE}-ld")
# set(CMAKE_AR  "${TOOLCHAIN_ROOT}${GNU_MACHINE}-ar")
find_program(CMAKE_C_COMPILER NAMES ${GNU_MACHINE}-gcc)
find_program(CMAKE_CXX_COMPILER NAMES ${GNU_MACHINE}-g++)
find_program(CMAKE_LINKER NAMES ${GNU_MACHINE}-ld)
find_program(CMAKE_AR NAMES ${GNU_MACHINE}-ar)
```
* https://cmake.org/cmake/help/v3.0/command/find_program.html

* [Switching between GCC and Clang/LLVM using CMake](https://stackoverflow.com/questions/7031126/switching-between-gcc-and-clang-llvm-using-cmake)

# linker

* [CMake: use a custom linker](https://stackoverflow.com/questions/1867745/cmake-use-a-custom-linker)

```
cmake -DCMAKE_CXX_FLAGS="-fuse-ld=lld"
```

## `add_link_options`
* [How to add linker flag for libraries with CMake?](https://stackoverflow.com/questions/24532853/how-to-add-linker-flag-for-libraries-with-cmake)

## skip linking
* [cmake: how to define target without linking (compilation only)](https://stackoverflow.com/questions/29634101/cmake-how-to-define-target-without-linking-compilation-only)

```
add_library(dummy OBJECT <source files>)
```


# C++ standard
* [Enabling C++11 And Later In CMake](https://crascit.com/2015/03/28/enabling-cxx11-in-cmake/)

```
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
```

* [How to get CMake to pass either std=c++14/c++1y or c++17/c++1z based on GCC version?](https://stackoverflow.com/questions/42834844/how-to-get-cmake-to-pass-either-std-c14-c1y-or-c17-c1z-based-on-gcc-vers/42842447)

# archieve

* [How do I set the options for CMAKE_AR?](https://stackoverflow.com/questions/5659225/how-do-i-set-the-options-for-cmake-ar)

```
SET(CMAKE_CXX_ARCHIVE_CREATE "<CMAKE_AR> -X -r5 -o <TARGET> <LINK_FLAGS> <OBJECTS>")
SET(CMAKE_C_ARCHIVE_CREATE "<CMAKE_AR> -X -r5 -o <TARGET> <LINK_FLAGS> <OBJECTS>")
```


# CFLAGS
* [CMake 入门/加入编译选项](https://zh.wikibooks.org/zh-cn/CMake_%E5%85%A5%E9%96%80/%E5%8A%A0%E5%85%A5%E7%B7%A8%E8%AD%AF%E9%81%B8%E9%A0%85)

## warnings as errors flag

* [Disable -Werror for one of CMakeLists.txt](https://stackoverflow.com/questions/41182827/disable-werror-for-one-of-cmakelists-txt)
* [disable -Werror ini configure file](https://stackoverflow.com/questions/8132594/disable-werror-ini-configure-file)
* [Quick way to override -Werror flag?](https://stackoverflow.com/questions/11750988/quick-way-to-override-werror-flag)
* [Tutorial: Managing Compiler Warnings with CMake](https://foonathan.net/2018/10/cmake-warnings/)
* [Integrate Clang-Tidy into CMake](https://ortogonal.github.io/cmake-clang-tidy/)

# Check CPU feature flags
* [How to detect sse availability in CMake](https://stackoverflow.com/questions/6901369/how-to-detect-sse-availability-in-cmake)
* https://gitorious.org/vc/vc/blobs/master/cmake/FindSSE.cmake
* https://gitorious.org/vc/vc/blobs/master/cmake/OptimizeForArchitecture.cmake
* https://android.googlesource.com/platform/external/eigen/+/master/CMakeLists.txt
* https://chromium.googlesource.com/external/github.com/google/crc32c/+/1.0.5/CMakeLists.txt
* [What do the flags in /proc/cpuinfo mean?](https://unix.stackexchange.com/questions/43539/what-do-the-flags-in-proc-cpuinfo-mean/43540#43540)
* https://cmake.org/cmake/help/v3.0/command/target_compile_definitions.html
* https://git.networks.imdea.org/nicola_bui/imdeaowl/blob/c1e3a9624be5b74c837a32876b65078482ee3450/cmake/modules/FindSSE.cmake


# `include_directories`
* https://stackoverflow.com/questions/19981534/cmake-include-directories
* https://stackoverflow.com/questions/6921695/how-can-i-build-a-c-project-with-multiple-interdependent-subdirectories
* https://stackoverflow.com/questions/13703647/how-to-properly-add-include-directories-with-cmake

# `target_include_directories`
* [What is the difference between include_directories and target_include_directories in CMake?](https://stackoverflow.com/questions/31969547/what-is-the-difference-between-include-directories-and-target-include-directorie)

## `INTERFACE_INCLUDE_DIRECTORIES`
* https://cmake.org/cmake/help/v3.2/prop_tgt/INTERFACE_INCLUDE_DIRECTORIES.html

# `target_compile_definitions`
* https://cmake.org/cmake/help/latest/command/target_compile_definitions.html
* [cmake的四个命令:add_compile_options、add_definitions、target_compile_definitions、build_command](https://www.cnblogs.com/the-capricornus/p/4766331.html)

# Public VS Private VS Interface
* [cmake：target_** 中的 PUBLIC，PRIVATE，INTERFACE](https://zhuanlan.zhihu.com/p/82244559)
* [CMake: Public VS Private VS Interface](https://leimao.github.io/blog/CMake-Public-Private-Interface/)

# `CMAKE_CURRENT_LIST_DIR` `CMAKE_CURRENT_SOURCE_DIR`
* [Difference between CMAKE_CURRENT_SOURCE_DIR and CMAKE_CURRENT_LIST_DIR](https://stackoverflow.com/questions/15662497/difference-between-cmake-current-source-dir-and-cmake-current-list-dir)

# load flag / LDFLAGS
* https://stackoverflow.com/questions/6077414/cmake-how-to-set-the-ldflags-in-cmakelists-txt

# cross compile
* [CMake Cross Compiling](https://cmake.org/Wiki/CMake_Cross_Compiling)
* [CMake设置arm-linux-gcc交叉编译器](http://blog.sina.com.cn/s/blog_627bb2cf0101ge3r.html)
* [CMake交叉编译配置](http://www.cnblogs.com/rickyk/p/3875334.html)
* https://stackoverflow.com/questions/12844772/how-to-cross-compile-cmake-for-arm-with-cmake
* https://stackoverflow.com/questions/29677974/cmake-cross-compiling-gnu-tools
* [CMake交叉编译](http://zhixinliu.com/2016/02/01/2016-02-01-cmake-cross-compile/)
* [CMake交叉编译](http://blog.csdn.net/samssm/article/details/51479741)

# install
* https://cmake.org/cmake/help/v3.0/command/install.html
* [[7] CMake总结 - 4 INSTALL](https://blog.csdn.net/yangfeng2014/article/details/50638601)

* [How can I install a hierarchy of files using CMake?](https://stackoverflow.com/questions/11096471/how-can-i-install-a-hierarchy-of-files-using-cmake/23766303)

* [How to get the list of files that will be installed when installing a CMake component](https://stackoverflow.com/questions/25904074/how-to-get-the-list-of-files-that-will-be-installed-when-installing-a-cmake-comp)

## `CMAKE_INSTALL_PREFIX`
* [What is cmake equivalent of 'configure --prefix=DIR && make all install '?](https://stackoverflow.com/questions/6003374/what-is-cmake-equivalent-of-configure-prefix-dir-make-all-install)
* [How to use CMAKE_INSTALL_PREFIX](https://stackoverflow.com/questions/6241922/how-to-use-cmake-install-prefix)
* https://cmake.org/cmake/help/v3.0/variable/CMAKE_INSTALL_PREFIX.html
## filter
* [Regex in CMake install command](https://stackoverflow.com/questions/20796048/regex-in-cmake-install-command)
```
cmake_minimum_required(VERSION 2.8)
project(foo)

install(
    DIRECTORY
    "./src"
    DESTINATION
    "include/foo"
    FILES_MATCHING
    PATTERN
    "*.hpp"
)
```

# component
* [For CMake's “install” command, what can the COMPONENT argument do?](https://stackoverflow.com/questions/9190098/for-cmakes-install-command-what-can-the-component-argument-do)
* https://github.com/markeastwood82/nomnoms

* [How to configure project with COMPONENTS in cmake](https://stackoverflow.com/questions/54702582/how-to-configure-project-with-components-in-cmake)
* [Naming convention for components and namespaces in cmake](https://stackoverflow.com/questions/48524359/naming-convention-for-components-and-namespaces-in-cmake)
* [Cmake: Exporting subproject targets to main project](https://stackoverflow.com/questions/36037841/cmake-exporting-subproject-targets-to-main-project)

# string

* https://cmake.org/cmake/help/v3.7/command/string.html

# `STREQUAL`
* [CMake compare to empty string with STREQUAL failed](https://stackoverflow.com/questions/19982340/cmake-compare-to-empty-string-with-strequal-failed?lq=1)
* [CMAKE string comparison fails](https://stackoverflow.com/questions/36087987/cmake-string-comparison-fails)
* [If value not equal in cmake 2.8](https://stackoverflow.com/questions/11741325/if-value-not-equal-in-cmake-2-8)

# regex
* escape `.` by `\\.`

* [CMake: escaping symbols inside a variable, in regular expressions](https://stackoverflow.com/questions/13569660/cmake-escaping-symbols-inside-a-variable-in-regular-expressions)

* [cmake string token inclusion check](https://stackoverflow.com/questions/28532444/cmake-string-token-inclusion-check)

# `get_filename_component`

* https://cmake.org/cmake/help/latest/command/get_filename_component.html
* https://gist.github.com/abravalheri/11214134
* [Get target filename without extension with CMake](https://stackoverflow.com/questions/32676291/get-target-filename-without-extension-with-cmake)

```
get_filename_component(lib_we ${lib_loc} NAME_WE)
```



# test
* [CMake: Project structure with unit tests](https://stackoverflow.com/questions/14446495/cmake-project-structure-with-unit-tests)
* https://cmake.org/Wiki/CMake/Testing_With_CTest

#  `CMAKE_BUILD_TYPE` DEBUG RELEASE
```
mkdir Release
cd Release
cmake -DCMAKE_BUILD_TYPE=Release ..
make


mkdir Debug
cd Debug
cmake -DCMAKE_BUILD_TYPE=Debug ..
make
```

* [What are CMAKE_BUILD_TYPE: Debug, Release, RelWithDebInfo and MinSizeRel?](https://stackoverflow.com/questions/48754619/what-are-cmake-build-type-debug-release-relwithdebinfo-and-minsizerel/48755129)

```
1. Release: `-O3 -DNDEBUG`
2. Debug: `-O0 -g`
3. RelWithDebInfo: `-O2 -g -DNDEBUG`
4. MinSizeRel: `-Os -DNDEBUG`
```


* [Change default value of CMAKE_CXX_FLAGS_DEBUG and friends in CMake](https://stackoverflow.com/questions/28732209/change-default-value-of-cmake-cxx-flags-debug-and-friends-in-cmake)
* [ [Cmake] Setting different compiler flags for Debug vs Release builds ](https://cmake.org/pipermail/cmake/2003-October/004395.html)
* [Debug vs Release in CMAKE](https://stackoverflow.com/questions/7724569/debug-vs-release-in-cmake)
* [Optimize in CMake by default](https://stackoverflow.com/questions/41361631/optimize-in-cmake-by-default)

* https://devtalk.nvidia.com/default/topic/970117/how-to-using-cmake/
```
LIST(APPEND CUDA_NVCC_FLAGS_RELEASE -DNDEBUG )
LIST(APPEND CUDA_NVCC_FLAGS_RELEASE -O3 )
LIST(APPEND CUDA_NVCC_FLAGS_RELEASE --use_fast_math )
```
* [Building CUDA object files using cmake](https://stackoverflow.com/questions/13073717/building-cuda-object-files-using-cmake)

# `add_definitions`
* https://cmake.org/cmake/help/v3.0/command/add_definitions.html
# `add_compile_options`
* https://cmake.org/cmake/help/v3.12/command/add_compile_options.html
* [Difference between add_compile_options and SET(CMAKE_CXX_FLAGS…)](https://stackoverflow.com/questions/39501481/difference-between-add-compile-options-and-setcmake-cxx-flags)


# `LIBRARY_OUTPUT_NAME`
* https://cmake.org/cmake/help/v3.0/prop_tgt/LIBRARY_OUTPUT_NAME.html
* [How do you rename a library filename in CMake?](https://stackoverflow.com/questions/31038963/how-do-you-rename-a-library-filename-in-cmake)

# `LIST`
* https://cmake.org/cmake/help/v3.0/command/list.html

## filter list
* [How do I exclude a single file from a cmake `file(GLOB … )` pattern?](https://stackoverflow.com/questions/15550777/how-do-i-exclude-a-single-file-from-a-cmake-fileglob-pattern)

```
list(REMOVE_ITEM <list> <value> [<value> ...])
```

```
list(FILTER <list> <INCLUDE|EXCLUDE> REGEX <regular_expression>)
```

# CMP0060: link library with full path
* https://cmake.org/cmake/help/v3.3/policy/CMP0060.html
* [Force CMake to use the full library path](https://stackoverflow.com/questions/33165270/force-cmake-to-use-the-full-library-path)

# `GLOB`

* [Automatically add all files in a folder to a target using CMake?](https://stackoverflow.com/questions/3201154/automatically-add-all-files-in-a-folder-to-a-target-using-cmake)

```
file(GLOB helloworld_SRC
    "*.h"
    "*.cpp"
)

add_executable(helloworld ${helloworld_SRC})
```

# `CONFIGURE_DEPENDS`
* [Is it better to specify source files with GLOB or each file individually in CMake?](https://stackoverflow.com/questions/1027247/is-it-better-to-specify-source-files-with-glob-or-each-file-individually-in-cmak)

# build id
* [CMake save stripped debug information](https://stackoverflow.com/questions/32861480/cmake-save-stripped-debug-information)

# `add_subdirectory`
* [[CMake] list subdirectories from a given folder](https://cmake.org/pipermail/cmake/2011-July/045535.html)
* https://cmake.org/cmake/help/latest/command/subdirs.html
* [CMake : How to get the name of all subdirectories of a directory?](https://stackoverflow.com/questions/7787823/cmake-how-to-get-the-name-of-all-subdirectories-of-a-directory)

```
MACRO(SUBDIRLIST result curdir)
  FILE(GLOB children RELATIVE ${curdir} ${curdir}/*)
  SET(dirlist "")
  FOREACH(child ${children})
    IF(IS_DIRECTORY ${curdir}/${child} AND EXISTS ${curdir}/${child}/CMakeLists.txt)
      LIST(APPEND dirlist ${child})
    ENDIF()
  ENDFOREACH()
  SET(${result} ${dirlist})
ENDMACRO()

SUBDIRLIST(SUBDIRS ${MY_CURRENT_DIR})

FOREACH(subdir ${SUBDIRS})
  ADD_SUBDIRECTORY(${subdir})
ENDFOREACH()
```

# ENV
## RPATH
* [CMake RPATH handling](https://cmake.org/Wiki/CMake_RPATH_handling)

## LD_LIBRARY_PATH
* [Set linker search path for build in CMake](https://stackoverflow.com/questions/35848747/set-linker-search-path-for-build-in-cmake)

# CUDA
* [Building Cross-Platform CUDA Applications with CMake](https://devblogs.nvidia.com/parallelforall/building-cuda-applications-cmake/)
* [cuda_runtime.h error without even including it](http://answers.opencv.org/question/99665/cuda_runtimeh-error-without-even-including-it/)
* [How to let cmake find CUDA](https://stackoverflow.com/questions/19980412/how-to-let-cmake-find-cuda)
* [Building CUDA object files using cmake](https://stackoverflow.com/questions/13073717/building-cuda-object-files-using-cmake)
* https://cmake.org/cmake/help/v3.0/module/FindCUDA.html
* [How to build CUDA programs using CMake](https://codeyarns.com/2013/09/13/how-to-build-cuda-programs-using-cmake/)
* [CMake: how to add cuda to existing project](https://stackoverflow.com/questions/18273760/cmake-how-to-add-cuda-to-existing-project)

-----

* [Building CUDA object files using cmake](https://stackoverflow.com/questions/13073717/building-cuda-object-files-using-cmake)

```
# CMakeLists.txt for G4CU project                                                                                                                                                                          
project(test-cuda-thrust-gdb)

# required cmake version                                                                                                                                                                                   
cmake_minimum_required(VERSION 2.8)

# packages                                                                                                                                                                                                 
find_package(CUDA)

# nvcc flags                                                                                                                                                                                               
set(CUDA_NVCC_FLAGS ${CUDA_NVCC_FLAGS};-gencode arch=compute_20,code=sm_20)

cuda_compile(HELPER_O helper.cu)
cuda_compile(DRIVER_O driver.cu OPTIONS -G)

cuda_add_executable(driver ${HELPER_O} ${DRIVER_O})
```

* [CMake如何编译CUDA(.cu)源文件](https://www.mobibrw.com/2018/10312)


# OpenCV
* [CMake Linking Path](https://stackoverflow.com/questions/20441580/cmake-linking-path)
* [Crosscompiling with cmake for ARM with OpenCV](https://stackoverflow.com/questions/23111123/crosscompiling-with-cmake-for-arm-with-opencv)
* [OpenCV with hard-float support for Android](https://stackoverflow.com/questions/28391685/opencv-with-hard-float-support-for-android)

# C++11
* [How to detect c++11 support of a compiler with cmake](https://stackoverflow.com/questions/10984442/how-to-detect-c11-support-of-a-compiler-with-cmake)


# `message`
* https://cmake.org/cmake/help/v3.0/command/message.html

# multi-line string
* [How to split strings across multiple lines in CMake?](https://stackoverflow.com/questions/7637539/how-to-split-strings-across-multiple-lines-in-cmake)

# `add_custom_command`
* [CMake: How to run a add_custom_command before everything else](https://stackoverflow.com/questions/15972898/cmake-how-to-run-a-add-custom-command-before-everything-else/15973676#15973676)
* [CMake add_custom_command not being run](https://stackoverflow.com/questions/2937128/cmake-add-custom-command-not-being-run/6785560#6785560)
* [Run custom shell script with CMake](https://stackoverflow.com/questions/39960173/run-custom-shell-script-with-cmake)

* [CMake: dependencies between targets and files and custom commands](https://samthursfield.wordpress.com/2015/11/21/cmake-dependencies-between-targets-and-files-and-custom-commands/)

* https://gist.github.com/baiwfg2/39881ba703e9c74e95366ed422641609
* https://gist.github.com/socantre/7ee63133a0a3a08f3990

## clean custom target `ADDITIONAL_MAKE_CLEAN_FILES`

* [clean custom_target](http://cmake.3232098.n2.nabble.com/clean-custom-target-td7594459.html)
* https://cmake.org/cmake/help/v2.8.8/cmake.html#command%3aset_directory_properties

* https://cmake.org/cmake/help/latest/prop_dir/ADDITIONAL_MAKE_CLEAN_FILES.html
* [ADDITIONAL_MAKE_CLEAN_FILES on multiple targets](https://stackoverflow.com/questions/40501523/additional-make-clean-files-on-multiple-targets)

# `pkg-config`
* https://cmake.org/cmake/help/v3.15/module/FindPkgConfig.html
* [What is the proper way to use `pkg-config` from `cmake`?](https://stackoverflow.com/questions/29191855/what-is-the-proper-way-to-use-pkg-config-from-cmake)
* [set PKG_CONFIG_PATH in cmake](https://stackoverflow.com/questions/44487053/set-pkg-config-path-in-cmake?rq=1)

# `configure_file`
* https://cmake.org/cmake/help/latest/command/configure_file.html

# `find_library`
* [cmake - find_library - custom library location](https://stackoverflow.com/questions/12075371/cmake-find-library-custom-library-location)

# `set_source_files_properties`
## `OBJECT_OUTPUTS`
* https://cmake.org/cmake/help/v3.3/prop_sf/OBJECT_OUTPUTS.html
* [Different compile flags for same file in different targets](https://stackoverflow.com/questions/6665887/different-compile-flags-for-same-file-in-different-targets)
* [Creating multiple objects from a single source file using cmake](https://stackoverflow.com/questions/57058329/creating-multiple-objects-from-a-single-source-file-using-cmake/57063927)

# `set_target_properties`
* https://cmake.org/cmake/help/v2.8.10/cmake.html#prop_tgt%3aCOMPILE_DEFINITIONS
* https://cmake.org/cmake/help/v2.8.10/cmake.html#command%3aset_target_properties

* [Disable CMake auto add `lib` prefix when using `add_library`](https://coderwall.com/p/gtcfva/disable-cmake-auto-add-lib-prefix-when-using-add_library)

```
SET_TARGET_PROPERTIES(name PROPERTIES PREFIX "")
```

# `export`
* [cmake simple config file example](https://stackoverflow.com/questions/49857596/cmake-simple-config-file-example)

```
install(TARGETS
        your_target
    EXPORT YourPackageConfig
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)
export(TARGETS
        your_target
    NAMESPACE YourPackage::
    FILE "${CMAKE_CURRENT_BINARY_DIR}/YourPackageConfig.cmake"
)
install(EXPORT
        YourPackageConfig
    DESTINATION "${CMAKE_INSTALL_DATADIR}/YourPackage/cmake"
    NAMESPACE YourPackage::
)
```

* [CMake Exported Lib - Cannot find include/lib paths in client app](https://stackoverflow.com/questions/51431013/cmake-exported-lib-cannot-find-include-lib-paths-in-client-app)

# `CMakePackageConfigHelpers`
* https://cmake.org/cmake/help/latest/module/CMakePackageConfigHelpers.html

# Python
* [Building the CMake Python wheel](https://cmake-python-distributions.readthedocs.io/en/latest/building.html)
* [CMake and distutils](https://bloerg.net/2012/11/10/cmake-and-distutils.html)
* [Build a python package with setup.py in CMake](https://stackoverflow.com/questions/29232614/build-a-python-package-with-setup-py-in-cmake)

# assembly / asm
* https://cmake.org/cmake/help/v3.14/envvar/ASM_DIALECT.html
* https://cmake.org/cmake/help/latest/command/enable_language.html
* https://gitlab.kitware.com/cmake/community/-/wikis/doc/cmake/languages/Assembler

* https://wiki.osdev.org/CMake_Build_System#Building_Assembly_Code

* https://chromium.googlesource.com/external/github.com/DynamoRIO/dynamorio/+/refs/heads/master/make/cpp2asm_support.cmake

## CMAKE_ASM_COMPILER

* https://cmake.org/cmake/help/v3.14/envvar/ASM_DIALECT.html

# language checking
* [Let CMake not detect C++ compiler](https://stackoverflow.com/questions/12023879/let-cmake-not-detect-c-compiler)

```
project(XXX LANGUAGES NONE)
```

* https://github.com/conan-io/conan/pull/4276

# function
* https://cmake.org/cmake/help/latest/command/function.html
* [CMake Functions and Macros](https://asitdhal.medium.com/cmake-functions-and-macros-22293041519f)

## global var
* [How to set the global variable in a function for cmake?](https://stackoverflow.com/questions/10031953/how-to-set-the-global-variable-in-a-function-for-cmake)

```
set_property(GLOBAL PROPERTY source_list_property "${source_list}")
get_property(source_list GLOBAL PROPERTY source_list_property)
```

## cmake_parse_arguments
* https://cmake.org/cmake/help/latest/command/cmake_parse_arguments.html
* [cmake学习之- cmake_parse_arguments](https://www.cnblogs.com/gaox97329498/p/10991449.html)
* [More Modern CMake - Functions in CMake](https://hsf-training.github.io/hsf-training-cmake-webpage/11-functions/index.html)
* [Calling a CMake function: number of arguments](https://stackoverflow.com/questions/57415761/calling-a-cmake-function-number-of-arguments)
* [CMake macro : how to iterate over arguments](https://stackoverflow.com/questions/42682912/cmake-macro-how-to-iterate-over-arguments)
* [cmake_parse_arguments storing empty strings](https://stackoverflow.com/questions/58105230/cmake-parse-arguments-storing-empty-strings)

# Trouble shooting
## Link static library
* Use full path of library

* https://stackoverflow.com/questions/14077611/how-do-i-tell-cmake-to-link-in-a-static-library-in-the-source-directory
* [How to add libraries with relative path via TARGET_LINK_LIBRARIES?](https://stackoverflow.com/questions/33347837/how-to-add-libraries-with-relative-path-via-target-link-libraries)
* [CMake: Convert relative path to absolute path, with build directory as current directory](https://stackoverflow.com/questions/39027269/cmake-convert-relative-path-to-absolute-path-with-build-directory-as-current-d)
* [How do I tell CMake to link in a static library in the source directory?](https://stackoverflow.com/questions/14077611/how-do-i-tell-cmake-to-link-in-a-static-library-in-the-source-directory)

## set_target_properties called with incorrect number of arguments.
* [set_target_properties called with incorrect number of arguments?](https://stackoverflow.com/questions/3221996/set-target-properties-called-with-incorrect-number-of-arguments)
* [Error “set_target_properties called with incorrect number of arguments” when building Blender as Python module on Mac OS X](https://stackoverflow.com/questions/37192723/error-set-target-properties-called-with-incorrect-number-of-arguments-when-bui)

## "/usr/include/opencv-3.1.0-dev/opencv"non-existent path
* [解决"/usr/include/opencv-3.1.0-dev/opencv"non-existent path问题](https://blog.csdn.net/sunyoop/article/details/79940885)

## CUDA nvcc redefinition of argument 'std'
* [CMake 3.x + CUDA - compilation busted](https://stackoverflow.com/questions/34137744/cmake-3-x-cuda-compilation-busted)
```
SET(CUDA_PROPAGATE_HOST_FLAGS OFF)
```

* https://github.com/ComputationalRadiationPhysics/alpaka/pull/189
* [nvcc fatal : redefinition of argument 'compiler-bindir'](https://devtalk.nvidia.com/default/topic/1026540/cuda-setup-and-installation/nvcc-fatal-redefinition-of-argument-compiler-bindir-/)

## `-isystem`
* [-I and -isystem different behaviour when compiling](https://stackoverflow.com/questions/52377652/i-and-isystem-different-behaviour-when-compiling)

```
set_target_properties(my_target
    PROPERTIES
    NO_SYSTEM_FROM_IMPORTED ON
    )
```

* https://cmake.org/cmake/help/v3.0/prop_tgt/NO_SYSTEM_FROM_IMPORTED.html
* [[CMake] Making CMake *not* use -isystem at all](https://cmake.org/pipermail/cmake/2015-December/062166.html)

## All uses of `target_link_libraries` with a target must be either all-keyword or all-plain.
// TODO

```
CMake Error at CMakeLists.txt: (target_link_libraries):                                                                                                                   
  The plain signature for target_link_libraries has already been used with
  the target "".  All uses of target_link_libraries with
  a target must be either all-keyword or all-plain.
```

## CMakeTestCCompiler

```
CMake Error at /arm/tools/gnu/cmake/3.14.3/share/cmake-3.14/Modules/CMakeTestCCompiler.cmake:60 (message):                                                    
  The C compiler
  is not able to compile a simple test program.
```

* [Can I skip cmake compiler tests or avoid “error: unrecognized option '-rdynamic'”](https://stackoverflow.com/questions/10599038/can-i-skip-cmake-compiler-tests-or-avoid-error-unrecognized-option-rdynamic)

```
set(CMAKE_C_COMPILER_WORKS 1)
```

## `add_executable` Cannot find source file

* [Cmake can't find source files where they exists](https://stackoverflow.com/questions/42953465/cmake-cant-find-source-files-where-they-exists)
* [When should I quote CMake variables?](https://stackoverflow.com/questions/35847655/when-should-i-quote-cmake-variables)

* `set(_my_text "A B C")` with `message("${_my_text}")` would give A B C
* `set(_my_list A B C)` with `message("${_my_list}")` would give A;B;C
* `set(_my_list "A" "B" "C")` with `message("${_my_list}")` would give A;B;C
* `set(_my_list "A" "B" "C")` with `message(${_my_list})` would give ABC

## CMake Error: Cannot determine link language for target
* [CMake unable to determine linker language with C++](https://stackoverflow.com/questions/11801186/cmake-unable-to-determine-linker-language-with-c)
* [How do I add objects with a custom extension to a cmake library?](https://stackoverflow.com/questions/25935811/how-do-i-add-objects-with-a-custom-extension-to-a-cmake-library)
* [CMake Error: CMake can not determine linker language for target: myapp](https://stackoverflow.com/questions/31130612/cmake-error-cmake-can-not-determine-linker-language-for-target-myapp)
* [How to add in a CMake project a global file extension (*.pde) to GCC which is treated like C++ code](https://stackoverflow.com/questions/30556429/how-to-add-in-a-cmake-project-a-global-file-extension-pde-to-gcc-which-is-tr)

```
set_source_files_properties(${SOURCE} PROPERTIES LANGUAGE CXX)
```

## change the file extension name of object files
* [How to change CMake object file suffix from default ‘.o’](https://techoverflow.net/2019/06/08/how-to-change-cmake-object-file-suffix-from-default-o/)

```
set(CMAKE_C_OUTPUT_EXTENSION ".rel")
set(CMAKE_CXX_OUTPUT_EXTENSION ".rel")
```

## add compiler macro through CMake argument
* [Passing an argument to CMAKE via command prompt](https://stackoverflow.com/questions/12896988/passing-an-argument-to-cmake-via-command-prompt)
* [How to overwrite macro definition in CMake](https://stackoverflow.com/questions/41866614/how-to-overwrite-macro-definition-in-cmake)
* [How to define a C++ preprocessor macro through the command line with CMake?](https://stackoverflow.com/questions/8564337/how-to-define-a-c-preprocessor-macro-through-the-command-line-with-cmake)
