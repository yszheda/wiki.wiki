* [Linux x86 Program Start Up or - How the heck do we get to main()?](http://dbp-consulting.com/tutorials/debugging/linuxProgramStartup.html)

* [Beginner's Guide to Linkers](http://www.lurklurk.org/linkers/linkers.html)

* [Program Library HOWTO](http://tldp.org/HOWTO/Program-Library-HOWTO/shared-libraries.html)

* [Detour: Dynamic linking on Linux without Libc](https://github.com/graphitemaster/detour)

-----

* ***[[Advanced C and CPP Compiling Notes]]***

-----

// TODO

* [Where do executables look for shared objects at runtime?](https://unix.stackexchange.com/questions/22926/where-do-executables-look-for-shared-objects-at-runtime)

* [Better understanding Linux secondary dependencies solving with examples](http://www.kaizou.org/2015/01/linux-libraries/)

# ELF

---

## [How programs get run: ELF binaries](https://lwn.net/Articles/631631/)

### The ELF format

An ELF file for an executable program (rather than a shared library or an object file) must always contain a [program header table](http://www.sco.com/developers/gabi/latest/ch5.pheader.html) near the start of the file.

The kernel only really cares about three types of program header entries:
1. `PT_LOAD`: areas of the new program's running memory (code, data sections and the size of a BSS section).
1. `PT_INTERP`: run-time linker needed to assemble the complete program.
1. `PT_GNU_STACK`: whether the program's stack should be made executable or not.

### Processing ELF binaries

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/2fca2fe8-eb07-4241-ae8f-2101bbe58d03" />

### Populating the stack: the auxiliary vector, environment and arguments

<img width="100%" alt="WXWorkCapture_17618095373206" src="https://github.com/user-attachments/assets/2c53b413-6681-48de-8626-c0827491be74" />

the ELF auxiliary vector:
* `AT_ENTRY`: the entry point for the text segment, i.e. where program execution should start.
* `AT_EXECFN`: the location of the program filename that was pushed as the very first thing on the stack.

https://aeb.win.tue.nl/linux/hh/stack-layout.html

### Dynamically linked programs

### Compatibility with other architectures


---

# version

* [Linking with multiple versions of a library](https://stackoverflow.com/questions/3232822/linking-with-multiple-versions-of-a-library)
* [Version numbers in shared object files](https://stackoverflow.com/questions/5760111/version-numbers-in-shared-object-files)
* [7.2 Libtool’s versioning system](https://www.gnu.org/software/libtool/manual/html_node/Libtool-versioning.html)

# Position Independent Code (`PIC`)
* [Position Independent Code and x86-64 libraries](https://www.technovelty.org/c/position-independent-code-and-x86-64-libraries.html)

# Address space layout randomization (ASLR) / Position-independent executable (`PIE`)
* https://en.wikipedia.org/wiki/Address_space_layout_randomization
* [What is the -fPIE option for position-independent executables in gcc and ld?
](https://stackoverflow.com/questions/2463150/what-is-the-fpie-option-for-position-independent-executables-in-gcc-and-ld)

# linker
## gold
* https://en.wikipedia.org/wiki/Gold_(linker)
* [Replacing ld with gold - any experience?](https://stackoverflow.com/questions/3476093/replacing-ld-with-gold-any-experience)

## lld
* [Is the lld linker a drop-in replacement for ld and gold?](https://stackoverflow.com/questions/29361801/is-the-lld-linker-a-drop-in-replacement-for-ld-and-gold)

# Loader
* [Understanding ld-linux.so.2](https://www.cs.virginia.edu/~dww4s/articles/ld_linux.html)

# `prelink`
* https://en.wikipedia.org/wiki/Prelink
* [动态库优化——Prelink（预连接）技术](http://blog.csdn.net/jxgz_leo/article/details/52870225)

# LD_PRELOAD #
* http://yurichev.com/mirrors/LD_PRELOAD/lca2009.pdf
* http://lilydjwg.is-programmer.com/2011/6/26/use-ld_preload-to-redirect-file-read-and-write.27558.html
* https://security.stackexchange.com/questions/63599/is-there-any-way-to-block-ld-preload-and-ld-library-path-on-linux

# ldconfig #
* http://www.cnblogs.com/lwm-1988/archive/2012/05/28/2520725.html

# `ldd`
* [Hierarchical ldd(1)](https://stackoverflow.com/questions/1488527/hierarchical-ldd1)
* [How to find out the dynamic libraries executables loads when run?](https://unix.stackexchange.com/questions/120015/how-to-find-out-the-dynamic-libraries-executables-loads-when-run)

# `LD_LIBRARY_PATH`
* [LD_LIBRARY_PATH considered harmful](https://gms.tf/ld_library_path-considered-harmful.html)


# static library
* [How can I force linking with a static library when a shared library of same name is present](https://stackoverflow.com/questions/4500158/how-can-i-force-linking-with-a-static-library-when-a-shared-library-of-same-name)

```
g++ -o main main.cpp -Wl,-Bstatic -lmath -Wl,-Bdynamic
```

```
g++ -o main main.cpp -l:libmath.a
```

# glibc version
* [How to check glibc version on Linux](http://ask.xmodulo.com/check-glibc-version-linux.html)

# symbols in lib
* [How do i find out what all symbols are exported from a shared object?](https://stackoverflow.com/questions/1237575/how-do-i-find-out-what-all-symbols-are-exported-from-a-shared-object)
* [Find where is a shared library symbol defined on a live system / list all symbols exported on a system](https://unix.stackexchange.com/questions/103744/find-where-is-a-shared-library-symbol-defined-on-a-live-system-list-all-symbol)

```
nm -g /usr/lib/blah.a
readelf -Ws /usr/lib/blah.so
```

```
scanelf -l -s _ZN6Kopete6Global10PropertiesC2Ev | grep _ZN6Kopete6Global10PropertiesC2Ev
```

# exit / `atexit` / `__run_exit_handlers`
* [What would you use an exit handler for?](https://stackoverflow.com/questions/7262300/what-would-you-use-an-exit-handler-for)
* [When is a function registered with atexit() called](https://stackoverflow.com/questions/13586451/when-is-a-function-registered-with-atexit-called)

# `dlopen` / `dlclose`
* https://linux.die.net/man/3/dlopen

* [C++: dlclose doesn't unload the shared library](https://stackoverflow.com/questions/8792363/c-dlclose-doesnt-unload-the-shared-library)
* [Preventing a DLL (or shared library) from being unloaded](https://forums.ni.com/t5/LabVIEW/Preventing-a-DLL-or-shared-library-from-being-unloaded/td-p/2167886)

* [What exactly does `-rdynamic` do and when exactly is it needed?](https://stackoverflow.com/questions/36692315/what-exactly-does-rdynamic-do-and-when-exactly-is-it-needed)

* http://www.tldp.org/HOWTO/Program-Library-HOWTO/dl-libraries.html

* [What is the use of _start() in C?](https://stackoverflow.com/questions/29694564/what-is-the-use-of-start-in-c)
* [Compiling without libc](https://stackoverflow.com/questions/2548486/compiling-without-libc)
* [A Whirlwind Tutorial on Creating Really Teensy ELF Executables for Linux](http://www.muppetlabs.com/~breadbox/software/tiny/teensy.html)

# `ar` / `ranlib`

* [ar, ranlib, ld issue](http://hungmingwu-blog.logdown.com/posts/14285-ar-ranlib-ld-issue)

# Trouble shooting
## failed to map segment from shared object: Operation not permitted

## restore `/lib64/ld-linux-x86-64.so`
* [CentOS 7 /lib64被重命名后的解决](https://www.linuxidc.com/Linux/2017-01/139826.htm)
* [How to recover after deleting the symbolic link libc.so.6?](https://stackoverflow.com/questions/12249547/how-to-recover-after-deleting-the-symbolic-link-libc-so-6)
* [What is /lib64/ld-linux-x86-64.so.2 and why can it be used to execute file?](https://unix.stackexchange.com/questions/400621/what-is-lib64-ld-linux-x86-64-so-2-and-why-can-it-be-used-to-execute-file)

## `-l:`
* https://github.com/ros/catkin/issues/694

# unrecognized relocation 0x2a in section text
* [unable to compile: unrecognized relocation 0x2a in section text](https://stackoverflow.com/questions/52737698/unable-to-compile-unrecognized-relocation-0x2a-in-section-text)
* [Unable to compile: unrecognized relocation](https://stackoverflow.com/questions/46058050/unable-to-compile-unrecognized-relocation)