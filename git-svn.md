* https://stackoverflow.com/questions/350907/git-svn-on-windows-where-to-get-binaries
* https://stackoverflow.com/questions/25635769/git-svn-https-authentication
* https://stackoverflow.com/questions/21040553/git-svn-clone-password-pass-gives-unknown-option-password


# git svn #
* https://www.kernel.org/pub/software/scm/git/docs/git-svn.html
* http://stackoverflow.com/questions/3140356/working-in-sync-with-svn-upstream/3220481#3220481
* http://stackoverflow.com/questions/296975/how-do-i-tell-git-svn-about-a-remote-branch-created-after-i-fetched-the-repo#

* http://stackoverflow.com/questions/17689582/git-svn-clone-certain-revision-and-continue-cloning-other-revisions-in-theg-futu
* http://openoffice.apache.org/svn-basics.html

* https://viget.com/extend/effectively-using-git-with-subversion

* https://www.atlassian.com/git/articles/use-git-even-if-your-team-doesnt-git-svn-tips-and-tricks/

* http://stackoverflow.com/questions/20060363/git-svn-unable-to-determine-upstream-svn-information-from-working-tree-history
* http://stackoverflow.com/questions/9805980/unable-to-determine-upstream-svn-information-from-working-tree-history
* http://stackoverflow.com/questions/1269566/unable-to-determine-upstream-svn-information-from-head-history

* http://blogs.atlassian.com/2013/12/git-svn-tips-and-tricks/

# Remote branch
```
git config --add svn-remote.newbranch.url https://svn/path_to_newbranch/
git config --add svn-remote.newbranch.fetch :refs/remotes/newbranch
git svn fetch newbranch [-r<rev>]
git checkout -b local-newbranch -t newbranch
git svn rebase newbranch
```

* [How do I tell git-svn about a remote branch created after I fetched the repo?](https://stackoverflow.com/questions/296975/how-do-i-tell-git-svn-about-a-remote-branch-created-after-i-fetched-the-repo)

* [git-svn: Unable to determine upstream SVN information from working tree history](https://stackoverflow.com/questions/20060363/git-svn-unable-to-determine-upstream-svn-information-from-working-tree-history)


# cherry-pick
* http://yanpritzker.com/2008/05/13/git-tips-and-tricks-part-3-working-with-svn-branches-and-cherry-pick/
* http://www.draconianoverlord.com/2013/09/07/no-cherry-picking.html
* http://stackoverflow.com/questions/9429922/git-svn-cherry-pick-ignored-warning

# ignore
* http://stackoverflow.com/questions/7430645/with-git-svn-can-i-ignore-specific-git-commits-while-fetching

# password
* [git-svn pass password on command-line](https://superuser.com/questions/354819/git-svn-pass-password-on-command-line)
* [git svn: password for svn is not stored](https://stackoverflow.com/questions/3127097/git-svn-password-for-svn-is-not-stored)

# Trouble shooting
## Unable to extract revision information  from commit ##
* http://stackoverflow.com/questions/7772485/git-svn-dcommit-does-not-find-changes-and-reset-head


## RA layer request failed: REPORT ##
* http://stackoverflow.com/questions/8451480/ra-layer-request-failed-report-request-failed-during-git-svn
* http://hub.jmonkeyengine.org/t/ra-layer-request-failed-when-trying-to-checkout-jme3/13383/8
* https://ruby-china.org/topics/24124
* http://www.sqlpower.ca/forum/posts/list/1803.page
* http://www.wandisco.com/svnforum/forum/opensource-subversion-forums/general-setup-and-troubleshooting/1354-can-browse-repos-from-client-but-can-t-checkout-ra-layer-re
* http://stackoverflow.com/questions/15095561/cannot-do-git-svn-fetch-behind-proxy
* http://stackoverflow.com/questions/750120/ra-layer-request-failed-while-git-svn-fetch
* http://stackoverflow.com/questions/11491579/how-do-i-clean-up-completely-after-svn-git-migration
* http://tomasmuller.com.br/2010/10/08/resolving-svn-ra-layer-request-failed-error/


## cygwin_exception::open_stackdumpfile: Dumping stack trace to perl.exe.stackdump
* [git svn cygwin_exception](http://www.cnblogs.com/chucklu/p/4768295.html)
* https://github.com/git-for-windows/git/issues/274