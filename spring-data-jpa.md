### 在自定义的query中如何使用 join, sql会抛出 path expected
在spring data jpa中的语句默认是使用hibernate转成hql的, 在hql中join要求其中一个表必须要维护了两表之间的关系, 所以必须写成 `FROM GameDownloadLog b LEFT JOIN b.gameDownload a`, 并且不需要写on~~!

### 如何在自定义的query中返回自定义的dto
默认的page查询中是无视method的return type的, 只会根据select里的字段, 来决定返回的Page里的T是什么. 如果你使用的是 `selete a.id, a.name`的方式的话, 就会把T变成是一个数组 返回的也就是 `content:[[id, name],[]]` 这样的形式了, 所以如果想返回自定义对象就要这样:
```
	@Query(value = "SELECT new com.hengrui.tomato.dto.GameDownloadManage(a, count(a.id)) FROM GameDownloadLog b LEFT JOIN b.gameDownload a WHERE 1 = 1 AND (?5 is null or ?5 = a.id) AND (?1 is null or ?1 = a.gameId) AND (?2 is null or ?2 = a.platform) AND (?3 is null or ?3 <= b.time) AND (?4 is null or ?4 > b.time) GROUP BY a.id ORDER BY count(a.id) DESC")
	Page<GameDownloadManage> findByCountBetween(Integer gameId,
			Integer platform, Long begin, Long end, Integer id,
			Pageable pageable);
```

### 使用ManyToOne
```
	@Column(name = "game_id")
	private Integer gameId;
	@ManyToOne
	@JoinColumn(insertable = false, updatable = false, name = "game_id")
	private Game game;
```

### 使用ManyToMany
主要用在多对多使用了一张中间关系表的情况下.
```
	@Column(name = "tags")
	private String tags;
	@ManyToMany
	@JoinTable(name = "game_tag_rel", joinColumns = @JoinColumn(name = "game_id"), inverseJoinColumns = @JoinColumn(name = "tag_id"))
	private Set<Tag> tagSet;
```

### 如何添加字段的默认值
这里存在两种情况 , 是否使用了lombok builder
1. 使用了 : 要在字段上加上注解 `@Builder.default`, 初始化字段值 ` private Boolean xxx = true; `
2. 未使用 : 直接进行字段初始化 ` private Boolean  xxx = true `;