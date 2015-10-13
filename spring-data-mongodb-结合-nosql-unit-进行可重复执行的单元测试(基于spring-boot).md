# spring data mongodb 结合 nosql unit 进行可重复执行的单元测试
由于在传统关系型数据库中, 我们可以通过dbunit框架来进行可重复执行的单元测试, 完成单元测试的数据初始化与清理.但是改用nosql型数据库后. dbunit就无法支持非sql的脚本了, 比如mongodb的json数据. 所以我们寻找了一种新的jar包来替换dbunit, 那就是[nosqlunit](https://github.com/lordofthejars/nosql-unit/tree/master/nosqlunit-demo/src/main/java/com/lordofthejars/nosqlunit/demo/mongodb).并且由于一些线上环境的原因, 我们的开发以及QA环境的数据库不能被无限重置,所以只好使用内存式的mongodb数据库[fongo](https://github.com/fakemongo/fongo), 来进行我们的单元测试了.下面我们介绍一下具体的做法:
## 初始配置
* 首先拷贝我们项目中的application.properties到`src/test/resources`目录下, 并删除掉其中所有的spring data mongodb配置.因为我们要使用Fongo 不是使用使用properties文件来配.
* 拷贝我们的main入口类到src/test/java/的包下, 并在其中加入一个静态类继承`AbstractMongoConfiguration`, 在其中配置好使用Fongo的mongodb, 并且用@Bean注解好返回Mongo的函数. 这样nosqlunit才能在applicationContext里找到并使用对应的mongo bean对象.
```
/**
 * 应用启动类.
 * @author ptzhuf
 *
 */
@Configuration
@ComponentScan
@EnableAutoConfiguration
public class ModuleMngTestApplication extends SpringBootServletInitializer {
    public static void main(String[] args) {
        SpringApplication.run(ModuleMngTestApplication.class, args);
    }

    /**
     * 增加UTF-8过滤. 
     * @return
     * @author ptzhuf
     */
    @Bean
    public CharacterEncodingFilter characterEncodingFilter() {
        CharacterEncodingFilter filter = new CharacterEncodingFilter();
        filter.setEncoding("utf-8");
        filter.setForceEncoding(true);
        return filter;
    }

    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
        return application.sources(ModuleMngTestApplication.class);
    }

    @Configuration
    @EnableMongoRepositories
    static class MongoConfiguration extends AbstractMongoConfiguration {

        @Override
        protected String getDatabaseName() {
            // 这个数据库名必须和单元测试里指定的一致
            return "unit-db";
        }

        @Override
        @Bean
        public Mongo mongo() {
            return new Fongo("unit-test").getMongo();
        }
    }
}
```
* 在我们的测试类上使用拷贝过来的`ModuleMngTestApplication.class`来配置.`
@RunWith(SpringJUnit4ClassRunner.class)
@SpringApplicationConfiguration(classes = ModuleMngTestApplication.class)
public class ModuleAppRepositoryTest {`
* 在测试类中加入一个注入字段`ApplicationContext`
```

    @Autowired
    private ApplicationContext appliactionContext;
```
* 在测试类中写入`nosql unit` 要求的MongoDbRule 要加上@Rule注解, 并且使用defaultSpringMongoDb来赋值, 参数必须是前面ModuleAppTestApplication里指定的databaseName`unit-db`. 这个字段初始化了`nosql`用于进行mongo数据处理的对象.
```
    @Rule
    public MongoDbRule rule = MongoDbRuleBuilder.newMongoDbRule().defaultSpringMongoDb("unit-db");
```

到这里配置的部分就基本完成了, 下面是针对单元测试方法的操作

## 单元测试写法
* 首先, 在测试方法上通过加上`@UsingDataSet`注解来进行数据库的初始化, 注意是数据库的初始化, 而不是某个Collection的初始化. 所以我们的数据集文件里写入的也是整个库的数据. 测试方法:
```
    @Test
    @UsingDataSet(loadStrategy = LoadStrategyEnum.CLEAN_INSERT, locations = "testFindAppinameByCategoryIdInit.json")
    public void testFindAppinameByCategoryId() {
```
* `locations`参数指定了一个或者多个数据集文件, `nosqlunit`的约定是在测试类所在的路径下查找数据集文件, 并且拥有一套自己的命名规则, 如果符合规则可以不写locations参数. 而我基本都是不符合规则的, 所以这里把数据集文件放在了src/test/resources下对应的类包路径下: 
```
{
	  "category": [{
	      "_id": "001",
	      "label": "被改过的根节点",
	      "name": "root-001",
	      "path": "root-001"
	    }],
	  "moduleApp": [{
	      "_id": "testmoduleapp-001",
	      "appname": "zf-test-001",
	    }]
}
```
* 没错, 在UsingDataSet注解里还有一个参数是`loadStrategy`, 目前nosqlunit共提供了三种初始化策略分别是`INSERT(InsertLoadStrategyOperation.class), CLEAN_INSERT(CleanInsertLoadStrategyOperation.class), DELETE_ALL(DeleteAllLoadStrategyOperation.class)` 仅写入数据\清理并写入数据\删除全部, 这里涉及到清理或者删除的动作都是进行全库删除, 所以nosqlunit以及fongo之流也只是适合做一些小型的单元测试, 不适合搞那些大量数据的集成测试.
* 上面的方法适合于测试 查询型的方法比如 findXXXX, 如果是测试写入型的方法.则可以使用`@ShouldMatchdataSet`注解来进行断言判定:
```
    @UsingDataSet(loadStrategy = LoadStrategyEnum.CLEAN_INSERT, locations = "testSave.json")
    @ShouldMatchDataSet(location = "ModuleAppRepositoryTest#testSave.expected.json")
    public void testSave() {
        ModuleApp entity = new ModuleApp();
        entity.setAppname("zf-test-001");
        entity.setCategoryId("001");
        moduleAppRepository.save(entity);
    }
```
ModuleAppRepositoryTest#testSave.expected.json
```
{
	  "category": [{
	      "_id": "001",
	      "_class": "com.nd.sdp.factory.module.po.Category",
	      "label": "被改过的根节点",
	      "name": "root-001",
	      "path": "root-001"
	    }],
	  "moduleApp": [{
	      "_class": "com.nd.sdp.factory.module.po.ModuleApp",
	      "appname": "zf-test-001",
	      "categoryId": "001",
	    }]
}
```
* 恩, 这里先用`@UsingDataSet`注解写入了依赖的初始数据, 在用`@ShouldMatchDataSet`来进行断言判断插入后的数据是否正确, 由于`nosqlunit`的断言会使用collections的names来检测, 所以在`@ShouldMatchDataSet` 最好要把所有的collection都写进去, 可以是"collection" : []

## 原理与过程就描述完了, 下面是相对完整的测试demo
pom.xml:
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>com.nd.sdp</groupId>
		<artifactId>sdp-web-parent</artifactId>
		<version>0.2.0</version>
	</parent>
	<groupId>com.nd.sdp.factory.module</groupId>
	<artifactId>module-mng</artifactId>
	<packaging>war</packaging>
	<version>0.1.0-SNAPSHOT</version>
	<name>应用工厂模块管理</name>
	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<start-class>com.nd.sdp.factory.module.ModuleMngApplication</start-class>
		<java.version>1.7</java.version>
	</properties>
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
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-actuator</artifactId>
		</dependency>
		<!-- <dependency> <groupId>org.springframework.boot</groupId> <artifactId>spring-boot-starter-thymeleaf</artifactId> 
			</dependency> -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-mongodb</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-tomcat</artifactId>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>org.apache.commons</groupId>
			<artifactId>commons-lang3</artifactId>
			<version>3.3.2</version>
		</dependency>
		

		<!-- TEST -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>com.lordofthejars</groupId>
			<artifactId>nosqlunit-mongodb</artifactId>
			<version>0.8.1</version>
			<scope>test</scope>
		</dependency>
	</dependencies>

	<build>
		<finalName>module-mng</finalName>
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


	<distributionManagement>
		<repository>
			<id>java-releases</id>
			<name>ND java releases nexus mirror.</name>
			<url>http://nexus.sdp.nd/nexus/content/repositories/java/</url>
		</repository>
		<snapshotRepository>
			<id>java-snapshots</id>
			<name>ND java snapshots nexus mirror.</name>
			<url>http://nexus.sdp.nd/nexus/content/repositories/java_snapshot/</url>
		</snapshotRepository>
	</distributionManagement>
</project>
```
ModuleMngTestApplication
```
package com.nd.sdp.factory.module;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
import org.springframework.boot.builder.SpringApplicationBuilder;
import org.springframework.boot.context.web.SpringBootServletInitializer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.mongodb.config.AbstractMongoConfiguration;
import org.springframework.data.mongodb.repository.config.EnableMongoRepositories;
import org.springframework.web.filter.CharacterEncodingFilter;

import com.github.fakemongo.Fongo;
import com.mongodb.Mongo;

/**
 * 应用启动类.
 * @author ptzhuf
 *
 */
@Configuration
@ComponentScan
@EnableAutoConfiguration
public class ModuleMngTestApplication extends SpringBootServletInitializer {
    public static void main(String[] args) {
        SpringApplication.run(ModuleMngTestApplication.class, args);
    }

    /**
     * 增加UTF-8过滤. 
     * @return
     * @author ptzhuf
     */
    @Bean
    public CharacterEncodingFilter characterEncodingFilter() {
        CharacterEncodingFilter filter = new CharacterEncodingFilter();
        filter.setEncoding("utf-8");
        filter.setForceEncoding(true);
        return filter;
    }

    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
        return application.sources(ModuleMngTestApplication.class);
    }

    @Configuration
    @EnableMongoRepositories
    static class MongoConfiguration extends AbstractMongoConfiguration {

        @Override
        protected String getDatabaseName() {
            // 这个数据库名必须和单元测试里指定的一致
            return "unit-db";
        }

        @Override
        @Bean
        public Mongo mongo() {
            return new Fongo("unit-test").getMongo();
        }
    }
}
```
ModuleAppRepositoryTest
```
package com.nd.sdp.factory.module.repository;

import java.util.List;

import org.junit.Assert;
import org.junit.Rule;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.SpringApplicationConfiguration;
import org.springframework.context.ApplicationContext;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;

import com.lordofthejars.nosqlunit.annotation.ShouldMatchDataSet;
import com.lordofthejars.nosqlunit.annotation.UsingDataSet;
import com.lordofthejars.nosqlunit.core.LoadStrategyEnum;
import com.lordofthejars.nosqlunit.mongodb.MongoDbRule;
import com.lordofthejars.nosqlunit.mongodb.MongoDbRule.MongoDbRuleBuilder;
import com.nd.sdp.factory.module.ModuleMngTestApplication;
import com.nd.sdp.factory.module.po.Module;
import com.nd.sdp.factory.module.po.ModuleApp;
import com.nd.sdp.factory.module.po.Version;

@RunWith(SpringJUnit4ClassRunner.class)
@SpringApplicationConfiguration(classes = ModuleMngTestApplication.class)
public class ModuleAppRepositoryTest {
    @Autowired
    private ModuleAppRepository moduleAppRepository;

    @Autowired
    private ApplicationContext appliactionContext;

    @Rule
    public MongoDbRule rule = MongoDbRuleBuilder.newMongoDbRule().defaultSpringMongoDb("unit-db");

    @Test
    @UsingDataSet(loadStrategy = LoadStrategyEnum.CLEAN_INSERT, locations = "testFindAppinameByCategoryIdInit.json")
    public void testFindAppinameByCategoryId() {
        String categoryId = "001";
        List<ModuleApp> result = moduleAppRepository.findByCategoryId(categoryId);
        System.out.println(result);
        // assert
        Assert.assertNotNull(result);
        Assert.assertEquals(result.size(), 1);
        ModuleApp moduleApp = result.get(0);
        Assert.assertEquals("zf-test-001", moduleApp.getAppname());
        Assert.assertEquals("001", moduleApp.getCategoryId());
    }

    @Test
    @UsingDataSet(loadStrategy = LoadStrategyEnum.CLEAN_INSERT, locations = "testSave.json")
    @ShouldMatchDataSet(location = "ModuleAppRepositoryTest#testSave.expected.json")
    public void testSave() {
        ModuleApp entity = new ModuleApp();
        entity.setAppname("zf-test-001");
        entity.setCategoryId("001");
        moduleAppRepository.save(entity);
    }

    /**
     * test {@link ModuleAppRepository#findByModulesModuleIdAndModulesModuleVersionsVersion(String, String)}
     * @author ptzhuf
     */
    @Test
    @UsingDataSet(loadStrategy = LoadStrategyEnum.CLEAN_INSERT, locations = "ModuleAppRepositoryTest#testFindByModulesModuleIdAndModulesModuleVersionsVersion.init.json")
    public final void testFindByModulesModuleIdAndModulesModuleVersionsVersion() {
        String moduleVersion = "1";
        String moduleId = "ns001-moduleapp001-module011";
        ModuleApp result = moduleAppRepository.findByModulesModuleIdAndModulesModuleVersionsVersion(moduleId,
                moduleVersion);
        System.out.println(result);

        // assert
        Assert.assertNotNull(result);
        List<Module> moduleList = result.getModules();
        Assert.assertNotNull(result.getModules());
        Assert.assertEquals(1, moduleList.size());
        List<Version> versionList = moduleList.get(0).getVersions();
        Assert.assertEquals(1, versionList.size());
        Assert.assertEquals("1", versionList.get(0).getVersion());
    }
}
```
testSave.json
```
{
	  "category": [
	    {
	      "_id": "001",
	      "_class": "com.nd.sdp.factory.module.po.Category",
	      "label": "被改过的根节点",
	      "name": "root-001",
	      "path": "root-001"
	    }
	  ]
}
```
testFindAppinameByCategoryIdInit.json
```
{
	  "category": [
	    {
	      "_id": "001",
	      "_class": "com.nd.sdp.factory.module.po.Category",
	      "label": "被改过的根节点",
	      "name": "root-001",
	      "path": "root-001"
	    }
	  ],
	  "moduleApp": [
	    {
	      "_id": "testmoduleapp-001",
	      "_class": "com.nd.sdp.factory.module.po.ModuleApp",
	      "appname": "zf-test-001",
	      "categoryId": "001",
	      "icon": ""
	    }
	  ]
}
```
ModuleAppRepositoryTest#testFindByModulesModuleIdAndModulesModuleVersionsVersion.init.json:
```
{
	  "category": [
	    {
	      "_id": "001",
	      "_class": "com.nd.sdp.factory.module.po.Category",
	      "label": "根节点",
	      "name": "root-001",
	      "path": "root-001"
	    }
	  ],
	  "moduleApp": [
	    {
	      "_id": "testmoduleapp-001",
	      "_class": "com.nd.sdp.factory.module.po.ModuleApp",
	      "appname": "moduleapp001",
	      "categoryId": "001",
	      "icon": "",
	      	  "modules" : [{
		      "_id" : "ns001-moduleapp001-module011",
		      "appname" : "moduleapp001",
		      "description" : "模块测试模块001",
		      "label" : "module011",
		      "moduleName" : "module011",
		      "namespace" : "ns001",
		      "versions" : [{
		          "version" : "1",
		          "xml" : "http://cs.101.com/v0.1/download?path=/dev_content_module_mng/ns001/moduleapp001/module011/1/main.xml",
		          "icon" : "http://cs.101.com/v0.1/download?path=/dev_content_module_mng/ns001/moduleapp001/module011/1/icon.png"
		        }],
		      "categoryId" : "001"
		    }]
	    }
	  ]
}
```
ModuleAppRepositoryTest#testSave.expected.json:
```
{
	  "category": [
	    {
	      "_id": "001",
	      "_class": "com.nd.sdp.factory.module.po.Category",
	      "label": "被改过的根节点",
	      "name": "root-001",
	      "path": "root-001"
	    }
	  ],
	  "moduleApp": [
	    {
	      "_class": "com.nd.sdp.factory.module.po.ModuleApp",
	      "appname": "zf-test-001",
	      "categoryId": "001",
	    }
	  ]
}
```