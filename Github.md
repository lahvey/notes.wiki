### GFW
* Set local: `git config http.proxy http://<domain|ip>:<port>`, will be saved in `.git/config`
* Set global: `git config --global` ..., will be saved in `~/.gitconfig`
* Remove proxy: `git config --unset http.proxy`
* Check proxy: `git config --get http.proxy`

### Merge 
* [Merge Tool](http://git-scm.com/docs/git-mergetool) [GUI](http://www.gitguys.com/topics/merging-with-a-gui/)
* `git mergetool -t diffmerge/kdiff3/meld`
* `git status`
* `git diff -- <filename>`

### SSH Keys
Multiple SSH Keys for deployment:
```
Host a.github.com
    Hostname github.com
    IdentityFile ~/.ssh/id_rsa
Host b.github.com
    Hostname github.com
    IdentityFile ~/.ssh/id_rsa-b
```
```
$ git clone git@b.github.com:lahvey/b.git
```

### Revert & Reset
* [Reverting The Working Copy to an Older Commit](http://stackoverflow.com/questions/4114095/how-to-revert-git-repository-to-a-previous-commit#answer-12049323)
* Reset to remote: git reset FETCH_HEAD --hard

### Rebase
* [Rebase](https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request)
* `git reset --hard <sha1-commit-id>|HEAD|HEAD~1|HEAD~n` [Stack Overflow](http://stackoverflow.com/questions/1338728/delete-commits-from-a-branch-in-git) `git push --force`
* git fork update
```
$ git remote
$ git remote add <some name> <original git url>
// git remote add webot https://github.com/node-webot/wechat-api
$ git fetch <some name>
$ git merge <some name>/master
$ git push origin master
```

### Skill
* [GitFlow笔记](https://github.com/xirong/my-git)
* 在URL中添加?w=1就可以在显示diff时忽略空格
* Todo
- [x] Done
- [ ] To Be Done
* Git Ignore - "/<file name>" only excludes file from root folder, otherwise it will exclude files with the name under all sub folders.
 1. `.gitignore`
 2. `$GIT_DIR/info/exclude`
 3. `$HOME/.config/git/ignore` (`core.excludesFile` in `~/.gitconfig` as default)
 4. `.gitignore` only ignore untracked files, use `git rm --cached file` to remove tracked files from `.gitignore`
* [Tags](http://stackoverflow.com/questions/5195859/push-a-tag-to-a-remote-repository-using-git)
```bash
$ git tag -a v1.0 [branch_name|sha1] -m "Version 1.0 Stable"
$ git push --follow-tags | git push --tags
$ git tag -d v1.0 #删除 
$ git push origin :v1.0
```

### [Squash All Commits into a Single Commit](https://github.com/ginatrapani/todo.txt-android/wiki/Squash-All-Commits-Related-to-a-Single-Issue-into-a-Single-Commit)
squash the first 3 commits:
```
$ git rebase -i HEAD~3
```
```
pick 957fbfb comment A
squash 9bb71ff comment B
squash e60d97a comment C
```
edit the commit message and push
```
$ git commit --amend
$ git push origin <branch> --force
```

### Issues
* If ssh is configured but still no permission, try `git remote set-url origin https://name:password@github.org/repo.git` or use git protocol: `git remote set-url origin git@github.com:user/repo.git`
* `git add .` gives **warning: CRLF will be replaced by LF**. if `git config --global core.autocrlf false` not work, add config in `.gitattributes`:
```config
# (binary is a macro for -text -diff)
*.png binary
*.jpg binary
*.jpeg binary
*.gif binary
*.ico binary
*.mov binary
*.mp4 binary
*.mp3 binary
*.flv binary
*.fla binary
*.swf binary
*.gz binary
*.zip binary
*.7z binary
*.ttf binary
*.eot binary
*.woff binary
*.pyc binary
*.pdf binary
*.ez binary
*.bz2 binary
*.swp binary
```