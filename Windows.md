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