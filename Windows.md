### 开网页出现dns probe finished no Internet
进入命令行窗口:
```
netsh int ip reset
netsh winsock reset
ipconfig/flushdns
```
重启电脑

### 如何将win11右键菜单恢复成win10模式（始终显示更多）
在命令行输入如下，改为win10模式
```
reg.exe add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve
```
完成后在任务管理器中, 找到"Windows 资源管理器"右键"重启"

输入如下恢复win11模式：
```
reg.exe delete "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /va /f
```
完成后在任务管理器中, 找到"Windows 资源管理器"右键"重启".
参考:
https://zhuanlan.zhihu.com/p/550043382

### 安装wsl
1. `win + r` 输入 `appwiz.cpl`
2. 左侧边栏，启用或关闭windows功能
3. 勾选`适用于windows的linux子系统` `虚拟机平台`
4. 立即重启
5. powershell 设置代理,以vn为例端口为`10809` , `$env:HTTP_PROXY="http://127.0.0.1:10809"` `$env:HTTPS_PROXY="https://127.0.0.1:10809"`
6. powershell `wsl --set-default-version 2` `wsl --update` `wsl --install` 完成后会安装最新版ubuntu, 输入用户名密码

### wsl: 检测到 localhost 代理配置，但未镜像到 WSL。NAT 模式下的 WSL 不支持 localhost 代理
```
[experimental]
autoMemoryReclaim=gradual  
networkingMode=mirrored
dnsTunneling=true
firewall=true
autoProxy=true
```
关闭wsl`wsl --shutdown`再重启`wsl`