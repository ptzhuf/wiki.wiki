### nexus6p 修复wifi上的xx叉叉
1. 首先开启usb调试，然后用数据线连接电脑和手机。
2. 然后解决好您的adb驱动问题，具体教程见：http://www.pixcn.cn/thread-1084-1-1.html
3. 在电脑开始菜单-运行 输入cmd，打开命令提示符
依次输入下面语句
(以下办法支持安卓7.1.2/7.1.1)
adb shell settings put global captive_portal_https_url https://www.google.cn/generate_204

然后开启飞行模式，然后关闭飞行模式解决！亲自测试有效！


下面语句对安卓7.1/7.0有效
adb shell settings delete global captive_portal_server  
adb shell settings put global captive_portal_detection_enabled 0
[参考](http://www.pixcn.cn/article-2990-1.html)