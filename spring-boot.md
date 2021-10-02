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
* spring web中设置了cors策略
```
    @Bean
    public CorsFilter corsFilter() {
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        CorsConfiguration config = jHipsterProperties.getCors();
        if (!CollectionUtils.isEmpty(config.getAllowedOrigins()) || !CollectionUtils.isEmpty(config.getAllowedOriginPatterns())) {
            log.debug("Registering CORS filter");
            source.registerCorsConfiguration("/api/**", config);
            source.registerCorsConfiguration("/management/**", config);
            source.registerCorsConfiguration("/v2/api-docs", config);
            source.registerCorsConfiguration("/v3/api-docs", config);
            source.registerCorsConfiguration("/swagger-resources", config);
            source.registerCorsConfiguration("/swagger-ui/**", config);
        }
        return new CorsFilter(source);
    }
``` 
```
  cors:
    # Allow Ionic for JHipster by default (* no longer allowed in Spring Boot 2.4+)
    allowed-origins: 'http://localhost:8100,http://localhost:9000,http://localhost:9060'
    allowed-methods: '*'
    allowed-headers: '*'
    exposed-headers: 'Authorization,Link,X-Total-Count,X-${jhipster.clientApp.name}-alert,X-${jhipster.clientApp.name}-error,X-${jhipster.clientApp.name}-params'
    allow-credentials: true
    max-age: 1800
```
* 发起https请求, 检查spring web里的exchange header, origin为 https://domain , scheme为http. 跟踪代码 CorsUtils, 可以看到:
```
	/**
	 * Returns {@code true} if the request is a valid CORS one by checking {@code Origin}
	 * header presence and ensuring that origins are different.
	 */
	public static boolean isCorsRequest(HttpServletRequest request) {
		String origin = request.getHeader(HttpHeaders.ORIGIN);
		if (origin == null) {
			return false;
		}
		UriComponents originUrl = UriComponentsBuilder.fromOriginHeader(origin).build();
		String scheme = request.getScheme();
		String host = request.getServerName();
		int port = request.getServerPort();
		return !(ObjectUtils.nullSafeEquals(scheme, originUrl.getScheme()) &&
				ObjectUtils.nullSafeEquals(host, originUrl.getHost()) &&
				getPort(scheme, port) == getPort(originUrl.getScheme(), originUrl.getPort()));

	}
```
* 足见, 我们只要保障request的scheme和 origin的scheme一样, 就能解决这个问题
* 通过询问原阿里支付真大佬, 现B站头部大神, 宙神(宙爷), 后得知使用X-Forwarded-Proto可以解决这个问题, 经资料查询, 可以看到http中 forwarded就是用来解决代理后原始的ip\scheme\port等信息丢失的. 所以我们在nginx location里配置上:
```
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
```
* 然鹅鹅鹅鹅......测试后发现并没有卵用....这里要说下我们用的是sprng-boot-2.4.7, undertow-2.2.8. 为什么没有卵用呢, 我们开始了排查之路, 可以先找一下既然request.getScheme, 那一定有地方setScheme! 既然头部是Forwarded的, 找找有没有哪个类是 Forwarded
* io.undertow.server.handlers.ForwardedHandler
```
    @Override
    public void handleRequest(HttpServerExchange exchange) throws Exception {
        HeaderValues forwarded = exchange.getRequestHeaders().get(Headers.FORWARDED);
        if (forwarded != null) {
            Map<Token, String> values = new HashMap<>();
            for (String val : forwarded) {
                parseHeader(val, values);
            }
            String host = values.get(Token.HOST);
            String proto = values.get(Token.PROTO);
            String by = values.get(Token.BY);
            String forVal = values.get(Token.FOR);

            if (host != null) {
                exchange.getRequestHeaders().put(Headers.HOST, host);
                if (isChangeLocalAddrPort) {
                    exchange.setDestinationAddress(InetSocketAddress.createUnresolved(exchange.getHostName(), exchange.getHostPort()));
                }
            } else if (by != null) {
                //we only use 'by' if the host is null
                InetSocketAddress destAddress = parseAddress(by);
                if (destAddress != null && isChangeLocalAddrPort) {
                    exchange.setDestinationAddress(destAddress);
                }
            }
            if (proto != null) {
                exchange.setRequestScheme(proto);
            }
            if (forVal != null) {
                InetSocketAddress sourceAddress = parseAddress(forVal);
                if (sourceAddress != null) {
                    exchange.setSourceAddress(sourceAddress);
                }
            }
        }


        next.handleRequest(exchange);
    }
```
* 可以看到ForwardedHandler里是有处理Forwarded的header的. 为什么没有生效呢, 我们下断点看看.
* 鹅鹅鹅, ForwardedHandler里的断点 没有任何进入! 我们查一下Forwardedhandler是否有被哪一个类调用, 是否需要设置什么属性才能激活.
* 经过ctrl+b跟踪发现, 这个handler只有在一个 `io.undertow.server.handlers.builder.HandlerBuilder`文件中描述过`io.undertow.server.handlers.RequestDumpingHandler$Builder` 没有任何调用....这个文件有点像spi
* 既然没有调用, 我们看一下所有handler的接口, 看下有没有机会注册进去. 我们在io.undertow.server.HttpHandler#handleRequest方法上下个断点看看. 跟踪后发现调用顺序大致如下
```
HttpContinueReadHandler
ServletInitialHandler
SessionRestoringHandler
PredicateHandler
SendErrorPageHandler
PredicateHandler
AbstractSecurityContextAssociationHandler
CachedAuthenticatedSessionHandler
AuthenticationMechanismsHandler
ServletConfidentialityConstraintHandler
AbstractConfidentialityHandler
PredicateHandler
ServletAuthenticationCallHandler
SSLInformationAssociationHandler
RedirectDirHandler
ServletDispatchingHandler
ServletChain.new HttpHandler
() nimingServletSecurityRoleHandler
FilterHandler
```
* 可以跟踪到 handler的处理方式是 通过handler的next方法找到下一个要处理的哦handler... 线索暂时中断, 我们换个思路
* 在网上搜索nginx forwarded相关的资料发现一篇官方文章, [nginx forwarded](https://www.nginx.com/resources/wiki/start/topics/examples/forwarded/), 文章中说道, X-Forwarded-* 是一种非标准的头部, 而在RFC 7239标准中, 使用 Frowarded来描述这种代理场景下的准确头部, 但是nginx还没有官方提供变量, 需要自己写. 所以我们根据文章所说的加入两段配置, 在http下
```
	map $remote_addr $proxy_forwarded_elem {
	    # IPv4 addresses can be sent as-is
	    ~^[0-9.]+$          "for=$remote_addr";

	    # IPv6 addresses need to be bracketed and quoted
	    ~^[0-9A-Fa-f:.]+$   "for=\"[$remote_addr]\"";

	    # Unix domain socket names cannot be represented in RFC 7239 syntax
	    default             "for=unknown";
	}

	map $http_forwarded $proxy_add_forwarded {
	    # If the incoming Forwarded header is syntactically valid, append to it
	    "~^(,[ \\t]*)*([!#$%&'*+.^_`|~0-9A-Za-z-]+=([!#$%&'*+.^_`|~0-9A-Za-z-]+|\"([\\t \\x21\\x23-\\x5B\\x5D-\\x7E\\x80-\\xFF]|\\\\[\\t \\x21-\\x7E\\x80-\\xFF])*\"))?(;([!#$%&'*+.^_`|~0-9A-Za-z-]+=([!#$%&'*+.^_`|~0-9A-Za-z-]+|\"([\\t \\x21\\x23-\\x5B\\x5D-\\x7E\\x80-\\xFF]|\\\\[\\t \\x21-\\x7E\\x80-\\xFF])*\"))?)*([ \\t]*,([ \\t]*([!#$%&'*+.^_`|~0-9A-Za-z-]+=([!#$%&'*+.^_`|~0-9A-Za-z-]+|\"([\\t \\x21\\x23-\\x5B\\x5D-\\x7E\\x80-\\xFF]|\\\\[\\t \\x21-\\x7E\\x80-\\xFF])*\"))?(;([!#$%&'*+.^_`|~0-9A-Za-z-]+=([!#$%&'*+.^_`|~0-9A-Za-z-]+|\"([\\t \\x21\\x23-\\x5B\\x5D-\\x7E\\x80-\\xFF]|\\\\[\\t \\x21-\\x7E\\x80-\\xFF])*\"))?)*)?)*$" "$http_forwarded, $proxy_forwarded_elem";
```
location中
```
            proxy_set_header Forwarded "$proxy_add_forwarded;proto=$scheme";
```
* 配置后我们再次调试, 发现exchange的 request header中已经有了 Forwarded头部, 并且正确描述了, proto为 https. 然而鹅鹅鹅, 还是没有进入到ForwardedHandler.
* 没办法我们继续查, 这次我们从框架层查一下spring boot nginx undertow forwarded看看. 终于查到了一篇至关重要的文章[How to cope with x-forwarded-headers in Spring Boot 2.2.0? (Spring Web MVC behind reverse proxy)](https://stackoverflow.com/questions/59126518/how-to-cope-with-x-forwarded-headers-in-spring-boot-2-2-0-spring-web-mvc-behin), 果然万事还是要靠google|stackoverflow啊.
* 在文章中明确写到  
``` With Spring Boot <= 2.1.x you had to provide a ForwardedHeaderFilter-Bean. Since Spring Boot 2.2.0 you don't have to do this anymore. Just add server.forward-headers-strategy=NATIVE or server.forward-headers-strategy=FRAMEWORK to your application.properties-file.

NATIVE means that the servlet container (e.g. undertow, tomcat) is resolving the x-forwarded-*-headers which is fine in most cases. If you rely on X-Forwarded-Prefix than you must use FRAMEWORK so that request.getContextPath() is set properly. 
```
哈~~~~! 在spring boot 2.2.0以上默认就不再支持x-forwarded了!!! 需要自己手动配置策略, 支持三种策略 NATIVE | FRAMEWORK 和 NONE. 那么我们试试看 framework, 这个是由spring来处理的模式
* 调试!成功! 但是我们还是希望看下如果是native, undertow是怎么做的! 再来
* 跟踪server.forward-headers-strategy=NATIVE的代码, 我们可以在 `org.springframework.boot.autoconfigure.web.embedded.UndertowWebServerFactoryCustomizer#getOrDeduceUseForwardHeaders` 中看到取了这段spring的配置,整体初始化可以看到在初始化UndertowWebServer的时候有一个明确的判断是否useForwardedHeaders, 有的话,就添加一个 `ProxyPeerAddressHandler` , 原来是这个handler才会处理 `X-Forwarded-*` ....!!!!!!!

```
org.springframework.boot.web.embedded.undertow.UndertowReactiveWebServerFactory#getWebServer
org.springframework.boot.web.embedded.undertow.UndertowWebServerFactoryDelegate#createHttpHandlerFactories(org.springframework.boot.web.server.AbstractConfigurableWebServerFactory, org.springframework.boot.web.embedded.undertow.HttpHandlerFactory...)
org.springframework.boot.web.embedded.undertow.UndertowWebServerFactoryDelegate#createHttpHandlerFactories(org.springframework.boot.web.server.Compression, boolean, java.lang.String, org.springframework.boot.web.server.Shutdown, org.springframework.boot.web.embedded.undertow.HttpHandlerFactory...)
io.undertow.Handlers#proxyPeerAddress
```
