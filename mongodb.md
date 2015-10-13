### linux安装 mongodb
http://docs.mongodb.org/manual/tutorial/install-mongodb-on-linux/?_ga=1.46236399.912850323.1419490477

### mongodb 开机启动
1. `/opt/mongodb/mongodb-linux-x86_64-2.6.6/bin/mongod --dbpath=/data/db/ --fork --logpath=/data/log/m.log --directoryperdb --journal`

### about to fork child process, waiting until server is ready for connections.
1. 直接执行开机启动的命令报错,手动创建目录 /data/db  与 /data/log 后正常启动

### mongodb 停止服务
<pre>
MongoDB服务停止: 
  在linux下大家停止很多服务都喜欢直接kill -9 PID，但是对于MongoDB如果执行了kill -9 PID，在下次启动时可能提示错误，导致服务无法启动，这个时候可以通过执行: 
Java代码  收藏代码
rm -f /app/hadoop/db/mongod.lock  
也即删除指定数据目录下的mongod.lock文件即可。 

正常停止方法: 
kill  -2 PID 
或者 
./mongo -host ip:port  
先连接需要停止的服务,然后: 
>use  admin  
>db.shutdownServer();  

这样也可以正常停止服务。 
</pre>

### 创建用户
<pre>
use test
db.createUser(
  {
        user:"test",
        pwd:"test123",
       roles:
        [ 
           {
            role:"dbOwner",
            db:"test"
            }
        ]
    }
);
</pre>