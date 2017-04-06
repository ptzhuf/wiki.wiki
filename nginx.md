### ng配置文件在哪里
1. 一般在 `/etc/nginx` 目录下的  `nginx.conf`

### ng如何平滑重启
1. 0.8.x之后的ng可以直接执行`nginx -s reload`

### ng手工启动
1. `/usr/local/nginx/sbin/nginx` 

### ng配置从一个二级域名转到一个本地tomcat应用中(保持cookies)
``` nginx
server {
        listen 80;
        server_name xxxx.fqyouxi.com;

        location / {
                proxy_pass http://localhost:8080/yourappContext/;
                proxy_cookie_path /yourappContext/ /;
                proxy_redirect off;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                client_max_body_size 10m;
                client_body_buffer_size 128k;
                proxy_connect_timeout 90;
                proxy_read_timeout 90;
                proxy_buffer_size 4k;
                proxy_buffers 6 32k;
                proxy_busy_buffers_size 64k;
                proxy_temp_file_write_size 64k;
        }        
}
```

### centos 7 安装nginx
1. 解压tar.gz包到文件夹中
2. `./configure`
``` nginx
  nginx path prefix: "/usr/local/nginx"
  nginx binary file: "/usr/local/nginx/sbin/nginx"
  nginx configuration prefix: "/usr/local/nginx/conf"
  nginx configuration file: "/usr/local/nginx/conf/nginx.conf"
  nginx pid file: "/usr/local/nginx/logs/nginx.pid"
  nginx error log file: "/usr/local/nginx/logs/error.log"
  nginx http access log file: "/usr/local/nginx/logs/access.log"
  nginx http client request body temporary files: "client_body_temp"
  nginx http proxy temporary files: "proxy_temp"
  nginx http fastcgi temporary files: "fastcgi_temp"
  nginx http uwsgi temporary files: "uwsgi_temp"
  nginx http scgi temporary files: "scgi_temp"
```
遇到找不到的模块都用 `yum install 对应模块-devel`

3. `make && make install`

### ng配置文件服务
在 `nginx.conf`中http节点下增加一个server
``` nginx
    server {
        listen 80;
        server_name  192.168.0.18;  
        location / {
            root /home/www/fqtv/;
            index index.shtml;
        }      

    }
```

### nginx 限制ip访问
``` nginx
        server
        {
        listen 80;
        server_name xx.xx.xx.xxip;

        location / {
                allow ipxx.xx.xx.xx;
                deny all;
        }
```
### nginx 负载均衡
``` nginx
    upstream tomatoserver{
        ip_hash;
        server localhost:8081 weight=1;
        server localhost:8082 weight=1;
    }
    server {
        listen 80;
        server_name internal.tomatotv.fqyouxi.com;

        location / {
                proxy_pass http://tomatoserver/tomato-tv/;
                proxy_cookie_path /tomato-tv/ /;
                proxy_redirect off;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                client_max_body_size 10m;
                client_body_buffer_size 128k;
                proxy_connect_timeout 90;
                proxy_read_timeout 90;
                proxy_buffer_size 4k;
                proxy_buffers 6 32k;
                proxy_busy_buffers_size 64k;
                proxy_temp_file_write_size 64k;
        }
    }
```

### nginx 监听非80端口, 丢失端口, 登录后跳转到80端口
1. 如果nginx的监听端口不是默认的80端口，改为其他非80端口后，后端服务tomcat中的request.getServerPort()方法无法获得正确的端口号，仍然返回到80端口。在response.sendRedirect()时，客户端可能无法获得正确的重定向URL。
2. 在location中注意加上端口号 `proxy_set_header Host $host:8080;`

### nginx 查看安装了哪一些模块
1. nginx -V
2. 如果额外安装了一些模块 会显示 `configure arguments: --add-module=/opt/nginx_upstream_check_module-0.3.0`

### nginx 增加 nginx_upstream_check_module模块(心跳检查)
1. 下载模块包 `wget https://github.com/yaoweibin/nginx_upstream_check_module/archive/v0.3.0.tar.gz`
2. 解压 ` tar -zxf v0.3.0.tar.gz `
3. 添加补丁 ` patch -p1 < ../../nginx_upstream_check_module-0.3.0/check_1.5.12+.patch `
4. 配置nginx `./configure --add-module=/opt/nginx_upstream_check_module-0.3.0`
5. 编译安装 `make && make install`
6. 查看安装信息 `nginx -V`

### nginx 配置 nginx_upstream_check_module模块
1. 在http中的upstream里加上`check interval=3000 rise=1 fall=3 timeout=1000 type=http;` 通过http请求检查
2. 加上 `check_http_send "HEAD /tomato-tv/front/home/100080001 HTTP/1.0\r\n\r\n";` 表示向 对应的地址发送请求
3. 加上 `check_http_expect_alive http_2xx http_3xx http_5xx;` 因为我们的后端进行了全加密head, 但是检查模块里加不上自定义的head, 所以这里只好让 5xx的错误也认定为实例是正常运行的了.
4. 加上 nginx 的实例状态查看请求地址
``` nginx
        location /ngstatus {
                check_status;
                access_log off;
        }
```

### nginx 清理日志
1. 备份日志 cp xxx xxxbak.log
2. true>access.log 清空日志

或者使用 mv方式避免cp太久..., kill -USR1 `ps axu | grep "nginx: master process" | grep -v grep | awk '{print $2}'` 向 Nginx 主进程发送 USR1 信号，重新打开日志文件

``` bash
#!/bin/bash
#初始化
LOGS_PATH='/data/nginx/nginx-1.6.2/logs/'
YESTERDAY=$(date -d "yesterday" +%Y-%m-%d)
#按天切割日志
mv ${LOGS_PATH}/access.log ${LOGS_PATH}/access_${YESTERDAY}.log
#向 Nginx 主进程发送 USR1 信号，重新打开日志文件，否则会继续往mv后的文件写内容，导致切割失败.
kill -USR1 `ps axu | grep "nginx: master process" | grep -v grep | awk '{print $2}'`
#删除7天前的日志
cd ${LOGS_PATH}
find . -mtime +7 -name "*20[1-9][3-9]*" | xargs rm -f
exit 0
```
http://www.webyang.net/Html/web/article_266.html
http://zhangge.net/4152.html

### tengine 或 nginx 手工链接安装
``` bash
# 必备环境
yum install -y gcc gcc-c++
yum install -y bzip2

# 下载pcre安装
wget ftp://ftp.csx.cam.ac.uk/pub/software/programming/pcre/pcre-8.39.tar.gz
tar -zxf pcre-8.39.tar.gz
cd pcre-8.39
./configure
make
sudo make install
cd ..

# 下载zlib安装
wget http://zlib.net/zlib-1.2.8.tar.gz
tar -zxf zlib-1.2.8.tar.gz
cd zlib-1.2.8
./configure 
make
sudo make install
cd ..

# 下载openssl
wget http://www.openssl.org/source/openssl-1.0.2f.tar.gz
tar zxf openssl-1.0.2f.tar.gz 
cd openssl-1.0.2f
cd ..

# 下载jemalloc
wget https://github.com/jemalloc/jemalloc/releases/download/4.3.1/jemalloc-4.3.1.tar.bz2
tar xjf jemalloc-4.3.1.tar.bz2 
cd jemalloc-4.3.1/
./configure 
make
make install
cd ..

# 下载安装nginx or tengine
tar zxf tengine-2.2.0.tar.gz 
cd tengine-2.2.0/
./configure --prefix=/opt/nginx --with-openssl=../openssl-1.0.2f --with-jemalloc=../jemalloc-4.3.1
make
sudo make install

```
安装目录在 /opt/nginx下

### nginx 无法转发 header
header name 在有下划线的情况下会被nginx忽略掉. 因为nginx要避免在转给CGI的时候出现歧义, 然而java程序并不用什么CGI傻逼. so, 尽管放心的开启吧
```
http {
    underscores_in_headers on | off;
}
```
http://nginx.org/en/docs/http/ngx_http_core_module.html#underscores_in_headers