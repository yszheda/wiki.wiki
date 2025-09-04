* https://gerrit-review.googlesource.com/Documentation/index.html
* [Git的三种Workflow及相关概念](https://note.qidong.name/2019/04/git-workflow/)



```
git push gerrit HEAD:refs/for/<BRANCH>
```

* [Why is git push gerrit HEAD:refs/for/master used instead of git push origin master](https://stackoverflow.com/questions/10461214/why-is-git-push-gerrit-headrefs-for-master-used-instead-of-git-push-origin-mast)
* [Gerrit Code Review - Uploading Changes](https://gerrit-documentation.storage.googleapis.com/Documentation/2.12.2/user-upload.html)

* [The refs/for namespace](https://gerrit-review.googlesource.com/Documentation/concept-refs-for-namespace.html)

# Change-Id
* https://gerrit-review.googlesource.com/Documentation/user-changeid.html
* [Gerrit recreating change-ids](https://stackoverflow.com/questions/7893854/gerrit-recreating-change-ids)

# WIP
* https://gerrit-review.googlesource.com/Documentation/rest-api-changes.html#set-ready-for-review
* [How to remove WIP flag from Gerrit changeset with Git](https://stackoverflow.com/questions/52440736/how-to-remove-wip-flag-from-gerrit-changeset-with-git)

```
git commit --amend --no-edit
git push origin HEAD:refs/for/master%ready ==> replace "master" with your branch name.
```

# Search by git commit ID

```
message:<Change-Id>
```

* [Is it possible to search for commit by Change-Id in Gerrit?](https://stackoverflow.com/questions/30432830/is-it-possible-to-search-for-commit-by-change-id-in-gerrit)

```
ssh -p 29418 your.gerrit.com gerrit query --format=JSON 8958202
ssh -p 29418 your.gerrit.com gerrit query --format=JSON change:'8958202'
ssh -p 29418 your.gerrit.com gerrit query --format=JSON change:'I3054034b91597e54f84f3fa2c4afbcc9f8b60e63'
```