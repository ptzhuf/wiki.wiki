### windows 安装openldap
1. 下载
2. 一路下一步, 选择bdb 数据库

### windows 启动 openldap
1. `slapd.exe -d 1 -f ./slapd.conf  ` 传统的方式已经不行了, 必须要带上 -f
