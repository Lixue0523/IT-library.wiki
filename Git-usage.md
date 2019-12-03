## delete branch
git branch -D "local branch-name"

使用下面两条命令来删除远程分支

git branch -r -d origin/branch-name

git push origin :branch-name

上面的第一句是删除了本地的远程跟踪分支此, 所以第二句就是真正的删除原种分支。