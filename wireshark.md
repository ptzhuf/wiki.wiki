### 如何写filter
`http && (http.host contains module || ip.src == 172.24.133.123)`此段过滤http协议, 仅包含host中包含"module"串的或者从指定ip发来的包

### 如何展示返回的utf-8信息, 在wireshark中是乱码
1. 选中要展示的信息, 右键`export selected packet bytes...`
2. 将导出的文件用文本编辑器(比如 notepad +)打开, 就可以看到utf-8后的文字了.