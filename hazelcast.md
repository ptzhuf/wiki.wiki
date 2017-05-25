---- 转载自 池

##hazelcast使用过程中遇到问题及其解决方案#
###  # 前言 #
实践工程为用jhister生成的服务，Spring Boot 1.4.0，hazelcast版本为3.6.5。  
### # hazelcast的简单介绍
Hazelcast为基于jvm环境运行的各种应用提供分布式集群和分布式缓存服务。  
Hazelcast 有开源版本和商用版本。两者之间最大的区别在于：商用版本提供了数据高密度存储。该特性能大大降低Jvm的内存开销，从而降低GC开销。
##### ## hazelcast主要特性
1.自治集群（无中心化）：Hazelcast 不需要特别指定一个中心节点，它会自己根据特定规则决定某个节点作为中心节点。
2.简易性：所有的 Hazelcast 功能只需引用一个jar包，除此之外，他不依赖任何第三方包
3.抗单点故障：在集群中存储的数据都会有一个备份（可以配置备份的个数，也可以关闭数据备份）。在开启备份时，当某个节点退出时，节点上存放的数据会由备份数据替代，而集群会重新创建新的备份数据。
4.数据按应用分布式存储。在p2p模式中，集群中所有的节点都存储等量的数据以及进行等量的计算。每个节点都分担集群的总体性能，每增加一个节点都可以线性增加集群能力。
##### ## hazelcast存储原理
Hazelcast通过分片来存储和管理所有进入集群的数据，采用分片的方案目标是保证数据可以快速被读写、通过冗余保证数据不会因节点退出而丢失、节点可线性扩展存储能力。  
###### ### 分片：  
Hazelcast的每个数据分片（shards）被称为一个分区（Partitions）。分区是一些内存段，根据系统内存容量的不同，每个这样的内存段都包含了几百到几千项数据条目，默认情况下，Hazelcast会把数据划分为271个分区（hazelcast.partition.count配置），并且每个分区都有一个备份副本。当启动一个集群成员时，这271个分区将会一起被启动。	  
当只有一个节点启动时，所有的分区都在一个节点中。当有两个节点启动时，若当前没有开启备份，那每个节点保存一半的分区，也就意味着，若有节点退出，则会丢失一半数据；若是开启备份，且备份数为一，则每个节点拥有两类分区，1.主分区，2.备份分区，各占一半。第一个节点的主分区的数据都在第二个节点的备份分区中。当增加更多的成员时，Hazelcast会将主数据和备份数据一个接一个的迁移到新成员上，最终达成成员之间数据均衡且相互备份。当Hazelcast发生扩展的时候，只有最小数量的分区被移动。当有四个节点，且备份数为1的时候，每个节点的主分区都有67或68个分区。204或202个都为备份分区。  
###### ### 数据分区管理：  	
创建了分区以后，Hazelcast会将所有的数据存放到每个分区中。它通过哈希运算将数据分布到每个分区中。获取存储数据Key值（例如map）或value值（例如topic、list），然后进行以下处理：1.将设定的key或value转换成byte[]；2.对转换后的byte[]进行哈希计算；3.将哈希计算的结果和分区的数量（271）进行模运算（同余运算、mod运算、%运算）。因为byte[]是和271进行同模运算，因此计算结果一定会在0~270之间，根据这个值可以指定到用于存放数据的分区。  
###### ### 分区表：  
每个节点维护一个分区表，存储着分区号与节点之间的对应关系。这样每个节点都知道如何获取数据。集群中最老的节点（通常情况下是第一个启动的成员）定期发送分区表给所有的节点。以这种方式，当分区的所有权发生变动时，集群中的所有节点都会被通知到。
###  # 遇到问题并解决 #
####1.集群部署时，集群hazelcast间的链接会在系统启动时建立，链接有时候会成功建立，有时候不行。  

问题原因：当一个节点启动后，会对集群内的其他成员发起建立连接请求。此时，hazelcast会把请求主机想要连接的ip地址和自己本机ip地址进行比较，比较结果为不匹配，此时就显示断开连接。具体代码在TcpIpConnectionManager类的bind方法中!thisAddress.equals(localEndpoint)做简单的字符串匹配，thisAddress的地址为虚拟网卡(测试环境)或外网地址(线上)的地址，而发起连接请求提供的lcalEndPoint中是该主机的内网地址。：  

		if (logger.isFinestEnabled()) {
            logger.finest("Binding " + connection + " to " + remoteEndPoint + ", reply is " + reply);
        }
        final Address thisAddress = ioService.getThisAddress();
        if (ioService.isSocketBindAny() && !connection.isClient() && !thisAddress.equals(localEndpoint)) {
            logger.warning("Wrong bind request from " + remoteEndPoint
                    + "! This node is not requested endpoint: " + localEndpoint);
            connection.close();
            return false;
        }
  
问题分析：首先我们分析为什么hazelcast把虚拟网卡或是外网地址作为自己的本机地址。于是跟踪代码，发现其在没有配置任何相关参数的情况下，是用DefaultAddressPicker类的pickInterfaceAddress方法作为地址找寻器，这个寻址器会把从注册中心处拿到的所有地址和自己网卡中的地址做匹配，匹配相等的，就作为自己的本机地址。但是hazelcast在启动时，当前主机还未把自己的信息注册到注册中心中，导致从注册中心处拿到的地址中，就没有自己的地址信息，这样就会造成匹配失败。这个时候，hazelcast就会把所有网卡中第一个找到的，非回环的ipv4地址作为自己的本机地址。这样的情况就会导致找到的是虚拟网卡或外网的地址。找寻器的入口代码如下：重要语句为###号标注。

	private AddressDefinition pickAddress(NetworkConfig networkConfig) throws UnknownHostException, SocketException {
        AddressDefinition addressDef = getSystemConfiguredAddress(node.getConfig());
        if (addressDef == null) {
            addressDef = pickInterfaceAddress(networkConfig);
        }
        if (addressDef != null) {
            // check if scope id is set correctly
            addressDef.inetAddress = fixScopeIdAndGetInetAddress(addressDef.inetAddress);
        }
        if (addressDef == null) {
            addressDef = pickLoopbackAddress();
        }
        return addressDef;
    }

	private AddressDefinition getSystemConfiguredAddress(Config config) throws UnknownHostException {
        String address = config.getProperty("hazelcast.local.localAddress");
        if (address != null) {
            address = address.trim();
            if ("127.0.0.1".equals(address) || "localhost".equals(address)) {
                return pickLoopbackAddress();
            } else {
                logger.info("Picking address configured by property 'hazelcast.local.localAddress'");
                return new AddressDefinition(address, InetAddress.getByName(address));
            }
        }
        return null;
    }

	private AddressDefinition pickInterfaceAddress(NetworkConfig networkConfig) throws UnknownHostException, SocketException {
        Collection<InterfaceDefinition> interfaces = getInterfaces(networkConfig);
        if (interfaces.contains(new InterfaceDefinition("127.0.0.1"))
                || interfaces.contains(new InterfaceDefinition("localhost"))) {
            return pickLoopbackAddress();
        }
        if (preferIPv4Stack()) {
            logger.info("Prefer IPv4 stack is true.");
        }
        if (interfaces.size() > 0) {
        ###    AddressDefinition addressDef = pickMatchingAddress(interfaces);
            if (addressDef != null) {
                return addressDef;
            }
        }
        if (networkConfig.getInterfaces().isEnabled()) {
            String msg = "Hazelcast CANNOT start on this node. No matching network interface found.\n"
                    + "Interface matching must be either disabled or updated in the hazelcast.xml config file.";
            logger.severe(msg);
            throw new RuntimeException(msg);
        }
        if (networkConfig.getJoin().getTcpIpConfig().isEnabled()) {
            logger.warning("Could not find a matching address to start with! Picking one of non-loopback addresses.");
        }
        ### return pickMatchingAddress(null);
    }
具体匹配策略代码：

	private AddressDefinition pickMatchingAddress(Collection<InterfaceDefinition> interfaces) throws SocketException {
        Enumeration<NetworkInterface> networkInterfaces = NetworkInterface.getNetworkInterfaces();
        boolean preferIPv4Stack = preferIPv4Stack();
        while (networkInterfaces.hasMoreElements()) {
            NetworkInterface ni = networkInterfaces.nextElement();
            Enumeration<InetAddress> e = ni.getInetAddresses();
            while (e.hasMoreElements()) {
                InetAddress inetAddress = e.nextElement();
                if (preferIPv4Stack && inetAddress instanceof Inet6Address) {
                    continue;
                }
                if (interfaces != null && !interfaces.isEmpty()) {
                    AddressDefinition address = match(inetAddress, interfaces);
                    if (address != null) {
                        return address;
                    }
                } else if (!inetAddress.isLoopbackAddress()) {
                    return new AddressDefinition(inetAddress);
                }
            }
        }
        return null;
    }
至此知道问题发生的深层次原因，所以解决途径也就三个方法：1.让hazelcast启动时，注册中心处已经有本机的具体信息；2.在networkConfig中主动加上本机地址；3.通过hazelcast.local.localAddress配置项，在虚拟机环境中或启动参数中配上本机地址。  
经过考虑，我们最终选择方案2.因为若采用方案1的话，就必须让hazelcast启动在注册之后，这样就会有一段时间hazelcast缓存无法使用，有可能造成其他问题。若采用方案3的话，部署不方便。采用方案2是考虑到，每个主机在注册中心处的本机地址都是正确的，那只要我们采用注册时查找本机的代码，就可以让hazelcast也找到正确的本机地址。于是我们跟踪注册时查找本机地址的代码。		
从DiscoveryClient类的register方法开始跟踪，最后发现InetUtils类的findFirstNonLoopbackHostInfo方法为其采用的寻址器。具体如下：
		
	public HostInfo findFirstNonLoopbackHostInfo() {
		InetAddress address = findFirstNonLoopbackAddress();
		if (address != null) {
			return convertAddress(address);
		}
		HostInfo hostInfo = new HostInfo();
		hostInfo.setHostname(this.properties.getDefaultHostname());
		hostInfo.setIpAddress(this.properties.getDefaultIpAddress());
		return hostInfo;
	}

	public InetAddress findFirstNonLoopbackAddress() {
		InetAddress result = null;
		try {
			int lowest = Integer.MAX_VALUE;
			for (Enumeration<NetworkInterface> nics = NetworkInterface
					.getNetworkInterfaces(); nics.hasMoreElements();) {
				NetworkInterface ifc = nics.nextElement();
				if (ifc.isUp()) {
					log.trace("Testing interface: " + ifc.getDisplayName());
					if (ifc.getIndex() < lowest || result == null) {
						lowest = ifc.getIndex();
					}
					else if (result != null) {
						continue;
					}

					// @formatter:off
					if (!ignoreInterface(ifc.getDisplayName())) {
						for (Enumeration<InetAddress> addrs = ifc
								.getInetAddresses(); addrs.hasMoreElements();) {
							InetAddress address = addrs.nextElement();
							if (address instanceof Inet4Address
									&& !address.isLoopbackAddress()) {
								log.trace("Found non-loopback interface: "
										+ ifc.getDisplayName());
								result = address;
							}
						}
					}
					// @formatter:on
				}
			}
		}
		catch (IOException ex) {
			log.error("Cannot get first non-loopback address", ex);
		}

		if (result != null) {
			return result;
		}

		try {
			return InetAddress.getLocalHost();
		}
		catch (UnknownHostException e) {
			log.warn("Unable to retrieve localhost");
		}

		return null;
	}
采用这个找到地址后，在CacheConfiguration中hazelcast启动的代码中，加上如下代码：

		//FIXME  找到hazelcast本机地址 这个方法好像只是找最后一个网卡的最后一个地址，并没有保证找到的是内网地址
        String localAddress = new InetUtils(new InetUtilsProperties()).findFirstNonLoopbackHostInfo().getIpAddress();

        String clusterMyself = localAddress + ":" + (serverProperties.getPort() + 5701);
        log.info("Adding Hazelcast (itself) cluster member " + clusterMyself);

通过分析代码得知，其并没有采用什么特殊的策略，只是查找所有网卡中，index最小的网卡中，最后一个非回环的地址作为本机地址。不过实际测试发现，最终都是可以找到正确的本机地址。所以估计网卡的index是采用特殊规律排序的，不过目前没有查到资料证实这一点。  

####2.jhipster默认生成的工程做hazelcast集群时，关闭一个主机，缓存内容会减少。  

问题分析：通过特性3.抗单点故障处的论述，知道在启动备份的情况下，节点退出或新增时，都会有数据迁移。节点退出时，节点上存放的数据会由备份数据替代，而集群会重新创建新的备份数据。所以应该是，默认生成的hazelcast配置，没有开启备份
解决方案：跟踪CacheConfiguration代码，initializeDefaultMapConfig方法处是设置配置参数的地方，这里果然没有开启备份。所以这里设置备份个数为1。

		MapConfig mapConfig = new MapConfig();

        /*
            Number of backups. If 1 is set as the backup-count for example,
            then all entries of the map will be copied to another JVM for
            fail-safety. Valid numbers are 0 (no backup), 1, 2, 3.
         */
        mapConfig.setBackupCount(0);

        /**
         * 异步备份
         */
        mapConfig.setAsyncBackupCount(1);
我们这里采用的是异步备份，这里说明下原因：同步备份，会先更新副本数据，然后再return到调用put方法的线程，在添加数据完成之前，调用线程都是被阻塞的。而异步备份，是在先添加主表数据成功后，就直接返回给调用线程，然后再去异步执行数据备份。所以明显异步同步速度更快。虽然说异步备份有备份失败的风险，但是我们的系统对速度的要求比质量更高。所以这里以牺牲质量换取速度。  

####3.jhipster默认生成的工程做hazelcast集群时，生产环境下，同一注册中心下的所有服务都共享一个hazelcast集群。  

问题分析：生产环境下，所有应用都是用port5721作为集群节点起始端口，那么只要有两个服务在一台机器上启动，那么就会使这两个应用连接在一起。而hazelcast集群，节点只要连接上集群中的一个节点，就会连接上整个集群。而我们线上服务，一号机会启动wuxing-web和car工程，二号机也会同时部署两个应该。那么必然会导致所有的服务都在一个集群中
解决方案：生产环境下，car工程和wuxing工程用不同的端口作为集群起始端口，就可以让不同服务产生不同的hazelcast集群。具体代码如下：

	String clusterMember = instance.getHost() + ":" + (instance.getPort() + 5701);
我们这里用服务的端口号加上5721，儿car工程和wuxing-web工程的端口肯定是不一样的，就比如导致hazelcast集群的起始端口号不一样。就可以让不同服务产生不同集群。