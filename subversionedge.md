### 搭建
1. 下载https://downloads-guests.open.collab.net/files/documents/61/9424/CollabNetSubversionEdge-4.0.11_linux-x86_64.tar.gz
2. 上传到linux服务器
3. 服务器上创建一个linux用户csvn（subversion edge 不允许使用root用户）
4. visudo 修改sudo权限，在Allow root to run 的下方 root下，再增加一行csvn tommy   ALL=(ALL)     ALL，允许csvn使用所有命令
5. chomd 777 /opt 为上传上来的CollabNetSubversionEdge安装包解压目录/opt/ 授权任意访问
6. 切换到csvn用户
7. tar -zxf CollabNetSubversionEdge-1.1.0_linux-x86.tar.gz 在opt目录解压
8. 安装java
9. 修改环境变量<br />
<pre>`
export JAVA_HOME=/usr/java/default
export CLASSPATH=.:$JAVA_HOME/jre/lib/rt.jar:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
export PATH=$PATH:$JAVA_HOME/bin
`</pre>
10. cd csvn
11. bin/csvn start
12. 修改/etc/sysconfig/iptables加上3343、80端口，service iptables restart重启，http://hostname:3343/csvn 访问页面剩下的根据向导去做吧~！
13. chown root:csvn /opt/csvn/lib/httpd_bind/httpd_bind 向导中还会提示我们要开放csvn的80端口绑定权限 
14. chmod u+s /opt/csvn/lib/httpd_bind/httpd_bind 向导中还会提示我们要开放csvn的80端口绑定权限 

### 导出导入svn dump load
1. svnadmin dump 仓库名 > 导出文件路径      。如果是直接在仓库目录下层启动的svn，可以直接使用点（.）取代仓库名。
2. svndumpfilter include code/k12_exam < svn201411141529 > k12_exam_dump      。因为我们不一定需要dump整个库下的所有东西，所以可以通过svndumpfilter过滤出我们希望dump出的目录，比如这里希望导出code/k12_exam ，箭头<>中间的为之前dump出来的完整dump文件，最后将希望dump出的目录写入到指定的文件里
3. vi k12_exam_dump 修改导出的文件
4. :%s/code\/k12_exam\///g 全文替换掉我们不需要的路径，第一个/后的是正则表达式第二个斜杆后的是内容第三个斜杆后可以写g全文.中间的\/是转义哦
5. :wq 退出vi保存。
6. 打开subversion edge ，创建一个仓库，选中仓库复选框 点击load。
7. 选择自己dump改好的的文件，可以勾选上忽略uuid，运行
8. job中load任务结束后点击版本库，查看下是否都load成功了。

### 导入遇到svnadmin: E200014: Checksum mismatch for 
1. 最好要通过vi直接修改，如果下载windows本地有一些editor会自动修改掉换行符之类的符号，导致校验失败。

### csvn 限速
1. 本地弄一个apache把旧版的mod_bw编译好 参考 https://github.com/ptzhuf/learning/wiki/apache#限速模块mod_bw的安装
2. 拷贝编译好的mod_bw.so文件到 csvn的lib/modules下
3. 在data/conf/httpd.conf中加上 
<pre>
    LoadModule bw_module          /opt/csvn/lib/modules/mod_bw.so

    BandwidthModule On
    ForceBandWidthModule On
    Bandwidth all 512000
    MinBandwidth all -1
</pre>
4. 重启 /opt/csvn/bin/csvn-http restart
即可把速度限制在500k上下了.

### 钩子hook中使用中文
1. 在 `/opt/csvn/data/conf/http.conf` 文件中加入 `SVNUseUTF8 on`
2. `/opt/csvn/bin/csvn-http restart`