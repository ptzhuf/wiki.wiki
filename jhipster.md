### 服务在prod模式下一启动就变成down的状态问题跟踪.
netflix eureka client 在启动的时候会创建一个类`InstanceInfoReplicator`的实例, 用户将本地实例信息复制到远程注册中心. 启动后`InstanceInfoReplicator`会初始化一个任务调度线程池`Executors.newScheduledThreadPool` 用于定时执行任务:
InstanceInfoReplicator:
``` java
package com.netflix.discovery;
    InstanceInfoReplicator(DiscoveryClient discoveryClient, InstanceInfo instanceInfo, int replicationIntervalSeconds, int burstSize) {
        this.discoveryClient = discoveryClient;
        this.instanceInfo = instanceInfo;
        // 任务调度池
        this.scheduler = Executors.newScheduledThreadPool(1,
                new ThreadFactoryBuilder()
                        .setNameFormat("DiscoveryClient-InstanceInfoReplicator-%d")
                        .setDaemon(true)
                        .build());

        this.scheduledPeriodicRef = new AtomicReference<Future>();

        this.started = new AtomicBoolean(false);
        this.rateLimiter = new RateLimiter(TimeUnit.MINUTES);
        this.replicationIntervalSeconds = replicationIntervalSeconds;
        this.burstSize = burstSize;

        this.allowedRatePerMinute = 60 * this.burstSize / this.replicationIntervalSeconds;
        logger.info("InstanceInfoReplicator onDemand update allowed rate per min is {}", allowedRatePerMinute);
    }

    public void start(int initialDelayMs) {
        if (started.compareAndSet(false, true)) {
            instanceInfo.setIsDirty();  // for initial register
            Future next = scheduler.schedule(this, initialDelayMs, TimeUnit.SECONDS);
            scheduledPeriodicRef.set(next);
        }
    }

    public void stop() {
        scheduler.shutdownNow();
        started.set(false);
    }
    /**
     * 被调用后启动实例信息复制的任务.
     */
    public boolean onDemandUpdate() {
        if (rateLimiter.acquire(burstSize, allowedRatePerMinute)) {
            scheduler.submit(new Runnable() {
                @Override
                public void run() {
                    logger.debug("Executing on-demand update of local InstanceInfo");

                    Future latestPeriodic = scheduledPeriodicRef.get();
                    if (latestPeriodic != null && !latestPeriodic.isDone()) {
                        logger.debug("Canceling the latest scheduled update, it will be rescheduled at the end of on demand update");
                        latestPeriodic.cancel(false);
                    }

                    InstanceInfoReplicator.this.run();
                }
            });
            return true;
        } else {
            logger.warn("Ignoring onDemand update due to rate limiter");
            return false;
        }
    }

    public void run() {
        try {
            discoveryClient.refreshInstanceInfo();

            Long dirtyTimestamp = instanceInfo.isDirtyWithTime();
            if (dirtyTimestamp != null) {
                discoveryClient.register();
                instanceInfo.unsetIsDirty(dirtyTimestamp);
            }
        } catch (Throwable t) {
            logger.warn("There was a problem with the instance info replicator", t);
        } finally {
            Future next = scheduler.schedule(this, replicationIntervalSeconds, TimeUnit.SECONDS);
            scheduledPeriodicRef.set(next);
        }
    }

```
上面这个类就是核心问题, 我们再来看看究竟是谁来调用的:

在工程启动的时候`spring cloud`会配置类`EurekaDiscoveryClientConfiguration` 并被调用`start()`.

EurekaDiscoveryClientConfiguration:
``` java
	@Override
	public void start() {
		// only set the port if the nonSecurePort is 0 and this.port != 0
		if (this.port.get() != 0 && this.instanceConfig.getNonSecurePort() == 0) {
			this.instanceConfig.setNonSecurePort(this.port.get());
		}

		// only initialize if nonSecurePort is greater than 0 and it isn't already running
		// because of containerPortInitializer below
		if (!this.running.get() && this.instanceConfig.getNonSecurePort() > 0) {

			maybeInitializeClient();

			if (log.isInfoEnabled()) {
				log.info("Registering application " + this.instanceConfig.getAppname()
						+ " with eureka with status "
						+ this.instanceConfig.getInitialStatus());
			}

			this.applicationInfoManager
					.setInstanceStatus(this.instanceConfig.getInitialStatus());

			if (this.healthCheckHandler != null) {
				// 关键语句, 调用注册监看检查.
				this.eurekaClient.registerHealthCheck(this.healthCheckHandler);
			}
			this.context.publishEvent(
					new InstanceRegisteredEvent<>(this, this.instanceConfig));
			this.running.set(true);
		}
	}
```
这里调用到了`eurekaClient.registerHealthCheck(this.healthCheckHandler);`.
DiscoveryClient:
``` java 
@Singleton
public class DiscoveryClient implements EurekaClient {
    ...
    @Override
    public void registerHealthCheck(HealthCheckHandler healthCheckHandler) {
        if (instanceInfo == null) {
            logger.error("Cannot register a healthcheck handler when instance info is null!");
        }
        if (healthCheckHandler != null) {
            this.healthCheckHandler = healthCheckHandler;
            // schedule an onDemand update of the instanceInfo when a new healthcheck handler is registered
            if (instanceInfoReplicator != null) {
                // 关键调用.
                instanceInfoReplicator.onDemandUpdate();
            }
        }
    }
    ...
}
```
通过`instanceInfoReplicator.onDemandUpdate()`启用了InstanceInfoReplicator的实例信息复制功能.
InstanceInfoReplicator:
``` java
    /**
     * 被调用后启动实例信息复制的任务.
     */
    public boolean onDemandUpdate() {
        if (rateLimiter.acquire(burstSize, allowedRatePerMinute)) {
            scheduler.submit(new Runnable() {
                @Override
                public void run() {
                    logger.debug("Executing on-demand update of local InstanceInfo");

                    Future latestPeriodic = scheduledPeriodicRef.get();
                    if (latestPeriodic != null && !latestPeriodic.isDone()) {
                        logger.debug("Canceling the latest scheduled update, it will be rescheduled at the end of on demand update");
                        latestPeriodic.cancel(false);
                    }

                    InstanceInfoReplicator.this.run();
                }
            });
            return true;
        } else {
            logger.warn("Ignoring onDemand update due to rate limiter");
            return false;
        }
    }
```
当任务被运行就会执行刷新refresh实例信息.
InstanceInfoReplicator:
``` java
    public void run() {
        try {
            // 关键调用.
            discoveryClient.refreshInstanceInfo();

            Long dirtyTimestamp = instanceInfo.isDirtyWithTime();
            if (dirtyTimestamp != null) {
                discoveryClient.register();
                instanceInfo.unsetIsDirty(dirtyTimestamp);
            }
        } catch (Throwable t) {
            logger.warn("There was a problem with the instance info replicator", t);
        } finally {
            Future next = scheduler.schedule(this, replicationIntervalSeconds, TimeUnit.SECONDS);
            scheduledPeriodicRef.set(next);
        }
    }
```
在刷新实例信息中就会进行服务健康状态的检查.
DiscoveryClient:
``` java 
    /**
     * Refresh the current local instanceInfo. Note that after a valid refresh where changes are observed, the
     * isDirty flag on the instanceInfo is set to true
     */
    void refreshInstanceInfo() {
        applicationInfoManager.refreshDataCenterInfoIfRequired();
        applicationInfoManager.refreshLeaseInfoIfRequired();

        InstanceStatus status;
        try {
            // 关键调用.
            status = getHealthCheckHandler().getStatus(instanceInfo.getStatus());
        } catch (Exception e) {
            logger.warn("Exception from healthcheckHandler.getStatus, setting status to DOWN", e);
            status = InstanceStatus.DOWN;
        }

        if (null != status) {
            applicationInfoManager.setInstanceStatus(status);
        }
    }
```
依次进入`EurekaHealthCheckHandler.getHealthStatus()`→`CompositeHealthIndicator.health()`, 在健康指示器中处理所有的health检查.<br/> 
CompositeHealthIndicator:
``` java
	@Override
	public Health health() {
		Map<String, Health> healths = new LinkedHashMap<String, Health>();
		for (Map.Entry<String, HealthIndicator> entry : this.indicators.entrySet()) {
			healths.put(entry.getKey(), entry.getValue().health());
		}
		// 关键
		return this.healthAggregator.aggregate(healths);
	}
```
在默认情况下会有如下几个`indicator`:
* discoveryClient
* diskSpaceHealthIndicator
* dbHealthIndicator
* elasticsearchHealthIndicator
* refreshScopeHealthIndicator
* configServerHealthIndicator
* hystrixHealthIndicator
循环后进入聚合器.<br/>
AbstractHealthAggregator:
``` java
	@Override
	public final Health aggregate(Map<String, Health> healths) {
		List<Status> statusCandidates = new ArrayList<Status>();
		for (Map.Entry<String, Health> entry : healths.entrySet()) {
			// 获取每个健康指示器的状态
			statusCandidates.add(entry.getValue().getStatus());
		}
		// 聚合状态结果
		Status status = aggregateStatus(statusCandidates);
		Map<String, Object> details = aggregateDetails(healths);
		return new Health.Builder(status, details).build();
	}
```
在`OrderedHealthAggregator` 进行 aggregeteStatus聚合状态结果 <br/>
OrderedHealthAggregator:
``` java
	@Override
	protected Status aggregateStatus(List<Status> candidates) {
		// Only sort those status instances that we know about
		List<Status> filteredCandidates = new ArrayList<Status>();
		for (Status candidate : candidates) {
			// 过滤已有的状态
			if (this.statusOrder.contains(candidate.getCode())) {
				filteredCandidates.add(candidate);
			}
		}
		// If no status is given return UNKNOWN
		if (filteredCandidates.isEmpty()) {
			return Status.UNKNOWN;
		}
		// Sort given Status instances by configured order
		// 按照状态order排序, 关键调用.
		Collections.sort(filteredCandidates, new StatusComparator(this.statusOrder));
		return filteredCandidates.get(0);
	}
```
在`StatusComparator`中进行状态排序<br/>
StatusComparator:
``` java
	private class StatusComparator implements Comparator<Status> {

		private final List<String> statusOrder;

		StatusComparator(List<String> statusOrder) {
			this.statusOrder = statusOrder; //[DOWN, OUT_OF_SERVICE, UP, UNKNOWN]
		}

		@Override
		public int compare(Status s1, Status s2) {
			int i1 = this.statusOrder.indexOf(s1.getCode());
			int i2 = this.statusOrder.indexOf(s2.getCode());
			return (i1 < i2 ? -1 : (i1 == i2 ? s1.getCode().compareTo(s2.getCode()) : 1));
		}

	}
```
根据`statusOrder`中的顺序[DOWN, OUT_OF_SERVICE, UP, UNKNOWN], 把list进行排序. 最终取得最糟糕的状态排在最前并返回给`DiscoveryClient`的`ApplicationInfoManager`

**在整个源码跟踪的过程中, 我们发现我们的elasticsearchHealthIndicator是DOWN的, 这也就是导致我们服务最终被DOWN的主要原因**

注:
eureka client发送远程状态更新请求的部分代码<br/>
com.netflix.discovery.DiscoveryClient:
```
    private synchronized void updateInstanceRemoteStatus() {
        // Determine this instance's status for this app and set to UNKNOWN if not found
        InstanceInfo.InstanceStatus currentRemoteInstanceStatus = null;
        if (instanceInfo.getAppName() != null) {
            Application app = getApplication(instanceInfo.getAppName());
            if (app != null) {
                InstanceInfo remoteInstanceInfo = app.getByInstanceId(instanceInfo.getId());
                if (remoteInstanceInfo != null) {
                    currentRemoteInstanceStatus = remoteInstanceInfo.getStatus();
                }
            }
        }
        if (currentRemoteInstanceStatus == null) {
            currentRemoteInstanceStatus = InstanceInfo.InstanceStatus.UNKNOWN;
        }

        // Notify if status changed
        if (lastRemoteInstanceStatus != currentRemoteInstanceStatus) {
            onRemoteStatusChanged(lastRemoteInstanceStatus, currentRemoteInstanceStatus);
            lastRemoteInstanceStatus = currentRemoteInstanceStatus;
        }
    }
```


### 网关zuul 调用服务超时, 最后返回200到response里
原因:

 默认jhipster是用undertow做容器, undertow默认情况下要求传入的 request response都是标准的 ServletRequestWrapper子类, 然而这里zuul偏偏就是用的自定义的, 而不是标准继承的. 所以最后会抛出一个非法参数异常.

本身zuul的错误信息是放在request的header里, 交给容器, 容器再写入到response里. 可是由于发生了上面的异常, 最后容器没有能成功修改response. 所以最后返回给页面的信息就是默认的200.

解决方案:

在springboot下添加一个配置, 设置 allowNonStandardWrappers为true即可.
``` java

    /**
     * 修改undertow容器, 支持非标准的 ServletRequestWrapper与 ServletResponseWrapper.
     * 解决zuul使用非标准的导致服务超时时候返回异常进入到undertow包装的时候出问题. 最后返回200.
     *
     * @return
     */
    @Bean
    public UndertowEmbeddedServletContainerFactory embeddedServletContainerFactory() {
        UndertowEmbeddedServletContainerFactory factory = new UndertowEmbeddedServletContainerFactory();
        factory.addDeploymentInfoCustomizers((UndertowDeploymentInfoCustomizer) deploymentInfo -> deploymentInfo.setAllowNonStandardWrappers(true));
        return factory;
    }

```
[参考](https://stackoverflow.com/questions/31905412/error-in-zuul-senderrorfilter-during-forward)
源码跟踪建议从SendErrorFilter开始.


### yarn 设置
1. yarn 设置私服 `yarn config set registry https://registry.npm.taobao.org`
2. yarn 本地缓存路径: `yarn config set cache-folder D:\workspace\cache\yarn_cache`
3. 设置 ng 使用 yarn 管理包: `ng set --global packageManager=yarn`
4. 有时候 yarn虽然提示了 timeout, 但是后台似乎还在下载, 一会儿再泡就正常了..........

### jhipster 5.0.1beta下 idea启动异常java.lang.ClassFormatError: springfox/documentation/builders/ParameterMerger   crash
1. 在pom.xml下删除swagger相关
2. 在application.yml下删除swagger相关
3. 在application-dev.yml下删除swagger相关
分析应该是swagger与springboot2的兼容问题导致的。

### mvn package 出现前端 npm install故障，怎么更换国内镜像，或者代理

### 在vue下, 如何上传文件, 并不保存到数据库, 转换成文件保存到本地或者三方OSS等.
通过jhipster 生成的blob 一般性文件存储字段, 会自动把文件存储到数据库。我们如下解析一下生成的与文件字段相关的代码逻辑：
1. 有blob字段的文件与一般实体生成的文件主要有几个地方有差异：*.component.ts -> *-update.component.ts -> *-update.vue。
2. component.ts : 文件中涉及到的修改 `import { mixins } from 'vue-class-component';` `import JhiDataUtils from '@/shared/data/data-utils.service';` `export default class Message extends mixins(JhiDataUtils) {` 添加了混入的功能，混入继承了JhiDataUtils，提供页面使用JhiDataUtils当中的 base64ToFile，openFile等方法。
3. update.component.ts : 文件中涉及到的修改 `import { mixins } from 'vue-class-component';` `import JhiDataUtils from '@/shared/data/data-utils.service';` `export default class Message extends mixins(JhiDataUtils) {` 添加了混入的功能，混入继承了JhiDataUtils，提供页面使用JhiDataUtils当中的 base64ToFile，openFile等方法。
4. 如果是手工修改添加字段，还需要注意在`const validations: any = {`中添加额外的字段， 比如添加一个承载base64文件的字段 attachFile。
5. update.vue : 这个模板文件中修改的内容较多，因为文件本身是需要通过input file选择，最后又要经过base64转换到表单字段进行提交，所以涉及到的东西较多。
5.1. 这里添加了 A标签用于打开 选中的文件，可以触发在线打开或者下载（这个标签不需要可以不加）。span展示了文件的类型，与文件的size。button按钮用于取消选择的文件。<input type=file>用于选择上传的文件， 其中 v-on:change="setFileData" 用于在选中文件后对相应的 <input name=attachFile> 以及<iput name=attachFileContentType> 进行赋值（文件的base64以及文件的类型），这里要注意contentType的设置要求name必须是 `${field}ContentType`。
```
          <div class="form-group">
            <label class="form-control-label" v-text="$t('mono781App.room.attachFile')" for="room-attachFile">Attach File</label>
            <div>
              <div v-if="room.attachFile" class="form-text text-danger clearfix">
                <a class="pull-left" v-on:click="openFile(room.attachFileContentType, room.attachFile)" v-text="$t('entity.action.open')"
                  >open</a
                ><br />
                <span class="pull-left">{{ room.attachFileContentType }}, {{ byteSize(room.attachFile) }}</span>
                <button
                  type="button"
                  v-on:click="
                    room.attachFile = null;
                    room.attachFileContentType = null;
                  "
                  class="btn btn-secondary btn-xs pull-right"
                >
                  <font-awesome-icon icon="times"></font-awesome-icon>
                </button>
              </div>
              <input
                type="file"
                ref="file_attachFile"
                id="file_attachFile"
                data-cy="attachFile"
                v-on:change="setFileData($event, room, 'attachFile', false)"
                v-text="$t('entity.action.addblob')"
              />
            </div>
            <input
              type="hidden"
              class="form-control"
              name="attachFile"
              id="room-attachFile"
              data-cy="attachFile"
              :class="{ valid: !$v.room.attachFile.$invalid, invalid: $v.room.attachFile.$invalid }"
              v-model="$v.room.attachFile.$model"
            />
            <input
              type="hidden"
              class="form-control"
              name="attachFileContentType"
              id="room-attachFileContentType"
              v-model="room.attachFileContentType"
            />
          </div>
        </div>
```
6. 服务端处理：服务端处理就和常规的处理没有什么区别， dto里多加上一个用于接受base64文件内容的字段，然后进行转文件存储或者存到三方对象存储即可 
```
            byte[] fileContent = org.springframework.util.Base64Utils.decodeFromString(fileBase64);
            org.springframework.util.FileCopyUtils.copy(fileContent, file);
```