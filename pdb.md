# Debug
* https://wiki.python.org/moin/DebuggingWithGdb
* https://devguide.python.org/gdb/

## pdb

* [Become a pdb power-user](https://medium.com/instamojo-matters/become-a-pdb-power-user-e3fc4e2774b2)

* [Catching segfault with debugger in Python](https://stackoverflow.com/questions/28108851/catching-segfault-with-debugger-in-python)
```
python -m pdb myscript.py
```
* https://github.com/lmmx/devnotes/wiki/Debugging-Python-SegFault-with-gdb
* https://docs.python.org/2.0/lib/module-pdb.html
* [Python Debugging With Pdb](https://realpython.com/python-debugging-pdb/)
* [Setting a breakpoint in Python](https://poweruser.blog/setting-a-breakpoint-in-python-438e23fe6b28)

* [How can I get python stack trace information using GDB?](https://askubuntu.com/questions/175412/how-can-i-get-python-stack-trace-information-using-gdb)

* [Simpler way to put PDB breakpoints in Python code?](https://stackoverflow.com/questions/6980749/simpler-way-to-put-pdb-breakpoints-in-python-code)
* [pdb: set a breakpoint on file which isn't in sys.path](https://stackoverflow.com/questions/46317180/pdb-set-a-breakpoint-on-file-which-isnt-in-sys-path)

```
(Pdb) import sys                                                                                                                                              
(Pdb) sys.path.append('')
```

* [conditional breakpoint using pdb](https://stackoverflow.com/questions/25275410/conditional-breakpoint-using-pdb)
* [Is it possible to skip breakpoints in pdb / ipdb?](https://stackoverflow.com/questions/39371646/is-it-possible-to-skip-breakpoints-in-pdb-ipdb)

* [PDB.run - restarting a pdb session](https://stackoverflow.com/questions/12783321/pdb-run-restarting-a-pdb-session)

```
(Pdb) restart
```

* [Is it possible to automatically break into the debugger when a exception is thrown?](https://stackoverflow.com/questions/18960242/is-it-possible-to-automatically-break-into-the-debugger-when-a-exception-is-thro)

```
import pdb; pdb.pm()
```

* [pdb repeat next command N times](https://stackoverflow.com/questions/47104381/pdb-repeat-next-command-n-times)

```
ignore <breakpoint id> <skip times>
```

### frame

```
w(here)
Print a stack trace, with the most recent frame at the bottom. An arrow indicates the current frame, which determines the context of most commands.

d(own) [count]
Move the current frame count (default one) levels down in the stack trace (to a newer frame).

u(p) [count]
Move the current frame count (default one) levels up in the stack trace (to an older frame).
```