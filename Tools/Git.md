## 基本使用

git安装完成后全局配置用户名、邮箱
```
$ git config --global user.name "user name on github"
$ git config --global user.email "user email on github"
```

SSH 密钥生产与绑定
1. ssh-keygen -t rsa -C "youremail@example.com" 创建SSH Key
2. 将ssh公钥(id_rsa.pub)贴到github上
3. ssh -T git@github 测试是否成功

两种本地与仓库关联情形
- 本地创建仓库
本地手动创建新仓库，与github上创建的空仓库关联，将本地仓库内容推送到github仓库
 1. git init 将当前目录变为git可管理的仓库(生成.git目录)
 2. git add <file> 文件添加到仓库，
 3. git commit -m “first commit” -m本次提交说明，方便将来通过log查看每次改动了哪些内容
 4. git remote add origin git@github.com:newer2/Blog.git 将本地仓库和github仓库关联起来
 5. git push -u origin master 本地仓库内容推送到远程；-u不但会将本地matser分支内容推送到远程新的master分支，而且还会将本地master分支和远程的关联起来以后推送或拉取时就可以简化命令了
 6. git push origin master 通常情况下的推送命令，origin是git默认远程库的名字


- 远程仓库clone本地
直接从github上clone，本地修改后，再推送到github仓库
1. git clone git@github.com:newer2/Blog.git clone本地库
2. git clone git@github.com:newer2/Blog.wiki.git clone wiki到本地
3. git还支持多种协议，eg：git clone https://github.com:newer2/Blog.git,使用https除了速度慢以外，还有个最大的麻烦是每次推送都必须输入口令，但是在某些只开放http端口的公司内部就无法使用ssh协议而只能用https。

提交历史，显示提交日志，--prtty=oneline参数，提供简化信息
其中一大串数字是commit id版本号，Git中HEAD表示当前版本，上一个版本是HEAD^,往上100版本是HEAD~100
```
$ git log
$ git log --pretty=oneline
```

回退到上一版本，可以使用git log中的commit id作为该命令参数
```
$ git reset --hard HEAD^
```
命令历史，当回退后像恢复之前版本，使用该命令查看最近commit id，从而返回特定版本
```
$ git reflog
```