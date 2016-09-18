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