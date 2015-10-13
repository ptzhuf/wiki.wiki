### 问题：tomcat经常shutdown失败，提示已经关闭，ps出来的进程却还在(大多是由于启动的应用自己又启动了其他进程）
1. 方案1 
1.1. 
<code>tomcat_pid=`ps -ef | grep 'tomcat' | awk '{print $2}' | awk 'NR==1'`
kill -9 $tomcat_pid</code>

2. 方案2
2.1. 设置CATALINA_PID的输出文件位置，编辑 catalina.sh 文件，在首行增加 `CATALINA_PID="/tmp/catalina.pid"`
2.2. 利用 catalina.sh stop 5 -force 命令强制停止Tomcat`/usr/local/tomcat/apache-tomcat-7.0.56/bin/catalina.sh stop 5 –force`

### maven 远程部署(兼容 7 & 8)
1. 配置tomcat conf下的tomcat-users.xml, 添加角色用户
<pre>`
<role rolename="manager-gui"/>
<role rolename="manager-script"/>
<user username="username" password="password" roles="manager-gui,manager-script"/>`
</pre>
2. 启动tomcat
3. 配置pom.xml
<pre>`
            <plugin>  
                <groupId>org.apache.tomcat.maven</groupId>  
                <artifactId>tomcat7-maven-plugin</artifactId>  
                <version>2.2</version>  
                <configuration>  
                    <url>http://localhost:8080/manager/text</url>  
                    <username>username</username>  
                    <password>password</password>  
                    <path>/${project.artifactId}</path>  
                </configuration>  
            </plugin>  `
</pre>
4. 执行mvn tomcat7:redeploy

### tomcat 限制本机访问
在 Connector节点中添加 address属性, 设置值为127.0.0.1 则无法通过IP访问了.
