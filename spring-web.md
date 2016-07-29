### 通过spring rest template 调用带请求体body的 DELETE方法，body会消失不见
因为JDK 中 HttpURLConnection 对象不支持带body的DELETE方法，如果直接调用会抛出IOException，所以spring在遇到DELETE的时候忽略掉了，见SimpleClientHttpRequestFactory.prepareConnection()方法中除了PUT、POST、PATCH的都设置了connection.setDoOutput(false);所以我们的body就不会被写入了。。。<br />
1. 创建自己的DELETE模式<br />
`	public static class HttpEntityEnclosingDeleteRequest extends HttpEntityEnclosingRequestBase {

		public HttpEntityEnclosingDeleteRequest(final URI uri) {
			super();
			setURI(uri);
		}

		@Override
		public String getMethod() {
			return "DELETE";
		}
	}`
2. 创建自己的工厂<br />
`	class MyRequestFactory extends HttpComponentsClientHttpRequestFactory {

		@Override
		protected HttpUriRequest createHttpUriRequest(HttpMethod httpMethod, URI uri) {
			if (HttpMethod.DELETE == httpMethod) {
				return new HttpEntityEnclosingDeleteRequest(uri);
			}
			return super.createHttpUriRequest(httpMethod, uri);
		}
	}`
3. 设置template用自己的工厂`template.setRequestFactory(new MyRequestFactory());`


### 设置rest template中的authorization header
<pre>
	private HttpHeaders createHeaders(final String username, final String password) {
		return new HttpHeaders() {
			/**
			 * 
			 */
			private static final long serialVersionUID = -6786665228537044580L;
			{
				String auth = username + ":" + password;
				byte[] encodedAuth = Base64.encodeBase64(auth.getBytes(Charset.forName("UTF-8")));
				String authHeader = "Basic " + new String(encodedAuth);
				set("Authorization", authHeader);
				// System.out.println(new String(encodedAuth));
			}
		};
	}
</pre>


### resttemplate使用UTF-8
<pre>
RestTemplate template = new RestTemplate();
template.getMessageConverters()
        .add(0, new StringHttpMessageConverter(Charset.forName("UTF-8")));
ResponseEntity<Object> response = template.exchange(endpoint, method, entity, 
                                                    Object.class);
</pre>

### 通过全局设置, 默认对未匹配到的请求转到对应路径的index下
通过配置``` 	@RequestMapping(value = "**/*", method = RequestMethod.GET) ``` 即可实现.

### 在上述功能中, 如果目标页面不存在, spring会抛出自己的404页面. 如何定制化这个页面.
```
		String returnLoc = new StringBuilder(request.getRequestURI()).append(
				"/index").toString();
		String loc = new StringBuilder(prefix).append(returnLoc).append(suffix)
				.toString();
		// 判断是否存在对应的页面
		URL filePath = new PathMatchingResourcePatternResolver().getResource(
				loc).getURL();
		if (filePath != null) {
			return returnLoc;
		} else {
			String errorMsg = "index页面不存在, request path : {}, file path : {}";
			LOG.error(errorMsg, request.getRequestURI(), loc);
			throw new PageNotFoundException(loc);
		}
```
通过PathMatchingResourcePatternResolver预判目标页面是否存在. 不存在抛出异常, 然后通过
```
	@ExceptionHandler(PageNotFoundException.class)
	public ModelAndView handlingNotFound(HttpServletRequest req,
			Exception exception) {
		LOG.error("Request: " + req.getRequestURL() + " raised " + exception);
		ModelAndView view = new ModelAndView("error/404");
		ModelMap model = view.getModelMap();
		model.addAttribute("exception", exception);
		model.addAttribute("url", req.getRequestURL());
		return view;
	}
```
ExceptionHandler来处理对应异常. 并返回自定义的404页面.


### 如何支持跨域访问
参考http://spring.io/guides/gs/rest-service-cors/

1. 服务器方案, 增加一个filter @Component, 配置domain设定允许的域, 也可以增加enable配置.检查是否打开跨域允许
```
/**
 * 支持跨域访问.
 * @author ptzhuf
 *
 */
@Component
public class SimpleCORSFilter implements Filter {
    @Value("${allow.domain}")
    private String domain;
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) throws IOException,
            ServletException {
        HttpServletResponse response = (HttpServletResponse) res;
        response.setHeader("Access-Control-Allow-Origin", domain);
        response.setHeader("Access-Control-Allow-Methods", "POST, GET, PUT, OPTIONS, DELETE");
        response.setHeader("Access-Control-Max-Age", "3600");
        response.setHeader("Access-Control-Allow-Headers", "x-requested-with");
        chain.doFilter(req, res);
    }
    public void init(FilterConfig filterConfig) {}
    public void destroy() {}
}
```

### 分页对象如何从前端传参
1. `http://localhost:8080/admin/companies?sort=name,desc&sort=logo,desc&page=0&size=2` 这个代表根据name降序后根据logo降序, 从第0页开始, 每页2条

### 通过FormData传输不带图片的数据到后端报错400错误, 提示无法转换字符串类型到MultipartFile
1. 错误信息: `Failed to convert property value of type 'java.lang.String' to required type 'org.springframework.web.multipart.MultipartFile' for property 'logo'; nested exception is java.lang.IllegalStateException: Cannot convert value of type [java.lang.String] to required type [org.springframework.web.multipart.MultipartFile] for property 'logo': no matching editors or conversion strategy found`
2. 错误原因分析: 后端中将文件字段logo封装在了一个form的DTO中, spring web在解析的时候通过传上来的值判断要解析成什么类型的dto对象中的字段. 因为logo的值是 undefined, spring web认为这是一个字符串, 和目标类型不匹配, 所以报错.
3. 解决办法: 将logo字段单独提取出来放到controller的 method param里. spring在遇到到的时候会直接通过 multipartfile的解析器来处理, 能够有效滤掉undefined解析成字符串导致类型不匹配的问题.

### PUT 的body 为空
http://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html#mvc-ann-form-urlencoded-data