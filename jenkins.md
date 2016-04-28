### jenkins权限配置
1. 注册一个administrator账户
2. 系统配置-安全管理，启用安全管理
3. 安全域 使用jenkins专有数据库，不允许注册
4. 授权策略 安全矩阵 authenticated 拥有所有权限，匿名用户没有任何权限
5. 保存

### jenkins 启动 "Starting Jenkins -bash: /usr/bin/java: No such file or directory"
`ln -s $JAVA_HOME/bin/java /usr/bin/java`

### jenkins更换数据主目录
```
主目录	/var/lib/jenkins	Help for feature: 主目录
Jenkins储存所有的数据文件在这个目录下. 你可以通过以下几种方式更改：
使用你Web容器的管理工具设置JENKINS_HOME环境参数.
在启动Web容器之前设置JENKINS_HOME环境变量.
(不推荐)更改Jenkins.war(或者在展开的Web容器)内的web.xml配置文件.
这个值在Jenkins运行时是不能更改的. 其通常用来确保你的配置是否生效.
```

### jenkins 更换JENKINS_HOME B方案
`vi /etc/sysconfig/jenkins` 修改其中的jenkins_home

### jenkins 可更新列表无数据
第一次进入可更新列表需要到高级中点击立即获取更新列表才行

### jenkins 配置邮箱
1. 在邮件配置里配置好stmp相关信息, 包括认证信息
2. 在Jenkins Location里也必须配置好系统管理员邮件地址, 这个作为发件箱.


