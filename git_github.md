# git-github-笔记

## git 管理项目

在git管理前，至少先将git安装好，并且配置好git的用户名和邮箱。  
之后再要管理的项目中，执行以下命令：  
```bash
git init
```  
会创建一个.git的隐藏文件夹，里面存放了git管理项目所需要的所有文件。  

每次文件修改后，执行以下命令：
```bash
git add 文件名
git commit -m "提交信息"
```
则会将修改的文件提交到git管理中，并在本地仓库中保存。

#### git中文件的几种状态：  

|状态|说明|
|--:|--:|
|untracked |未跟踪的文件| 
|staged   |已暂存的文件|  
|committed|已提交的文件|  
|modified|已修改的文件|  

`git add`    转为staged状态  
`git commit` 转为committed状态

#### HEAD 和 master

HEAD是一个指针，指向当前分支的最新提交。
master是git默认的分支名称，指向最新提交的分支。  
在github上，master分支的名称已经被改为main分支。  
>简单来说，HEAD:我在哪个分支，
>而 master/main:这个分支叫什么。

#### Git 追踪的是文件内容的版本变化；而不是简单地“盯着这个文件”。

例如将文件删除时，还需要将删除的文件提交到git中，  
git才会记录这个文件被删除的版本变化。

#### 如何忽略不用管理的文件  

在项目的根目录下创建一个.gitignore文件  
`*后缀名`表示忽略所有该后缀名的文件，  
`文件名`表示忽略该文件，  
`文件夹名/`表示忽略该文件夹以及该文件夹下的所有文件。 

#### .gitignore 的规则  

已经被·git管理的文件，修改后不会被.gitignore忽略。
需要先将该文件从git管理中删除，执行以下命令：
```bash
git rm --cached 文件名
```
这样就会从 Git 的追踪列表中删除，但保留我电脑上的文件。  
之后再将该文件加入.gitignore中，就不会再被git管理了。

## github 管理项目

`git remote add origin https://github.com/emotion620/git-markdown-notes`  
连接远程仓库，origin是远程仓库的别名，可以自定义。
`git branch -M main`
将本地分支名称改为main，和github上的默认分支名称一致。  
|git     |branch   |  -M     |  main|
|--:|--:|--:|--:|
| ↓       | ↓        | ↓     |    ↓|
|Git     | 分支      |强制改名   | 新名字|

`git push -u origin main`
|git    |push   |   -u    |   origin  |    main|
 |--:|--:|--:|--:|--:|
| ↓       | ↓        | ↓     |    ↓|    ↓|
|Git     | 推送     | 建立关联    | 远程仓库    | 分支|

>如果出现这种问题:  
>error: failed to push some refs to 'https://github.com/emotion620/git-markdown-notes'  

即出现 README 冲突，需要先拉取远程更新：  
`git pull origin main --allow-unrelated-histories`
再执行  
`git push -u origin main`  

就连接好啦 😁😁❤️

之后有修改文件时，执行以下命令即可将修改的文件提交到github上：
```bash
git add .
git commit -m "提交信息"
git push
```
<!-- 这个作为多人协作使用但现在就这样吧 -->  

另外如果要cloning一个远程仓库到本地，执行以下命令：
```bash
git clone 仓库地址
```
git clone 本身就会自动完成 git init 类似的工作

它不仅仅是“下载文件”，还会:  
创建项目文件夹  
下载项目代码  
创建 .git 文件夹  
把远程仓库地址记录下来  
把远程仓库的 Git 历史一起下载下来  
自动建立 origin 远程仓库  
所以不用``git init``，直接``git clone``就可以了。  
