### 开网页出现dns probe finished no Internet
进入命令行窗口:
```
netsh int ip reset
netsh winsock reset
ipconfig/flushdns
```
重启电脑