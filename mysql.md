### 在windows 安装配置解压版的mysql
1. 解压mysql在任意目录
2. 复制其目录下的 `my-default.ini` 到系统盘根目录下, 并改名为 `my.ini`
3. 打开修改my.ini 像下面这样, 配置好路径与字符集
```
[mysqld]
loose-default-character-set=utf8
character-set-server=utf8
basedir=D:/Program Files/mysql-5.6.24-winx64
datadir=D:/Program Files/mysql-5.6.24-winx64/data
[client]
loose-default-character-set=utf8
[WinMySQLadmin]  
Server=D:/Program Files/mysql-5.6.24-winx64/bin/mysqld.exe
```
* 在5.7以上的版本要先为空的data目录进行初始化， 先执行`mysqld.exe --initialize` 或者 `mysqld.exe--initialize-insecure`（出问题了就试试带密码的）, 前者会为root用户产生一个随机的密码， 后者则不产生密码。 千万不要用powershell执行，会导致出错无提示，新安装的主机需要添加MSCVP120.dll和MSCVR120.dll，千万不要用powershell执行，会导致出错无提示，新安装的主机需要添加MSCVP120.dll和MSCVR120.dll，千万不要用powershell执行，会导致出错无提示，新安装的主机需要添加MSCVP120.dll和MSCVR120.dll
* 启动mysql , 进入到mysql bin目录下执行 `mysqld.exe`
* 检查是否成功, 执行`mysql -u root`, 进入mysql提示符后执行 `show variables like '%char%';`将展示出所有字符集, 应该为utf-8
```
mysql> show variables like '%char%';
+--------------------------+------------------------------------------------------+
| Variable_name            | Value                                                |
+--------------------------+------------------------------------------------------+
| character_set_client     | utf8                                                 |
| character_set_connection | utf8                                                 |
| character_set_database   | utf8                                                 |
| character_set_filesystem | binary                                               |
| character_set_results    | utf8                                                 |
| character_set_server     | utf8                                                 |
| character_set_system     | utf8                                                 |
| character_sets_dir       | D:\Program Files\mysql-5.6.24-winx64\share\charsets\ |
+--------------------------+------------------------------------------------------+
8 rows in set (0.00 sec)
```
6. 停止mysql `mysqladmin -u root shutdown`

### 安装mysql为windows服务
1. 执行命令：mysqld -install将mysql安装到windows的服务。执行成功后会提示：Service successfully installed.
2. 启动服务: `net start mysql`
3. 停止服务: `net stop mysql`
4. 卸载服务: `mysqld -remove`

### linux上下载安装配置mysql
1. 打开oracle mysql网站， 下载rhel的或者 genreric的版本的rpm-bundle， 新建mysql目录
2. 打开tar提取mysql-server的rpm到新建的mysql目录下
3. 进入terminal su到root权限
4. `rpm -ivh "*.rpm --replacefiles"` 安装, 通过replacefiles参数强制更换掉冲突包， 避免与以前的mysql版本或者mariadb-libs冲突
5. 安装完成后如果遇到了各种启动问题，如：“Creating or opening ./ibdata1 failed!“”The error means mysqld does not have the access rights to“等， 则删除掉`/etc/my.cnf`, 命令：`mv /etc/my.cnf /etc/my.cnf.bak`
6. 启动mysql `systemctl start mysql`
7. 修改mysql密码， 根据安装的提示找到默认生成的随机密码在`cat /root/.mysql_secret`， 得到默认密码`KGV6xZaC8rGq2Th_`， 使用密码进入mysql `mysql -uroot -pKGV6xZaC8rGq2Th_`。 执行`SET PASSWORD FOR 'root'@'localhost'=PASSWORD('123456');` 设置密码为123456. 退出mysql `exit`， 使用新密码登陆试试。

### centos 7 中无法从远程机器连接到mysql， 但是关闭iptables失败
1. 因为centos 7使用了firewalld防火墙而不是iptables。所以关闭firewalld即可
2. `systemctl stop firewalld`
3. `chkconfig firewalld off` 关闭开机启动

### 远程连接mysql 提示 `is not allowed to connect this mysql server`
1. 没有配置远程连接的权限
2. `mysql -uroot -p` 在localhost登陆mysql并输入密码
3. `grant all privileges on *.* to 'root'@'%' identified by '123456' with grant option;` 为任何一个数据库的任何表赋予 使用root用户在任意ip机器上使用密码123456登陆连接的所有权力。

### mysql服务器断电, 重启服务报错, ERROR! The server quit without updating PID file
1. 修改`/usr/my.conf`
2. 在`[mysqld]`节点下增加`innodb_force_recovery=6`
3. 再次启动mysql service
4. 还原 `/usr/my.conf`
5. 备份好数据库
6. 如果 innodb_force_recovery > 0 则无法写入数据库只可读, 则还须注释掉 `innodb_forc_recovery`. 
7. 关闭重启mysql service
8. 如果遇到重启失败, 则多尝试几次上述步骤, 或者删除iblogfile之类的日志文件.
9. 启动成功后, 如果数据库中表不对, 数据有错误, 可删除全数据库, 重新创建, 并导入之前第5中备份好的数据库.

### expected Identifier 问题
各种奇怪的问题请检查下domain类是不是使用了mysql的关键字.比如 current_time