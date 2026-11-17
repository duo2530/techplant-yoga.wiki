---
title: 用户端门店 · StorePublicController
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

# 用户端门店 · StorePublicController

用户端（小程序）门店列表接口，免登录：按区域与关键字分页查询门店展示信息，不返回门店编号与任何审计字段。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/store/controller/StorePublicController.java`

- 基础路径：`/api/stores`
- 鉴权方式：**免登录**。类上标注 `@Anonymous`，框架安全链把类级映射的地址加入 permitAll；同时用户端安全过滤链（`MemberSecurityConfig`，匹配 `/api/**`）对 `GET /api/stores` 显式 permitAll
- 响应包装类型：`TableDataInfo`（`total` / `rows` / `code` / `msg`）
- Swagger 标签：`用户端-门店`
- 接口数：1
- 错误响应约定：业务异常统一由 `GlobalExceptionHandler` 处理，**HTTP 状态码恒为 200**，结果看响应体 `code`：400 参数校验/取值非法、401 未登录（本接口免登录，正常不会触发）、500 内部错误
- 主键序列化：实体中 `id` 为 `Long`；`JacksonConfig` 把 `com.techplant.yoga` 包下对象的 `id` / `*Id` 长整型字段序列化为**字符串**（雪花 ID 防精度丢失）

Base URLs:

# Authentication

- 无需认证（No authentication）

本接口类上标注 `@Anonymous`，且用户端安全过滤链对 `GET /api/stores` 显式 permitAll，请求头无需携带 `Authorization`。

# 用户端门店

|#|功能|方法|路径|权限|
|---|---|---|---|---|
|1|用户端查询门店列表|GET|`/api/stores`|免登录（`@Anonymous` + 用户端安全链 permitAll）|

<a id="opIdStorePublicList"></a>

## GET 用户端查询门店列表

GET /api/stores

分页查询门店展示信息。筛选：`regionCode` 精确、`keyword` 同时模糊匹配门店名称与地址；排序固定为 `region_code ASC, name ASC, id DESC`（按区再按名，最后按 ID 倒序，稳定分页）。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|regionCode|query|string|否|区域 code 精确匹配（字典 `store_region`）；空白视为不传；传值必须存在于字典，否则 400。校验：`@Size(max = 6)`「所在区域 code 长度不能超过 6」|
|keyword|query|string|否|关键字，同时模糊匹配门店名称与地址；`null` 或纯空白不参与筛选。校验：`@Size(max = 64)`「关键字长度不能超过 64」|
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
      "name": "徐汇店",
      "storeType": 1,
      "storeTypeName": "主力店",
      "regionCode": "310104",
      "regionName": "徐汇区",
      "phone": "021-12345678",
      "businessHours": "周一至周日 09:00-22:00",
      "address": "漕溪北路 88 号",
      "imageUrl": "https://cdn.example.com/store/1.jpg"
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
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：具体校验提示（如「关键字长度不能超过 64」） ｜ 触发条件：查询参数不满足校验注解，抛 `BindException`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`所在区域取值非法` ｜ 触发条件：`regionCode` 不在字典 `store_region` 中（service 校验）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[pageNum]格式非法` ｜ 触发条件：参数类型与声明类型不匹配|None|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|total|integer(int64)|true|none|总记录数|符合条件的总记录数；服务层返回 `null` 时置 0|
|rows|[[StorePublicItemVO](#schemastorepublicitemvo)]|true|none|门店列表|当前页数据；无数据为空数组|
|code|integer|true|none|业务码|固定 200|
|msg|string|true|none|提示信息|固定「查询成功」|

本接口**不返回**：`storeNo`（门店编号）、`createTime` / `updateTime` 等审计字段，以及任何状态字段（门店本身没有状态）。

# 数据模型

<h2 id="tocS_StorePublicItemVO">StorePublicItemVO</h2>

<a id="schemastorepublicitemvo"></a>
<a id="schema_StorePublicItemVO"></a>
<a id="tocSstorepublicitemvo"></a>
<a id="tocsstorepublicitemvo"></a>

```json
{
  "id": "1856739201475235901",
  "name": "徐汇店",
  "storeType": 1,
  "storeTypeName": "主力店",
  "regionCode": "310104",
  "regionName": "徐汇区",
  "phone": "021-12345678",
  "businessHours": "周一至周日 09:00-22:00",
  "address": "漕溪北路 88 号",
  "imageUrl": "https://cdn.example.com/store/1.jpg"
}
```

用户端门店列表项，不含门店编号、审计字段与状态字段。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none|门店 ID|雪花 ID 序列化为字符串|
|name|string|true|none|门店名称|无|
|storeType|integer|true|none|门店类型|1 主力店、2 精品店|
|storeTypeName|string|true|none|门店类型名称|由 `StoreTypeEnum` 翻译；未知码返回空字符串|
|regionCode|string|true|none|区域 code|6 位行政区划代码|
|regionName|string|true|none|区域名称|后端按字典翻译；翻译不到时为空字符串|
|phone|string|true|none|联系电话|无|
|businessHours|string|true|none|营业时间|一段展示文本|
|address|string|true|none|地址|无|
|imageUrl|string|true|none|门店图片|单图 URL，可空 → **空字符串**，不返回 `null`|

#### 枚举值

|属性|值|
|---|---|
|storeType|1 主力店|
|storeType|2 精品店|
