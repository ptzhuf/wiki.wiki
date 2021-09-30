# 实体主机安装ubuntu 20.04.2 ( i5-10400)
1. 下载rufus
2. 下载ubuntu镜像 20.04.2
3. 使用rufus 写入镜像到u盘, mbr, 一切默认(u盘没问题的话)
4. 插入U盘到实体主机,开机连续按下del进入bios
5. bios中选择u盘开机.
6. 进入安装选择界面, 选择ubuntu. (直接按下enter会导致安装过程黑屏, 应该是10400集成的核显uhd630 不被ubuntu所支持), 所以要按下e进入修改
7. 找到quiet slash 修改后面的`---` 为 `$vt_handoff acpi_osi=linux nomodeset`, 按下F10
8. 安装一路顺畅, 选择清除磁盘, 单磁盘全新安装单系统.
9. 安装完成提示拔出 U盘(媒体介质). 启动
10. 进入系统选择页面, 选择ubuntu, 这里要再次按e修改, 不然还是会黑屏
11. 同上,找到quite splash 修改后面的 `---` 为 `$vt_handoff acpi_osi=linux nomodeset`. F10进入系统
12. 上述步骤后, 每次进入系统还是都会黑屏, 需要反复配置, 成功进入系统后应该修改系统配置, 如下
13. `sudo chmod +w /boot/grub/gurb.cfg` `sudo gedit /boot/grub/grub.cfg`
14. 搜索quiet splash 后面的 --- 全部修改成`$vt_handoff acpi_osi=linux nomodeset`
15. ctrl + s 保存
16. 关闭
17. `sudo chmod -w /boot/grub/grub.cfg`
18. 完成, 下次进入系统不需要修改grub了. 

# 安装fq代理 v2ray, qv2ray
## 安装qv2ray
1. 安装工具 `sudo apt install gnupg ca-certificates curl`
2. 安装证书 `curl https://qv2ray.net/debian/pubkey.gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/qv2ray-stable-archive.gpg`
3. 添加lsb_release 模块 `apt-get update && apt-get install -y lsb-release`
4. 添加仓库 `echo "deb [arch=amd64] https://qv2ray.net/debian/ `lsb_release -cs` main" | sudo tee /etc/apt/sources.list.d/qv2ray.list` 原qv2ray站点指令有误
5. 安装`sudo apt update` `sudo apt install qv2ray`
## 安装v2ray core
* 进入`https://github.com/v2fly/v2ray-core/releases` 选择版本, 如`https://github.com/v2fly/v2ray-core/releases/tag/v4.41.1` 下载`v2ray-linux-64.zip`
* 上面安装的qv2ray 应该在当前用户目录下, 在目录下创建一个vcore `mk vcore` 
* 将下载的v2ray 压缩包在vcore中解压
* 配置v2ray中的可执行权限, chmod +x , 怕麻烦就777吧.
* 运行`sudo qv2ray` 
* 在`首选项` , `内核设置`中配置`v2ray`执行文件, 以及v2ray资源目录(geoip.dat\geosite.dat所在目录).
* 配置后点击`检查v2ray核心设置` 来验证你的核心设置
* 订阅: 在qv2ray的主窗口中选择'默认分组', 点击底部的'分组'按钮, 在弹出的窗口中, 设置分组名称, 点击订阅设置, 勾选'此分组是一个订阅', 配置订阅地址, 然后点击'更新订阅', 'ok'
* 在qv2ray主界面点击分组名称, 打开分组下拉列表, 右键分组名称测速. 双击延迟最小的那个连上
* 配置系统代理, 打开qv2ray的首选项中的`入站设置`, 勾选`设置系统代理`
* 打开系统配置, `网络`, 设置手工代理, 填入http\https\socks5\ftp, 除了socks5, 其他都是配置到http的端口. 
* 配置firefox, firefox里需要手工选择使用系统代理.
* 配置chrome, chrome不需要配置, 新版本chrome自动使用系统代理

参考 https://qv2ray.net/getting-started/



# 关闭自动休眠(默认间隔一段时间后会自动休眠)
1. systemctl stauts sleep.target 看下状态
2. `sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target` 关闭休眠

# 安装ssh
1. `sudo apt update` `sudo apt install openssh-server`
2. 启动ssh`sudo systemctl start ssh`
3. 如果有防火墙可能需要允许ssh `sudo ufw allow ssh`

# 安装远程桌面
1. 安装xrdp `sudo apt install xrdp`
2. 启用xrdp `sudo systemctl enable --now xrdp
3. 打开防火墙 `sudo ufw allow from any to any port 3389 proto tcp`
4. 可以在windows上通过`mstsc`进行远程连接了, 连接之前要先手动注销linux ubuntu里正在运行桌面的用户..


# 远程xrdp黑屏
1. `sudo gedit /etc/xrdp/startwm.sh`
2. 增加 两行unset片段, 如下
```
if test -r /etc/profile; then
        . /etc/profile
fi

unset DBUS_SESSION_BUS_ADDRESS
unset XDG_RUNTIME_DIR

test -x /etc/X11/Xsession && exec /etc/X11/Xsession
exec /bin/sh /etc/X11/Xsession
```

# 安装chrome
从chrome官网下载完直接安装会提示无法安装.
1. 从chrome官网下载
2. 进入目录 `sudo apt install ./chromexxx`

# 安装向日葵
1. 进入向日葵官网下载向日葵11 for linux图形版本 `https://sunlogin.oray.com/download/`
2. 直接安装图形版本无太多问题.
3. 启动配置帐号绑定即可.

# 生成git ssh key
1. `cd ~/.ssh` 没有的话创建一个, 有的话做一下备份, `mkdir key_backup` `mv id_isa* key_backup`
2. 生成key `ssh-keygen -t rsa -C "yourmail@yourmaildomain"`
3. 一路回车不要修改默认路径, 不要添加密码
4. 拷贝id_rsa.pub 里的内容到需要使用ssh公钥的地方.

# 安装nodejs
1. `sudo apt install nodejs`
2. `node --version` 查看版本为 v10.19.xx
3. `sudo apt install npm` 安装npm
4. `sudo npm install -g n` 安装nodejs版本切换工具n
5. `sudo n stable`用n安装稳定版nodejs
6. `node --version` `npm --version` 查看版本 还是旧版 以及打印异常
7. 关闭终端重新打开, 查看版本正常为最新稳定版了.

# 安装docker
1. 安装必要包: `sudo apt update` `sudo apt install apt-transport-https ca-certificates curl gnupg-agent software-properties-common`
2. 导入库密钥: `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
3. 添加存储库: `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`
4. 安装Docker CE: `sudo apt update` `sudo apt install docker-ce`
5. 添加命令组: `sudo usermod -aG docker $USER`
6. 注销登陆尝试: `docker container run hello-world`  不注销的话, 需要sudo
## 安装docker-compose
1. 获取dcoker-compose 到/usr/local/bin/docker-compose `sudo curl -x socks5://127.0.0.1:1089 -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
2. 配置权限 `sudo chmod +x /usr/local/bin/docker-compose`
3. 运行 `docker-compose --version` 看看, 如果没权限干脆给777吧
4. 运行个jhipster工程里的kafka看看, `sudo docker-compose -f ./kafka.yml up -d` 注意之前安装docker没注销要有sudo

# 使用VPN连接公司内网(L2TP)
1. 安装l2tp `sudo apt install network-manager-l2tp network-manager-l2tp-gnome`
2. 打开 **网络** VPN 点击加号添加, 选择 **第2层隧道协议(L2TP)`
3. 输入:名称\网关(VPN对外的IP地址)\用户名\密码
4. 如果连接不上尝试修改**ppp配置** 钩上点对点加密
5. 启用VPN: 在右上角或者**网络**界面打开.
6. 尝试访问内网`ping 192.168.20.1` 无法访问
7. 查看路由表 `route` 发现路由表中走**ppp0**的vpn网络的地址里没有**192.168.20.1**
8. 添加路由表 `sudo route add -net 192.168.20.0 netmask 255.255.255.0 gw 172.16.10.1` 
9. 尝试访问, 成功!

# 安装钉钉dingtalk
1. `https://www.v2ex.com/t/800246` 查看下v2ex有没有新版本的钉钉. 目前官方没有直接放出linux版本的钉钉
2. 下载deb `https://dtapp-pub.dingtalk.com/dingtalk-desktop/xc_dingtalk_update/linux_deb/Release/com.alibabainc.dingtalk_1.0.0.285_amd64.deb`
3. 双击安装, 如果之前有安装, 建议先卸载
4. 安装完成后直接打开即可. 这个版本快捷键基本没用...

# 安裝nginx
1. 安装pcre `sudo apt install libpcre3 libpcre3-dev`
2. 安装zlib `sudo apt install zlib1g zlib1g-dev`
3. 安装openssl 看情况可选
4. 安装 `./configure --prefix=/opt/nginx --with_ssl_module` `make` `make & install`
 
# 安装搜狗输入法
TODO 