---
title: 教练管理 API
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

# 教练管理 API

管理端教练主数据接口：分页列表、详情、新增、全量修改、教练等级设置（1 普通／2 金牌）与物理删除（带排课删除门禁）。教练**没有状态字段**，姓名允许重名（服务端不做唯一校验），相册上限 5 张。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/coach/controller/CoachController.java`

Base URLs:

# Authentication

- HTTP Authentication, scheme: bearer

管理端接口需登录：JWT 认证，请求头 `Authorization: Bearer <token>`；类与方法上均无 `@PreAuthorize`，**没有具体权限串**——源码未体现更细的权限控制。

业务异常统一由 `GlobalExceptionHandler` 处理，**HTTP 状态码恒为 200**，结果看响应体 `code`：400 参数校验/取值非法、401 未登录、404 不存在、409 冲突、500 内部错误。未携带或携带无效 token 时提示 `请求访问：{URI}，认证失败，无法访问系统资源`。

# 教练管理

**模块信息**

| 项 | 值 |
| --- | --- |
| 基础路径 | `/admin/coaches` |
| 鉴权方式 | 需登录：JWT 认证，请求头 `Authorization: Bearer <token>`；类与方法上均无 `@PreAuthorize`，**没有具体权限串**——源码未体现更细的权限控制 |
| 响应包装类型 | 列表接口 `TableDataInfo`（`total` / `rows` / `code` / `msg`）；其余接口 `AjaxResult`（`code` / `msg` / 可选 `data`） |
| Swagger 标签 | `管理端-教练管理` |
| 类级注解 | 无 `@Validated`（只有 `@RestController`、`@RequestMapping`、`@RequiredArgsConstructor`）；参数校验靠方法参数上的 `@Valid` |
| 接口数 | 6 |
| 错误响应约定 | 业务异常统一由 `GlobalExceptionHandler` 处理，**HTTP 状态码恒为 200**，结果看响应体 `code`：400 参数校验/取值非法、401 未登录、404 不存在、409 冲突、500 内部错误 |
| 主键序列化 | 实体 `CoachDO.id` 为 `Long`；`JacksonConfig` 把 `com.techplant.yoga` 包下对象的 `id` / `*Id` 长整型字段序列化为**字符串**（雪花 ID 防精度丢失） |
| 关联源码 | `coach/query/CoachQuery.java`、`coach/dto/CoachCreateDTO.java`、`coach/dto/CoachUpdateDTO.java`、`coach/vo/CoachListItemVO.java`、`coach/vo/CoachDetailVO.java`、`coach/service/impl/CoachServiceImpl.java` |

**接口总览**

| # | 功能 | 方法 | 路径 | 权限 |
| --- | --- | --- | --- | --- |
| 1 | 查询教练列表 | GET | `/admin/coaches` | 需登录（无权限串） |
| 2 | 查询教练详情 | GET | `/admin/coaches/{coachId}` | 需登录（无权限串） |
| 3 | 新增教练 | POST | `/admin/coaches` | 需登录（无权限串） |
| 4 | 修改教练 | PUT | `/admin/coaches/{coachId}` | 需登录（无权限串） |
| 5 | 设置教练等级 | PUT | `/admin/coaches/{coachId}/level` | 需登录（无权限串） |
| 6 | 删除教练 | DELETE | `/admin/coaches/{coachId}` | 需登录（无权限串） |

**相关回归测试**

- `ruoyi-yoga/src/test/java/com/techplant/yoga/coach/controller/CoachLevelHttpTest.java`：覆盖等级 1／2 设置与取消、非法等级与非法 ID 返回 400、不存在返回 404、重复设置幂等、审计字段、新增默认普通、资料编辑不覆盖等级、游客／会员 401。
- `ruoyi-yoga/src/test/java/com/techplant/yoga/coach/dao/CoachDaoTest.java`（Testcontainers MySQL）：列表 / 详情 / 物理删除 / 全量更新；含「列表 SQL 只 select 必要列（`intro` 与 `gallery` 不查出）」「删除是真的 DELETE」「更新全量覆盖业务列、`create_by` 不动」三条与本文档口径直接对应的断言。

<a id="opIdlistCoaches"></a>

## GET 查询教练列表

GET /admin/coaches

分页查询教练，固定按 `id DESC` 排序（稳定分页）。列表**只查、只返回必要列**：`intro`（简介）与 `gallery`（相册）两个大字段不在列表出参里。`name` 为模糊匹配，`null` 或纯空白不参与筛选。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|name|query|string| 否 |`@Size(max = 32)`「教练姓名长度不能超过 32」；姓名模糊匹配，`null` 或纯空白不参与筛选。|
|pageNum|query|integer| 否 |`@Min(1)`「页码不能小于 1」；页码从 1 开始，默认 1。|
|pageSize|query|integer| 否 |`@Min(1)`「每页条数不能小于 1」、`@Max(100)`「每页条数不能超过 100」；每页条数默认 10，上限 100。|

> 返回示例

> 200 Response

```json
{
  "total": 1,
  "rows": [
    {
      "id": "1856739201475237001",
      "name": "林教练",
      "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
      "phone": "13800000001",
      "level": 2,
      "createTime": "2026-09-28 10:00:00",
      "updateTime": "2026-11-17 12:30:00"
    }
  ],
  "code": 200,
  "msg": "查询成功"
}
```

### 返回结果

以下为响应体 `code`（HTTP 状态码恒为 200）：

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功；业务失败时 HTTP 状态码仍为 200，`code` 见本表的错误行|[CoachListResult](#schemacoachlistresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：具体校验提示（如「每页条数不能超过 100」「页码不能小于 1」） ｜ 触发条件：查询参数不满足校验注解|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[pageNum]格式非法` ｜ 触发条件：参数类型与声明类型不匹配（例如 `pageNum=abc`）|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/coaches，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token；会员 token 同样被拒|None|

<a id="opIdgetCoachDetail"></a>

## GET 查询教练详情

GET /admin/coaches/{coachId}

按 ID 查询单个教练，返回全部业务字段（含简介与相册）。相册出参是 `List<String>`，空相册返回**空数组**（不是 `null`）。教练被物理删除后即返回 404。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|coachId|path|integer(int64)| 是 |教练 ID。|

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
    "phone": "13800000001",
    "intro": "专注基础体式与体态调整",
    "gallery": [
      "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/0a1b2c3d4e5f6789abcdef0123456789.jpg",
      "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/1a2b3c4d5e6f7890abcdef0123456789.jpg"
    ],
    "level": 2,
    "createTime": "2026-09-28 10:00:00",
    "updateTime": "2026-11-17 12:30:00"
  }
}
```

### 返回结果

以下为响应体 `code`（HTTP 状态码恒为 200）：

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功，`data` 为教练详情|[CoachDetailResult](#schemacoachdetailresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[coachId]格式非法` ｜ 触发条件：`coachId` 不是整数|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`教练不存在或已被删除` ｜ 触发条件：ID 查不到记录（本模块为物理删除，删除后即查不到）|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/coaches/{coachId}，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token|None|

<a id="opIdcreateCoach"></a>

## POST 新增教练

POST /admin/coaches

新增一名教练。服务端固定把等级置为 **1 普通**，等级只能通过「设置教练等级」接口维护；姓名**允许重名**，不做唯一校验。成功**不返回新教练 ID**。请求体 Content-Type：`application/json`。

> Body 请求参数

```json
{
  "name": "林教练",
  "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
  "intro": "专注基础体式与体态调整",
  "phone": "13800000001",
  "gallery": [
    "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/0a1b2c3d4e5f6789abcdef0123456789.jpg"
  ]
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object| 是 |教练新增请求体（`CoachCreateDTO`，`@RequestBody` + `@Valid`）；缺请求体或 JSON 无法解析 → 400。|
|» name|body|string| 是 |`@NotBlank`「教练姓名不能为空」、`@Size(max = 32)`「教练姓名长度不能超过 32」；允许重名；首尾空格由转换层去除。|
|» avatarUrl|body|string| 否 |`@Size(max = 255)`「教练头像URL长度不能超过 255」；头像 URL（一般先用图片上传接口拿到地址）。|
|» intro|body|string| 否 |`@Size(max = 512)`「教练简介长度不能超过 512」；教练简介。|
|» phone|body|string| 否 |`@Size(max = 32)`「教练联系电话长度不能超过 32」；联系电话（管理端专用）。|
|» gallery|body|array\<string\>| 否 |元素个数由 service 校验：**超过 5 张 → 409**「相册最多 5 张」；无 `@Size` 注解。相册图片 URL 数组；元素两端空格去掉、空串丢弃；去完为空则存 `NULL`。|

请求体里若夹带 `level`、`id` 等未定义字段，DTO 未声明 → 被忽略（不参与新增）。

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功"
}
```

### 返回结果

以下为响应体 `code`（HTTP 状态码恒为 200）：

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|新增成功，不返回新教练 ID（无 `data`）|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`教练姓名不能为空` / `教练姓名长度不能超过 32` / `教练头像URL长度不能超过 255` / `教练简介长度不能超过 512` / `教练联系电话长度不能超过 32` ｜ 触发条件：请求体字段不满足校验注解|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`请求体不能为空或格式非法` ｜ 触发条件：缺请求体或 JSON 无法解析|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`相册最多 5 张` ｜ 触发条件：`gallery` 元素超过 5 个（service 校验，先于写库）|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：`新增教练失败` ｜ 触发条件：插入影响行数不为 1 或未拿到 ID|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/coaches，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token|None|

新教练 ID 源码未返回（`create` 返回 `success()`，不带头部 `Location` 或响应体 ID）；需要拿 ID 请按 `id DESC` 查列表首条或从数据库取。

<a id="opIdupdateCoach"></a>

## PUT 修改教练

PUT /admin/coaches/{coachId}

按 ID 全量编辑教练资料，成功返回最新详情。**这是全量覆盖：请求体里没传的业务字段会被写成 `null`**（`CoachConverter.applyUpdate` 逐字段覆盖，不是局部更新）。等级**不在**请求体里，改资料不会影响等级（请求体夹带 `level` 会被忽略）。修改**不做排课引用检查**：已被排课引用时仍允许改资料。请求体 Content-Type：`application/json`。

> Body 请求参数

```json
{
  "name": "林教练",
  "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
  "intro": "更新后的简介",
  "phone": "13800000001",
  "gallery": []
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|coachId|path|integer(int64)| 是 |教练 ID。|
|body|body|object| 是 |教练修改请求体（`CoachUpdateDTO`，`@RequestBody` + `@Valid`，字段与新增一致）；缺请求体或 JSON 无法解析 → 400。|
|» name|body|string| 是 |`@NotBlank`「教练姓名不能为空」、`@Size(max = 32)`「教练姓名长度不能超过 32」；不传 → 校验失败（400）。|
|» avatarUrl|body|string| 否 |`@Size(max = 255)`「教练头像URL长度不能超过 255」；不传 → 置 `null`。|
|» intro|body|string| 否 |`@Size(max = 512)`「教练简介长度不能超过 512」；不传 → 置 `null`。|
|» phone|body|string| 否 |`@Size(max = 32)`「教练联系电话长度不能超过 32」；不传 → 置 `null`。|
|» gallery|body|array\<string\>| 否 |元素个数由 service 校验：**超过 5 张 → 409**「相册最多 5 张」；不传或传 `[]` → 存 `NULL`（出参即空数组）。|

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
    "phone": "13800000001",
    "intro": "更新后的简介",
    "gallery": [],
    "level": 2,
    "createTime": "2026-09-28 10:00:00",
    "updateTime": "2026-11-17 12:35:00"
  }
}
```

### 返回结果

以下为响应体 `code`（HTTP 状态码恒为 200）：

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|修改成功，`data` 为修改后的最新详情|[CoachDetailResult](#schemacoachdetailresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`教练姓名不能为空` 等校验提示 ｜ 触发条件：请求体不满足校验注解（`name` 是必填项）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[coachId]格式非法` ｜ 触发条件：`coachId` 不是整数|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`请求体不能为空或格式非法` ｜ 触发条件：缺请求体或 JSON 无法解析|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`教练不存在或已被删除` ｜ 触发条件：修改前查不到记录（含并发删除后回查不到）|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`相册最多 5 张` ｜ 触发条件：`gallery` 元素超过 5 个|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/coaches/{coachId}，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token|None|

服务端会额外写入 `update_by`（当前登录用户）与 `update_time`。

<a id="opIdupdateCoachLevel"></a>

## PUT 设置教练等级

PUT /admin/coaches/{coachId}/level

单独维护教练等级：1 普通、2 金牌。**等级不走资料编辑接口**，新增时也固定为普通，只有本接口能改。同一等级重复设置幂等成功。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|coachId|path|integer(int64)| 是 |教练 ID。|
|level|query|integer| 是 |`@RequestParam("level")`，默认 `required=true`；**无 Bean Validation 注解**，取值由 service 校验必须为 1 或 2。目标等级：1 普通、2 金牌。|

请求示例：

```
PUT /admin/coaches/1856739201475237001/level?level=2
```

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功"
}
```

### 返回结果

以下为响应体 `code`（HTTP 状态码恒为 200）：

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|设置成功，不返回业务数据（无 `data`）|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[level]不能为空` ｜ 触发条件：未传 `level` 查询参数|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[level]格式非法` ｜ 触发条件：`level` 不是整数（如 `abc`、`2.5`）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`教练等级取值为 1 或 2` ｜ 触发条件：`level` 传 1／2 以外的值（如 0、3）；service 先校验等级再查教练|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[coachId]格式非法` ｜ 触发条件：`coachId` 不是整数|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`教练不存在或已被删除` ｜ 触发条件：教练不存在，或并发删除导致更新 0 行（按不存在处理）|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/coaches/{coachId}/level，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token|None|

<a id="opIddeleteCoach"></a>

## DELETE 删除教练

DELETE /admin/coaches/{coachId}

按 ID **物理删除**教练（`t_coach` 没有 `deleted` 字段、没有 `@TableLogic`）。删除前做排课引用门禁：存在「未结束（`end_time > NOW()`）且状态为待上架 1／已上架 2」的排课时拒绝删除。门禁统计失败时 **fail-closed**：不降级放行，直接拒绝本次删除。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|coachId|path|integer(int64)| 是 |教练 ID。|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功"
}
```

### 返回结果

以下为响应体 `code`（HTTP 状态码恒为 200）：

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|删除成功，不返回业务数据（无 `data`）|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[coachId]格式非法` ｜ 触发条件：`coachId` 不是整数|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`教练不存在或已被删除` ｜ 触发条件：ID 查不到记录|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`该教练仍有 N 节未结束的排课，无法删除` ｜ 触发条件：存在 `end_time > NOW()` 且状态为 1／2 的排课；提示里的 N 为实际条数（如「该教练仍有 3 节未结束的排课，无法删除」）|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`引用检查未完成，已拒绝本次删除` ｜ 触发条件：调排课模块统计引用数时抛异常（fail-closed）|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/coaches/{coachId}，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token|None|

# 数据模型

<h2 id="tocS_AjaxResult">AjaxResult</h2>

<a id="schemaajaxresult"></a>
<a id="schema_AjaxResult"></a>
<a id="tocSajaxresult"></a>
<a id="tocsajaxresult"></a>

```json
{
  "code": 200,
  "msg": "操作成功"
}
```

统一成功响应（无业务数据）。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||业务码，成功固定 200。|
|msg|string|true|none||提示信息，成功为「操作成功」。|

<h2 id="tocS_CoachListResult">CoachListResult</h2>

<a id="schemacoachlistresult"></a>
<a id="schema_CoachListResult"></a>
<a id="tocScoachlistresult"></a>
<a id="tocscoachlistresult"></a>

```json
{
  "total": 1,
  "rows": [
    {
      "id": "1856739201475237001",
      "name": "林教练",
      "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
      "phone": "13800000001",
      "level": 2,
      "createTime": "2026-09-28 10:00:00",
      "updateTime": "2026-11-17 12:30:00"
    }
  ],
  "code": 200,
  "msg": "查询成功"
}
```

教练分页列表响应包装（`TableDataInfo`）。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|total|integer(int64)|true|none||符合条件的总记录数；服务层返回 `null` 时置 0。|
|rows|[[CoachListItem](#schemacoachlistitem)]|true|none||当前页数据，按 `id DESC` 排序。|
|code|integer|true|none||固定 200。|
|msg|string|true|none||固定「查询成功」。|

<h2 id="tocS_CoachListItem">CoachListItem</h2>

<a id="schemacoachlistitem"></a>
<a id="schema_CoachListItem"></a>
<a id="tocScoachlistitem"></a>
<a id="tocscoachlistitem"></a>

```json
{
  "id": "1856739201475237001",
  "name": "林教练",
  "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
  "phone": "13800000001",
  "level": 2,
  "createTime": "2026-09-28 10:00:00",
  "updateTime": "2026-11-17 12:30:00"
}
```

教练列表项，只含列表必要列。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none||教练 ID（雪花 ID 序列化为字符串）。|
|name|string|true|none||姓名；允许重名。|
|avatarUrl|string|true|none||头像 URL；可为 `null`。|
|phone|string|true|none||联系电话（管理端专用）；可为 `null`。|
|level|integer|true|none||教练等级：1 普通、2 金牌。|
|createTime|string|true|none||创建时间，格式 `yyyy-MM-dd HH:mm:ss`。|
|updateTime|string|true|none||更新时间，格式 `yyyy-MM-dd HH:mm:ss`。|

<h2 id="tocS_CoachDetailResult">CoachDetailResult</h2>

<a id="schemacoachdetailresult"></a>
<a id="schema_CoachDetailResult"></a>
<a id="tocScoachdetailresult"></a>
<a id="tocscoachdetailresult"></a>

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475237001",
    "name": "林教练",
    "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
    "phone": "13800000001",
    "intro": "专注基础体式与体态调整",
    "gallery": [],
    "level": 2,
    "createTime": "2026-09-28 10:00:00",
    "updateTime": "2026-11-17 12:30:00"
  }
}
```

教练详情响应（`AjaxResult` 包一层 `data`）。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||固定 200。|
|msg|string|true|none||固定「操作成功」。|
|data|[CoachDetail](#schemacoachdetail)|true|none||教练详情。|

<h2 id="tocS_CoachDetail">CoachDetail</h2>

<a id="schemacoachdetail"></a>
<a id="schema_CoachDetail"></a>
<a id="tocScoachdetail"></a>
<a id="tocscoachdetail"></a>

```json
{
  "id": "1856739201475237001",
  "name": "林教练",
  "avatarUrl": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.jpg",
  "phone": "13800000001",
  "intro": "专注基础体式与体态调整",
  "gallery": [
    "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/0a1b2c3d4e5f6789abcdef0123456789.jpg"
  ],
  "level": 2,
  "createTime": "2026-09-28 10:00:00",
  "updateTime": "2026-11-17 12:30:00"
}
```

教练详情数据。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none||教练 ID（雪花 ID 序列化为字符串）。|
|name|string|true|none||姓名。|
|avatarUrl|string|true|none||头像 URL；可为 `null`。|
|phone|string|true|none||联系电话（管理端专用）；可为 `null`。|
|intro|string|true|none||简介；可为 `null`。|
|gallery|array\<string\>|true|none||相册图片 URL 列表，按保存顺序返回；空相册为 `[]`，不返回 `null`。|
|level|integer|true|none||教练等级：1 普通、2 金牌。|
|createTime|string|true|none||创建时间，格式 `yyyy-MM-dd HH:mm:ss`。|
|updateTime|string|true|none||更新时间，格式 `yyyy-MM-dd HH:mm:ss`。|
