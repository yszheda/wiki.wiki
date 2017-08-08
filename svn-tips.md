* http://svnbook.red-bean.com/

# force commit comments #
* http://stackoverflow.com/questions/1928023/how-can-i-prevent-subversion-commits-without-comments
* https://tortoisesvn.net/docs/release/TortoiseSVN_en/tsvn-howto-minlogmsgsize.html
* http://stackoverflow.com/questions/5410283/maximum-length-for-svn-comment

# hook #
* http://svnbook.red-bean.com/nightly/en/
* http://svn.apache.org/repos/asf/subversion/trunk/tools/hook-scripts/

* https://dzone.com/articles/useful-subversion-pre-commit
* http://wordaligned.org/articles/a-subversion-pre-commit-hook
* http://www.cri.ensmp.fr/~coelho/svn-pre-commit.html
* http://blog.tankywoo.com/svn/2014/05/28/simple-use-svn-hook.html
* http://stackoverflow.com/questions/29410720/svn-hook-pre-commit-hook-to-prevent-addition-of-same-filename
* http://stackoverflow.com/questions/11016458/commit-blocked-by-pre-commit-hook-svn
* http://svn.haxx.se/users/archive-2007-10/0498.shtml
* http://stackoverflow.com/questions/8302076/how-can-i-debug-a-subversion-pre-commit-hook-script
* http://stackoverflow.com/questions/819874/how-do-i-implement-an-svn-hook-to-know-the-filename-of-the-file-committed-etc
* http://stackoverflow.com/questions/6697340/pre-commit-hook-validate-filename
* http://stuporglue.org/svn-pre-commit-hook-which-can-syntax-check-all-files/
* http://www.wandisco.com/svnforum/forum/opensource-subversion-forums/scripts-contributions/8120-script-to-avoid-spaces-and-special-characters
* https://pear.php.net/manual/en/package.php.php-codesniffer.svn-pre-commit.php
* http://www.wandisco.com/svnforum/forum/opensource-subversion-forums/general-setup-and-troubleshooting/tortoisesvn-community-support/10609-pre-commit-hook-to-read-contents-of-a-file
## error msg ##
* http://stackoverflow.com/questions/5330419/unable-to-write-an-error-message-when-on-a-pre-commit-hook

# server #
* http://blog.sina.com.cn/s/blog_4b93170a0100leb2.html
* http://stackoverflow.com/questions/60736/how-to-setup-a-subversion-svn-server-on-gnu-linux-ubuntu

# others #
* http://stackoverflow.com/questions/11171773/svn-and-local-folder-authentication
* http://serverfault.com/questions/254758/svn-works-with-file-cant-access-via-svn-svnserve-is-running

# tutorial #
* http://www.tonyspencer.com/2007/03/02/setup-a-subversion-server-in-4-minutes/
* http://rubyrobot.org/tutorial/subversion-with-mac-os-x
* http://programmers.stackexchange.com/questions/142123/can-we-set-up-svn-server-on-a-local-computer-without-any-network-access
* http://www.thinkplexx.com/learn/howto/scm/svn/how-to-create-and-use-local-svn-subversion-repository-on-windows-or-linux-simple-and-fast-step-by-step
* http://wordaligned.org/articles/a-subversion-pre-commit-hook
* https://www.open.collab.net/scdocs/ddUsingSVN_command-line.html.zh-cn

# stash #
* http://stackoverflow.com/questions/1554278/temporarily-put-away-uncommited-changes-in-subversion-a-la-git-stash
* http://www.benrady.com/2009/09/svn-replacement-for-git-stash.html

# problems #
* http://stackoverflow.com/questions/16864426/subversion-svn-e205007-commit-failed-could-not-use-external-editor-to-fetch
* http://stackoverflow.com/questions/3903037/commit-failed-error-when-committing-new-version-to-svn-repository

# ignore #

```
svn propset svn:ignore "*.jpg" .
```

```
svn propset svn:ignore -RF /root/svn-ignore.txt .
```

* https://stackoverflow.com/questions/17298668/svn-ignore-like-gitignore
* [How do I ignore files in Subversion?](https://stackoverflow.com/questions/86049/how-do-i-ignore-files-in-subversion)
* https://tortoisesvn.net/docs/release/TortoiseSVN_en/tsvn-dug-ignore.html

* http://stackoverflow.com/questions/2733430/how-to-do-svn-ignore-on-a-single-file
* http://superchlorine.com/2013/08/getting-svn-to-ignore-files-and-directories/
* http://svnbook.red-bean.com/en/1.1/ch07s02.html
* http://stackoverflow.com/questions/13865354/ignore-multiple-specific-files-with-svn
* http://blog.bogojoker.com/2008/07/command-line-svnignore-a-file/
* https://stackoverflow.com/questions/12913232/tortoise-svn-how-to-ignore-bin-contents-from-commit

* [SVN 忽略获取和提交obj、bin文件夹](http://www.cnblogs.com/kissdodog/p/5419936.html)

# reset #
* https://mybravenewworld.wordpress.com/2007/11/13/subversion-how-to-revert-a-bad-commit/

# lock #
* http://www.blogjava.net/qqqibm/archive/2008/09/14/228880.html
* http://svnbook.red-bean.com/en/1.7/svn.ref.svn.c.lock.html
* http://stackoverflow.com/questions/3155250/how-can-i-release-locks-in-subversion-recursively

# revert #
* http://stackoverflow.com/questions/9463695/how-to-discard-local-changes-svn

# local change #
* http://stackoverflow.com/questions/862950/subversion-prevent-local-modifications-to-one-file-from-being-committed

# case sensitive #
* https://tortoisesvn.net/docs/release/TortoiseSVN_en/tsvn-dug-rename.html
* http://binary.freeperspective.net/countzero/2009/02/23/svn-change-filename-letters-case-only/
* http://stackoverflow.com/questions/12763444/changing-filename-case-with-tortoisesvn-on-windows
* http://stackoverflow.com/questions/713220/subversion-problem-with-case-sensitivity
* http://stackoverflow.com/questions/595081/can-svn-handle-case-sensitivity-issues

# branch #
* https://blog.evanweaver.com/2007/08/15/svn-branching-best-practices-in-practice/
* http://stackoverflow.com/questions/2041/how-do-i-create-a-branch-in-svn
* http://stackoverflow.com/questions/8142279/create-svn-branch-with-no-revision-history