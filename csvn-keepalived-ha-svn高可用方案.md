### 同步主机到备机, 并智能切换主备
1. 首先在备机上的repository里进行主机库(所有库)的同步初始化
``` svnsync init file:///date/svn/repositories/xxxx http://283.454.6.7/svn/xxxx  ```
2. 在备机上同步主机库
``` svnsync sync file:///data/svn/repositories/xxxx ```
3. 在主机上的库post-commit hook中加入同步远程仓库的语句
``` /opt/csvn/bin/svnsync sync --non-interactive http://192.168.33.132/svn/xxxx --username 100000101 --password ********* ```
4. 在两部机子上安装keepalived
``` yum install keepalived ```
5. 配置主机的keepalived
```
vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass 1111
    }
    virtual_ipaddress {
        192.168.33.202
    }
}
```
6. 配置备机的keepalived
```
vrrp_instance VI_1 {
    state BACKUP
    interface eth0
    virtual_router_id 51
    priority 99
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass 1111
    }
    virtual_ipaddress {
        192.168.33.202
    }
}
```
7. 启动两机的keepalived
``` service keepalived start ```
8. 启用keepalived开机启动项
``` chkconfig  keepalived on ```

这样就初步完成了主机到备机的svn同步, 并且能在主机发生故障的时候自动将备机提升为master

### 故障恢复主机
1. 重启主机后需要手工在主机上同步备机库, 同在备机上同步主机库一样
``` 
svnsync init
svnsync sync
```
2. 手工提升主机为keepalived的master

### 方案问题与缺陷
1. 此套方案仅能针对双机互备的情况.<br />
想要多机互备可能需要一个更高级别的管理应用层来进行自动化.
2. 主机发生问题时, 可能正在执行的提交失败. <br />
没办法总会丢失的, 并且客户端是允许重新提交的, 除了影响下体验, 没问题
3. 故障后主机的恢复需要人工参与.<br />
要想不人工参与, 就要有开机棒, 以及自动化恢复脚本. (没玩过服务器真机, 不知道服务器是不是在关机后仍能有自带远程开机的能力)
4. 仅处理主机问题, 无法应对csvn服务内部问题.<br />
可以通过在keepalived中设置外部检查脚本, 针对csvn内部服务进行检查.

### 关于为什么不使用drbd
在已经有数据的并且不是使用lvm创建的分区而言, 非常难以使用brdb(虽然有外部metadata的方法), 不易动态扩展分区来满足drbd对metadata的需要.