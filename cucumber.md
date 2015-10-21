# spring boot 结合cucumber
1. 添加依赖
```
		<!-- test -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
		<!-- json path -->
		<dependency>
			<groupId>com.jayway.jsonpath</groupId>
			<artifactId>json-path</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>info.cukes</groupId>
			<artifactId>cucumber-junit</artifactId>
			<version>1.2.4</version>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>info.cukes</groupId>
			<artifactId>cucumber-spring</artifactId>
			<version>1.2.4</version>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>info.cukes</groupId>
			<artifactId>cucumber-java</artifactId>
			<version>1.2.4</version>
			<scope>test</scope>
		</dependency>
```
2. 创建feature
```
#language:zh-CN
功能: 创建app
  作为一名用户想要使用如影平台必须先创建一个应用

  场景大纲: 通过点击创建应用按钮输入必要信息, 得到一个应用
    假设用户在我的页面
    当用户点击新增按钮输入"<应用名称>"后点击确定
    那么他应该得到一个应用"<应用名称>"

    例子: 
      | 应用名称 |
      | abc  |
      | 番茄礼包 |
      | 番茄tv |
```
3. 安装过cucumber-eclipse的直接右键run as → cucumber
4. 拷贝console里的java代码到在test/java下创建好的stepdef类中
```
import org.hamcrest.Matchers;
import org.hmzb.ptgen.StartApplication;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.SpringApplicationContextLoader;
import org.springframework.test.context.ContextConfiguration;
import org.springframework.test.context.web.WebAppConfiguration;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.ResultActions;
import org.springframework.test.web.servlet.request.MockMvcRequestBuilders;
import org.springframework.test.web.servlet.result.MockMvcResultHandlers;
import org.springframework.test.web.servlet.result.MockMvcResultMatchers;
import org.springframework.test.web.servlet.setup.MockMvcBuilders;
import org.springframework.web.context.WebApplicationContext;

import cucumber.api.java.zh_cn.假设;
import cucumber.api.java.zh_cn.当;
import cucumber.api.java.zh_cn.那么;

/**
 * @author ptzhuf
 *
 */
@WebAppConfiguration
@ContextConfiguration(classes = StartApplication.class, loader = SpringApplicationContextLoader.class)
public class CreateAppStep {
	@Autowired
	protected WebApplicationContext wac;
	private MockMvc mvc;
	private ResultActions ra;
	@假设("^用户在我的页面$")
	public void 用户在我的页面() throws Throwable {
		mvc = MockMvcBuilders.webAppContextSetup(wac).build();
	}
	@当("^用户点击新增按钮输入\"([^\"]*)\"后点击确定$")
	public void 用户点击新增按钮输入_后点击确定(String appname) throws Throwable {
		String urlTemplate = "/apps";
		// FIXME 默认使用uid为1的, 后期需做cucumber 前置登录,或者改成selenium通过浏览器点击访问.
		ra = mvc.perform(MockMvcRequestBuilders.post(urlTemplate)
				.param("appname", appname).param("uid", "1"));
	}
	@那么("^他应该得到一个应用\"([^\"]*)\"$")
	public void 他应该得到一个应用(String appname) throws Throwable {
		// ra.andDo(MockMvcResultHandlers.print());
		ra.andExpect(MockMvcResultMatchers.jsonPath("$.data.appname",
				Matchers.is(appname)));
	}
}
```
注意必须用ContextConfiguration 不能用 SpringApplicationConfiguration cucumber执行无法识别.

5. 再次运行检查控制台, 如果需要junit执行就要再创建一个 junit的类
```
package org.hmzb.ptgen;
import org.junit.runner.RunWith;
import cucumber.api.junit.Cucumber;
/**
 * @author ptzhuf
 *
 */
@RunWith(Cucumber.class)
public class RunCucumberTest {
}
```

### springboot+cucumber+dbunit+springtestdbunit遭遇 Annotations differs on glue classes found
1. 分析:在Stepdef类上加上`@DatabaseSetup(type = DatabaseOperation.CLEAN_INSERT, value = "createApp.xml")`运行时报错了, 跟踪源代码发现在cucumber-spring的类`SpringFactory.checkAnnotationsEqual`里比较了多个Stepdef类的annotation数量(傻逼吧), 必须要一样多才能通过检查...................
2. 解决: 随便在少annotation的Stepdef类上加点什么annotation(!-_-)
3. 即使这样也无法正常执行dbunit初始化.... 还是手写吧....(!-_-)