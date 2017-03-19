#### git(2) 

跟踪别人的远程分支到本地

基本步骤如下
> git fetch orgin  

从远程服务器抓取本地没有的数据，但是并不会和本地的分支进行合并，需要另外自己设置本地分支进行跟踪。　

> git checkout -b 创建跟踪的本地名称(可以和远程一样也可以不一样) origin/跟踪的github上的分支名

这样你就会在自己的本地创建一个分支并且切换到该分支

可以使用　git branch 查看　分支情况。　

切换分支

>git checkout  分支名称

git checkout -b  ..　相当于git branch 分支名称　然后在 git checkout 分支名称 

建议 拉取在不同的目录下拉去跟踪别人的分支，这样比较好，免得切换来切换去.

我的建议是不同的人分支建立不同的目录，然后拉取下来，操作基本一样先　git clone .. 仅仅拉取的是master这个分支，后git fetch ..
git checkout .... 

当有其他人更新的时候，到相应的目录下进行 git pull，　然后尽量不要改其他人代码，把要用的拷走

git pull 相当于　git fetch 然后　git merge  这两个命令整合到一起








