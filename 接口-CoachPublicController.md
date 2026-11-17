---
title: 用户端教练 API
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

# 用户端教练 API

用户端（小程序）教练公开只读接口：首页金牌教练卡片列表与教练公开详情（资料 + 相册）。免登录，只返回公开字段，**不返回联系电话、等级与审计时间**。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/coach/controller/CoachPublicController.java`

Base URLs:

# Authentication

- HTTP Authentication, scheme: bearer

本组接口**免登录**：类上标注 `@Anonymous`；用户端安全过滤链（`MemberSecurityConfig`，匹配 `/api/**`）对 `GET /api/coaches/featured` 与 `GET /api/coaches/*` 显式 `permitAll`。请求无需携带 `Authorization`。

# 用户端教练

**模块信息**

| 项 | 值 |
| --- | --- |
| 基础路径 | `/api/coaches` |
| 鉴权方式 | **免登录**：类上标注 `@Anonymous`；用户端安全过滤链（`MemberSecurityConfig`，匹配 `/api/**`）对 `GET /api/coaches/featured` 与 `GET /api/coaches/*` 显式 `permitAll` |
| 响应包装类型 | `AjaxResult`（`code` / `msg` / `data`） |
| Swagger 标签 | `用户端-教练` |
| 类级注解 | `@Anonymous`、`@RestController`、`@RequestMapping`、`@RequiredArgsConstructor`；无 `@Validated`，也没有任何参数校验注解（本 controller 只有路径变量） |
| 接口数 | 2 |
| 错误响应约定 | 业务异常统一由 `GlobalExceptionHandler` 处理，**HTTP 状态码恒为 200**，结果看响应体 `code`：400 参数格式非法、404 不存在、500 内部错误；本组接口免登录，正常不会出现 401 |
| 主键序列化 | `CoachFeaturedVO` / `CoachPublicDetailVO` 的 `id` 为 `Long`，`JacksonConfig` 将其序列化为**字符串** |
| 关联源码 | `coach/vo/CoachFeaturedVO.java`、`coach/vo/CoachPublicDetailVO.java`、`coach/service/impl/CoachServiceImpl.java`、`coach/dao/CoachDaoImpl.java` |

**接口总览**

| # | 功能 | 方法 | 路径 | 权限 |
| --- | --- | --- | --- | --- |
| 1 | 查询全部金牌教练 | GET | `/api/coaches/featured` | 免登录（`@Anonymous` + 用户端安全链 permitAll） |
| 2 | 查询教练公开详情 | GET | `/api/coaches/{coachId}` | 免登录（`@Anonymous` + 用户端安全链 permitAll） |

**相关回归测试**

- `ruoyi-yoga/src/test/java/com/techplant/yoga/coach/controller/CoachPublicControllerHttpTest.java`：覆盖 101 位金牌全量返回不截断、普通教练排除、`id DESC` 稳定排序、ID 为字符串、相册原顺序、空相册为空数组、删除后 404、非法 ID 400，以及公开字段边界（不返回 `phone` / `level` / 审计时间）。

<a id="opIdlistFeaturedCoaches"></a>

## GET 查询全部金牌教练

GET /api/coaches/featured

返回**全部**金牌教练（`level = 2`）的首页卡片，按 `id DESC` 排序。**不分页、不按 100 条上限截断**；没有金牌教练时返回空数组（不返回模拟数据）。普通教练不出现。本接口无请求参数，也无需 `Authorization` 请求头。

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": [
    {
      "id": "1856739201475237002",
      "name": "金牌教练甲",
      "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
      "intro": "专注基础体式与体态调整"
    },
    {
      "id": "1856739201475237001",
      "name": "金牌教练乙",
      "avatarUrl": null,
      "intro": null
    }
  ]
}
```

### 返回结果

以下为响应体 `code`（HTTP 状态码恒为 200）：

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功；无金牌教练时 `data` 为 `[]`|[CoachFeaturedResult](#schemacoachfeaturedresult)|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：异常消息原文 ｜ 触发条件：数据库异常等未知运行时异常，由 `GlobalExceptionHandler` 兜底；固定文案源码未体现|None|

本接口**不返回**：`phone`（联系电话）、`level`（等级）、`gallery`（相册）、`createTime` / `updateTime` 等审计字段。

本接口无参数校验分支，因此不产生 400；也不需要登录态。

<a id="opIdgetPublicCoachDetail"></a>

## GET 查询教练公开详情

GET /api/coaches/{coachId}

按 ID 查询教练公开资料与相册。**不要求教练仍为金牌教练**（普通教练同样可查）；相册按保存顺序返回，空相册为空数组。教练被物理删除后即返回 404。请求无需 `Authorization` 请求头。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|coachId|path|integer(int64)| 是 |教练 ID。|

请求示例：

```
GET /api/coaches/1856739201475237001
```

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475237001",
    "name": "林教练",
    "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
    "intro": "专注基础体式与体态调整",
    "gallery": [
      "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/album-3.jpg",
      "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/album-1.jpg"
    ]
  }
}
```

### 返回结果

以下为响应体 `code`（HTTP 状态码恒为 200）：

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功，`data` 为教练公开资料|[CoachPublicDetailResult](#schemacoachpublicdetailresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[coachId]格式非法` ｜ 触发条件：`coachId` 不是整数（如 `/api/coaches/abc`）|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`教练不存在或已被删除` ｜ 触发条件：ID 查不到记录（含已物理删除的教练）|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：异常消息原文 ｜ 触发条件：未知运行时异常兜底；固定文案源码未体现|None|

本接口**不返回**：`phone`、`level`、`createTime` / `updateTime`。

# 数据模型

<h2 id="tocS_CoachFeaturedResult">CoachFeaturedResult</h2>

<a id="schemacoachfeaturedresult"></a>
<a id="schema_CoachFeaturedResult"></a>
<a id="tocScoachfeaturedresult"></a>
<a id="tocscoachfeaturedresult"></a>

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": [
    {
      "id": "1856739201475237002",
      "name": "金牌教练甲",
      "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
      "intro": "专注基础体式与体态调整"
    }
  ]
}
```

金牌教练卡片列表响应。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||固定 200。|
|msg|string|true|none||固定「操作成功」。|
|data|[[CoachFeatured](#schemacoachfeatured)]|true|none||全部金牌教练卡片；没有金牌教练时为 `[]`。|

<h2 id="tocS_CoachFeatured">CoachFeatured</h2>

<a id="schemacoachfeatured"></a>
<a id="schema_CoachFeatured"></a>
<a id="tocScoachfeatured"></a>
<a id="tocscoachfeatured"></a>

```json
{
  "id": "1856739201475237002",
  "name": "金牌教练甲",
  "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
  "intro": "专注基础体式与体态调整"
}
```

首页金牌教练卡片。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none||教练 ID（雪花 ID 序列化为字符串）。|
|name|string|true|none||姓名。|
|avatarUrl|string|true|none||头像 URL；可为 `null`。|
|intro|string|true|none||简介；可为 `null`。|

<h2 id="tocS_CoachPublicDetailResult">CoachPublicDetailResult</h2>

<a id="schemacoachpublicdetailresult"></a>
<a id="schema_CoachPublicDetailResult"></a>
<a id="tocScoachpublicdetailresult"></a>
<a id="tocscoachpublicdetailresult"></a>

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475237001",
    "name": "林教练",
    "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
    "intro": "专注基础体式与体态调整",
    "gallery": [
      "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/album-3.jpg"
    ]
  }
}
```

教练公开详情响应。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||固定 200。|
|msg|string|true|none||固定「操作成功」。|
|data|[CoachPublicDetail](#schemacoachpublicdetail)|true|none||教练公开资料。|

<h2 id="tocS_CoachPublicDetail">CoachPublicDetail</h2>

<a id="schemacoachpublicdetail"></a>
<a id="schema_CoachPublicDetail"></a>
<a id="tocScoachpublicdetail"></a>
<a id="tocscoachpublicdetail"></a>

```json
{
  "id": "1856739201475237001",
  "name": "林教练",
  "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
  "intro": "专注基础体式与体态调整",
  "gallery": [
    "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/album-3.jpg",
    "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/album-1.jpg"
  ]
}
```

教练公开资料与相册。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none||教练 ID（雪花 ID 序列化为字符串）。|
|name|string|true|none||姓名。|
|avatarUrl|string|true|none||头像 URL；可为 `null`。|
|intro|string|true|none||简介；可为 `null`。|
|gallery|array\<string\>|true|none||相册图片 URL 列表，**按保存顺序**返回（后台保存时什么顺序就返回什么顺序）；空相册为 `[]`，不返回 `null`。|
