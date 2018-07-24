* [Linux x86 Program Start Up or - How the heck do we get to main()?](http://dbp-consulting.com/tutorials/debugging/linuxProgramStartup.html)

* [Beginner's Guide to Linkers](http://www.lurklurk.org/linkers/linkers.html)

-----

# Advanced C and C++ Compiling
## Chap.2 Simple Program Lifetime Stages
### Executable File Properties
* crt0 is the “plain vanilla” entry point, the first part of program code that gets executed under the control of kernel.
* crt1 is the more modern startup routine with support for tasks to be completed before the main function gets executed and after the program terminates.

## Chap.3 Program Execution Stages
### Kernel Role
Regardless of which particular exec-type function is chosen, each of them ultimately makes a call to the `sys_execve` function, which starts the actual job of executing the program.
The immediate next step (which happens in function `search_binary_handler` (file `fs/exec.c`) is to identify the
executable format. In addition to supporting the most recent ELF binary executable format, Linux provides backwards
compatibility by supporting several other binary formats. If the ELF format is identified, the focus of action moves into
the `load_elf_binary` function (file `fs/binfmt_elf.c`).

### Executing Program Entry Point
#### The Loader Finds the Entry Point
> After loading the program (i.e. preparing the program blueprint and copying the necessary sections to the memory for
its execution), the loader takes a quick look at the value of e_entry field from the ELF header. This value contains the
program memory address from which the execution will start.
> Disassembling the executable binary file typically shows that the e_entry value carries nothing less than the first
address of the code (`.text`) section. Coincidentally, this program memory address typically denotes the origin of the
`_start` function.
#### The Role of `__libc_start_main( )` Function
* Starts up the program’s threading.
* Calls the `_init()` function, which performs initializations required to be completed before the `main()` function starts.
The GCC compiler through the `__attribute__ ((constructor))` keyword supports custom design of the routines you may want to be completed before your program starts.
* Registers the `_fini()` and `_rtld_fini()` functions to be called to cleanup after the program terminates. Typically, the action of `_fini()` is inverse to the actions of the `_init()` function.
The GCC compiler, through the `__attribute__ ((destructor))` keyword, supports custom design of the routines you may want to complete before your program starts.
#### Functions Calling Conventions
* [“Calling Conventions Demystified” by Nemanja Trifunovic](www.codeproject.com/Articles/1388/Calling-Conventions-Demystified)
* [The History of Calling Conventions](http://blogs.msdn.com/b/oldnewthing/archive/2004/01/02/47184.aspx)

## Chap.4 The Impact of Reusing Concept

## Chap.5 Working with Static Libraries
### Specific Rules of Linking Static Libraries
Linking static libraries in Linux adheres to the following set of rules:
* Linking static libraries happens sequentially, one static library by one.
* Linking static libraries starts from the last static library on the list of static libraries passed to the linker (from command line or through the makefile), and goes backwards, toward the first library on the list.
* The linker searches the static libraries in detail, and of all the object files contained in the static library it links in only the object file, which contains symbols that are really needed by the client binary.
### Static Libraries Issues on 64-bit Linux
* Linking the static library into the executable does not differ from doing the same thing on 32-bit Linux.
* However, linking the static library into the shared library requires that the static library be built with either the `-fPIC` compiler flag (suggested by the compiler’s error printout) or with the `-mcmodel=large` compiler flag.
The truth is that the use of `-fPIC` flag is not the decisive factor of whether the static or dynamic library will be created; it is the `-shared` linker flag.


## Chap.6 Designing Dynamic Libraries: Basics
### Static Initialization Order Fiasco
* SOLUTION 1: Provide the custom implementation of the `_init()` method, a standard method called immediately when the dynamic library is loaded, in which a class static method instantiates the object, thus forcing initialization by the construction. Consequently, the custom implementation of the standard `_fini()`, a standard method called immediately before the dynamic library is unloaded, may be provided in which the object deallocation may be completed.
* SOLUTION 2: Replace direct access to such object with a call to a custom function. Such function will contain a static instance of the C++ class, and will return the reference to it. Before the first access, a variable declared static will be constructed, ensuring that its initialization will happen before the first actual call. The GNU compiler as well as the C++11 standard guarantees that this solution is thread safe.
### Designing the Application Binary Interface
#### Guideline #1: Implement the Dynamic Library ABI as a Set of C-style Functions
#### Guideline #2: Provide the Header File Carrying the Complete ABI Declaration
#### Guideline #3: Use Widely-Supported Standard C Keywords
#### Guideline #4: Use a Class Factory Mechanism (C++) or Module (C)
#### Guideline #5: Export Only the Really Important Symbols
#### Guideline #6: Use Namespaces to Avoid Symbol Naming Collision
### Exporting the Linux Dynamic Library Symbols
#### The Symbol Export Control at Build Time
1. (affecting the whole body of code)
```
-fvisibility compiler flag
```
2. (affecting individual symbols only)
```
__attribute__ ((visibility("<default | hidden>")))
```
3. (affecting individual symbols or a group of symbols)
```
#pragma GCC visibility [push | pop]
```
### --no-undefined Linker Flag
> Passing the `--no-undefined` flag to the `gcc` linker will result with the unsuccessful build if each and every symbol
is not resolved at build time. This way, the Linux default of tolerating the presence of unresolved symbols is effectively
reverted into the Windows-like strict criteria.
```
$ gcc -fPIC <source files> -l <libraries> -Wl,--no-undefined -o <shlib output filename>
```
## Chap.7 Locating the Libraries
### Build Time Library Location Rules
```
$ gcc -shared <list of object files> -Wl,-soname,libfoo.so.1 -o libfoo.so.1.0.0
```
### Linux Runtime Dynamic Library Location Rules
#### Preloaded Libraries
* By setting the `LD_PRELOAD` environment variable.
* Through the `/etc/ld.so.preload` file.
#### `rpath`
> Nowadays, both `rpath` and `runpath` are available, but `runpath` is given higher regard in the runtime search
priority list. Only in the absence of its younger sibling `runpath` (`DT_RUNPATH` field), the `rpath` (`DT_RPATH` field) remains the search path information of the highest priority for the Linux loader. If, however, the `runpath` (`DT_RUNPATH`) field of the ELF binary is non-empty, the `rpath` is ignored.

```
$ gcc -Wl,-R/home/milan/projects/ -lmilanlibrary
```

```
$ export LD_RUN_PATH=/home/milan/projects:$LD_RUN_PATH
```

> Finally, the `rpath` of the binary may be modified after the fact, by running the `chrpath` utility program. One
notable drawback of the chrpath is that it can’t modify the `rpath` beyond its already existing string length. More
precisely, `chrpath` can modify and delete/empty the `DT_RPATH` field, but cannot insert it or extend it to a longer string.
>
> The way to examine the binary file for the value of the `DT_RPATH` field is to examine the binary’s ELF header (such
as running `readelf -d` or `objdump -f`).

#### `LD_LIBRARY_PATH` Environment Variable
> When the `rpath` (`DT_RPATH`) value is not set, this path supplied this way is used as the highest priority search
path information.

#### `runpath`

```
# -Wl: prefix required when invoking linker indirectly, through gcc instead of directly invoking ld
# -R: run path linker flag
# --enable-new-dtags: both rpath and runpath set to the same string value
$ gcc -Wl,-R /home/milan/projects/ -Wl,--enable-new-dtags -lmilanlibrary
```

```
$ patchelf --set-rpath <one or more paths> <executable>
```

#### [ldconfig](http://linux.die.net/man/8/ldconfig) Cache
#### The Default Library Paths (`/lib` and `/usr/lib`)
> Please notice that the path `/usr/local/lib` does _not_ belong to this category.

#### Priority Scheme Summary
* http://linux.die.net/man/1/ld

> When `RUNPATH` field is specified (i.e. `DT_RUNPATH` is non-empty)
> 1. `LD_LIBRARY_PATH`
> 2. `runpath` (`DT_RUNPATH` field)
> 3. `ld.so.cache`
> 4. default library paths (`/lib` and `/usr/lib`)

> In the absence of `RUNPATH` (i.e. `DT_RUNPATH` is empty string)
> 1. `RPATH` of the loaded binary, followed by the `RPATH` of the binary, which loads it all the way up to either the executable or the dynamic library which loads all of them
> 2. `LD_LIBRARY_PATH`
> 3. `ld.so.cache`
> 4. default library paths (`/lib` and `/usr/lib`)


### Windows Runtime Dynamic Library Location Rules
* http://msdn.microsoft.com/en-us/library/windows/desktop/ms682586(v=vs.85).aspx

> The Windows runtime dynamic library search priority schemes:
> * The Windows Store applications (Windows 8) have the different set of rules than the Windows Desktop Applications.
> * Whether the DLL of the same name is already loaded in the memory.
> * Whether the DLL belongs to the group of known DLLs for the given version of Windows OS.

## Chap.8 Designing Dynamic Libraries: Advanced Topics
#### Which Symbols Are Likely to Suffer from Address Translation?
> It is almost a no-brainer that the functions and variables declared `static` (in the C language sense, as in relevant only for the file in which they reside) are out of danger. Indeed, since only the nearby instructions need to access these
symbols, all the accesses can be implemented by supplying the relative address offsets.
> In fact, _only the functions and variables whose symbols are exported by the dynamic library_ are guaranteed
to suffer from the negative effects of the address translation. In fact, when the linker knows that a certain symbol
is exported, it implements all the accesses via the absolute addresses. The address translation then renders such
instructions unusable.

### Linker-Loader Coordination
> In general, the exchange of information between the linker and the loader happens through the specific `.rel.dyn`
section inserted by the linker into the body of the binary.

### Linker-Loader Coordination Implementation Techniques
#### Load Time Relocation (LTR)

#### Position Independent Code (PIC)
> The special twist in the solution is that the symbol addresses are kept in a so-called **global offset table (GOT)**
for which the linker reserves a dedicated `.got` section. The distance between the `.text` section and `.got` section is
constant and known at link time.

#### Lazy Binding

## Chap.9 Handling Duplicate Symbols When Linking In Dynamic Libraries
### Location, Location, Location: Code Priority Zoning Rules
#### First Level Priority Symbols: Client Binary Symbols
#### Second Level Priority Symbols: Dynamic Library Visible Symbols
#### Third Level Priority (Unprioritized, Noncompeting) Symbols

// TODO

### Interesting Scenario: Singleton in Static Library
// TODO

> The ultimate solution to the problem would be to host the singleton class in a dynamic library.

## Chap.10 Dynamic Libraries Versioning
### Gradation of Versions and their Impact on Backwards Compatibility
#### Major Version Code Changes
* A substantial change in provided runtime functionality, such as the complete elimination of a previously supported feature, substantial change of requirements for a feature to be supported, etc.
* Inability of the client binary to link against the dynamic library due to a changed ABI, such as removed functions or whole interfaces, changed exported function signatures, reordered structure or class layout, etc.
* Completely changed paradigms in maintaining the running process or changes requiring the major infrastructure changes.
#### Minor Version Code Changes
> The code changes that qualify for the increment of dynamic library minor version numbers typically do not impose recompiling/relinking of the client binaries, nor cause substantially changed runtime behavior.
#### Patch Version
> Code changes that are mostly of internal scope, which neither cause any change in the ABI interface nor bring a substantial functionality change typically qualify for the “patch” status.

### Linux Dynamic Library Versioning Schemes
#### Linux Soname-based Versioning Scheme
#### Linux Symbol Versioning Scheme
> In this scheme, the text files known as version scripts featuring a fairly simple syntax are passed to the linker during the linking stage, which the linker inserts into the ELF sections (`.gnu.version` and similar ones) specialized in carrying the symbol versioning information.
##### The Basic Implementation Ingredients
###### Linker Version Script
`simpleVersionScript `:
```
LIBSIMPLE_1.0 {
global:
first_function; second_function;
local:
*;
};
```

`$ gcc -shared simple.o -Wl,--version-script,simpleVersionScript -o libsimple.so.1.0.0`

###### .symver Assembler Directive
```
__asm__(".symver list_occupancy_1_0, list_occupancy@MYLIBVERSION_1.0");
unsigned long list_occupancy_1_0(struct List* pStart)
{
// here we scan the list, and return the number of elements
return nElements;
}

__asm__(".symver list_occupancy_2_0, list_occupancy@@MYLIBVERSION_2.0");
unsigned long list_occupancy_2_0(struct List* pStart)
{
// here we scan the list, but now return the total number of bytes
return nElements*sizeof(struct List);
}
```

## Chap.11 Dynamic Libraries: Miscellaneous Topics


## Chap.12 Linux Toolbox
### Safer `ldd` Alternatives

```
$ objdump -p /path/to/program | grep NEEDED
```
```
$ readelf -d /path/to/program | grep NEEDED
```

### `nm`

* www.thegeekstuff.com/2012/03/linux-nm-command/

```
# lists only the symbols in the dynamic section (i.e., exported/visible symbols of a shared library).
$ nm -D <path-to-binary>

# lists the symbols in demangled format
$ nm -C <path-to-binary>

# search for a symbol in multitude of binaries located in the same folder
$ nm -A <library-folder-path>/* | grep symbol-name

# list the library’s undefined symbols
$ nm -u <path-to-binary>
```

### `objdump`
* http://linux.die.net/man/1/objdump

```
# Parsing ELF Header
$ objdump -f

# list the available sections
$ objdump -h

# Listing All Symbols
# `nm <path-to-binary>`
$ objdump -t <path-to-binary>

# Listing Dynamic Symbols Only
# `nm -D <path-to-binary>`
$ objdump -T <path-to-binary>

# `nm -C <path-to-binary>`
$ objdump -C <path-to-binary>

# examines the dynamic section (useful for finding `DT_RPATH` and/or `DT_RUNPATH` settings)
$ objdump -p <path-to-binary>

# Examining Relocation Section
$ objdump -R <path-to-binary>

# Examining Data Section
$ objdump -s -j <section name> <path-to-binary>
```

### `readelf`
* http://linux.die.net/man/1/readelf

```
# nm <path-to-binary>
$ readelf --symbols

# `nm -D <path-to-binary>`
$ readelf --dyn-syms

# examines the dynamic section (useful for finding DT_RPATH and/or DT_RUNPATH settings)
$ readelf -d

# Examining the Relocation Section
$ readelf -r

# Examining the Data Section
$ readelf -x

# Listing and Examining Segments
$ readelf --segments

# Detecting the Debug Build
$ readelf --debug-dump=line <binary file path>| wc -l
if readelf --debug-dump=line $1 > /dev/null; then echo "$1 is built for debug"; fi
```

### Deployment Phase Tools
#### `chrpath`
* http://linux.die.net/man/1/chrpath
#### `patchelf`
* http://nixos.org/patchelf.html
#### `strip`
* http://linux.die.net/man/1/strip
#### `ldconfig`
* http://linux.die.net/man/8/ldconfig

### Runtime Analysis Tools
#### `strace`
#### `addr2line`
If (and if only) the binary is built for debug (by passing the-g -O0 compiler flags)
```
$ addr2line -C -f -e /usr/mylibs/libxyz.so 0000d8cc6
```
#### `gdb`

### Static Library Tools
#### `ar`

```
# Creating the Static Library
$ ar -rcs <library name> <list of object files>

# Listing the Static Library Object Files
$ ar -t <library name>

# Deleting an Object File from the Static Library
$ ar -d <library name> <object file to remove>

# Adding the New Object File to the Static Library
$ ar -r <library name> <object file to append>

# Restoring the Order of Object Files
$ ar -m -b <object file before> <library name> <object file to move>
```

## Chap.13 Linux How To’s
### Debugging the Linking
`LD_DEBUG`
### Determining the Binary File Type
* `file`
* `$ readelf -h <path-of-binary> | grep Type`
* * EXEC (executable file)
* * DYN (shared object file)
* * REL (relocatable file)
* `$ objdump -f <path-of-binary>`
* * EXEC_P (executable file)
* * DYNAMIC (shared object file)
* * No type indicated, in the case of an object file
### Determining the Binary File Entry Point
#### Determining the Executable Entry Point
* `$ readelf -h <path-of-binary> | grep Entry`
* `$ objdump -f <path-of-binary> | grep start`
#### Determining the Dynamic Library Entry Point
`LD_DEBUG=files gdb <exe>`
#### List Symbols
* `nm`
* `readelf`
* `objdump`
### List and Examine Sections
#### Listing the Available Sections
* `$ readelf -S <path-to-binary>`
* `$ objdump -t <path-to-binary>`
#### Examining Specific Sections
##### Examining the Dynamic Section
* `$ readelf -d <path-to-binary>`
* `$ objdump -p <path-to-binary>`
###### Determining Whether Dynamic Library is PIC or LTR
`pic_or_ltr.sh`:
```
if readelf -d $1 | grep TEXTREL > /dev/null; \
then echo "library is LTR, built without the -fPIC flag"; \
else echo "library was built with -fPIC flag"; fi
```
##### Examining the Relocation Section
* `$ readelf -r <path-to-binary>`
* `$ objdump -R <path-to-binary>`
##### Examining the Data Section
* `$ readelf -x <section name> <path-to-binary>`
* `$ objdump -s -j <section name> <path-to-binary>`

### List and Examine Segments
* `$ readelf --segments <path-to-binary>`
* `$ objdump -p <path-to-binary>`

### Disassembling the Code
#### Disassembling the Binary File
* `$ objdump -d <path-to-binary>`
* * `$ objdump -d -M intel <path-to-binary>`
* * `$ objdump -d -M intel -S <path-to-binary>`
* * `$ objdump -d -S -M intel -j .plt <path-to-binary>`
#### Disassembling the Running Process

### Identifying the Debug Build
`$ readelf --debug-dump=line <path-to-binary>`

### Listing Load-time Dependencies
* `$ ldd <path-to-binary>`
* `$ objdump -p /path/to/program | grep NEEDED`
* `$ readelf -d /path/to/program | grep NEEDED`

### Listing the Libraries Known to the Loader
`$ ldconfig -p`

### Listing Dynamically Linked Libraries
#### `strace`
* `open()`
* `mmap()` Whenever a shared library is mentioned, typically the few output lines below the `mmap()` call reveals
the loading address.
#### `LD_DEBUG` Environment Variable
`LD_DEBUG=files`
#### `/proc/<ID>/maps` File
#### `lsof`
* http://linux.die.net/man/8/lsof
```
$ lsof -p `pgrep firefox`
```
#### Programmatic Way
`dl_iterate_phdr()`





-----

// TODO

* [Where do executables look for shared objects at runtime?](https://unix.stackexchange.com/questions/22926/where-do-executables-look-for-shared-objects-at-runtime)

# version

* [Linking with multiple versions of a library](https://stackoverflow.com/questions/3232822/linking-with-multiple-versions-of-a-library)
* [Version numbers in shared object files](https://stackoverflow.com/questions/5760111/version-numbers-in-shared-object-files)
* [7.2 Libtool’s versioning system](https://www.gnu.org/software/libtool/manual/html_node/Libtool-versioning.html)

# Position Independent Code
* [Position Independent Code and x86-64 libraries](https://www.technovelty.org/c/position-independent-code-and-x86-64-libraries.html)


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

# Trouble shooting
## failed to map segment from shared object: Operation not permitted

## restore `/lib64/ld-linux-x86-64.so`
* [CentOS 7 /lib64被重命名后的解决](https://www.linuxidc.com/Linux/2017-01/139826.htm)
* [How to recover after deleting the symbolic link libc.so.6?](https://stackoverflow.com/questions/12249547/how-to-recover-after-deleting-the-symbolic-link-libc-so-6)
* [What is /lib64/ld-linux-x86-64.so.2 and why can it be used to execute file?](https://unix.stackexchange.com/questions/400621/what-is-lib64-ld-linux-x86-64-so-2-and-why-can-it-be-used-to-execute-file)