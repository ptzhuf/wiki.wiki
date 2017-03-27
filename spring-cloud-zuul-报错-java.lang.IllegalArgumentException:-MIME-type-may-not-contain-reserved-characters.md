### spring cloud zuul 转发请求报错 java.lang.IllegalArgumentException: MIME type may not contain reserved characters 
**现象:**<br/>
    通过zuul代理请求到接口, 当用户请求的content-type为 `application/json; charset=utf-8`的时候后端就会报错`java.lang.IllegalArgumentException: MIME type may not contain reserved characters `

**版本:**<br/>
```
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-netflix</artifactId>
            <version>1.2.5.RELEASE</version>
```

**解决过程:**<br/>
    跟踪调试代码发现调用栈为 `SimpleHostRoutingFilter.forward`方法中进行了一次contentType的解析, 由于contentType的空格解析不对, 最后传入`ContentType.create`的时候被`valid`检测失败.

_SimpleHostRoutingFilter.forward:_
```
		Map<String, Object> info = this.helper.debug(verb, uri, headers, params,
				requestEntity);
		URL host = RequestContext.getCurrentContext().getRouteHost();
		HttpHost httpHost = getHttpHost(host);
		uri = StringUtils.cleanPath((host.getPath() + uri).replaceAll("/{2,}", "/"));
		int contentLength = request.getContentLength();

		ContentType contentType = null;

		if (request.getContentType() != null) {
			String contentTypeString = request.getContentType();
			Charset charset = null;
			if (contentTypeString.contains(";charset=")) { // 关键错误
				final String[] split = contentTypeString.split(";charset=");
				contentTypeString = split[0];
				charset = Charset.forName(split[1]);
			}
			contentType = ContentType.create(contentTypeString, charset);
		}

		InputStreamEntity entity = new InputStreamEntity(requestEntity, contentLength, contentType);

		HttpRequest httpRequest = buildHttpRequest(verb, uri, entity, headers, params);
		try {
			log.debug(httpHost.getHostName() + " " + httpHost.getPort() + " "
					+ httpHost.getSchemeName());
			HttpResponse zuulResponse = forwardRequest(httpclient, httpHost, httpRequest);
			this.helper.appendDebug(info, zuulResponse.getStatusLine().getStatusCode(),
					revertHeaders(zuulResponse.getAllHeaders()));
			return zuulResponse;
		}
		finally {
			// When HttpClient instance is no longer needed,
			// shut down the connection manager to ensure
			// immediate deallocation of all system resources
			// httpclient.getConnectionManager().shutdown();
		}
```
_ContentType.create:_
```
    public static ContentType create(final String mimeType, final Charset charset) {
        final String normalizedMimeType = Args.notBlank(mimeType, "MIME type").toLowerCase(Locale.ROOT);
        Args.check(valid(normalizedMimeType), "MIME type may not contain reserved characters");
        return new ContentType(normalizedMimeType, charset);
    }


    private static boolean valid(final String s) {
        for (int i = 0; i < s.length(); i++) {
            final char ch = s.charAt(i);
            if (ch == '"' || ch == ',' || ch == ';') { // 因为之前解析错误, 导致传入的是整个"application/json; charset=utf-8"包含分号
                return false;
            }
        }
        return true;
    }

```

**解决方案:**<br/>
    升级spring-cloud-netflix到1.2.6-RELEASE
```
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-netflix</artifactId>
            <version>1.2.6.RELEASE</version>
```

**参考:**<br/>
* https://github.com/spring-cloud/spring-cloud-netflix/issues/1649
* https://github.com/spring-cloud/spring-cloud-netflix/commit/d76bd84466616f53e5eee6879fee9a823d767841
* https://github.com/spring-cloud/spring-cloud-netflix/commit/ee953bef07034f88e352a7ebf938cbd345e2535e
* https://github.com/spring-cloud/spring-cloud-netflix/issues/1663

可以通过参考文章里看到, 大神也是会犯错啊, 原来没错的, 为了解决问题1, 导致出现了这个文章里的问题, 最后又修复了....