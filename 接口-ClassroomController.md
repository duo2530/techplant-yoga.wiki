---
title: 教室管理 API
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

# 教室管理 API

管理端教室主数据接口：分页列表、新增、改名与物理删除。**没有详情接口**——列表项已包含编辑弹窗回填所需的全部字段。教室归属门店只能在新增时指定，修改接口的请求体里**没有 `storeId` 字段**，从入参层面杜绝「换门店」；删除是物理删除，且带排课引用门禁。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/classroom/controller/ClassroomController.java`

Base URLs:

# Authentication

- HTTP Authentication, scheme: bearer

管理端接口需登录：JWT 认证，请求头 `Authorization: Bearer <token>`；类与方法上均无 `@PreAuthorize`，**没有具体权限串**——源码未体现更细的权限控制。

业务异常统一由 `GlobalExceptionHandler` 处理，**HTTP 状态码恒为 200**，结果看响应体 `code`：400 参数校验/取值非法、401 未登录、404 不存在、409 冲突、500 内部错误。未携带或携带无效 token 时提示 `请求访问：{URI}，认证失败，无法访问系统资源`。

# 教室管理

**模块信息**

| 项 | 值 |
| --- | --- |
| 基础路径 | `/admin/classrooms` |
| 鉴权方式 | 需登录：JWT 认证，请求头 `Authorization: Bearer <token>`；类与方法上均无 `@PreAuthorize`，**没有具体权限串**——源码未体现更细的权限控制 |
| 响应包装类型 | 列表接口 `TableDataInfo`（`total` / `rows` / `code` / `msg`）；其余接口 `AjaxResult`（`code` / `msg`） |
| Swagger 标签 | `管理端-教室管理` |
| 类级注解 | 无 `@Validated`；参数校验靠方法参数上的 `@Valid` |
| 接口数 | 4 |
| 错误响应约定 | 业务异常统一由 `GlobalExceptionHandler` 处理，**HTTP 状态码恒为 200**，结果看响应体 `code`：400 参数校验/取值非法、401 未登录、404 不存在、409 冲突、500 内部错误 |
| 主键序列化 | 实体 `ClassroomDO.id`、`ClassroomListItemVO.storeId` 均为 `Long`；`JacksonConfig` 把 `com.techplant.yoga` 包下对象名为 `id` 或以 `Id` 结尾的长整型字段序列化为**字符串**（`id`、`storeId` 都会是字符串） |
| 关联源码 | `classroom/query/ClassroomQuery.java`、`classroom/dto/ClassroomCreateDTO.java`、`classroom/dto/ClassroomUpdateDTO.java`、`classroom/vo/ClassroomListItemVO.java`、`classroom/service/impl/ClassroomServiceImpl.java` |

**接口总览**

| # | 功能 | 方法 | 路径 | 权限 |
| --- | --- | --- | --- | --- |
| 1 | 查询教室列表 | GET | `/admin/classrooms` | 需登录（无权限串） |
| 2 | 新增教室 | POST | `/admin/classrooms` | 需登录（无权限串） |
| 3 | 修改教室（只改名称） | PUT | `/admin/classrooms/{classroomId}` | 需登录（无权限串） |
| 4 | 删除教室 | DELETE | `/admin/classrooms/{classroomId}` | 需登录（无权限串） |

**跨模块口径**

- 新增时校验门店存在：走 `StoreService.getById`，门店不存在由对方抛 404「门店不存在或已被删除」。
- 列表补齐 `storeName`：走 `StoreService.summaries` 批量取，一次查回避免 N+1；门店已被删除时名称为 `null`。
- 删除门禁统计：走 `ScheduleService.countActiveByClassroomId`，统计口径 `end_time > NOW() AND status IN (1, 2)`。
- 排课模块反向依赖：`ClassroomService.validateExistsAndBelongsToStore`（教室不存在 404、归属不符 409「所选教室不属于该门店」）与 `summaries`（ID、`storeId`、名称）。这些是 Java 服务方法，**不对外暴露 HTTP 接口**。

<a id="opIdlistClassrooms"></a>

## GET 查询教室列表

GET /admin/classrooms

分页查询教室，按 `store_id ASC, name ASC, id DESC` 稳定排序；`storeName` 由 service 调门店模块**批量补齐**（跨模块不读表）。列表项已含编辑回填所需字段，因此本模块**不提供详情接口**。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|storeId|query|integer(int64)| 否 |`@Min(1)`「门店ID必须大于 0」；所属门店 ID 精确匹配，不传表示不限门店（排课表单里是必传条件）。|
|name|query|string| 否 |`@Size(max = 32)`「教室名称长度不能超过 32」；教室名称模糊匹配，`null` 或纯空白不参与筛选。|
|pageNum|query|integer| 否 |`@Min(1)`「页码不能小于 1」；页码从 1 开始，默认 1。|
|pageSize|query|integer| 否 |`@Min(1)`「每页条数不能小于 1」、`@Max(100)`「每页条数不能超过 100」；每页条数默认 10，上限 100。|

> 返回示例

> 200 Response

```json
{
  "total": 1,
  "rows": [
    {
      "id": "1856739201475236001",
      "storeId": "1856739201475235901",
      "storeName": "徐汇店",
      "name": "瑜伽团课大教室",
      "createTime": "2026-10-01 10:00:00",
      "updateTime": "2026-10-02 09:30:00"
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
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功；业务失败时 HTTP 状态码仍为 200，`code` 见本表的错误行|[ClassroomListResult](#schemaclassroomlistresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：具体校验提示（如「每页条数不能超过 100」「门店ID必须大于 0」） ｜ 触发条件：查询参数不满足校验注解|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[pageNum]格式非法` ｜ 触发条件：参数类型与声明类型不匹配（例如 `pageNum=abc`）|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/classrooms，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token|None|

<a id="opIdcreateClassroom"></a>

## POST 新增教室

POST /admin/classrooms

在指定门店下新增教室。门店必须存在（跨模块调 `StoreService` 校验，不读对方表）；同一门店内名称唯一。成功**只返回统一成功响应，不返回新 ID**。请求体 Content-Type：`application/json`。

> Body 请求参数

```json
{
  "storeId": 1856739201475235901,
  "name": "普拉提器械教室"
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object| 是 |教室新增请求体（`ClassroomCreateDTO`，`@RequestBody` + `@Valid`）；缺请求体或 JSON 无法解析 → 400。|
|» storeId|body|integer(int64)| 是 |`@NotNull`「所属门店不能为空」、`@Min(1)`「门店ID必须大于 0」；所属门店 ID，门店不存在 → 404。|
|» name|body|string| 是 |`@NotBlank`「教室名称不能为空」、`@Size(max = 32)`「教室名称长度不能超过 32」；教室名称，同一门店内唯一（查重在 service 内做）。|

`name` 由转换层（`ClassroomConverter.toDO`）trim 后落库；纯空白已被 `@NotBlank` 挡住，不会写入。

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
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|新增成功，不返回新教室 ID（无 `data`）|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`所属门店不能为空` / `门店ID必须大于 0` / `教室名称不能为空` / `教室名称长度不能超过 32` ｜ 触发条件：请求体字段不满足校验注解|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`请求体不能为空或格式非法` ｜ 触发条件：缺请求体或 JSON 无法解析|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`门店不存在或已被删除` ｜ 触发条件：`storeId` 在门店表查不到（由 `StoreService.getById` 抛出）|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`该门店下已存在同名教室` ｜ 触发条件：该门店下已有同名教室（按 `store_id` + `name` 精确匹配）|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：`新增教室失败` ｜ 触发条件：插入影响行数不为 1|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/classrooms，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token|None|

新教室 ID 源码未返回；需要 ID 请按 `store_id ASC, name ASC, id DESC` 查列表或用门店 + 名称定位。

<a id="opIdupdateClassroom"></a>

## PUT 修改教室（只改名称）

PUT /admin/classrooms/{classroomId}

按 ID 修改教室名称。请求体**只有 `name`**：`ClassroomUpdateDTO` 不定义 `storeId`，服务端 UPDATE 也只 set `name` 与审计字段，门店归属不变。改名**不加排课门禁**（已被排课引用时仍允许改名）。成功只返回统一成功响应，不返回最新详情。请求体 Content-Type：`application/json`。

> Body 请求参数

```json
{
  "name": "普拉提小班课"
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|classroomId|path|integer(int64)| 是 |教室 ID。|
|body|body|object| 是 |教室修改请求体（`ClassroomUpdateDTO`，`@RequestBody` + `@Valid`）；缺请求体或 JSON 无法解析 → 400。|
|» name|body|string| 是 |`@NotBlank`「教室名称不能为空」、`@Size(max = 32)`「教室名称长度不能超过 32」；新名称，同门店查重时**排除自身**，服务端会 trim 后再落库。|

请求体里若夹带 `storeId` 等未定义字段，DTO 未声明 → 被忽略，门店不会改变。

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
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|修改成功，不返回最新详情（无 `data`）|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`教室名称不能为空` / `教室名称长度不能超过 32` ｜ 触发条件：请求体不满足校验注解|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[classroomId]格式非法` ｜ 触发条件：`classroomId` 不是整数|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`请求体不能为空或格式非法` ｜ 触发条件：缺请求体或 JSON 无法解析|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`教室不存在或已被删除` ｜ 触发条件：ID 查不到记录|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`该门店下已存在同名教室` ｜ 触发条件：同门店下已有同名教室（排除自身后仍命中）|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/classrooms/{classroomId}，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token|None|

服务端同时写入 `update_by`（当前登录用户）与 `update_time`。

<a id="opIddeleteClassroom"></a>

## DELETE 删除教室

DELETE /admin/classrooms/{classroomId}

按 ID **物理删除**教室（`ClassroomDO` 无 `@TableLogic`，生成 `DELETE FROM t_classroom WHERE id = ?`）。删除前做排课引用门禁：存在「未结束（`end_time > NOW()`）且状态为待上架 1／已上架 2」的排课则拒绝；门禁统计失败 **fail-closed**：不降级放行。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|classroomId|path|integer(int64)| 是 |教室 ID。|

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
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[classroomId]格式非法` ｜ 触发条件：`classroomId` 不是整数|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`教室不存在或已被删除` ｜ 触发条件：ID 查不到记录|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`该教室仍有 N 节未结束的排课，无法删除` ｜ 触发条件：存在 `end_time > NOW()` 且状态为 1／2 的排课；提示里的 N 为实际条数（如「该教室仍有 3 节未结束的排课，无法删除」）|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`引用检查未完成，已拒绝本次删除` ｜ 触发条件：调排课模块统计引用数时抛运行时异常（fail-closed）|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/classrooms/{classroomId}，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token|None|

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

<h2 id="tocS_ClassroomListResult">ClassroomListResult</h2>

<a id="schemaclassroomlistresult"></a>
<a id="schema_ClassroomListResult"></a>
<a id="tocSclassroomlistresult"></a>
<a id="tocsclassroomlistresult"></a>

```json
{
  "total": 1,
  "rows": [
    {
      "id": "1856739201475236001",
      "storeId": "1856739201475235901",
      "storeName": "徐汇店",
      "name": "瑜伽团课大教室",
      "createTime": "2026-10-01 10:00:00",
      "updateTime": "2026-10-02 09:30:00"
    }
  ],
  "code": 200,
  "msg": "查询成功"
}
```

教室分页列表响应包装（`TableDataInfo`）。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|total|integer(int64)|true|none||符合条件的总记录数；服务层返回 `null` 时置 0。|
|rows|[[ClassroomListItem](#schemaclassroomlistitem)]|true|none||当前页数据，按 `store_id ASC, name ASC, id DESC` 排序。|
|code|integer|true|none||固定 200。|
|msg|string|true|none||固定「查询成功」。|

<h2 id="tocS_ClassroomListItem">ClassroomListItem</h2>

<a id="schemaclassroomlistitem"></a>
<a id="schema_ClassroomListItem"></a>
<a id="tocSclassroomlistitem"></a>
<a id="tocsclassroomlistitem"></a>

```json
{
  "id": "1856739201475236001",
  "storeId": "1856739201475235901",
  "storeName": "徐汇店",
  "name": "瑜伽团课大教室",
  "createTime": "2026-10-01 10:00:00",
  "updateTime": "2026-10-02 09:30:00"
}
```

教室列表项，已含编辑回填所需字段。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none||教室 ID（雪花 ID 序列化为字符串）。|
|storeId|string|true|none||所属门店 ID（长整型字段序列化为字符串）。|
|storeName|string|true|none||所属门店名称（跨模块批量补齐）；门店已被删除时该值为 `null`。|
|name|string|true|none||教室名称（同一门店内唯一）。|
|createTime|string|true|none||创建时间，格式 `yyyy-MM-dd HH:mm:ss`。|
|updateTime|string|true|none||更新时间，格式 `yyyy-MM-dd HH:mm:ss`。|
