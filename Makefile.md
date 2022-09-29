# `wildcard`
* [What does wildcard mean in makefile?](https://stackoverflow.com/questions/11184389/what-does-wildcard-mean-in-makefile)
* https://www.gnu.org/software/make/manual/html_node/Wildcard-Function.html

* [Makefile – Check if a file exists using wildcard function](http://www.humbug.in/2012/makefile-check-if-a-file-exists-using-wildcard-function/)
```
ifneq ("$(wildcard $(PATH_TO_FILE))","")
FILE_EXISTS = 1
else
FILE_EXISTS = 0
endif
```
* [How do I check if file exists in Makefile so I can delete it?](https://stackoverflow.com/questions/5553352/how-do-i-check-if-file-exists-in-makefile-so-i-can-delete-it)
* [在 makefile 判斷目錄是否存在](http://jyhshin.pixnet.net/blog/post/37303716-%E5%9C%A8-makefile-%E5%88%A4%E6%96%B7%E7%9B%AE%E9%8C%84%E6%98%AF%E5%90%A6%E5%AD%98%E5%9C%A8)
* [Checking if a directory exists within makefile](https://www.linuxquestions.org/questions/linux-newbie-8/checking-if-a-directory-exists-within-makefile-946504/)

# `override`
* https://www.gnu.org/software/make/manual/make.html#Override-Directive
* [Append to GNU make variables via command line](https://stackoverflow.com/questions/2129391/append-to-gnu-make-variables-via-command-line)
* [Add compiler option without editing Makefile](https://stackoverflow.com/questions/3602927/add-compiler-option-without-editing-makefile)
* [passing optional arguments to a makefile](https://stackoverflow.com/questions/70643366/passing-optional-arguments-to-a-makefile)

# `.PHONY`
* https://www.gnu.org/software/make/manual/html_node/Phony-Targets.html
* [What is the purpose of .PHONY in a Makefile?](https://stackoverflow.com/questions/2145590/what-is-the-purpose-of-phony-in-a-makefile)
* [Passing Makefile arguments to a command, as they are typed in the command line.](https://pawamoy.github.io/posts/pass-makefile-args-as-typed-in-command-line/)

# print
* [How to print out a variable in makefile](https://stackoverflow.com/questions/16467718/how-to-print-out-a-variable-in-makefile)

```
$(error   VAR is $(VAR))
$(warning VAR is $(VAR))
$(info    VAR is $(VAR))
```

# assembly

* [Makefiles - ar: *.a: No such file or directory… but there is… it's right there](https://stackoverflow.com/questions/21446206/makefiles-ar-a-no-such-file-or-directory-but-there-is-its-right-th)
* [How to make a Makefile for a program for assembly Language?](https://stackoverflow.com/questions/18652832/how-to-make-a-makefile-for-a-program-for-assembly-language)
* [Makefile for building ASM/C project](https://codereview.stackexchange.com/questions/156479/makefile-for-building-asm-c-project)

# GNU Make Parallelization
* [Is it possible to make -jN dynamic based on CPU load?](https://unix.stackexchange.com/questions/558453/is-it-possible-to-make-jn-dynamic-based-on-cpu-load)
* [How to determine the maximum number to pass to make -j option?](https://unix.stackexchange.com/questions/208568/how-to-determine-the-maximum-number-to-pass-to-make-j-option)
* [How to speed up compilation time in linux](https://stackoverflow.com/questions/17743547/how-to-speed-up-compilation-time-in-linux/17749621#17749621)
* [How to use GNU make --max-load on a multicore Linux machine?](https://stackoverflow.com/questions/13909355/how-to-use-gnu-make-max-load-on-a-multicore-linux-machine)
* [How to determine a good value for --load-average using gnu Make?](https://stackoverflow.com/questions/3413384/how-to-determine-a-good-value-for-load-average-using-gnu-make)
* [The Pitfalls and Benefits of GNU Make Parallelization](https://www.cmcrossroads.com/article/pitfalls-and-benefits-gnu-make-parallelization?__cf_chl_captcha_tk__=2612bb538da28a96ddf7573f78c04d39d4b5c656-1609901734-0-AaD35ItAcKKiPKg4iSUfJYCVqFEKjWHz8ueR5QOXPHTU6GlwehI3KXUzKd3SGFHi_5pmYZac3jJLYburnom8yf8uuIzUDLVoqIHUJGlF3oBa0QVL2SfemM6ppQQaj3uES3xUoXEYY3BUz8HbSu77Ill1K-l-puXgxaXU-PvdBpXOk9ZZ785fp4o53-KBUA8XL5L60Zf3NNYD7rLhrOQhuC2u2r_ouvjWPLg-iw5yg8DXJKeUQsAS4TF6r4tunS-L19VJCxcf8TzkuVOj_Bk8hw8DmLgqARgFgDD9nXEqVwtGBaREPYz6DTCBpF6HFMsJkQVR_cILLQeR8XDRRFbz-3cnlecDHyZolUbfN0O-4byPTYYpuuQVjjtg2Y7Cz1odc8wMpaq927scjWKzvjZYRWhQMW8xdWgY6gsrARBwBWIg4Oq5aaPE4lMXX1zNNx2ZEtfQ5Wxqz9uGhSFoJMCpfKcjT0cueXLn2t0xOXVCeutFV9aEXXmEApYdfH4voXqK0IEcjKirzth5Nw9wGFy9-OPD2N6iA1fKF8o9c_CZYmFSSvbQ5CbYBMCUWYOzlnAx7pCZ6gSa5uk7D8TxZtNAn7Q)