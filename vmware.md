### 使用典型模式,快速安装centos minimal 报错
1. centos minimal不可以使用快速安装
2. 典型创建虚拟机的时候选择稍后安装系统
3. 把系统载入到创建好的虚拟机光驱中
4. 启动,通过引导安装 centos minimal

### centos minimal使用静态ip怎么访问网络
1. 查看 vmnet 8 的 子网地址
2. 查看 vmnet 8 dhcp 的 分配地址
3. 查看 vmnet 8 的nat设置中的网关地址
4. 设置 /etc/sysconfig/network-script/ifcfg-eth0 中的 ip, 子网掩码, 网关等, 一般都要用 `.2`的地址作为网关dns等
<pre>
DEVICE=eth0
HWADDR=00:0C:29:DD:9B:EC
TYPE=Ethernet
UUID=0a046847-a4cb-41a5-9f95-71e25278e9a7
ONBOOT=yes
NM_CONTROLLED=yes
BOOTPROTO=none
IPADDR=192.168.33.129
NETMARSK=255.255.255.0
PREFIX=24
GATEWAY=192.168.33.2
DNS1=192.168.33.2
DEFROUTE=yes
IPV4_FAILURE_FATAL=yes
IPV6INIT=no
NAME="system eth0"
USERCTL=no
</pre>
5. 设置dns 服务器 `vi /etc/resolv.conf`
<pre>
nameserver 192.168.33.2
</pre>
6. 重启network `service network restart`

### 如何在centos minimal中安装 vmware
http://www.ytyzx.net/index.php?title=%E5%A6%82%E4%BD%95%E5%9C%A8Linux(CentOS_7)%E5%91%BD%E4%BB%A4%E8%A1%8C%E6%A8%A1%E5%BC%8F%E5%AE%89%E8%A3%85VMware_Tools&variant=zh

### 虚拟机无法打开磁盘 "或者某一个快照所依赖的磁盘 原因：未能锁定文件"的解决办法
http://blog.sina.com.cn/s/blog_74e0ca8e0101nudz.html

### 克隆 clone vmware虚拟机
http://pangge.blog.51cto.com/6013757/1294026

1. 右键虚拟机标签
2. 管理
3. 克隆
4. 选择完整克隆(链接克隆会使用原虚拟机的快照, 之后保存不同客户的delta变更. 可以使用在虚拟桌面上)
5. 输入新的虚拟机名称与地址
6. 等待完成
7. 启动登录新的系统
8. 通过`ifconfig`查看网络状况` 可能只有lo 没有 eth0 可能还会有 eth1
9. 为了让系统内核找到eth0, 修改rules.d `cd /etc/udev/rules.d/`
10. `vi 70-persistent-net.rules`
11. 注释掉eth0的配置, 修改eth1 的配置的NAME为eth0, 并且记住其MAC地址
12. 更换mac与ip
  12.1. `cd /etc/sysconfig/network-scripts`
  12.2. `vi ifcfg-eth0`
  12.3. 修改HWADDR为刚才记录的mac地址, 修改IP为一个新的IP地址
13. 重启`reboot`


### vmware-tools安装不上, initctl: Job failed to start
1. 确定是否有安装 fuse-libs  `yum list fuse-libs` 一般minimal的 centos没有装
2. 强制安装 fuse-libs `yum -y install fuse-libs`
3. 重新配置一次 vmware-tools `vmware-config-tools.pl`

http://gmt-24.net/archives/1073

### 安装vmware-tools The path "" is not a valid path to the 3.10.0-229.4.2.el7.x86_64 kernel headers.
http://www.bubuko.com/infodetail-903317.html

### vmware虚拟机与主机同步
1. 选中需要同步的主机，右键“setting”-->"Options"里面选择“Vmware Tools”,将时间同步那个选项打钩，时间同步完成。
2. 安装vmtools重启虚拟机

### 虚拟机中centos7 提示有线电缆断开
1. 查看vmware是否是NAT 共享主机ip
2. 打开serviecs.msc 打开vmware DHCP服务与vmware NAT 服务

### popos 安装vmwaretool
1. sudo apt install open-vm-tools
2. sudo apt install open-vm-toolsdesktop     (桌面应用需要)