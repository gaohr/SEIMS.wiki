# Github使用说明
为了便于模型开发的多人协作，计划采用Github平台进行版本控制。关于Git的详细教程，推荐阅读[廖学峰的网站](http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000/)这一节主要介绍我们需要用到的一些命令操作。快速记忆一些[常用的Git命令](http://www.codeceo.com/article/git-command-guide.html)吧！
[返回目录](#目录)
## Windows下安装Git
[msysgit](http://msysgit.github.io/)是windows版的Git，直接下载安装即可，安装完成后，打开“开始”菜单，找到Git->Git Bash，出现一个类似命令行的窗口，说明Git安装成功了。
安装完成后，在git bash 命令行里输入：

~~~
$ git config --global user.name "Your Name"
$ git config --global user.email "email@example.com"
~~~

这两行表示，这台机器上的所有Git仓库都使用这个配置。当然，你也可以为不同的仓库配置不同的用户名，详情请参阅相关文档。

[返回目录](#目录)
## 从Github中克隆代码库
配置好本地的Git环境之后，我们需要将代码库从Github上克隆到本地计算机。
+ 首先在Github.com上注册一个账号。注册好之后，需要设置SSH key，在`git bash`中输入：
~~~
ssh-keygen -t rsa -C youremail@example.com
~~~

一路回车，如果顺利的话，在用户目录里能找到`.ssh`目录，里面有`id_rsa`和`id_rsa.pub`两个文件，这两个就是SSH Key的密钥对，前者是私钥，后者是公钥。
+ 然后，登录Github，打开 Account Settings，SSH key页面，点Add SSH Key，Title任意填，在Key文本框里填上`id_rsa.pub`的内容，点击Add key就好啦。
+ 打开SEIMS模型的首页https://github.com/seims/SEIMS， 点击`Fork`，来创建自己账户下的SEIMS克隆，克隆结束之后，复制克隆库的SSH地址，这样它会自动使用你自己的SSH密钥，而不用每次在`git pull`或者`push`时询问你的用户名和密码。下一步，我们将克隆一份代码库到本地计算机。
 
~~~
cd <destination folder>
git clone git@github.com:<yourname>/SEIMS.git
or
git clone https://github.com/<yourname>/SEIMS.git
~~~

两种克隆方式推荐使用https，不用每次push时都要输入密码，如果用第一种方式，可以采用如下方式免输密码：

~~~
open git bash
cd
touch .git-credentials //创建.git-credentials文件
vim .git-creditials    //用vim编辑此文件，输入以下内容
touch .git-credentials
vim .git-credentials
https://{username}:{password}@github.com
//然后输入
git config --global credential.helper store
//而后查看.gitconfig文件，发现多了一项：
[credential]
    helper = store
//重启git bash就会发现，git push时不用再输入密码了

~~~

+ 切换到克隆目录，在这里可以添加上游远程仓库：
~~~
git remote add upstream git@github.com:seims/SEIMS.git
~~~
+ 这样，我们就将SEIMS代码克隆到了本地计算机一份。接下来，我们尝试对本地SEIMS文件做一下修改，然后提交到远程库（你自己的），最后通过`pull request` 提交给SEIMS代码拥有者。

为了说明问题，我简单修改了一下README文件，然后 `git status`  查看本地和远程的差别
随后
~~~
Git add README.md
Git commit –m "modification test”
Git push –u origin master
~~~

这样就把本地的本次修改提交到了远程库中。

+ 在我的github目录下可以看到刚才提交的修改，这时候，如果想把这个修改，提交到`seims/SEIMS`，需要点击`pull request`按钮,然后点击`Create pull request`， 便把本次修改提交完成了。而SEIMS拥有者就会收到新的`pull request`并处理了。

[返回目录](#目录)
## 代码同步与更新
以上我们知道了如何将本地的修改提交到源代码库，接下来，看看如何将源代码库中的更新同步到本地库中。

比如我在`seims/SEIMS`下修改了README.md文件，现在同步到本地。
+ 查看远程主机地址
~~~
git remote -v
~~~
经过以上的设置，正常情况应该看到类似结果,如果没有upstream则需添加上游远程库

![](http://zhulj-blog.oss-cn-beijing.aliyuncs.com/seims-img%2Fgitremotev.png)

+ 将源代码库更新的内容同步到本地，检查差异，然后再和本机分支合并
~~~
git fetch upstream <branch>
git checkout master
git merge upstream/master
~~~

> fetch远程库的时候注意，如果仅用git fetch upstream命令，会把所有远程库分支下载，速度慢，因此推荐使用
> git fetch upstream master

+ 多数情况下，git可以自动合并，如果出现冲突，则需手动处理后，再`commit`提交，冲突结果类似：

![](http://zhulj-blog.oss-cn-beijing.aliyuncs.com/seims-img%2Fconflictwhenmerge.png)