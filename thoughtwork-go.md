### 安装go-server
1. 下载http://www.go.cd/download/
2. 在linux安装java, `vi /etc/profile`
<pre>
export JAVA_HOME=/opt/java/default
export CLASSPATH=.:$JAVA_HOME/jre/lib/rt.jar:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
export PATH=$PATH:$JAVA_HOME/bin
</pre>
除此之外, 你可能还需要安装svn,安装ant, 安装python, https://github.com/ptzhuf/learning/wiki/linux#linux-%E5%AE%89%E8%A3%85subversion , https://github.com/ptzhuf/learning/wiki/linux#%E5%AE%89%E8%A3%85ant , https://github.com/ptzhuf/learning/wiki/linux#%E5%AE%89%E8%A3%85python-%E6%AF%94%E8%BE%83%E5%A4%8D%E6%9D%82
3. 上传go的server安装包
4. 切换到包所在路径执行安装命令 `rpm -i go-server-14.4.0-1356.noarch.rpm `
打印:<pre>
'Go Server' installation will now use group 'go'
'Go Server' installation will now use user 'go'
Installation of Go Server completed.
using default settings from /etc/default/go-server
nohup: 重定向标准错误到标准输出
Started Go Server on http://ThoughtWorkGo:8153/go
</pre>
5. 修改防火墙配置8153端口 `vi /etc/sysconfig/iptables`
加上<pre>
-A INPUT -m state --state NEW -m tcp -p tcp --dport 8153 -j ACCEPT
</pre>
6. 重启防火墙 `service iptables restart`
7. 访问 http://192.168.33.131:8153/go

### go的重要目录
<pre>
/var/lib/go-server       #contains the binaries and database
/etc/go                  #contains the pipeline configuration files
/var/log/go-server       #contains the server logs
/usr/share/go-server     #contains the start script
/etc/default/go-server   #contains all the environment variables with default values. These variable values can be changed as per requirement.
</pre>

### 安装go-agent
1. 上传go-agent包
2. 安装 `rpm -i go-agent-14.4.0-1356.noarch.rpm `
<pre>
'Go Agent' installation will now use group 'go'
'Go Agent' installation will now use user 'go'
Found Java /opt/java/default in environment variable JAVA_HOME, using it.
Installation of Go Agent completed.
Now please edit /etc/default/go-agent and set GO_SERVER to the IP address of your Go Server.
Once that is done start the Go Agent with '/etc/init.d/go-agent start'
</pre>
3. 根据提示修改配置 `vi /etc/default/go-agent`, 如果是安装在同一台机器上就不需要修改 GO_SERVER了
4. 启动 go-agent `/etc/init.d/go-agent start`
<pre>
[2015年 01月 26日 星期一 23:56:52 CST] using default settings from /etc/default/go-agent
nohup: 重定向标准错误到标准输出
Started Go Agent.
</pre>


### go 使用过程
1. 选择ADMIN→pipeline
2. create a new pipeline within this group 创建pipeline
3. step 1 中写上pipeline name
4. step 2 选择好物料的类型, 比如 Subversion, 填好url, username password, check connection
5. step 3 填写第一个stage, package
6. 初始化job
<pre>
Job Name : package
task type : more
command : mvn
arguments : 
clean
package
-DskipTests=true
working directory : branch
</pre>
7. finish后在pipeline "web-demo-branch"的标签页上选择stages
8. add new stage
9. 输入出报表任务
<pre>
stage name : site
job name : site
task type : more
command : mvn
arguments : 
site
working directory : branch
</pre>
10. 在 web-demo-branch>>site>>site中打开artifacts输入
<pre>
source : branch/target/site
destination : site
type build artifact
</pre>
save
11. 选中custom tabs, 这是为了能够直接看到报表页面
<pre>
tab name : site
path : site/site/index.html
</pre>
12. 在stages再次添加一个stage
<pre>
stage name : deploy
job name : deploy
task type : more
command : mvn
arguments : 
tomcat7:redeploy
-DskipTests=true
working directory : branch
</pre>
13. 在stages再次添加stage
<pre>
stage name : it
job name : it
task type : ant
build file : src/it/build.xml
target : 
working directory : branch
</pre>
这样就定义完成了所有的 编译→打包→报表→部署到开发环境→集成测试. 后面可能还会有用户验收测试等一堆都做了才能算是持续交付CD.
14. 单击暂停符号, 解除暂停, 这样pipeline就会自动开始运行