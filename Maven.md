### maven 一次编译, 打出开发 测试 生产包 (多环境打包)
把同名包打在不同的目录中

1. 配置pom properties
```
	<properties>
		<war-outputDirectory></war-outputDirectory>
	</properties>
```
2. 配置pom war plugin
<pre>`
	<configuration>
		<outputDirectory>${project.build.directory}\${war-outputDirectory}</outputDirectory>
	</configuration>
`</pre>
3. `mvn clean compile` 编译
4. `mvn resources:resources war:war –DoutputDirectory=development –Pdevelopment` 打开发环境包
5. `mvn resources:resources war:war –DoutputDirectory=test –Ptest` 打测试环境包
6. `mvn resources:resources war:war –DoutputDirectory=product –Pproduct` 打生产环境包
传统的方案是直接profile 加上 -P 执行三次package, 那样由于时空的特性, 这三个包的编译一定是不同时间发生的. 这样就会存在依赖的snapshot包发生变化导致编译的class结果不同. 这里的方案在compile以后只进行resources的过滤拷贝, 以及war的组合操作, 这样就不会有重编源代码的风险了~!

### maven中使用 自定义的 archetype
指定catalog为部署 archetype的仓库即可获取. 不带参数默认只会从中央仓库与本地仓库获取, 不管你的mirrorof是否配置了私服.
```
mvn archetype:generate -DarchetypeCatalog=http://nexus.sdp.nd/nexus/content/repositories/android/
```

### 淘宝的maven库
```
    <mirror>
        <id>tae</id>
        <name>Taobao maven public</name>
        <url>http://mvnrepo.tae.taobao.com/content/groups/public/</url>
        <mirrorOf>central</mirrorOf>
    </mirror>
```

### nexus 3
nexus 3 不能使用root用户
```
useradd nexus
su - nexus
bin/nexus start
```

### nexus 3 上传包到私服
`mvn deploy:deploy-file -Dfile=E:/temp/lib/alipay-sdk-java20161129201425.jar -DgroupId=alipay-sdk-java -DartifactId=alipay-sdk-java -Dversion=20161129201425 -Dpackaging=jar -Durl=http://internal.nexus.taoqicar.com/repository/thirdparty/ -DrepositoryId=thirdparty`

在settings中必须配置了对应 repositoryId的 server的 username 与 password
```
	<server>
		<id>thirdparty</id>
		<username>admin</username>
		<password>admin123</password>
	</server>
```