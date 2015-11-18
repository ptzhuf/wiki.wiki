### 安装过程 （最好选择英文模式安装， 避免用户目录下的文件夹都是中文的 下载， 文档什么的）
1. 通过UltraISO 把下载好的 centos 7 dvd 镜像, 制作硬盘启动给格式化到usb里
2. 修改U盘卷标, 为一个容易输入的名称比如  centos7
3. 将U盘插入需要安装系统的实体机, 启动电脑选择U盘启动
4. 进入安装选择界面 按下tab按键, 修改`LABEL=CentOS\x207\x20x86_64` 为 `LABEL=centos7`
5. 选择安装
6. 根据推荐配置配置好硬盘, 此处注意回收所有硬盘资源.
7. 按需选择安装 gnome桌面 
8. 创建一个用户, 设置root用户密码
9. 安装完成后重启. 进入系统.

### 如果遇到network怎么搞都是失败的, 总是显示有线电缆未连接
1. 检查是否有多张网卡, 网线是否插对了.
2. 检查多网卡中 ifcfg的配置是否描述了HWADDR, 可以通过 IP ADDR查看网卡地址
3. 查看是否启用  NetworkManager-wait-online.service 服务, 可以通过 systemctl enable xxx 来启用
4. 重启试试看

### 如何打开拼音输入法
1. 进入系统工具→设置
2. 打开区域语言选项
3. 找到中文(中国)
4. 打开设置 添加拼音输入
5. 删除中文输入
6. super + 空格 就可以切换出拼音输入法了

### 安装flash插件
1. 进入 adobe flash插件的安装页面
2. 选择 其它linux(rpm)的版本. 6M多
3. 安装完成

### 安装QQ
1. 待续....

### 添加terminal快捷键
1. 设置-键盘
2. 自定义快捷键
3. 名称随便写'terminal' 命令'gnome-terminal' 确定
4. 点击新的快捷键修改快捷键 比如 win + t

### 安装chrome
1. 进入http://www.google.cn/chrome/ 下载rpm包 https://dl.google.com/linux/direct/google-chrome-stable_current_x86_64.rpm 到`/opt`下
2. 如果使用 `rpm -ivh `方式安装会报错 `lsb >= 4.0 被 google...需要`, 所以我们使用 `yum localinstall `的方式让yum自己来解决依赖问题.

### 安装远程桌面 tiger vnc
http://www.bkjia.com/Windowsjc/1047026.html

### 设置静态ip
1. 如果是使用 NetManager的服务, 那么光是修改网络配置是不够的, 这里选择关闭掉 NetManager `systemctl stop Netmanager`
2. 可以通过界面直接修改ip或者通过配置文件
3. 重启network服务 ` systemctl restart network `