# sonar windows 下安装启动
1. 下载 https://www.sonarqube.org/downloads/  download for free 你懂得
2. 解压下载到的`sonarqube-8.8.0.42792.zip`
3. 打开解压后的`conf\sonar.properties`，看到文件里有四中数据库，分别是h2嵌入式，oracle，postgresql，mssql。很显然要么用h2，要么当然是用postgresql咯
4. 安装postgresql。。。详见底下
5. 通过pgadmin链接数据库，创建一个sonarqube数据库
6. 修改sonarqube。propertise文件，调整jdbc用户名、jdbc链接url `sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonarqube`
7. 启动sonarqube，powershell切换到`bin\windows-x86-64`, 运行`StartSonar.bat`, 发现提示必须jdk11以上
8. 当然去下载openjdk16咯，为什么是open，你懂得。
9. 使用jdk16启动发现，启动失败。重新下载openjdk11.。。。
10. 成功启动soanrqube



## postgresql windows 下安装启动
1. 下载 https://www.postgresql.org/download/ download windows版本。
2. 安装 `postgresql-13.2-2-windows-x64.exe`
3. 初始化数据库 powershell下进入bin目录 `./initdb.exe -D e:/postgresql/13/data`
4. 启动数据库 `.\pl_ctl.exe start -D e:/postgresql/13/data` 默认账号为当前主机登录名。