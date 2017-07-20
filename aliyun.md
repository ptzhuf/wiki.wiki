### aliyun 启动云监控
先安装后运行
`/usr/local/cloudmonitor/wrapper/bin/cloudmonitor.sh start`
**安装云监控成功,页面显示没数据如何处理？**

首先确认云监控是否正确运行
`sudo /usr/local/cloudmonitor/wrapper/bin/cloudmonitor.sh status` # 正常运行 cloudmonitor is running: PID:14253, Wrapper:STARTED, Java:STARTED# 未运行  cloudmonitor is not running.
查看云监控日志确认数据提交成功
`sudo tail -100 /usr/local/cloudmonitor/logs/cloudmonitor.log` #正确   提交指标完成,耗时:435ms #错误   提交指标错误:xxxxxxxx