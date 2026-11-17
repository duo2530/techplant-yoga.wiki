---
title: 门店管理 · StoreController
language_tabs:
  - shell: Shell
  - http: HTTP
  - javascript: JavaScript
  - ruby: Ruby
  - python: Python
  - php: PHP
  - java: Java
  - go: Go
toc_footers: []
includes: []
search: true
code_clipboard: true
highlight_theme: darkula
headingLevel: 2
generator: "@tarslib/widdershins v4.0.30"

---

# 门店管理 · StoreController

管理端门店主数据的增删改查接口。门店编号 `storeNo` 由服务端在事务内从编号计数器分配，创建后不可修改；删除是物理删除，且带删除门禁（名下无教室、无未结束排课）。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/store/controller/StoreController.java`

- 基础路径：`/admin/stores`
- 鉴权方式：需登录。JWT 认证，请求头 `Authorization: Bearer <token>`；类与方法上均无 `@PreAuthorize`，**没有具体权限串**——源码未体现更细的权限控制
- 响应包装类型：列表接口 `TableDataInfo`（`total` / `rows` / `code` / `msg`）；其余接口 `AjaxResult`（`code` / `msg` / `data`）
- Swagger 标签：`管理端-门店管理`
- 类级注解：`@Validated`
- 接口数：5
- 错误响应约定：业务异常统一由 `GlobalExceptionHandler` 处理，**HTTP 状态码恒为 200**，结果看响应体 `code`：400 参数校验/取值非法、401 未登录、404 不存在、409 冲突、500 内部错误
- 主键序列化：实体中 `id` 为 `Long`；`JacksonConfig` 把 `com.techplant.yoga` 包下对象的 `id` / `*Id` 长整型字段序列化为**字符串**（雪花 ID 防精度丢失）

Base URLs:

# Authentication

- HTTP Authentication, scheme: bearer

管理端接口需在请求头携带 `Authorization: Bearer <token>`（`token.header=Authorization`）。本控制器源码未声明 `@PreAuthorize` 等权限注解，接口级权限串「源码未体现」。

# 门店管理

|#|功能|方法|路径|权限|
|---|---|---|---|---|
|1|查询门店列表|GET|`/admin/stores`|需登录（无权限串）|
|2|查询门店详情|GET|`/admin/stores/{storeId}`|需登录（无权限串）|
|3|新增门店|POST|`/admin/stores`|需登录（无权限串）|
|4|修改门店|PUT|`/admin/stores/{storeId}`|需登录（无权限串）|
|5|删除门店|DELETE|`/admin/stores/{storeId}`|需登录（无权限串）|

<a id="opIdStoreList"></a>

## GET 查询门店列表

GET /admin/stores

分页查询门店，按 `store_type ASC, id DESC` 稳定排序；`name` 模糊、`regionCode` 精确、`storeType` 精确。门店字段不多，列表不裁剪，字段与详情一致；`storeType` + `storeTypeName`、`regionCode` + `regionName` **成对返回**。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|name|query|string|否|门店名称模糊匹配；`null` 或纯空白不参与筛选。校验：`@Size(max = 64)`「门店名称长度不能超过 64」|
|regionCode|query|string|否|区域 code 精确匹配（字典 `store_region`）；空白视为不传；传值必须存在于字典，否则 400。校验：`@Size(max = 6)`「所在区域 code 长度不能超过 6」|
|storeType|query|integer|否|门店类型：1 主力店、2 精品店；不传表示不限。校验：`@Min(1)`、`@Max(2)`「门店类型取值为 1 或 2」|
|pageNum|query|integer|否|页码，从 1 开始，默认 1。校验：`@Min(1)`「页码不能小于 1」|
|pageSize|query|integer|否|每页条数，默认 10，上限 100。校验：`@Min(1)`「每页条数不能小于 1」、`@Max(100)`「每页条数不能超过 100」|

> 返回示例

> 200 Response

```json
{
  "total": 1,
  "rows": [
    {
      "id": "1856739201475235901",
      "storeNo": "0001",
      "name": "徐汇店",
      "storeType": 1,
      "storeTypeName": "主力店",
      "regionCode": "310104",
      "regionName": "徐汇区",
      "phone": "021-12345678",
      "businessHours": "周一至周日 09:00-22:00",
      "address": "漕溪北路 88 号",
      "imageUrl": "https://cdn.example.com/store/1.jpg",
      "createTime": "2026-09-20 10:12:33",
      "updateTime": "2026-09-21 09:03:11"
    }
  ],
  "code": 200,
  "msg": "查询成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功，`rows` 为当前页门店|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：具体校验提示（如「门店类型取值为 1 或 2」） ｜ 触发条件：查询参数不满足校验注解，抛 `BindException`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`所在区域取值非法` ｜ 触发条件：`regionCode` 不在字典 `store_region` 中（service 校验）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[pageNum]格式非法` ｜ 触发条件：参数类型与声明类型不匹配|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/stores，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token|None|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|total|integer(int64)|true|none|总记录数|符合条件的总记录数；服务层返回 `null` 时置 0|
|rows|[[StoreListItemVO](#schemastorelistitemvo)]|true|none|门店列表|当前页数据|
|code|integer|true|none|业务码|固定 200|
|msg|string|true|none|提示信息|固定「查询成功」|

<a id="opIdStoreDetail"></a>

## GET 查询门店详情

GET /admin/stores/{storeId}

按 ID 查询单个门店，字段与列表项一致（门店字段不多，列表不裁剪）。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|storeId|path|integer(int64)|是|门店 ID|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475235901",
    "storeNo": "0001",
    "name": "徐汇店",
    "storeType": 1,
    "storeTypeName": "主力店",
    "regionCode": "310104",
    "regionName": "徐汇区",
    "phone": "021-12345678",
    "businessHours": "周一至周日 09:00-22:00",
    "address": "漕溪北路 88 号",
    "imageUrl": "https://cdn.example.com/store/1.jpg",
    "createTime": "2026-09-20 10:12:33",
    "updateTime": "2026-09-21 09:03:11"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功，`data` 为门店详情（`StoreDetailVO`，与列表项字段一致）|[StoreListItemVO](#schemastorelistitemvo)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`门店不存在或已被删除` ｜ 触发条件：按 ID 查不到记录|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[storeId]格式非法` ｜ 触发条件：路径变量不是合法长整型|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：认证失败提示 ｜ 触发条件：未登录|None|

<a id="opIdStoreCreate"></a>

## POST 新增门店

POST /admin/stores

新增一家门店。门店名称全平台唯一；门店类型 1／2；`regionCode` 必须是字典 `store_region` 中的 code。**门店编号由服务端分配**（从计数器取下一个值，四位数字 0001~9999），请求体不接收 `storeNo`。成功**只返回操作结果，不返回新 ID**。

> Body 请求参数

```json
{
  "name": "徐汇店",
  "storeType": 1,
  "regionCode": "310104",
  "phone": "021-12345678",
  "businessHours": "周一至周日 09:00-22:00",
  "address": "漕溪北路 88 号",
  "imageUrl": "https://cdn.example.com/store/1.jpg"
}
```

请求字段在转换层去除前后空格。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object|是|请求体 `StoreCreateDTO`（`@Valid @RequestBody`）|
|» name|body|string|是|门店名称，全平台唯一。校验：`@NotBlank`「门店名称不能为空」、`@Size(max = 64)`「门店名称长度不能超过 64」|
|» storeType|body|integer|是|门店类型：1 主力店、2 精品店。校验：`@NotNull`「门店类型不能为空」、`@Min(1)` 与 `@Max(2)`「门店类型取值为 1 或 2」|
|» regionCode|body|string|是|所在区域：行政区划 code（字典 `store_region`）。校验：`@NotBlank`「所在区域不能为空」、`@Size(max = 6)`「所在区域 code 长度不能超过 6」|
|» phone|body|string|是|联系电话。校验：`@NotBlank`「联系电话不能为空」、`@Size(max = 32)`「联系电话长度不能超过 32」|
|» businessHours|body|string|是|营业时间（一段展示文本）。校验：`@NotBlank`「营业时间不能为空」、`@Size(max = 64)`「营业时间长度不能超过 64」|
|» address|body|string|是|地址。校验：`@NotBlank`「地址不能为空」、`@Size(max = 255)`「地址长度不能超过 255」|
|» imageUrl|body|string|否|门店图片 URL（单图）。校验：`@Size(max = 255)`「门店图片 URL 长度不能超过 255」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|新增成功，无 `data`，不返回新增的 ID 与门店编号|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：具体校验提示（如「门店名称不能为空」） ｜ 触发条件：请求体不满足校验注解，抛 `MethodArgumentNotValidException`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`请求体不能为空或格式非法` ｜ 触发条件：请求体缺失或 JSON 无法解析|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`门店类型取值为 1 或 2` ｜ 触发条件：service 兜底校验门店类型越界|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`所在区域取值非法` ｜ 触发条件：`regionCode` 不在字典 `store_region` 中|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`门店名称已存在` ｜ 触发条件：同名门店已存在（先查重，唯一键 `uk_store_name` 冲突也归到这里）|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`门店编号已用尽` ｜ 触发条件：计数器下一编号超过 9999|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`门店编号生成冲突，请稍后重试` ｜ 触发条件：计数器 UPDATE 影响行数不为 1，或唯一键 `uk_store_no` 冲突|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：`门店编号计数器未初始化，无法新增门店` ｜ 触发条件：计数器行缺失或 `last_no` 为空（不退回按门店表最大值推算）|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：`新增门店失败` ｜ 触发条件：插入影响行数不为 1，或插入后未拿到主键|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：认证失败提示 ｜ 触发条件：未登录|None|

<a id="opIdStoreUpdate"></a>

## PUT 修改门店

PUT /admin/stores/{storeId}

按 ID 全量修改门店（全量编辑），成功返回**更新后重新查询**的详情。

- **门店编号不可修改**：更新列里不含 `store_no`。
- **不做引用检查**：已被排课引用时仍允许修改。
- 名称查重排除自身；名称重复 → 409。
- **清空语义**：`imageUrl` 传 `null` 表示清空该字段（DAO 显式 SET 列表写 `NULL`）。

> Body 请求参数

```json
{
  "name": "徐汇店（新）",
  "storeType": 1,
  "regionCode": "310104",
  "phone": "021-87654321",
  "businessHours": "周一至周日 08:30-22:30",
  "address": "漕溪北路 90 号",
  "imageUrl": null
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|storeId|path|integer(int64)|是|门店 ID|
|body|body|object|是|请求体 `StoreUpdateDTO`（`@Valid @RequestBody`），字段与新增一致|
|» name|body|string|是|门店名称，全平台唯一（排除自身）。校验：`@NotBlank`「门店名称不能为空」、`@Size(max = 64)`「门店名称长度不能超过 64」|
|» storeType|body|integer|是|门店类型：1 主力店、2 精品店。校验：`@NotNull`「门店类型不能为空」、`@Min(1)` 与 `@Max(2)`「门店类型取值为 1 或 2」|
|» regionCode|body|string|是|所在区域：行政区划 code（字典 `store_region`）。校验：`@NotBlank`「所在区域不能为空」、`@Size(max = 6)`「所在区域 code 长度不能超过 6」|
|» phone|body|string|是|联系电话。校验：`@NotBlank`「联系电话不能为空」、`@Size(max = 32)`「联系电话长度不能超过 32」|
|» businessHours|body|string|是|营业时间（一段展示文本）。校验：`@NotBlank`「营业时间不能为空」、`@Size(max = 64)`「营业时间长度不能超过 64」|
|» address|body|string|是|地址。校验：`@NotBlank`「地址不能为空」、`@Size(max = 255)`「地址长度不能超过 255」|
|» imageUrl|body|string|否|门店图片 URL；传 `null` 表示清空。校验：`@Size(max = 255)`「门店图片 URL 长度不能超过 255」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475235901",
    "storeNo": "0001",
    "name": "徐汇店（新）",
    "storeType": 1,
    "storeTypeName": "主力店",
    "regionCode": "310104",
    "regionName": "徐汇区",
    "phone": "021-87654321",
    "businessHours": "周一至周日 08:30-22:30",
    "address": "漕溪北路 90 号",
    "imageUrl": null,
    "createTime": "2026-09-20 10:12:33",
    "updateTime": "2026-09-21 09:03:11"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|修改成功，`data` 为更新后重新查询的门店详情|[StoreListItemVO](#schemastorelistitemvo)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`门店不存在或已被删除` ｜ 触发条件：修改前按 ID 查不到；或更新后重查不到（并发删除）|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`门店名称已存在` ｜ 触发条件：与其它门店的 `name` 重复（排除自身，唯一键冲突也归到这里）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：具体校验提示 ｜ 触发条件：请求体不满足校验注解|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`门店类型取值为 1 或 2` ｜ 触发条件：service 兜底校验门店类型越界|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`所在区域取值非法` ｜ 触发条件：`regionCode` 不在字典 `store_region` 中|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：认证失败提示 ｜ 触发条件：未登录|None|

<a id="opIdStoreDelete"></a>

## DELETE 删除门店

DELETE /admin/stores/{storeId}

按 ID **物理删除**门店（`DELETE FROM t_store`，本表没有 `deleted` 字段）。删除前按顺序过三道门禁，任一不过即 409：

1. 门店存在；
2. 名下没有教室；
3. 没有「未结束且状态为待上架或已上架」的排课。

已取消／已结束的历史排课不阻塞删除；删除后门店编号不回收、计数器不回落。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|storeId|path|integer(int64)|是|门店 ID|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|删除成功，无 `data`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`门店不存在或已被删除` ｜ 触发条件：按 ID 查不到记录|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`该门店下仍有 N 间教室，无法删除` ｜ 触发条件：教室模块统计到该门店下有教室|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`该门店仍有 N 节未结束的排课，无法删除` ｜ 触发条件：统计口径 `end_time > NOW AND status IN (1,2)`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`引用检查未完成，已拒绝本次删除` ｜ 触发条件：教室或排课统计调用异常，**fail-closed** 拒绝删除，不降级放行|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[storeId]格式非法` ｜ 触发条件：路径变量不是合法长整型|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：认证失败提示 ｜ 触发条件：未登录|None|

# 数据模型

<h2 id="tocS_StoreListItemVO">StoreListItemVO</h2>

<a id="schemastorelistitemvo"></a>
<a id="schema_StoreListItemVO"></a>
<a id="tocSstorelistitemvo"></a>
<a id="tocsstorelistitemvo"></a>

```json
{
  "id": "1856739201475235901",
  "storeNo": "0001",
  "name": "徐汇店",
  "storeType": 1,
  "storeTypeName": "主力店",
  "regionCode": "310104",
  "regionName": "徐汇区",
  "phone": "021-12345678",
  "businessHours": "周一至周日 09:00-22:00",
  "address": "漕溪北路 88 号",
  "imageUrl": "https://cdn.example.com/store/1.jpg",
  "createTime": "2026-09-20 10:12:33",
  "updateTime": "2026-09-21 09:03:11"
}
```

管理端门店列表项；详情接口的 `StoreDetailVO` 字段与该模型完全一致，故详情响应也引用本模型。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none|门店 ID|雪花 ID 序列化为字符串|
|storeNo|string|true|none|门店编号|四位数字，服务端分配、创建后不可修改|
|name|string|true|none|门店名称|全平台唯一|
|storeType|integer|true|none|门店类型|1 主力店、2 精品店|
|storeTypeName|string|true|none|门店类型名称|由 `StoreTypeEnum` 翻译；未知码返回空字符串|
|regionCode|string|true|none|区域 code|字典 `store_region`|
|regionName|string|true|none|区域名称|后端按字典翻译；翻译不到时为空字符串|
|phone|string|true|none|联系电话|无|
|businessHours|string|true|none|营业时间|一段展示文本|
|address|string|true|none|地址|无|
|imageUrl|string|true|none|门店图片|单图 URL，可空，管理端原样返回，可为 `null`|
|createTime|string|true|none|创建时间|格式 `yyyy-MM-dd HH:mm:ss`|
|updateTime|string|true|none|更新时间|格式 `yyyy-MM-dd HH:mm:ss`|

#### 枚举值

|属性|值|
|---|---|
|storeType|1 主力店|
|storeType|2 精品店|
