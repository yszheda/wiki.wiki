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

# print
* [How to print out a variable in makefile](https://stackoverflow.com/questions/16467718/how-to-print-out-a-variable-in-makefile)

```
$(error   VAR is $(VAR))
$(warning VAR is $(VAR))
$(info    VAR is $(VAR))
```