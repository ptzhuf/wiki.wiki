# 实体主机安装ubuntu
1. 下载rufus
2. 下载ubuntu镜像 20.04.2
3. 使用rufus 写入镜像到u盘


# 关闭自动休眠
1. systemctl stauts sleep.target 看下状态
2. `sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target` 关闭休眠
