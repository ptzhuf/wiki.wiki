### mybatis plus json反序列化多态
1. 在po上 一定要在@TableName的注解中设置属性 autoResultMap = true
2. 字段上 @TableField(value = "contents", typeHandler = JacksonTypeHandler.class)
3. json字段的类型上加上：
```
@JsonTypeInfo(use = JsonTypeInfo.Id.NAME, include = JsonTypeInfo.As.PROPERTY, property = "benefitsType")
@JsonSubTypes({
        @JsonSubTypes.Type(value = GoodsDiscountRuleContent.class, name = "goods_discount"),
        @JsonSubTypes.Type(value = CouponReceiveRuleContent.class, name = "coupon_receive"),
        @JsonSubTypes.Type(value = PointsMultiplierRuleContnet.class, name = "point_ratio"),
        @JsonSubTypes.Type(value = OtherRuleContent.class, name = "other")
})
```

