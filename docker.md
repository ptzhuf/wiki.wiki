# docker desktop for windows  安装

1. Docker Desktop 官方下载地址： https://hub.docker.com/editions/community/docker-ce-desktop-windows 使用专业、企业、教育版本。
2. 安装hyper-v
2.1. 方案一：win+x，F（应用和功能）→ 设置里左侧：程序和功能→启用或关闭windows功能→弹出对话框中勾选所有hyper-v选项。
2.2. 方案二：powershell：`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`
3. 安装docker desktop for windows, 官网 https://hub.docker.com/?overlay=onboarding 下载，一路安装（下载要注册dockerid）。
4. 安装完成后会自启动，如果报错wsl问题就如下解决wsl问题。
5. 手动安装wsl https://docs.microsoft.com/zh-cn/windows/wsl/install-win10
- 5.1. 安装 powershell `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`
- 5.2. 启用虚拟机 powershell `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart` 完成→重启。
- 5.3. 下载linux内核 https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi 安装
- 5.4. 设置默认linux 发行版的wsl版本 powershell： `wsl --set-default-version 2`
- 5.5. 安装发行版linux
- 5.6. 已有安装过的发行版 通过 powershell `wsl --list --verbose` 列出，通过`wsl --set-version <distribution name> <versionNumber>` 来修改wsl版本到2.
- 5.7. 如果出现问题“安装失败并出现错误 0x80070003”，则调整“设置”->“系统”-->“存储”-> “更多存储设置”： 更改新内容的保存位置” 到C盘。不能在其他盘。
6. 如果启动docker出现wsl xxx报错，执行powershell `netsh winsock reset`，后重启即可，不知为何。

注意：testcontainer不支持docker windows模式，必须用docker linux模式，不然会报错。

# 常用指令
| 含义 | 命令 |
| ---- | ---- |
| 启动 | `docker-compose -f xxx.yml up -d` |
| 进入容器 | `docker exec -it ${docker_image_name} /bin/bash` | 
