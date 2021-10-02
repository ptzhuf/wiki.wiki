### 问题：springboot应用只需要使用 java -jar xx.jar就可以运行一个嵌入式的tomcat，如果把它作为一个jenkins的任务，必然是自动运行的，通过publish over ssh插件，对远程机子执行启动的命令，这样会导致卡死jenkins的任务构建，日志直接打印在了jenkins构建任务的console中，所以要怎么把运行后台化呢？
1. 通过`nohup **** & `的方式把linux进程后台化，`nohup /usr/local/java/jdk1.7.0_67/bin/java -jar /opt/html/portal-cc-tools-0.1.0-SNAPSHOT.jar > /opt/html/tools.log &`
2. 关于如何自动关闭掉运行中的进程，请见另外一篇wiki → https://github.com/ptzhuf/learning/wiki/tomcat

### spring security 无法登录
1. spring security提供默认的用户名 user
2. spring security启动的时候会在控制台中打印密码, 比如 
```
2015-04-03 11:20:26.583  INFO 7096 --- [ost-startStop-1] b.a.s.AuthenticationManagerConfiguration : 

Using default security password: 253a9d6d-548e-479c-a755-5ee0406aaee6

```
3. 使用用户名密码在页面上登录.

### spring-boot 项目打war包不使用web.xml发到tomcat访问404
1. 修改pom, 1.1.9 以及以下支持7
```
	<dependencyManagement>
		<dependencies>
			<dependency>
				<!-- Import dependency management from Spring Boot -->
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-parent</artifactId>
				<version>1.1.9.RELEASE</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>


	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
		<pluginManagement>
			<plugins>
				<plugin>
					<groupId>org.apache.maven.plugins</groupId>
					<artifactId>maven-war-plugin</artifactId>
					<configuration>
						<failOnMissingWebXml>false</failOnMissingWebXml>
					</configuration>
				</plugin>
				<!-- Support our own plugin -->
				<plugin>
					<groupId>org.springframework.boot</groupId>
					<artifactId>spring-boot-maven-plugin</artifactId>
					<executions>
						<execution>
							<goals>
								<goal>repackage</goal>
							</goals>
						</execution>
					</executions>
					<configuration>
						<mainClass>${start-class}</mainClass>
					</configuration>
				</plugin>
			</plugins>
		</pluginManagement>
	</build>

```
2. Application启动类必须继承`SpringBootServletInitializer`, 并实现
```
    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
        return application.sources(ModuleMngApplication.class);
    }
```

http://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/#howto-create-a-deployable-war-file

### 打包使用maven的resources filter不生效
在springboot 1.3以后:

Maven resources filtering

If you use the spring-boot-starter-parent, Maven tokens are only filtered using @ now. This prevents any Spring placeholders in your configuration (e.g. ${foo}) to be be expanded by the build.

Concretely, if you are still using the standard format (i.e. ${project.version}) please migrate them (@project.version@) or override the maven-resources-plugin configuration.

### 怎么添加String to ZonedDateTime的支持
方法1:
```
package com.taoqi.car.config;

import com.taoqi.car.domain.util.JSR310DateConverters;
import org.springframework.context.annotation.Configuration;
import org.springframework.format.FormatterRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurerAdapter;

/**
 * 添加ZonedDateTime的装换配置.
 * Created by ptzhuf on 2016/11/7.
 */
@Configuration
public class ZonedDateTimeConfiguration extends WebMvcConfigurerAdapter {

    @Override
    public void addFormatters(FormatterRegistry registry) {
        registry.addConverter(new JSR310DateConverters.StringToZonedDateTimeConverter());
    }
}
```
方法2: 在字段上加注解
```
import org.springframework.format.annotation.DateTimeFormat;
import static org.springframework.format.annotation.DateTimeFormat.ISO.DATE_TIME;
    @DateTimeFormat(iso = DATE_TIME)
```

### 集群下的任务调度
* 方法1: 使用aop+配置文件决定当前实例是否要启用schedule
* 方法2: 直接使用 @Profile 配合
```
@Profile(value = Constants.SPRING_PROFILE_SCHEDULE)
```
@Profile决定了在active的profile匹配的时候才会实例化当前被注解的bean

* 方法3: 单独创建一个工程, 专门做定时器调用远程服务.

### 使用@ConfigurationProperties 启动时候提示找不到对应的bean
```No qualifying bean of type 'com.example.demo.RestTeamplateFactoryProperties' available: expected at least 1 bean which qualifies as autowire candidate. Dependency annotations: {@org.springframework.beans.factory.annotation.Autowired(required=true)}```

实际原因是 没有扫描到 properties的bean. 有两种方法解决:
1. 在properties属性上加入@Component或者@Configuration
2. 在main类上添加注解 @EnableConfigurationProperties({A.class, B.class, .....})

### nginx 配置https后, 进入到spring web 提示 invalid cors 跨越请求被拒绝
* nginx 中设置了ssl配置
```
    server {
        listen       443 ssl;
        ssl_certificate      /opt/nginx/cert/minipro/dev/wanju.12301dev.com.pem;
        ssl_certificate_key  /opt/nginx/cert/minipro/dev/wanju.12301dev.com.key;
    }
```
* 




