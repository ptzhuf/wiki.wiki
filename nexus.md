### nexus maven 私服添加ldap支持
1. 打开Administration下拉菜单, 选择Server
2. 在标签页的 Security Settings分组里, 将OSS LDAP Authentication Realm 从 Available Realms 移到 Selected Realms.
3. Save
4. 打开Security下拉菜单, 选择LDAP Configuration
5. 配置ldap
<pre>
Connection
Protocol : ldap
Hostname : ldap.sdp.nd
Port : 389
Search Base : dc=nd,dc=com
</pre>
<pre>
Authentication
Authentication Method : Anonymous Authentication
</pre>
<pre>
User Element Mapping
Object Class : *
User ID Attribute : uid
Real Name Attribute : cn
E-mail Attribute : ou
</pre>
<pre>
Group Element Mapping
Group Type : Dynamic Groups
Member of Attribute : ou
</pre>
:8ball: 
由于公司里的ldap很多属性都没有,几乎是精简了, 按照常规的配置根本无法让nexus连上LDAP. 比较关键的有 Object Class 成了*, 根据ldap admin抓包看,只有配置成*的时候才能从公司的ldap数据中返回. 还有由于没有做 group, 但是通过客户端检查看到所有条目其实都是有ou属性的, 所以这里group映射的比较奇怪, 并且nexus如果不配置group的话, 暂时找不到方案可以给ldap用户权限.<br />
看这里https://issues.sonatype.org/browse/NEXUS-4541
6. 点击 Check User Mapping , 查看返回结果集的 Role字段, 这里返回的是42012
7. 打开Security下拉菜单, 选中Role
8. Add 一个Role, Role 的id 与ldap返回的role相同, 设置为42012
7. 添加权限
<pre>
Nexus Anonymous Role
Repo: All Reposiotries(View)
Repo: All Maven repositories(Read)
UI: Base UI Privileges
UI: Repository Browser
UI: Search
</pre>
8. Save. 用ldap账号登录,OK.~!

### 无法为用户添加角色, 提示id不可用
1. 原因是角色的ID里存在特殊符号 , 比如 `&` 号, 删除特殊符号后正常

### nexus 3
nexus 3 不能使用root用户
```
useradd nexus
su - nexus
bin/nexus start
```

### nexus 3 启动失败查错
nexus 3 通过`bin/nexus start` 启动失败，无任何日志，控制台只有`Starting nexus`。通过`bin/nexus run` 启动成功。（因为是特殊情况日志不会进入到`${karaf.home}/data/log/`底下.
1. 通过查看`bin/nexus`的命令文件,找到其中有一个`start-launchd`和`start`对比它去掉了`nohup  ...  > /dev/null 2>&1 &`.所以是可以输出真实日志到控制台的.   所以我们运行`bin/nexus start-launchd`
2. 执行`bin/nexus start-launchd`控制台提示`Could not delete id file /tmp/i4jdaemon__opt_nexus-3.0.2-02_bin_nexus. Aborting.` 看到这个提示基本就是文件的访问权限问题了, 所以我们只要到对应目录下找到相应文件进行赋权即可 `chown -R nexus *`
3. 感想
```
因为此前就有同事使用了root用户来启动nexus,导致了大量的文件写权限被修改,调整了很多地方. 所以请勿使用root用户启动nexus!!! 另外nexus命令中的start和run还是有区别的(如这个场景里是否有对tmp下的文件进行清理的动作),在这个场景中就无法测试出问题来. 还有没有其他的区别就不得而知了, 需要去跟踪com.install4j.runtime.launcher.UnixLauncher的源代码
```