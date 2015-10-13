### 安装RabbitMq
1. 从官网下载 rabbitmq http://www.rabbitmq.com/install-rpm.html 与 erlang的rpm包
2. 使用 yum install 安装两个rpm包
3. 启动 service rabbitmq-server start

参考http://www.rabbitmq.com/install-rpm.html

### 开启端口
<pre>
4369 (epmd), 25672 (Erlang distribution)
5672, 5671 (AMQP 0-9-1 without and with TLS)
15672 (if management plugin is enabled)
61613, 61614 (if STOMP is enabled)
1883, 8883 (if MQTT is enabled)

-A INPUT -m state --state NEW -m tcp -p tcp --dport 4369 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 25672 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 5672 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 5671 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 15672 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 61613 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 61614 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 1883 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 8883 -j ACCEPT
</pre>

### 开机自启动
1. `chkconfig rabbitmq-server on`

### 启动遇到FAILED - check /var/log/rabbitmq/startup_{log, _err}  , 日志显示`ERROR: epmd error for host leekwen: address (cannot connect to host/port)  `
1. 查看hostname `hostname`
2. 查看network里配置的hostname `cat /etc/sysconfig/network` 不一样的要改
3. 查看查看hosts里是否配置了 hostname到本机, `vi/etc/hosts`
<pre>
127.0.0.1 [hostname]
</pre>

### 启动管理插件
1. `rabbitmq-plugins enable rabbitmq_management`
2. 账号密码默认为guest

### 无法从网络上访问guest账号在管理界面里
1. 在3.3以后 guest用户只允许从本机访问

### 添加用户
rabbitmqctl add_user rainbird password
### 设置用户角色
rabbitmqctl set_user_tags administrator
### 添加vhost权限
rabbitmqctl set_permissions -p "/" rainbird ".*" ".*" ".*"
### 删除测试用户
rabbitmqctl delete_user guest

http://my.oschina.net/hncscwc/blog/262246

http://www.rabbitmq.com/man/rabbitmqctl.1.man.html

### 原理参考材料
http://blog.ftofficer.com/2010/03/translation-rabbitmq-python-rabbits-and-warrens/
http://rabbitmq-into-chinese.readthedocs.org/zh_CN/latest/AMQP/AMQP_0-9-1_Model_Explained/