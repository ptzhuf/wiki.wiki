### linux 查看版本
1. `cat /etc/redhat-release`（Linux查看版本当前操作系统发行版信息）
2. `cat /proc/version`（Linux查看当前操作系统版本信息）
3. `uname -a`（Linux查看版本当前操作系统内核信息）
4. `cat /proc/cpuinfo` （Linux查看cpu相关信息，包括型号、主频、内核信息等）
5. `getconf LONG_BIT`  （Linux查看版本说明当前CPU运行在32bit模式下， 但不代表CPU不支持64bit）
6. `lsb_release -a`

### linux 安装rpm包
`rpm -ivh example.rpm` 安装 example.rpm 包并在安装过程中显示正在安装的文件信息及安装进度；

### linux 如何查看已经安装的rpm包
`rpm -qa example*`

### linux 如何卸载rpm软件包
使用命令` rpm -e `包名，包名可以包含版本号等信息，但是不可以有后缀.rpm 

比如卸载软件包proftpd-1.2.8-1，可以使用下列格式： 
<pre>
rpm -e proftpd-1.2.8-1 
rpm -e proftpd-1.2.8 
rpm -e proftpd- 
rpm -e proftpd 
</pre>
有时会出现一些错误或者警告： 

... is needed by ... 这说明这个软件被其他软件需要，不能随便卸载 

可以用`rpm -e --nodeps`强制卸载


### linux 查看占用端口的进程
1. netstat -apn | grep port
2. ps -ef | grep pid

### linux 查看当前路径
pwd

### linux 新硬盘分区
1. fdisk -l 查看磁盘分区情况
2. fdisk /dev/sdb1 创建磁盘分区
3. m 查看命令帮助
4. n 创建磁盘分区
5. p 创建主分区
6. 1 主分区编号
7. enter 使用默认开始柱面1
8. enter 使用全部容量作为分区容量
9. p 查看分好的分区情况
10. w 保存分区
11. reboot 重启系统 或者 partprobe /dev/sdb1 触发操作系统获知新的分区表情况

### linux 分区格式化
1. mkfs -V -t ext4 -c /dev/sdb1 将/dev/sdb1格式化为ext4文件系统（-t），同时检查是否有坏轨存在（有信心可以不检查-c，检查花费的时间太久了），并且将过程详细列出来（-V）

### linux 文件挂载
1. mkdir /data 创建目录 data
2. mount /dev/sdb1 /data 临时挂载
3. df -hT 查看挂载情况
3. vi /etc/fstab 修改永久挂载文件
4. /dev/sdb1     /data     ext4     defaults     0     0 在文件中加入这一行

### linux 修改dns配置
1. vi /etc/resolv.conf 
2. nameserver 8.8.8.8
3. service network restart
http://ggb98.blog.163.com/blog/static/920685220121170144421/

### linux 多服务器同步时间
1. crontab -e
2. 09 * * * * /usr/sbin/ntpdate ntp.99.com >> /var/log/ntpdate.log 加入内容

### linux 查看crontab的运行日志
crontab的运行情况会被邮件到用户的邮箱中, 比如root用户的就可以在`cat /var/spool/mail/root`中看到

### linux crontab运行 service xxx start 没有生效
通过查看邮件可以发现service没有被找到, 可以通过`/sbin/service`的方式来保证crontab找到service命令

### linux 查找所有子目录中文件的内容匹配test
1. grep "test" ./ -rn

### linux 拷贝文件夹a到root下
1. cp -r /tmp/a /root/
选项说明:-b 同名,备分原来的文件
        -f 强制覆盖同名文件
        -r  按递归方式保留原目录结构复制文件

### linux tar 打包 解压
tar [-cxtzjvfpPN] 文件与目录 …. <br />
tar -cvf /tmp/etc.tar /etc <==仅打包，不压缩！ <br />
tar -cvf /tmp/etc.tar /etc <==打包后，以 gzip 压缩  <br />
tar -xvf /tmp/etc.tar ←解压到当前目录

### linux 添加yum源
1. 在目录 /etc/yum.repos.d/ 下添加需要的源的文件

### linux yum安装指定版本的软件
1. 先用 yum list subversion 找到想要安装的版本
2. yum install subversion-1.76.54.x86 输入完整的软件名称

### linux 软链接
1. ln -s 源目录 目标目录

### linux Permission denied
1. chmod 777 *
2. chmod -R a+rw files 递归赋予files文件夹所有用户可读可写权限 （不要乱用危险~！）

### linux 新建用户
1. adduser csvn
2. passwd csvn


### linux 安装 ftp
<pre>
yum install vsftpd

 
vi /etc/vsftpd/vsftpd.conf
anonymous_enable=NO
chroot_local_user=YES 
chkconfig vsftpd on

useradd -d /data/ftp -g ftp -s /sbin/nologin ciftp
passwd ciftp

vi /etc/sysconfig/iptables
-A INPUT -p tcp -m tcp --dport 21 -j ACCEPT
-A INPUT -p tcp -m tcp --dport 20 -j ACCEPT
service iptables restart

setsebool -P ftp_home_dir 1
setsebool -P allow_ftpd_full_access  1
setsebool -P allow_ftpd_use_cifs 1
setsebool -P allow_ftpd_use_nfs 1
setsebool -P httpd_enable_ftp_server 1
setsebool -P tftp_anon_write 1


service vsftpd restart
</pre>

### 修改linux hostname
1. `vi /etc/sysconfig/network` 修改hostname
2. `hostname 修改后的主机名`
3. ctrl d 注销重新登录


### 安装maven
1. 上传maven
2. 解压maven
3. 可以做一个软连接 ln -s apache-maven-3.2.2 default
4. 修改环境变量`vi /etc/profile`
<pre>
export MAVEN_HOME=/opt/maven/default
export PATH=$PATH:$MAVEN_HOME/bin
</pre>

### 安装ant
1. 上传ant
2. 解压ant
3. 可以做一个软连接 ln -s apache-ant-1.9.0 default
4. 修改环境变量`vi /etc/profile`
<pre>
export ANT_HOME=/opt/ant/default
export PATH=$PATH:$ANT_HOME/bin
</pre>

### 安装python, 比较复杂
1. 上传公司的python(带有插件的)
2. 安装好必须的东西
<pre>
yum install zlib
yum install zlib-devel
yum install mysql-devel
yum install gcc
</pre>
3. 编译python
<pre>
chmod -R 777 Python-2.7.8
cd Python-2.7.8/
./configure
make
make install
cd ..
</pre>
4. 拷贝覆盖
<pre>
rm -rf /usr/local/lib/python2.7/site-packages
cp -rf site-packages/ /usr/local/lib/python2.7
</pre>

### linux 安装subversion
1. 在目录 /etc/yum.repos.d/ 下添加需要的源的文件wandisco-svn.repo
<pre>
[WandiscoSVN]
name=Wandisco SVN Repo
baseurl=http://opensource.wandisco.com/centos/6/svn-1.8/RPMS/$basearch/
enabled=1
gpgcheck=0
</pre>
2. yum list subversion
<pre>
已加载插件：fastestmirror
WandiscoSVN                                                                                       |  951 B     00:00     
  00:06     
已安装的软件包
subversion.x86_64                                      1.8.11-1                                              @WandiscoSVN
可安装的软件包
subversion.i686                                        1.6.11-10.el6_5                                       base 
</pre>
3. yum install subversion.x86_64
这样就安装好新版的svn了~!

### 关闭iptables开机自启动
`chkconfig iptables off`

### linux ssh 连接另外一台 linux 
```
$ ssh -l liu 10.71.84.145   默认22端口

$ ssh -l liu -p 202 10.71.84.145 
```
### 使用expect处理远程交互脚本
```
# 清理掉/data/project下server对应的包
rm -rf /data/project_apps/shijianke-server/*

# 拷贝包到/data/project_apps/shijianke-server\
currentTime=$(date +%Y%m%d%H%d)
cp -f ${WORKSPACE}/shijianke-server/target/war/shijianke-server.war /data/project_apps/shijianke-server/shijianke-server_${currentTime}.war

expect -c " 
           spawn ssh tomcat@192.168.5.153;
           expect {
               yes/no { send \"yes\r\"; exp_continue }
               *assword* { send \"a\r\" }
           } ;
           expect tomcat@*   { send \" rm -rf /data/project_apps/shijianke-server/*.war \r\" }  ;
           expect tomcat@*   { send \" ls -l /data/project_apps/shijianke-server/ \r\" }  ;
           expect tomcat@*   { send exit\r } ;
           expect 100% ;
           expect eof ;
       "
expect -c "
           set timeout -1;
           spawn scp -P 22 /data/project_apps/shijianke-server/shijianke-server_${currentTime}.war tomcat@192.168.5.153:/data/project_apps/shijianke-server/  ;
           expect {
               yes/no { send \"yes\r\"; exp_continue }
               *assword* { send \"a\r\" }
           } ;
           expect user@*   {send \" ls -l \r\" }  ;
           expect user@*  { send exit\r } ;
           expect 100% ;
           expect eof ;
       "

expect -c " 
           spawn ssh tomcat@192.168.5.153;
           expect {
               yes/no { send \"yes\r\"; exp_continue }
               *assword* { send \"a\r\" }
           } ;
           expect tomcat@*   { send \" cd /data/server/apache-tomcat-7.0.57_8004/ \r\" }  ;
           expect tomcat@*   { send \" ./deploy.sh \r\" }  ;
           expect tomcat@*   { send \" ls \r\" } ;
           expect tomcat@*   { send \" sleep 20 \r\" } ;
           expect tomcat@*   { send exit\r } ;
           expect 100% ;
           expect eof ;
       "
sleep 20
# exit

```

### linux 安装nc
nc的全称是 nmap-ncat， 所以安装应该是 `yum install nmap-ncat`

### centos 安装openjdk, 设置环境变量
如果是带有java环境的centos系统, 安装后是有 jre的, 它的位置在 `/usr/lib/jvm`. ll后可以看到
``` bash
drwxr-xr-x. 4 root root 95 Oct 31 20:05 java-1.7.0-openjdk-1.7.0.91-2.6.2.3.el7.x86_64
lrwxrwxrwx. 1 root root 32 Nov  1 11:26 java-1.8.0 -> /etc/alternatives/java_sdk_1.8.0
lrwxrwxrwx. 1 root root 40 Nov  1 11:26 java-1.8.0-openjdk -> /etc/alternatives/java_sdk_1.8.0_openjdk
drwxr-xr-x. 7 root root 63 Nov  1 11:26 java-1.8.0-openjdk-1.8.0.111-1.b15.el7_2.x86_64
lrwxrwxrwx. 1 root root 34 Nov  1 11:26 java-openjdk -> /etc/alternatives/java_sdk_openjdk
lrwxrwxrwx. 1 root root 21 Nov  1 11:22 jre -> /etc/alternatives/jre
lrwxrwxrwx. 1 root root 27 Oct 31 20:06 jre-1.7.0 -> /etc/alternatives/jre_1.7.0
lrwxrwxrwx. 1 root root 35 Oct 31 20:06 jre-1.7.0-openjdk -> /etc/alternatives/jre_1.7.0_openjdk
lrwxrwxrwx. 1 root root 50 Oct 31 20:05 jre-1.7.0-openjdk-1.7.0.91-2.6.2.3.el7.x86_64 -> java-1.7.0-openjdk-1.7.0.91-2.6.2.3.el7.x86_64/jre
lrwxrwxrwx. 1 root root 27 Nov  1 11:22 jre-1.8.0 -> /etc/alternatives/jre_1.8.0
lrwxrwxrwx. 1 root root 35 Nov  1 11:22 jre-1.8.0-openjdk -> /etc/alternatives/jre_1.8.0_openjdk
lrwxrwxrwx. 1 root root 51 Nov  1 11:22 jre-1.8.0-openjdk-1.8.0.111-1.b15.el7_2.x86_64 -> java-1.8.0-openjdk-1.8.0.111-1.b15.el7_2.x86_64/jre
lrwxrwxrwx. 1 root root 29 Nov  1 11:22 jre-openjdk -> /etc/alternatives/jre_openjdk
```
1. 更新jdk `yum update java-1.8.0-openjdk.x86_64`
2. 安装开发工具devel `yum install java-1.8.0-openjdk-devel.x86_64`
3. 配置环境变量 `vim /etc/profile`   `export JAVA_HOME=/usr/lib/jvm/java``export PATH=$PATH:$JAVA_HOME/bin`
4. 执行环境变量 `export JAVA_HOME=/usr/lib/jvm/java``export PATH=$PATH:$JAVA_HOME/bin`
结束

### linux 压缩解压war
压缩: `jar   cvf   temp.war   */  .`

解压: `jar xvf temp.war`

### linux tar xjf 失败
报错 `bzip2: Cannot exec: No such file or directory` .
使用 `yum install bzip2` 即可tar xjf解压

### 下载oracle jdk
`wget --no-check-certificate --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u112-b15/jdk-8u112-linux-x64.tar.gz`

### linux 查看进程启动的线程数(3种)
1. `ps hH p <pid> | wc -l`
2. `cat /proc/<pid>/status` 底下的  Threads
3. `top Hp <pid>` 上方信息中有统计线程数
[参考](http://os.51cto.com/art/201509/491728.htm)

### centos设置静态IP
[参考](https://www.ytyzx.org/index.php/%E5%A6%82%E4%BD%95%E8%AE%BE%E7%BD%AELinux%E8%8E%B7%E5%8F%96%E5%8A%A8%E6%80%81%E5%8F%8A%E9%9D%99%E6%80%81IP%E5%9C%B0%E5%9D%80)

### linux centos 扩展磁盘空间
[参考](http://blog.csdn.net/evandeng2009/article/details/49814097)


### Linux 抓包
1. 安装tcpdump `yum install -y tcpdump`
2. 执行监听命令 `tcpdump -i eth1  'tcp port 8086 and (((ip[2:2] - ((ip[0]&0xf)<<2)) - ((tcp[12]&0xf0)>>2)) != 0)' -w abc.cap`

**说明: **

tcpdump tcp -i eth1 -t -s 0 -c 100 and dst port ! 22 and src net 192.168.1.0/24 -w ./target.cap  
(1)tcp: ip icmp arp rarp 和 tcp、udp、icmp这些选项等都要放到第一个参数的位置，用来过滤数据报的类型  
(2)-i eth1 : 只抓经过接口eth1的包  
(3)-t : 不显示时间戳  
(4)-s 0 : 抓取数据包时默认抓取长度为68字节。加上-S 0 后可以抓到完整的数据包  
(5)-c 100 : 只抓取100个数据包  
(6)dst port ! 22 : 不抓取目标端口是22的数据包  
(7)src net 192.168.1.0/24 : 数据包的源网络地址为192.168.1.0/24  
(8)-w ./target.cap : 保存成cap文件，方便用ethereal(即wireshark)分析  

`tcpdump -nnei any port 3306 -C 20 -W 50 -w /tmp/cap.pcap ` 抓mysql的包。

### 在ubuntu linux中使用rsa密钥连接linux ssh
1. `ssh -i /root/.ssh/ido_sch_pro ido@192.168.1.111 -p 7744`
2. 提示权限过于开放`It is required that your private key files are NOT accessible by others.`, 就修改密钥的权限
3. `chmod 600 ~/.ssh/id_rsa`

### 强制关闭指定tcp连接
1. 安装tcpkill `yum -y install dsniff `
2. 通过客户端端口杀连接, 查找客户端端口 `netstat -aop | grep 5005` 杀连接 `tcpkill -i eth0 -9 port 54774`

### 从windows拷贝的zip文件, 在ubuntu linux下解压出现乱码
1. `unzip -O CP936  xxx.zip` 即可不乱码