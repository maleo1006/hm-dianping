---
tags:
  - 黑马点评
  - Redis
  - GEO
  - 附近商户
  - 分页
---
# Day21 - 附近商铺（Redis GEO 地理搜索）

## 一、GEO 数据结构

**GEO 是什么？** GEO = Geolocation（地理位置）的简写，代表地理坐标。Redis 从 **3.2 版本**开始支持 GEO，用来存经纬度坐标，并**按距离检索**数据。

**七个常用命令：**

| 命令                 | 作用                                             | 备注                       |
| ------------------ | ---------------------------------------------- | ------------------------ |
| **GEOADD**         | 添加地理空间信息：**经度 longitude、纬度 latitude、值 member** | 最常用，相当于 ZSet 的 ZADD      |
| **GEODIST**        | 计算两个指定点之间的距离并返回                                | 可以指定单位（默认米）              |
| **GEOHASH**        | 把指定 member 的坐标转成 hash 字符串返回                    | geohash 是一种把经纬度编码成字符串的算法 |
| **GEOPOS**         | 返回指定 member 的坐标                                |                          |
| **GEORADIUS**      | 指定圆心、半径，找到圆内所有 member，按距离排序返回                  | **6.2 以后已废弃**            |
| **GEOSEARCH**      | 在指定范围内搜索 member，按与指定点的距离排序返回；范围可以是**圆形或矩形**    | **6.2 新功能**，本项目用它        |
| **GEOSEARCHSTORE** | 同 GEOSEARCH，但可以把结果存到指定 key                     | **6.2 新功能**              |

**关键理解：GEO 底层就是 ZSet！**

- **Key** = `shop:geo:美食`（按类型分的集合）
- **Value（member）** = 商铺 id
- **Score** = geohash 编码（一串数字，比如 4069152240174578）

所以 GEO 不是新数据结构，是 **ZSet 的特殊用法**：把经纬度用 geohash 算法编码成 score，查询时按 score 做范围计算来实现"附近搜索"。

## 二、导入商铺数据到 GEO

**先有需求：** 首页点频道 → 看到该频道下的商户（按距离、人气、评分排序）。

接口：`GET /shop/of/type`，参数 `typeId`（商户类型）、`current`（页码）、`x`（经度）、`y`（纬度），返回 `List<Shop>`。

**遇到的问题：** GEO 里只能存"经纬度 + member"，**没有 typeId 字段**，怎么区分不同类型

**解决：** **按 typeId 分组做 key**——同类型商铺放同一个 GEO 集合。查询时只查对应类型的 key，天然按类型隔离。

```java
@Test
void loadShopData() {
    // 1.查数据库商铺数据
    List<Shop> list = shopService.list();
    // 2.按typeId分组，typeId一致放到一个集合
    Map<Long, List<Shop>> map = list.stream().collect(Collectors.groupingBy(Shop::getTypeId));
    // 3.把数据分批导入redis(shop:geo:typeId)
    for (Map.Entry<Long, List<Shop>> entry : map.entrySet()) {
        // 3.1获取类型id
        Long typeId = entry.getKey();
        String key = SHOP_GEO_KEY + typeId;
        // 3.2获取同类型商铺集合
        List<Shop> shops = entry.getValue();
        List<RedisGeoCommands.GeoLocation<String>> locations = new ArrayList<>(shops.size());
        for (Shop shop : shops) {
            locations.add(new RedisGeoCommands.GeoLocation<>(
                    shop.getId().toString(),          // member：商铺id（字符串）
                    new Point(shop.getX(), shop.getY()) // 坐标：经度x、纬度y
            ));
        }
        // 3.3批量添加到GEO
        stringRedisTemplate.opsForGeo().add(key, locations);
    }
}
```

**逐个讲清楚：**

**① `Collectors.groupingBy(Shop::getTypeId)`**
- Stream 的分组工具：按 `Shop.getTypeId()` 的返回值分组
- 结果：`Map<Long, List<Shop>>` —— key 是 typeId，value 是这个类型的商铺列表

**② `Map.Entry<Long, List<Shop>>`**
- `map.entrySet()` 把 Map 转成"键值对集合"，遍历时每个 entry 就是一组（typeId + 该类型商铺列表）
- `entry.getKey()` 拿 typeId，`entry.getValue()` 拿商铺列表

**③ `RedisGeoCommands.GeoLocation<String>` —— 一个"位置成员"**
- Spring Data Redis 对 GEO 成员的封装，包含两样东西：**name（名称）** + **Point（坐标）**
- 泛型 `<String>` 表示 name 用 String 类型（这里存商铺 id 的字符串）
- 构造：`new GeoLocation<>(memberName, point)`

**④ `opsForGeo().add(key, locations)`**
- 批量 GEOADD：一次把同类型的所有商铺写进这个 key，比循环单条 add 快

## 三、实现附近商户功能

### 1. 先把版本问题解决

**报错原因：** `GEOSEARCH` 是 **Redis 6.2 的新命令**，而项目里的 **SpringDataRedis 2.3.9 版本不支持它**——调 `search()` 会报错（命令不存在 / 方法不支持）。

**解决：** 在 pom.xml 里**排除旧版本**，引入新版：
- `spring-data-redis` → **2.6.2**
- `lettuce-core` → **6.1.6.RELEASE**

```xml
<!-- 排除 spring-boot-starter-data-redis 自带的旧版本 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.data</groupId>
            <artifactId>spring-data-redis</artifactId>
        </exclusion>
        <exclusion>
            <groupId>io.lettuce</groupId>
            <artifactId>lettuce-core</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<!-- 引入新版本 -->
<dependency>
    <groupId>org.springframework.data</groupId>
    <artifactId>spring-data-redis</artifactId>
    <version>2.6.2</version>
</dependency>
<dependency>
    <groupId>io.lettuce</groupId>
    <artifactId>lettuce-core</artifactId>
    <version>6.1.6.RELEASE</version>
</dependency>
```

### 2. queryShopByType 完整代码
```java
@Override
public Result queryShopByType(Integer typeId, Integer current, Double x, Double y) {
    // 1.判断是否需要根据坐标查询
    if (x == null || y == null) {
        // 按数据库查询
        Page<Shop> page = query()
                .eq("type_id", typeId)
                .page(new Page<>(current, SystemConstants.DEFAULT_PAGE_SIZE));
        return Result.ok(page.getRecords());
    }
    // 2.计算分页参数
    int from = (current - 1) * SystemConstants.DEFAULT_PAGE_SIZE;
    int end = current * SystemConstants.DEFAULT_PAGE_SIZE;
    // 3.查redis，按距离排序，分页。结果：shopId，distance
    String key = SHOP_GEO_KEY + typeId;
    GeoResults<RedisGeoCommands.GeoLocation<String>> results = stringRedisTemplate.opsForGeo()
            .search(
                    key,
                    GeoReference.fromCoordinate(x, y),
                    new Distance(5000),
                    RedisGeoCommands.GeoSearchCommandArgs.newGeoSearchArgs().includeDistance().limit(end)
            );
    // 4.解析出id
    if (results == null) {
        return Result.ok(Collections.emptyList());
    }
    List<GeoResult<RedisGeoCommands.GeoLocation<String>>> list = results.getContent();
    List<Long> ids = new ArrayList<>(list.size());
    Map<String, Distance> distanceMap = new HashMap<>(list.size());
    // 4.1 截取 from ~ end的部分
    if (list.size() <= from) {
        // 没有下一页
        return Result.ok(Collections.emptyList());
    }
    list.stream().skip(from).forEach(result -> {
        // 4.2获取店铺id
        String shopIdStr = result.getContent().getName();
        ids.add(Long.valueOf(shopIdStr));
        // 4.3 获取距离
        Distance distance = result.getDistance();
        distanceMap.put(shopIdStr, distance);
    });
    // 5.根据id查询Shop
    String idStr = StrUtil.join(",", ids);
    List<Shop> shops = query().in("id", ids).last("ORDER BY FIELD(id," + idStr + ")").list();
    for (Shop shop : shops) {
        shop.setDistance(distanceMap.get(shop.getId().toString()).getValue());
    }
    // 6.返回
    return Result.ok(shops);
}
```
### 3. 逐段拆解

**① 第 1 段：没有坐标 → 普通数据库分页**

```java
if (x == null || y == null) {
    Page<Shop> page = query().eq("type_id", typeId).page(new Page<>(current, DEFAULT_PAGE_SIZE));
    return Result.ok(page.getRecords());
}
```
- 前端没传坐标（用户没开定位/不在"附近"场景），就退化成普通按类型分页
- `query()`：MyBatis-Plus 的 ServiceImpl 提供的链式查询入口
- `new Page<>(current, DEFAULT_PAGE_SIZE)`：MyBatis-Plus 的分页对象（当前页 + 每页条数）

**② 第 2 段：计算 from / end —— 手写分页的边界**

```java
int from = (current - 1) * DEFAULT_PAGE_SIZE;   // 当前页从第几条开始（跳过多少条）
int end  = current * DEFAULT_PAGE_SIZE;          // 当前页取到第几条（不包含）
```
- 比如每页 10 条：第 1 页 from=0、end=10；第 2 页 from=10、end=20
- **为什么要 end？** 因为 Redis GEO 的 `limit` 只能**限制"最多返回多少条"**，没有 offset 参数 → 只能先取前 end 条，再在 Java 里 `skip(from)` 掉前面的

**③ 第 3 段：GEOSEARCH —— 核心查询**

```java
GeoResults<RedisGeoCommands.GeoLocation<String>> results = stringRedisTemplate.opsForGeo()
    .search(
        key,                                              // 按类型分的 GEO key
        GeoReference.fromCoordinate(x, y),                // 中心点：用户当前坐标
        new Distance(5000),                               // 半径：5000 米（默认单位是米）
        RedisGeoCommands.GeoSearchCommandArgs.newGeoSearchArgs()
            .includeDistance()                            // 结果带上"距离"
            .limit(end)                                   // 最多返回 end 条
    );
```

**这几个类的含义：**

| 类 / 方法 | 是什么 |
|---|---|
| `GeoReference.fromCoordinate(x, y)` | 指定"搜索的中心点"（用户当前经纬度） |
| `new Distance(5000)` | 搜索半径，5 公里；`Distance` 还有一个构造函数可以指定单位（如 `Metrics.KILOMETERS`） |
| `GeoSearchCommandArgs.newGeoSearchArgs()` | GEOSEARCH 的**可选参数构造器** |
| `.includeDistance()` | 结果里**带上距离**（对应 Redis 的 `WITHDIST`），不写的话拿不到距离 |
| `.limit(end)` | 最多返回 **end 条**（不是每页条数！因为要配合下面的 skip） |
| `GeoResults<GeoLocation<String>>` | 搜索结果**集合**，可以 `getContent()` 拿到 List |

**④ 第 4 段：解析结果 —— 拿商铺 id 和距离**

```java
List<GeoResult<GeoLocation<String>>> list = results.getContent();
```

- `GeoResults` 是"一堆结果"，`getContent()` 变成 `List<GeoResult<GeoLocation<String>>>`
- 每个 `GeoResult` = **一条搜索结果**：
  - `result.getContent()` → `GeoLocation<String>`（一个位置成员）
  - `.getName()` → member 名称 = **商铺 id 字符串**（这就是为什么存的时候用 `shop.getId().toString()`）
  - `result.getDistance()` → **Distance 对象**（这条结果和中心点的距离）

```java
list.stream().skip(from).forEach(result -> {
    String shopIdStr = result.getContent().getName();
    ids.add(Long.valueOf(shopIdStr));          // id 收集起来
    Distance distance = result.getDistance();
    distanceMap.put(shopIdStr, distance);      // 距离按 id 存 map
});
```
- **skip(from)**：跳过前 from 条，只留当前页的（Redis 没有 offset，只能在这里截）
- **distanceMap**：先按 id 把距离缓存起来，等会儿查完商铺再塞回去

**⑤ 第 5 段：根据 id 查商铺 + 塞回距离**

```java
String idStr = StrUtil.join(",", ids);
List<Shop> shops = query().in("id", ids).last("ORDER BY FIELD(id," + idStr + ")").list();
for (Shop shop : shops) {
    shop.setDistance(distanceMap.get(shop.getId().toString()).getValue());
}
```
- `StrUtil.join("," , ids)`：Hutool 工具，把 id 列表拼成 `1,2,3`
- `ORDER BY FIELD(id, 1,2,3)`：**按指定 id 顺序返回**——因为 `in` 查询的返回顺序不可靠，不加它商铺顺序就和距离顺序对不上
- `setDistance(...getValue())`：把距离（米）塞进 Shop 的 distance 字段返回给前端

### 4. 问题：`have an error in sql syntax`

```sql
SELECT id,name,... FROM tb_shop WHERE (id IN ()) ORDER BY FIELD(id,)
```

**原因：** 一共有 9 条数据、每页 10 条时，下一页 `from = 10` → `skip(10)` 后列表为空 → `ids` 是空集合 → `in ()` 和 `FIELD(id, )` 都是**空参数**，SQL 语法直接错误。

**解决：** 截取前先判断，`from` 已经超出结果总量说明"没有下一页"，直接返回空列表：

```java
if (list.size() <= from) {
    return Result.ok(Collections.emptyList());
}
```
---
## ⚠️ 避坑 Tips

### 1. 版本坑：GEOSEARCH 不是每个版本都能用
- `GEOSEARCH` 是 **Redis 6.2** 才有的命令，`GEORADIUS` 在 6.2 后废弃
- **spring-data-redis 2.3.9 不支持 GEOSEARCH**：`opsForGeo().search()` 会失败，必须换到 **2.6.2+**，连带 `lettuce-core` 也要换到 **6.1.6**
- 换依赖时要用 `<exclusions>` 把旧版本排掉，否则 Maven 可能还引着旧的
- 判断版本对不对：Redis 里 `COMMAND INFO GEOSEARCH` 能查到、依赖里 `spring-data-redis` 版本 ≥ 2.6
### 2. 分页坑：GEO 没有 offset，只能 limit(end) + skip(from)
- Redis GEO 的 `limit` 参数只有 **"最多返回多少条"**，没有 offset → 不能直接"跳过前 N 条"
- 所以代码先 `limit(end)` 取前 end 条，再 `skip(from)` 截当前页
- **页数越大，前 end 条的数据量越大**（第 100 页要先取 1000 条再丢掉 990 条）——数据量大时这是性能隐患
- `skip(from)` 后可能为空 → 一定要判空再查 SQL，否则 `IN ()` 报语法错误
### 3. 顺序坑：`ORDER BY FIELD` 不能省
- `where id in (...)` 返回顺序**不保证**是传入顺序
- 不加 `ORDER BY FIELD(id, ...)`，查出来的商铺顺序和距离顺序对不上，"按距离排序"就失效了
- 拼 SQL 时 ids 来自 Redis 内部（自己生成的），无注入风险；如果来自用户输入必须参数化
---
## 🎯 面试题
### Q1：Redis GEO 的底层是什么？怎么实现"附近的人/商铺"？
> **回答框架：**
> 1. **底层是 ZSet**：member 是商铺 id，score 是经纬度经 geohash 编码后的值
> 2. **存**：`GEOADD key 经度 纬度 member`，批量导入时按 typeId 分组用不同 key
> 3. **查**：`GEOSEARCH key FROMLONLAT 经度 纬度 BYRADIUS 5000 m ASC WITHDIST` —— 以用户坐标为圆心、5 公里为半径，按距离升序返回，结果带距离
> 4. **为什么快**：geohash 把二维坐标编码成一维数字，位置相近的 score 也相近，ZSet 的范围查询可以快速定位候选集
### Q2：附近商户的分页怎么做的？为什么这么绕？
> **回答框架：**
> 1. **难点**：Redis GEO 的 `limit` 只能"最多返回 N 条"，**没有 offset**，不能直接翻页
> 2. **做法**：`limit(end)` 先取前 end 条（end = 当前页 × 每页条数）→ Java 里 `skip(from)` 截出当前页（from = (当前页-1) × 每页条数）
> 3. **为什么这么绕**：GEO 查询结果本来就按距离排好序，只能"从头取到第 end 条"，再人工丢掉前面的
> 4. **边界处理**：skip 后为空要直接返回空列表，否则拼出 `IN ()` 会 SQL 语法错误
### Q3：为什么商铺坐标要按 typeId 分 key 存？
> **回答框架：**
> 1. **GEO 的 member 只能存"名字 + 坐标"**，没有额外的业务字段，无法在搜索结果里按 typeId 过滤
> 2. **按类型分 key**：`shop:geo:{typeId}`，查询时直接查对应类型的集合，天然按类型隔离，不用先查全量再过滤
> 3. **好处**：每个 key 的数据量变小，搜索更快；不同类型互不干扰


**一条主线串起来：**
- 商铺有经纬度 → GEO（底层 ZSet，score=geohash）存坐标
- 一个 GEO 存不下类型 → 按 typeId 分 key
- 查"附近"→ GEOSEARCH 中心点 + 半径 + 距离排序 + 带距离
- GEOSEARCH 无 offset → limit(end) + skip(from) 手写分页
- 分页边界空列表 → 先判空再拼 SQL



没有天赋啊感觉，累第四十一天，附近商铺。
黑马点评 day21。今天用 Redis GEO 做附近商户，GEO 底层是 ZSet，member 存商铺 id，score 存 geohash 编码；按 typeId 分 key 存坐标；GEOSEARCH 按用户坐标搜 5 公里内商铺，按距离排序带距离；分页因为 GEO 没有 offset，只能 limit(end) 再 skip(from)。注意skip 之后空列表导致 IN () SQL 语法错误，加了 list.size() <= from 判断。代码api太多了吧，看懂了，自己写还是写不出来啊，得多敲几遍。
