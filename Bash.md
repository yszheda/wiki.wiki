* http://tldp.org/LDP/Bash-Beginners-Guide/html/index.html
* http://www.tldp.org/LDP/abs/html/special-chars.html

# Tip Docs
* [Linux 中高效编写 Bash 脚本的 10 个技巧](https://zhuanlan.zhihu.com/p/27450075)
* [关于 Linux 你可能不是非常了解的七件事](https://zhuanlan.zhihu.com/p/29896452)

# Tools
* [ShellCheck – A Tool That Shows Warnings and Suggestions for Shell Scripts](https://www.tecmint.com/shellcheck-shell-script-code-analyzer-for-linux/)

# Debug Bash
* `set -n` or `set -o noexec`: checks for syntax errors without actually running the script
* `set -v` or `set -o verbose`: echoes each command before executing it.
* `set -x` or `set -o xtrace`: echoes the result each command, but in an abbreviated manner.
* `set -u` or `set -o nounset`: gives an unbound variable error message and aborts the script
* `set -e` or `set -o errexit`: Abort script at first error, when a command exits with non-zero status (except in until or while loops, if-tests, list constructs)


# key binding
## delete last word
* [Adventures with bash's word erase](https://shallowsky.com/blog/linux/bash-word-erase.html)
* [Delete last word (Ctrl-W): Make bash shell behave like vim command line](https://superuser.com/questions/705807/delete-last-word-ctrl-w-make-bash-shell-behave-like-vim-command-line)
* [Is it possible to configure ctrl-w (delete word)?](https://unix.stackexchange.com/questions/27927/is-it-possible-to-configure-ctrl-w-delete-word)

```
Alt + Backspace
```

# color console
* [How to change the output color of echo in Linux](https://stackoverflow.com/questions/5947742/how-to-change-the-output-color-of-echo-in-linux)

# echo line break #
* http://stackoverflow.com/questions/3005963/how-can-i-have-a-newline-in-a-string-in-sh
* http://stackoverflow.com/questions/9139401/trying-to-embed-newline-in-a-variable-in-bash

# add header/tailer #
* http://stackoverflow.com/questions/17698700/shell-script-to-add-header-to-a-file
* http://www.theunixschool.com/2011/03/different-ways-to-add-header-and.html
* http://stackoverflow.com/questions/5980153/insert-header-to-a-file
* http://askubuntu.com/questions/151674/how-do-i-insert-a-line-at-the-top-of-a-text-file-using-the-command-line
* http://stackoverflow.com/questions/21852630/using-awk-to-put-a-header-in-a-text-file
* http://unix.stackexchange.com/questions/53600/how-to-add-header-and-footer-to-the-flat-file
* http://www.unix.com/shell-programming-and-scripting/100424-insert-header-huge-data-file-without-using-intermediate-file.html
* http://stackoverflow.com/questions/487894/how-can-i-add-a-line-to-a-file-in-a-shell-script

# read input #
* http://stackoverflow.com/questions/226703/how-do-i-prompt-for-input-in-a-linux-shell-script
* http://stackoverflow.com/questions/2654009/how-to-make-bash-script-ask-for-a-password
* http://stackoverflow.com/questions/226703/how-do-i-prompt-for-input-in-a-linux-shell-script

# shell var in sed #
* http://stackoverflow.com/questions/7006910/shell-variables-in-sed-script

# shell var in awk #
* http://stackoverflow.com/questions/19075671/how-to-use-shell-variables-in-awk-script

# `grep`
## grep only show filename
* http://stackoverflow.com/questions/5456120/how-to-only-get-file-name-with-linux-find
* http://stackoverflow.com/questions/27161454/silver-searcher-how-to-return-filename-without-path
* http://stackoverflow.com/questions/18713316/search-for-files-file-names-using-silver-searcher

## search in a given file type
* [How do I use ag to look for text in files with certain extensions?](https://unix.stackexchange.com/questions/343570/how-do-i-use-ag-to-look-for-text-in-files-with-certain-extensions)

```
   -G --file-search-regex PATTERN
          Only search files whose names match PATTERN.
```

## surrounding lines
* [grep a file, but show several surrounding lines?](https://stackoverflow.com/questions/9081/grep-a-file-but-show-several-surrounding-lines)
```
grep -B 3 -A 2 foo README.txt
grep -C 3 foo README.txt
```
## exclude dir
* [recursive grep: exclude specific directories](https://superuser.com/questions/66715/recursive-grep-exclude-specific-directories)
* [How can I exclude directories from grep -R?](https://stackoverflow.com/questions/6565471/how-can-i-exclude-directories-from-grep-r)


# array #
* http://www.thegeekstuff.com/2010/06/bash-array-tutorial/
* http://snailwarrior.blog.51cto.com/680306/154704
* http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_10_02.html
* http://wiki.bash-hackers.org/syntax/arrays
## associative array / hashtable ##
* http://www.artificialworlds.net/blog/2012/10/17/bash-associative-array-examples/
* http://unix.stackexchange.com/questions/91943/is-there-a-way-to-list-all-indexes-ids-keys-on-a-bash-associative-array-vari
* http://linuxpoison.blogspot.sg/2012/07/bash-script-create-use-associative.html
* http://stackoverflow.com/questions/3112687/how-to-iterate-over-associative-array-in-bash
* http://stackoverflow.com/questions/13648410/how-can-i-get-unique-values-from-an-array-in-linux-bash

* [How to define hash tables in Bash?](https://stackoverflow.com/questions/1494178/how-to-define-hash-tables-in-bash)

```
# Bash 4
animals=( ["moo"]="cow" ["woof"]="dog")
# animals['key']='value' to set value
# "${animals[@]}" to expand the values
# "${!animals[@]}" (notice the !) to expand the keys
```

## has element ##
* http://stackoverflow.com/questions/14366390/bash-if-condition-check-if-element-is-present-in-array
* http://stackoverflow.com/questions/3685970/check-if-an-array-contains-a-value

# working dir #
* http://stackoverflow.com/questions/3349105/how-to-set-current-working-directory-to-the-directory-of-the-script

# `pushd` / `popd` #
* http://superuser.com/questions/231881/push-pop-current-directory
* http://unix.stackexchange.com/questions/77077/how-do-i-use-pushd-and-popd-commands

# `ls` #
* http://stackoverflow.com/questions/3667329/listing-only-directories-in-unix
* http://unix.stackexchange.com/questions/1645/is-there-any-option-with-ls-command-that-i-see-only-the-directories
* http://stackoverflow.com/questions/14352290/listing-only-directories-using-ls-in-bash-an-examination

## numerical sort
* [List files sorted numerically](https://unix.stackexchange.com/questions/33909/list-files-sorted-numerically)

> `-v` — natural sort of (version) numbers within text

# default var #
* http://stackoverflow.com/questions/2013547/assigning-default-values-to-shell-variables-with-a-single-command-in-bash
* http://www.cyberciti.biz/faq/bash-ksh-if-variable-is-not-defined-set-default-variable/

# calculation #
* http://unix.stackexchange.com/questions/40786/how-to-do-integer-float-calculations-in-bash-or-other-languages-frameworks
* http://stackoverflow.com/questions/3279932/bash-multiplying-decimal-to-int
* http://stackoverflow.com/questions/27218141/multiplication-with-expr-in-shell-script
* https://nixshell.wordpress.com/2007/01/29/simple-maths-in-the-unix-shell/
* http://stackoverflow.com/questions/11039876/multiplication-on-command-line-terminal-unix
## round ##
* http://askubuntu.com/questions/179898/how-to-round-decimals-using-bc-in-bash
* http://stackoverflow.com/questions/2394988/get-ceiling-integer-from-number-in-linux-bash
* http://www.unix.com/shell-programming-and-scripting/122398-how-get-ceiling-value-floating-numbers.html
## printf ##
* http://stackoverflow.com/questions/8078167/bizarre-issue-with-printf-in-bash-script09-and-08-are-invalid-numbers-07
* http://unix.stackexchange.com/questions/170700/how-to-use-printf-to-show-the-results-of-a-calculation
* http://stackoverflow.com/questions/6400249/shell-printf-invalid-number-error
* http://stackoverflow.com/questions/12845997/unexplicable-error-in-bash-printf-command-inside-a-script-returns-invalid-numb
* http://unix.stackexchange.com/questions/24822/printf-white-space-character-in-bash-script
## comp ##
* http://www.unix.com/shell-programming-and-scripting/83530-how-use-not-equal-if-statement.html
* http://stackoverflow.com/questions/15471264/how-to-check-if-is-not-equal-to-zero-in-unix-shell-scripting
* http://stackoverflow.com/questions/8654051/how-to-compare-two-floating-point-numbers-in-a-bash-script
* http://stackoverflow.com/questions/2424770/floating-point-comparison-in-shell-script
## char ##
* http://unix.stackexchange.com/questions/83038/remove-last-character-from-line
* http://unix.stackexchange.com/questions/144298/delete-the-last-character-of-a-string-using-string-manipulation-in-shell-script
## is number ##
* http://stackoverflow.com/questions/806906/how-do-i-test-if-a-variable-is-a-number-in-bash
## to array ##
* http://stackoverflow.com/questions/9293887/in-bash-how-do-i-convert-a-space-delimited-string-into-an-array
* http://stackoverflow.com/questions/15575976/bash-script-to-convert-a-string-with-space-delimited-tokens-to-an-array

# `find` #
* http://stackoverflow.com/questions/4595078/how-to-check-return-value-of-find-statment-in-shell-script
* http://unix.stackexchange.com/questions/192439/find-result-used-in-if-statement
* http://unix.stackexchange.com/questions/46541/how-can-i-use-bashs-if-test-and-find-commands-together
* http://unix.stackexchange.com/questions/137101/find-no-such-file-or-directory-while-using-find-on-the-current-directory
* http://unix.stackexchange.com/questions/115863/delete-files-and-directories-by-their-names-no-such-file-or-directory
* http://unix.stackexchange.com/questions/180613/bash-find-get-directory-of-found-file
## find only show filename
* http://stackoverflow.com/questions/9202495/have-find-print-just-the-filenames-not-full-paths
* http://stackoverflow.com/questions/5456120/how-to-only-get-file-name-with-linux-find
## find empty files
* http://www.cyberciti.biz/faq/unix-linux-find-all-empty-files/
* http://stackoverflow.com/questions/9964823/how-to-check-if-a-file-is-empty-in-bash-shell
## find by date
* [How do you delete files older than specific date in Linux?](https://stackoverflow.com/questions/33091013/how-do-you-delete-files-older-than-specific-date-in-linux)

```
find /path ! -type f -newermt "YYYY-MM-DD HH:MM:SS" -delete. 
```

* [Linux Find Files By Date And List Files Modified On a Specific Date](https://www.cyberciti.biz/faq/linux-unix-osxfind-files-by-date/)
* [Linux: using find to locate files older than <date>](https://serverfault.com/questions/122824/linux-using-find-to-locate-files-older-than-date)

## skip “permission denied”
* https://unix.stackexchange.com/questions/42841/how-to-skip-permission-denied-errors-when-running-find-in-linux
* https://stackoverflow.com/questions/762348/how-can-i-exclude-all-permission-denied-messages-from-find
## depth ##
http://stackoverflow.com/questions/4509624/how-to-limit-depth-for-recursive-file-list
## OR / AND pattern
* [How to combine 2 -name conditions in find?](https://unix.stackexchange.com/questions/50612/how-to-combine-2-name-conditions-in-find)
* [find -name “*.xyz” -o -name “*.abc” -exec to Execute on all found files, not just the last suffix specified](https://stackoverflow.com/questions/8887972/find-name-xyz-o-name-abc-exec-to-execute-on-all-found-files-not-jus)
```
find . \( -name "*.xyz" -o -name "*.abc" \)
```
## leaf subdirs
* [List all leaf subdirectories in linux](https://stackoverflow.com/questions/1574403/list-all-leaf-subdirectories-in-linux)
```
find . -type d -links 2
```



# `dirname` #
* http://stackoverflow.com/questions/242538/unix-shell-script-find-out-which-directory-the-script-file-resides
* http://stackoverflow.com/questions/6121091/get-file-directory-path-from-filepath
* http://stackoverflow.com/questions/59895/can-a-bash-script-tell-what-directory-its-stored-in
* http://stackoverflow.com/questions/3915040/bash-fish-command-to-print-absolute-path-to-a-file

# `basename` #
* http://stackoverflow.com/questions/23162299/how-to-get-the-last-part-of-dirname-in-bash

# xml #
* http://unix.stackexchange.com/questions/159206/making-a-shell-script-to-write-to-xml-file
* http://stackoverflow.com/questions/23925525/create-xml-file-using-shell-script
* http://www.cnblogs.com/Mainz/archive/2012/09/22/2697955.html

# string #
* http://stackoverflow.com/questions/8467424/echo-new-line-in-bash-prints-literal-n
* http://unix.stackexchange.com/questions/67898/using-the-not-equal-operator-for-string-comparison
* http://stackoverflow.com/questions/5080988/how-to-extract-string-following-a-pattern-with-grep-regex-or-perl
* http://unix.stackexchange.com/questions/32569/removing-all-spaces-tabs-newlines-etc-from-a-variable
## multi line ##
* http://unix.stackexchange.com/questions/163898/how-to-assign-a-string-value-to-a-variable-over-multiple-lines-while-indented
* http://stackoverflow.com/questions/9533679/how-to-insert-a-text-at-the-beginning-of-a-file
* http://stackoverflow.com/questions/10849297/compare-a-string-in-unix
* http://stackoverflow.com/questions/20536112/how-to-insert-a-new-line-in-linux-shell-script

* [How to join multiple lines of file names into one with custom delimiter?](https://stackoverflow.com/questions/2764051/how-to-join-multiple-lines-of-file-names-into-one-with-custom-delimiter)

e.g.
```
export PATH=`echo $PATH | sed 's/:/\n/g' | grep -v ros | paste -sd ":" -`
```


## regex
* http://stackoverflow.com/questions/19737675/shell-script-how-to-extract-string-using-regular-expressions
### substr
* http://unix.stackexchange.com/questions/114754/extract-only-the-substring-after-double-quotes-grep
* http://stackoverflow.com/questions/16675179/how-to-use-sed-to-extract-substring
* http://stackoverflow.com/questions/15365871/code-for-parsing-a-key-value-in-in-file-from-shell-script
* http://stackoverflow.com/questions/3320416/how-to-extract-a-value-from-a-string-using-regex-and-a-shell
* http://stackoverflow.com/questions/20237966/extract-substring-using-regex-shell
* http://unix.stackexchange.com/questions/193223/regular-expression-to-extract-information-in-shell-script

* [How to extract the first two characters of a string in shell scripting?](https://stackoverflow.com/questions/1405611/how-to-extract-the-first-two-characters-of-a-string-in-shell-scripting)

```
$ long="USCAGol.blah.blah.blah"
$ short="${long:0:2}" ; echo "${short}"
US
```

### PCRE
* [古代简明魔法：bash](https://mp.weixin.qq.com/s/iveQMgSXJPytyqKo6_FGoQ)

```bash
echo 'time="2020-07-24 14:38:16" level=info msg="Networks: map[live:10.142.128.12]"' \
| grep -Po "(?<=live:).*(?=])"

# equivalent to:
echo 'time="2020-07-24 14:38:16" level=info msg="Networks: map[live:10.142.128.12]"' \
| grep -o "live:.*\]" \
| cut -d':' -f 2 \
| cut -d']' -f 1
```

* `(?=pattern)`: positive lookahead
* `(?!pattern)`: negative lookahead
* `(?<=)`: positive lookbehind
* `(?!=)`: negative lookbehind

### PCRE2

* https://github.com/PCRE2Project/pcre2

## occurrences ##
* http://stackoverflow.com/questions/16679369/count-occurrences-of-char-in-string-using-bash
* http://stackoverflow.com/questions/8629410/unix-count-occurrences-of-character-per-line-field
* http://stackoverflow.com/questions/1603566/count-occurrences-of-a-char-in-plain-text-file
* http://stackoverflow.com/questions/11832358/shell-script-to-count-the-occurrence-of-a-word-in-a-file
* http://stackoverflow.com/questions/16367598/grep-shell-scripting-how-do-i-count-the-number-of-occurrences-of-each-substring
## remove line break ##
* http://stackoverflow.com/questions/2103030/remove-line-breaks-in-bourne-shell-from-variable
## split ##
* http://stackoverflow.com/questions/19771965/split-bash-string-by-newline-characters
* http://stackoverflow.com/questions/10586153/split-string-into-an-array-in-bash
## to number ##
* http://stackoverflow.com/questions/11268437/how-to-convert-string-to-integer-in-unix

# function #
* http://stackoverflow.com/questions/3236871/how-to-return-a-string-value-from-a-bash-function
* http://stackoverflow.com/questions/8742783/returning-value-from-called-function-in-shell-script
* http://stackoverflow.com/questions/19262313/using-functions-in-bash

# local var #
* http://www.tldp.org/LDP/abs/html/localvar.html

# return #
* http://unix.stackexchange.com/questions/82113/how-to-return-the-exit-code-error-return-reading-numeric-argument-required

# stderr #
* http://www.perlmonks.org/?node=How%20can%20I%20capture%20STDERR%20from%20an%20external%20command%3F

# condition #
* http://stackoverflow.com/questions/4111475/how-to-do-a-logical-or-operation-in-shell-scripting
* http://www.cyberciti.biz/faq/comparing-numbers-in-bash-shell/

# bracket / parentheses #
* http://stackoverflow.com/questions/2188199/how-to-use-double-or-single-bracket-parentheses-curly-braces
* http://stackoverflow.com/questions/669452/is-preferable-over-in-bash-scripts

# The parameter list is too long. #
* http://blog.csdn.net/GoodStudy2009/article/details/14133355

# add header #
* http://unix.stackexchange.com/questions/226206/how-to-add-a-header-and-or-footer-to-a-sed-or-awk-stream
* http://unix.stackexchange.com/questions/113898/how-to-merge-two-files-based-on-the-matching-of-two-columns
* http://stackoverflow.com/questions/17698700/shell-script-to-add-header-to-a-file
* http://www.unix.com/unix-for-dummies-questions-and-answers/74435-adding-header-existing-file.html
* http://stackoverflow.com/questions/12902497/unix-linux-add-a-header-to-a-tab-delimited-file
* http://superuser.com/questions/228878/how-can-i-concatenate-two-files-in-unix

# compare files #
* http://stackoverflow.com/questions/22100384/awk-to-compare-two-files
* http://stackoverflow.com/questions/12854289/exclude-some-patterns-or-binary-files-using-sed-awk
* http://www.heapoverflow.me/question-using-awk-to-find-differences-in-two-files-using-specific-field-36103682
* http://www.commandlinefu.com/commands/view/6872/exclude-a-column-with-awk

# redirect output to array #
* http://stackoverflow.com/questions/1753366/redirect-output-to-a-bash-array

# parallel #
* http://stackoverflow.com/questions/3004811/how-do-you-run-multiple-programs-in-parallel-from-a-bash-script
* http://unethicalblogger.com/2010/11/11/gnu-parallel-changed-my-life.html
* http://stackoverflow.com/questions/11087256/parallel-processing-or-threading-in-shell-scripting
* [*]https://www.codeword.xyz/2015/09/02/three-ways-to-script-processes-in-parallel/
* https://www.gnu.org/software/parallel/parallel_tutorial.html
* http://stackoverflow.com/questions/30315532/parallel-shell-execution-and-parameters

* [BASH: launch background process and check when it ends](https://unix.stackexchange.com/questions/76717/bash-launch-background-process-and-check-when-it-ends)

* [How to run command or code in parallel in bash shell under Linux or Unix](https://www.cyberciti.biz/faq/how-to-run-command-or-code-in-parallel-in-bash-shell-under-linux-or-unix/)


# loop through alphabet #
* http://stackoverflow.com/questions/7300070/bash-script-looping-through-alphabet

# find latest dir #
* http://stackoverflow.com/questions/5504414/unix-command-to-find-most-recent-directory-created
* http://unix.stackexchange.com/questions/136976/get-the-latest-directory-not-the-latest-file

# abs path of script file #
* http://stackoverflow.com/questions/3915040/bash-fish-command-to-print-absolute-path-to-a-file
* http://stackoverflow.com/questions/59895/can-a-bash-script-tell-which-directory-it-is-stored-in
* http://stackoverflow.com/questions/4774054/reliable-way-for-a-bash-script-to-get-the-full-path-to-itself

# history
## Unlimited Bash History
```
# Eternal bash history.
# ---------------------
# Undocumented feature which sets the size to "unlimited".
# http://stackoverflow.com/questions/9457233/unlimited-bash-history
export HISTFILESIZE=
export HISTSIZE=
export HISTTIMEFORMAT="[%F %T] "
# Change the file location because certain bash sessions truncate .bash_history file upon close.
# http://superuser.com/questions/575479/bash-history-truncated-to-500-lines-on-each-login
export HISTFILE=~/.bash_eternal_history
# Force prompt to write history after every command.
# http://superuser.com/questions/20900/bash-history-loss
PROMPT_COMMAND="history -a; $PROMPT_COMMAND"
```

> n.  Setting HISTSIZE to a value less than zero causes the history list to be
>     unlimited (setting it 0 zero disables the history list).

> o.  Setting HISTFILESIZE to a value less than zero causes the history file size
>     to be unlimited (setting it to 0 causes the history file to be truncated
>     to zero size).

* http://www.faqs.org/docs/bashman/bashref_60.html
* [Unlimited Bash History](https://stackoverflow.com/questions/9457233/unlimited-bash-history)

## Multiple terminals
* [Preserve bash history in multiple terminal windows](https://unix.stackexchange.com/questions/1288/preserve-bash-history-in-multiple-terminal-windows)

```
# Avoid duplicates
HISTCONTROL=ignoredups:erasedups
# When the shell exits, append to the history file instead of overwriting it
shopt -s histappend

# After each command, append to the history file and reread it
PROMPT_COMMAND="${PROMPT_COMMAND:+$PROMPT_COMMAND$'\n'}history -a; history -c; history -r"
```

* [Bash history handling with multiple terminals](https://askubuntu.com/questions/80371/bash-history-handling-with-multiple-terminals)


## Remove duplicate
* [How can I remove duplicates in my .bash_history, preserving order?](https://unix.stackexchange.com/questions/48713/how-can-i-remove-duplicates-in-my-bash-history-preserving-order)

# environment variables

---

## [Environment variables are a legacy mess: Let's dive deep into them](https://allvpv.org/haotic-journey-through-envvars/)

### Where do they come from?
 
```c
SYSCALL_DEFINE3(execve,
		const char __user *, filename,
		const char __user *const __user *, argv,
		const char __user *const __user *, envp)
```

### Where do they go?

After launching the new program, the kernel dumps the variables on the stack as a sequence of null-terminated strings which contain the envvar definitions.

#### Bash

stores the variables in a stack of hashmaps

```bash
function locallyScoped() {
    local PATH="$PATH:/opt/secret/bin"
    export PATH
    env           # <- sees the PATH with /opt/scecret/bin
}


locallyScoped
env               # <- sees the PATH without modification
```

#### The default C library on Linux: `glibc`

glibc exposes a dynamic environ array, managed via `putenv` and `getenv` library functions.

#### Python

> Note that the propagation is one-directional: modifying `os.environ` will call `os.putenv`, but not the other way around. Call `os.putenv`, and `os.environ` won’t be updated.

### Liberal format


### Quirks

[Bash keeps invalid entries (e.g. containing whitespaces) in a special hashmap called](https://github.com/bminor/bash/blob/a8a1c2fac029404d3f42cd39f5a20f24b6e4fe4b/variables.c#L126) `invalid_env` and still passes them to child processes.

### The standard format

---

## LANG, LC_CTYPE, LC_ALL

* [Explain the effects of export LANG, LC_CTYPE, LC_ALL](https://stackoverflow.com/questions/30479607/explain-the-effects-of-export-lang-lc-ctype-lc-all)

### Terminal language

```
export LC_ALL=C
```

* [Switch command output language from native language to english](https://askubuntu.com/questions/264283/switch-command-output-language-from-native-language-to-english)
* [让ubuntu 终端显示英文提示，而桌面环境显示中文的方法](http://blog.sina.com.cn/s/blog_5f66526e0100xzpv.html)
* [How to change language only for terminal](https://askubuntu.com/questions/673741/how-to-change-language-only-for-terminal)

## `$PATH`

* [Duplicate entries in $PATH a problem?](https://unix.stackexchange.com/questions/14895/duplicate-entries-in-path-a-problem)
* [$PATH is filled with duplicates](https://superuser.com/questions/449636/path-is-filled-with-duplicates)
* [Why do I get duplicated entries in my $PATH?](https://superuser.com/questions/135730/why-do-i-get-duplicated-entries-in-my-path)
* [Remove duplicate $PATH entries with awk command](https://unix.stackexchange.com/questions/40749/remove-duplicate-path-entries-with-awk-command)
* [How can I clean out duplicate entries from my PATH? [duplicate]](https://unix.stackexchange.com/questions/110042/how-can-i-clean-out-duplicate-entries-from-my-path)

# `trap`
* [DEBUG trap and PROMPT_COMMAND in Bash](https://seasonofcode.com/posts/debug-trap-and-prompt_command-in-bash.html)
* http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_12_02.html

# `diff`
* [Difference between two directories in Linux](https://stackoverflow.com/questions/16787916/difference-between-two-directories-in-linux)

```
diff -rq dir1 dir2
```

* [How do I diff the output of two commands?](https://askubuntu.com/questions/229447/how-do-i-diff-the-output-of-two-commands/229450)

```
diff <(ls old) <(ls new)
```

* [How to compare binary files to check if they are the same?](https://stackoverflow.com/questions/12118403/how-to-compare-binary-files-to-check-if-they-are-the-same)
* [How do I compare binary files in Linux?](https://superuser.com/questions/125376/how-do-i-compare-binary-files-in-linux)

```
diff -y <(xxd foo1.bin) <(xxd foo2.bin)
```

# `xxd` / `hexdump`

* https://www.man7.org/linux/man-pages/man1/hexdump.1.html
* [hexdump vs xxd format difference](https://superuser.com/questions/315120/hexdump-vs-xxd-format-difference)
* [Hexdump reverse command](https://stackoverflow.com/questions/43724144/hexdump-reverse-command/52834021#52834021)

* [Linux Bash: Fill a binary file with copies of the same byte string](http://zeroset.mnim.org/2014/01/09/linux-bash-fill-a-binary-file-with-copies-of-the-same-byte-string/)
* [Write hexadecimal values to binary file with bash](https://unix.stackexchange.com/questions/377452/write-hexadecimal-values-to-binary-file-with-bash)

```
printf '01%.0s' {1..31616} | xxd -r -p - input0.bin
```

# `$IFS`
* [BASH Shell: For Loop File Names With Spaces](https://www.cyberciti.biz/tips/handling-filenames-with-spaces-in-bash.html)

# `split`
* [How to split a large text file into smaller files with equal number of lines?](https://stackoverflow.com/questions/2016894/how-to-split-a-large-text-file-into-smaller-files-with-equal-number-of-lines)
* https://linux.die.net/man/1/split
* [Split large files into a number of smaller files in Unix](https://kb.iu.edu/d/afar)

# Time measure
* [How to get execution time of a script effectively?](https://unix.stackexchange.com/questions/52313/how-to-get-execution-time-of-a-script-effectively)
* [Get program execution time in the shell](https://stackoverflow.com/questions/385408/get-program-execution-time-in-the-shell)
* [How to measure time of program execution and store that inside a variable](https://unix.stackexchange.com/questions/12068/how-to-measure-time-of-program-execution-and-store-that-inside-a-variable)

# `seq`
* [sh shell for loop without seq](https://stackoverflow.com/questions/24897772/sh-shell-for-loop-without-seq)

# Opened file & Process
## `lsof`
* [Linux process - find files open by a Linux process](https://alvinalexander.com/blog/post/linux-unix/determine-which-files-are-open-by-process-on-unix-linux-system)
* [Identify the files opened a particular process on linux](https://stackoverflow.com/questions/2681501/identify-the-files-opened-a-particular-process-on-linux)
* [Linux / UNIX: List Open Files for Process](https://www.cyberciti.biz/faq/howto-linux-get-list-of-open-files/)
## `fuser`
* [How can I determine what process has a file open in Linux?](https://superuser.com/questions/97844/how-can-i-determine-what-process-has-a-file-open-in-linux)

# `xargs`
## `--no-run-if-empty` / `-r`
* [How to ignore xargs commands if stdin input is empty?](https://stackoverflow.com/questions/8296710/how-to-ignore-xargs-commands-if-stdin-input-is-empty)

# `sudo`
* [“ sudo: source: command not found”](https://unix.stackexchange.com/questions/202332/sudo-source-command-not-found)
* [sudo: source: command not found](https://askubuntu.com/questions/20953/sudo-source-command-not-found/20955)
* [How to keep environment variables when using sudo](https://stackoverflow.com/questions/8633461/how-to-keep-environment-variables-when-using-sudo)
```
sudo env PATH=$PATH 
```
* [Get environment variable of other user [closed]](https://unix.stackexchange.com/questions/78061/get-environment-variable-of-other-user)
* [How to get another user’s PATH in Bash on Linux?](https://www.systutorials.com/241602/how-to-get-another-users-path-in-bash-on-linux/)
* [Environment variables when run with 'sudo'](https://askubuntu.com/questions/57915/environment-variables-when-run-with-sudo)

# `stdbuf`
* https://linux.die.net/man/1/stdbuf
* [what are practical uses of stdbuf or nohup?](https://unix.stackexchange.com/questions/192995/what-are-practical-uses-of-stdbuf-or-nohup)

# `less`
* [How to enable syntax highlighting in less](https://linux-tips.com/t/how-to-enable-syntax-highlighting-in-less/208)

# zsh-like configuration
## auto complete
* [Bash autocomplete like zsh](https://superuser.com/questions/288714/bash-autocomplete-like-zsh)

```
bind 'set show-all-if-ambiguous on'
bind 'TAB:menu-complete'
```

## history
* [zsh-like history in bash](https://stackoverflow.com/questions/42299437/zsh-like-history-in-bash)