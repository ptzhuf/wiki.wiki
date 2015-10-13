### apache 安装
1. http://httpd.apache.org/docs/2.4/install.html
2. 注意需要有 apr and apr util放置到apache解压出来的 http/srclib目录下对应的 apr apr-util里.
3. 需要有 pcre, 下载地址 http://jaist.dl.sourceforge.net/project/pcre/pcre/8.36/pcre-8.36.tar.bz2
4. 编译pcre 需要有gcc-c++ yum -y install gcc-c++ (gcc 最好也有)
5. ./configure && make && make install 安装pcre
6. 安装httpd

### 限速模块mod_bw的安装
1. http://blog.163.com/mrxie896@126/blog/static/53311987201362444746321/
2. 如果apache 2.4 遇到问题可以查看上面网址,如果网址丢失可以看看http://httpd.apache.org/docs/2.4/developer/new_api_2_4.html

### httpd:未被识别的服务
1. 使用 apachectl启动

### Could not reliably determine the server’s fully qualified domain name, using 127.0.1.1 for ServerName
1. 没有在httpd.conf中设置好ServerName  设置为ip就能正常启动了


### Forbidden 无法访问
1. 修改httpd.conf 中的 Directory节点下的 require all denied  可以注释掉
2. 修改vhost配置里的节点在VirtualHost 中加上一个节点
<pre>`
        <Directory "/data/ftp">
                Options FollowSymLinks Indexes
                AllowOverride None
                Allow from all
                Order allow,deny
        </Directory>
`</pre>