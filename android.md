###  问题：Please ensure that adb is correctly located at
1. 查看进程管理器中，没有adb程序
2. 查看默认adb端口是否被占用，netstat -aon | findstr "5037"
3. kill 占用端口的程序
4. 重启电脑

### 问题：eclipse使用android-maven-plugin:3.6.0的时候无法支持generate-sources与proguard的两个goal，如果使用eclipse的life-mapping去ignore掉这两个goal会导致直接使用run as的时候打在bin下的apk包没有把maven依赖的jar打进去，以致无法运行
1. 安装android m2e-connector，update site：http://rgladwell.github.io/m2e-android/updates/
<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=1171" title="Drag and drop into a running Eclipse Indigo workspace to install Android for Maven Eclipse">
  <img src="http://marketplace.eclipse.org/sites/all/modules/custom/marketplace/images/installbutton.png"/>
</a>(←正常的有marketplace的eclipse只要拖动这个小图标到eclipse里就可以安装插件了~！棒棒哒)
2. pom中去掉eclips life mapping 的plugin配置
3. maven update project
到此run as/debug as就都可以用了~！

### 问题：android调试启动模拟器太慢
1. http://www.360doc.com/content/13/1002/18/532901_318605525.shtml

### 问题：android apk签名
jdk1.7.0_60\jre\..\bin\jarsigner.exe -sigalg MD5withRSA -digestalg SHA1 -keystore debug.keystore -storepass xxxE:\workspace\zhufu-ma-demo\target\zhufu-ma-demo.jar xxxxxxx<br />
根据密钥库加密，算法必须对，storepass密码与最后的别名必须对

### 问题：android apk签名的时候提示 java.util.zip.ZipException: invalid entry compressed size (expected xxx but got xxx bytes)
1. 要在android-maven-plugin中去掉默认的debug签名，因为正常打包插件是会用debug的key来给apk签名的。
2. `<configuration><sign><debug>false</debug></sign><deleteConflictingFiles>true</deleteConflictingFiles>   </configuration>`

### 打包出来的程序安装提示安装包错误, 直接运行到真机失败
1. 检查打包出来的AndroidManifest.xml 文件, 看看manifestPackage的值是否包含了中划线等非法字符.
2. 修改pom.xml中的android-maven-plugin的renameAndroidManifest属性.


### android maven 如何构建 so项目(NDK-BUILD)
1. 按照ndk-build规范写好Android.mk(可选Application.mk)
2. 为项目添加`pom.xml`
```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>a</groupId>
	<artifactId>cmdctrl</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<packaging>so</packaging>
	<build>
		<plugins>
			<plugin>
				<groupId>com.simpligility.maven.plugins</groupId>
				<artifactId>android-maven-plugin</artifactId>
				<version>4.1.1</version>
				<extensions>true</extensions>
			</plugin>
		</plugins>
	</build>

	<distributionManagement>
		<repository>
			<id>android-releases</id>
			<name>Nexus Release Repository</name>
			<url>
                http://nexus.sdp.nd/nexus/content/repositories/android
            </url>
		</repository>
		<snapshotRepository>
			<id>android-snapshots</id>
			<name>Nexus Snapshot Repository</name>
			<url>
                http://nexus.sdp.nd/nexus/content/repositories/android_snapshot
            </url>
		</snapshotRepository>
	</distributionManagement>
</project>
```
3. `mvn clean deploy` 即可直接部署.


### maven编译so的时候报错: [DEBUG] [INFO] make.exe: *** No rule to make target `libcmdctrl'.  Stop.
执行ndk-build libxxxx的时候会报这个错误, 因为在 Android.mk里的`LOCAL_MODULE` 不能用`lib`开头. 同样的使用maven后`pom.xml`的`artifactId`也不能使用`lib`开头. 去掉lib后即可正常执行.

### android 程序运行启动的时候报错, "ADB not responding. If you'd like to retry, then please manually kill "adb.exe" and click 'Restart'”错误
1. `netstat -ano | findstr 5037` 查询谁占用了端口
2. 根据pid打开任务管理器查到一个kadb的程序
3. 杀掉该程序.(酷狗音乐是傻逼)