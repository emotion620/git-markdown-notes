# git-github-笔记

## git 管理项目

在git管理前，至少先将git安装好，并且配置好git的用户名和邮箱。  
之后再要管理的项目中，执行以下命令：  
```bash
git init
```  
会创建一个.git的隐藏文件夹，里面存放了git管理项目所需要的所有文件。

### git中档案的几种状态：  

|状态|说明|
|--:|--:|
|untracked |未跟踪的档案| `git add`转为staged状态
|staged   |已暂存的档案|  `git commit`转为committed状态
|committed|已提交的档案|  
|modified|已修改的档案|