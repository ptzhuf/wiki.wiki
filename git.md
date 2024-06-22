### 创建git版本库
1. yum install git
2. cd /opt/git
3. git clone --bare test1.git
4. test: 其他机子上 git clone root@104.453.234.34:/opt/git/test1.git

### git eclipse plugin
http://download.eclipse.org/egit/updates

### windows 系统连接http协议的git避免重复输入账号密码的办法
1. 在windows环境变量中创建一个 变量 HOME  值为 %USERPROFILE%
2. 打开%HOME%路径,创建一个 _netrc做为文件名的文件
3. 在文件中加入内容一份或者多份的如下内容 主机host 登录账号 密码
<pre>
machine 172.168.25.214
login 124547
password 13.54fds5
</pre>

### Linux系统连接http协议的git避免重复输入账号密码的办法
在`~/`下创建文件 .netrc写入如下内容
<pre>
machine 172.168.25.214
login 124547
password 13.54fds5
</pre>

### 上传空文件夹到git仓库中
1. 在linux下打开需要上传的多个空文件夹所在的父目录
2. 输入 `find . -type d -empty -exec touch {}/.gitignore \;`
3. 所有的空文件夹下都会多出一个 .gitignore的空文件
4. 上传这个文件到git, 自然就会有空目录被跟踪到了, 并且客户端下载下来也是一个空的目录

### 从源代码编译安装git
1. 因为默认的`yum install git` 只能安装到1.7.1的git, 一些软件, 比如jenkins的新版git插件不支持这么旧的版本, 所以我们要从源代码入手安装
2. 首先下载 https://github.com/git/git 的源代码. 可以是通过git clone 也可以直接下载压缩包解压.
3. 这些都装上`yum install curl-devel expat-devel gettext-devel \
  openssl-devel zlib-devel`
4. 执行`make prefix=/usr/local all` 如果报错 `cc not found` 则需要 `yum install gcc`, 如果报错`make[1]: *** [perl.mak] 错误 2`, 则需要安装`yum install perl-ExtUtils-MakeMaker`
5. 执行`make prefix=/usr/local install`安装
6. 执行`git --version` 测试是否安装成功, 如果提示`/usr/bin/git 不存在` 你可能需要重启`reboot`一下......

### git 设置代理 & 取消代理

``` bash
git config --global http.proxy http://127.0.0.1:1080
git config --global https.proxy https://127.0.0.1:1080

git config --global http.proxy socks://127.0.0.1:10808
git config --global https.proxy socks://127.0.0.1:10808

git config --global --unset http.proxy
git config --global --unset https.proxy

```

### git 强行回滚远程仓库
1. 本地reset到需要回滚到的版本
2. git add -A
3. git stash
4. git push -f origin release/v1.0.1_shouchebangding:release/v1.0.1_shouchebangding

### git 查看当前所在分支信息，关联的上游分支（推送分支）是哪个
`git branch -aa`