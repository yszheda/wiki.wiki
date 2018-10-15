# Documents
* [ [!]Autotools Mythbuster ](https://autotools.io/index.html)
* [The new guide of the conversation in Autoconf and Make](https://www.edwardrosten.com/code/autoconf/)

* [理解 configure 脚本](https://zhuanlan.zhihu.com/p/32369152)

# Debug / Release Build
* [GNU autotools: Debug/Release targets?](https://stackoverflow.com/questions/4553735/gnu-autotools-debug-release-targets)

```
$ mkdir debug
$ mkdir release
$ cd debug && /path/to/configure --prefix=/dbg \
   CPPFLAGS=-DDEBUG CXXFLAGS="-g -O0" && make && make install
$ cd ../release && /path/to/configure CPPFLAGS=-DNDEBUG && make && make install
```


# `AC_SUBST`
* https://stackoverflow.com/questions/30462230/ac-subst-macro-usage-in-makefile-am-subdirs

# `AC_ARG_ENABLE`
* https://stackoverflow.com/questions/11898782/how-to-conditionally-compile-in-a-autotools-project

# CUDA
* [automake with CUDA/custom language and $(eval) rule creation](https://stackoverflow.com/questions/33895351/automake-with-cuda-custom-language-and-eval-rule-creation)
* [CUDA and autotools configure.ac, makefile.am, ...](https://devtalk.nvidia.com/default/topic/382145/cuda-programming-and-performance/cuda-and-autotools-configure-ac-makefile-am-/2/post/2720300/post/2720300/)

# Trouble-shooting
## You should recreate aclocal.m4 with aclocal and run automake again.

```
aclocal
automake
make
```

* [Intltool: Automake version mismatch](https://askubuntu.com/questions/550824/intltool-automake-version-mismatch)

## configure: error: cannot find install-sh or install.sh in

```
autoreconf -f -i -Wall,no-obsolete
```

* [configure: error: cannot find install-sh or install.sh in . ./.. ./../..](https://www.linuxquestions.org/questions/debian-26/configure-error-cannot-find-install-sh-or-install-sh-in-364870/)