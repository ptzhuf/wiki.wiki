# 实体主机安装ubuntu ( i5-10400)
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
* 进入`https://github.com/v2fly/v2ray-core/releases` 选择版本, 如`https://github.com/v2fly/v2ray-core/releases/tag/v4.41.1`
* 



# 关闭自动休眠(默认间隔一段时间后会自动休眠)
1. systemctl stauts sleep.target 看下状态
2. `sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target` 关闭休眠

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