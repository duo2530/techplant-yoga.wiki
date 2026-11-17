---
title: 管理端会员管理 API · MemberController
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

# 管理端会员管理 API · MemberController

管理端（后台）会员档案接口：分页查询、查看详情、新增建档、修改性别与等级、删除会员，共 5 个接口。本类只维护会员身份档案，不签发登录凭证；账号登录与令牌由 `AuthController`／`MemberTokenService` 负责。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/member/controller/MemberController.java`

Base URLs:

- 基础路径：`/admin/members`
- Swagger 标签：`管理端-会员管理`
- 接口数：5
- 鉴权方式：需管理端登录。本类不匹配用户端 `/api/**` 安全链，由框架安全链 `anyRequest().authenticated()` 拦截；源码中本类与方法上均无 `@PreAuthorize`，**具体权限串源码未体现**
- 响应包装类型：列表为 `TableDataInfo`（`total` / `rows` / `code` / `msg`）；其余为 `AjaxResult`（`code` / `msg` / `data`）
- HTTP 状态码：恒为 200，业务结果放在响应体 `code`（由 `GlobalExceptionHandler` 统一装配）
- ID 序列化：业务对象中字段名为 `id`、或以 `Id` 结尾的 64 位整数由 `JacksonConfig` 序列化为字符串，因此 `id` 在 JSON 中是字符串
- 登录态失效：管理端未登录或 token 无效时由框架认证入口返回业务码 401

**接口总览**

| # | 功能 | 方法 | 路径 | 权限 |
|---:|---|---|---|---|
| 1 | 查询会员列表 | GET | `/admin/members` | 需登录（无权限串） |
| 2 | 查询会员详情 | GET | `/admin/members/{memberId}` | 需登录（无权限串） |
| 3 | 新增会员 | POST | `/admin/members` | 需登录（无权限串） |
| 4 | 修改会员 | PUT | `/admin/members/{memberId}` | 需登录（无权限串） |
| 5 | 删除会员 | DELETE | `/admin/members/{memberId}` | 需登录（无权限串） |

# Authentication

- HTTP Authentication, scheme: bearer

管理端接口（`/admin/**`）由框架安全链 `anyRequest().authenticated()` 只要求登录，请求头携带 `Authorization: Bearer <token>`（`token.header` 配置）。本模块所有 controller 均无 `@PreAuthorize`，权限串源码未体现；未登录或 token 无效时由框架认证入口返回业务码 401，HTTP 状态码仍为 200。

# 管理端会员管理

5 个接口共用基础路径 `/admin/members`，全部要求管理端登录。新增与修改的请求体为 `application/json`，其余接口无请求体。

<a id="opIdlistMembers"></a>

## GET 查询会员列表

GET /admin/members

分页查询会员，结果按会员 ID 降序（新建会员在最前）。筛选条件：手机号后 4 位精确、显示名模糊、会员等级精确。`pageNum` 与 `pageSize` 必填，每页上限 100。字符串参数会先 trim，空串视为未提交筛选。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|phone_last4|query|string|否|手机号后 4 位，精确匹配；驼峰参数名 `phoneLast4` 同样可用。约束：`@Pattern("^\\d{4}$")`（手机号后4位必须是 4 位数字）|
|name|query|string|否|会员显示名，模糊匹配。约束：`@Size(max = 64)`（会员显示名长度不能超过 64）|
|level|query|integer|否|会员等级，精确匹配；取值见字典 `member_level`。无校验注解；字典中不存在的等级码由服务层返回 400「会员等级取值非法」|
|pageNum|query|integer|是|页码，从 1 开始。约束：`@NotNull`（页码不能为空）、`@Min(1)`（页码不能小于 1）|
|pageSize|query|integer|是|每页条数，上限 100。约束：`@NotNull`（每页条数不能为空）、`@Min(1)`（每页条数不能小于 1）、`@Max(100)`（每页条数不能超过 100）|
|Authorization|header|string|是|管理端登录令牌，`Bearer <token>`；未登录或 token 无效返回业务码 401。|

> 返回示例

> 200 Response

```json
{
  "total": 1,
  "rows": [
    {
      "id": "1856739201475235901",
      "phone": "13800138000",
      "name": "忻会员8000",
      "gender": 0,
      "genderText": "未知",
      "level": 0,
      "levelText": "V0 普通会员",
      "registered": false,
      "createTime": "2026-10-03 10:00:00",
      "updateTime": "2026-10-03 10:00:00"
    }
  ],
  "code": 200,
  "msg": "查询成功"
}
```

`levelText` 示例值取自字典 `member_level` 的配置，实际文案以字典为准。

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功；`rows` 元素为 [MemberListItemVO](#schemamemberlistitemvo)。|[TableDataInfo](#schematabledatainfo)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：页码不能为空／每页条数不能为空 ｜ 触发条件：缺少 `pageNum` 或 `pageSize`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：页码不能小于 1／每页条数不能小于 1／每页条数不能超过 100 ｜ 触发条件：分页参数越界|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：手机号后4位必须是 4 位数字 ｜ 触发条件：`phone_last4` 不是 4 位数字|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：会员显示名长度不能超过 64 ｜ 触发条件：`name` 超长|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：参数[pageNum]格式非法 ｜ 触发条件：查询参数类型转换失败（字段名随实际参数变化）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：会员等级取值非法 ｜ 触发条件：`level` 不在字典 `member_level` 中|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示语：请求访问：{请求 URI}，认证失败，无法访问系统资源（框架认证入口文案） ｜ 触发条件：管理端未登录或 token 无效|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示语：会员等级字典未配置，无法保存会员等级 ｜ 触发条件：传了 `level` 筛选但字典 `member_level` 为空|None|

<a id="opIdgetMemberDetail"></a>

## GET 查询会员详情

GET /admin/members/{memberId}

按会员 ID 查询详情。会员不存在（含已物理删除）返回业务码 404。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|memberId|path|integer|是|会员 ID。无校验注解；类型转换失败返回 400「参数[memberId]格式非法」|
|Authorization|header|string|是|管理端登录令牌，`Bearer <token>`；未登录或 token 无效返回业务码 401。|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "id": "1856739201475235901",
    "phone": "13800138000",
    "name": "忻会员8000",
    "gender": 1,
    "genderText": "男",
    "level": 0,
    "levelText": "V0 普通会员",
    "registered": false,
    "createTime": "2026-10-03 10:00:00",
    "updateTime": "2026-10-03 10:00:00"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功；`data` 为 [MemberDetailVO](#schemamemberdetailvo)，字段与列表项一致。|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：参数[memberId]格式非法 ｜ 触发条件：`memberId` 不是合法整数|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示语：请求访问：{请求 URI}，认证失败，无法访问系统资源（框架认证入口文案） ｜ 触发条件：管理端未登录或 token 无效|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示语：会员不存在或已被删除 ｜ 触发条件：会员 ID 无对应行|None|

<a id="opIdcreateMember"></a>

## POST 新增会员

POST /admin/members

只建立会员档案，不创建登录账号：请求体不含密码、微信标识等登录凭证，也不含显示名。手机号唯一；显示名与手机号后四位由服务端生成（显示名规则为「忻会员 ＋ 手机号后 4 位」）。会员等级缺省取 0，性别缺省取 0（未知）。成功不返回新会员 ID。

> Body 请求参数

```json
{
  "phone": "13800138000",
  "gender": 0,
  "level": 0
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|MemberCreateDTO|是|新增会员请求体，字段见下。|
|» phone|body|string|是|手机号。约束：`@NotBlank`（手机号不能为空）、`@Size(max = 32)`（手机号长度不能超过 32）、`@Pattern("^1[3-9]\\d{9}$")`（手机号格式不正确）|
|» gender|body|integer|否|性别：0 未知／1 男／2 女；缺省为 0。约束：`@Min(0)`、`@Max(2)`（取值来自 `MemberGenderEnum.MIN_CODE`／`MAX_CODE`），提示「性别取值为 0~2」|
|» level|body|integer|否|会员等级，取值见字典 `member_level`；缺省为 0。无校验注解；字典中不存在的等级码由服务层返回 400「会员等级取值非法」|
|Authorization|header|string|是|管理端登录令牌，`Bearer <token>`；未登录或 token 无效返回业务码 401。|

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
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|新增成功。响应体不含 `data`（不返回新 ID）。|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：手机号不能为空／手机号格式不正确／性别取值为 0~2 ｜ 触发条件：请求体字段未通过 `@Valid` 校验|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：请求体不能为空或格式非法 ｜ 触发条件：请求体缺失或 JSON 解析失败|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：会员等级取值非法 ｜ 触发条件：`level` 不在字典 `member_level` 中|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示语：请求访问：{请求 URI}，认证失败，无法访问系统资源（框架认证入口文案） ｜ 触发条件：管理端未登录或 token 无效|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示语：该手机号已建立会员档案 ｜ 触发条件：手机号已建档，或并发下唯一键 `uk_member_phone` 冲突|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示语：新增会员失败 ｜ 触发条件：新增影响行数不为 1|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示语：会员等级字典未配置，无法保存会员等级 ｜ 触发条件：字典 `member_level` 为空|None|

<a id="opIdupdateMember"></a>

## PUT 修改会员

PUT /admin/members/{memberId}

只维护性别与会员等级两个字段；省略某字段表示保留原值，显式提交 `null` 视为参数非法（400）。请求体中携带 `phone`、`name`、`registered` 等本模型外字段时由 JSON 反序列化直接忽略。成功返回更新后的会员详情；两个字段都省略时不改库、直接返回当前详情。

> Body 请求参数

```json
{
  "gender": 2,
  "level": 0
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|memberId|path|integer|是|会员 ID。无校验注解；类型转换失败返回 400「参数[memberId]格式非法」|
|body|body|MemberUpdateDTO|是|修改会员请求体，只维护性别与等级。|
|» gender|body|integer|否|性别：0 未知／1 男／2 女；省略保留原值。无校验注解；服务层校验 0~2（提示「性别取值为 0~2」），显式 `null` 返回 400「性别不能为 null，若要保留原值请省略该字段」|
|» level|body|integer|否|会员等级；省略保留原值。无校验注解；服务层按字典 `member_level` 校验，显式 `null` 返回 400「会员等级不能为 null，若要保留原值请省略该字段」|
|Authorization|header|string|是|管理端登录令牌，`Bearer <token>`；未登录或 token 无效返回业务码 401。|

`level` 的接口说明标注「本期仅支持 0（V0 普通会员）」，服务层实际按字典 `member_level` 校验，字典内的其他等级码同样可保存。

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475235901",
    "phone": "13800138000",
    "name": "忻会员8000",
    "gender": 2,
    "genderText": "女",
    "level": 0,
    "levelText": "V0 普通会员",
    "registered": false,
    "createTime": "2026-10-03 10:00:00",
    "updateTime": "2026-11-17 12:00:00"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|修改成功；`data` 为 [MemberDetailVO](#schemamemberdetailvo)，字段与列表项一致。|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：参数[memberId]格式非法 ｜ 触发条件：`memberId` 不是合法整数|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：请求体不能为空或格式非法 ｜ 触发条件：请求体缺失或 JSON 解析失败|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：性别不能为 null，若要保留原值请省略该字段 ｜ 触发条件：请求体显式提交 `"gender": null`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：会员等级不能为 null，若要保留原值请省略该字段 ｜ 触发条件：请求体显式提交 `"level": null`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：性别取值为 0~2 ｜ 触发条件：`gender` 不在 0~2|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：会员等级取值非法 ｜ 触发条件：`level` 不在字典 `member_level` 中|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示语：请求访问：{请求 URI}，认证失败，无法访问系统资源（框架认证入口文案） ｜ 触发条件：管理端未登录或 token 无效|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示语：会员不存在或已被删除 ｜ 触发条件：会员 ID 无对应行，或并发下已被删除|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示语：会员等级字典未配置，无法保存会员等级 ｜ 触发条件：提交了 `level` 且字典 `member_level` 为空|None|

<a id="opIddeleteMember"></a>

## DELETE 删除会员

DELETE /admin/members/{memberId}

物理删除会员行（`t_member` 无逻辑删除标记），登录凭证随行删除。该会员已签发的 token 在下一次请求时因会员不存在或未注册被判为未登录并清理，因此既有登录态实际失效。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|memberId|path|integer|是|会员 ID。无校验注解；类型转换失败返回 400「参数[memberId]格式非法」|
|Authorization|header|string|是|管理端登录令牌，`Bearer <token>`；未登录或 token 无效返回业务码 401。|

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
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|删除成功。响应体不含 `data`。|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：参数[memberId]格式非法 ｜ 触发条件：`memberId` 不是合法整数|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示语：请求访问：{请求 URI}，认证失败，无法访问系统资源（框架认证入口文案） ｜ 触发条件：管理端未登录或 token 无效|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示语：会员不存在或已被删除 ｜ 触发条件：会员 ID 无对应行，或并发下已被其他请求删除（影响行数为 0）|None|

# 数据模型

<h2 id="tocS_TableDataInfo">TableDataInfo</h2>

<a id="schematabledatainfo"></a>
<a id="schema_TableDataInfo"></a>
<a id="tocStabledatainfo"></a>
<a id="tocstabledatainfo"></a>

```json
{
  "total": 1,
  "rows": [],
  "code": 200,
  "msg": "查询成功"
}

```

分页响应包装：`total` 与 `rows` 承载分页数据，`code` 与 `msg` 承载业务结果。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|total|integer|true|none|总记录数|符合条件的总记录数，保持数字类型（不受 ID 字符串化影响）。|
|rows|[[MemberListItemVO](#schemamemberlistitemvo)]|true|none|当前页数据|当前页数据，元素为 [MemberListItemVO](#schemamemberlistitemvo)。|
|code|integer|true|none|业务码|成功为 200。|
|msg|string|true|none|提示语|固定「查询成功」。|

<h2 id="tocS_AjaxResult">AjaxResult</h2>

<a id="schemaajaxresult"></a>
<a id="schema_AjaxResult"></a>
<a id="tocSajaxresult"></a>
<a id="tocsajaxresult"></a>

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {}
}

```

通用响应包装：`code` 为业务码，`msg` 为提示语，`data` 仅在接口有返回数据时出现。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none|业务码|成功为 200，业务失败见各接口返回结果表的错误行。|
|msg|string|true|none|提示语|服务端返回的中文提示。|
|data|object|false|none|返回数据|有返回数据时才出现；为 null 时该键不出现。|

<h2 id="tocS_MemberListItemVO">MemberListItemVO</h2>

<a id="schemamemberlistitemvo"></a>
<a id="schema_MemberListItemVO"></a>
<a id="tocSmemberlistitemvo"></a>
<a id="tocsmemberlistitemvo"></a>

```json
{
  "id": "1856739201475235901",
  "phone": "13800138000",
  "name": "忻会员8000",
  "gender": 0,
  "genderText": "未知",
  "level": 0,
  "levelText": "V0 普通会员",
  "registered": false,
  "createTime": "2026-10-03 10:00:00",
  "updateTime": "2026-10-03 10:00:00"
}

```

会员列表项：性别与等级「码与名成对返回」，`registered` 只表示是否已注册，不回显密码哈希。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none|会员 ID|雪花 ID，序列化为字符串。|
|phone|string|true|none|手机号|手机号。|
|name|string|true|none|会员显示名|系统生成，允许重复；空值兜底为空字符串。|
|gender|integer|true|none|性别|0 未知／1 男／2 女。|
|genderText|string|false|none|性别名称|由 `MemberGenderEnum` 翻译；非法码或空为 `null`。|
|level|integer|true|none|会员等级码|取值见字典 `member_level`。|
|levelText|string|false|none|等级名称|按字典 `member_level` 翻译，字典取不到时为 `null`。|
|registered|boolean|true|none|是否已注册|`password` 非空即已注册。|
|createTime|string|true|none|创建时间|格式 `yyyy-MM-dd HH:mm:ss`。|
|updateTime|string|true|none|更新时间|格式 `yyyy-MM-dd HH:mm:ss`。|

<h2 id="tocS_MemberDetailVO">MemberDetailVO</h2>

<a id="schemamemberdetailvo"></a>
<a id="schema_MemberDetailVO"></a>
<a id="tocSmemberdetailvo"></a>
<a id="tocsmemberdetailvo"></a>

```json
{
  "id": "1856739201475235901",
  "phone": "13800138000",
  "name": "忻会员8000",
  "gender": 1,
  "genderText": "男",
  "level": 0,
  "levelText": "V0 普通会员",
  "registered": false,
  "createTime": "2026-10-03 10:00:00",
  "updateTime": "2026-10-03 10:00:00"
}

```

会员详情：字段与列表项一致（会员字段不多，列表不裁剪）。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none|会员 ID|雪花 ID，序列化为字符串。|
|phone|string|true|none|手机号|手机号。|
|name|string|true|none|会员显示名|系统生成，允许重复；空值兜底为空字符串。|
|gender|integer|true|none|性别|0 未知／1 男／2 女。|
|genderText|string|false|none|性别名称|由 `MemberGenderEnum` 翻译；非法码或空为 `null`。|
|level|integer|true|none|会员等级码|取值见字典 `member_level`。|
|levelText|string|false|none|等级名称|按字典 `member_level` 翻译，字典取不到时为 `null`。|
|registered|boolean|true|none|是否已注册|`password` 非空即已注册。|
|createTime|string|true|none|创建时间|格式 `yyyy-MM-dd HH:mm:ss`。|
|updateTime|string|true|none|更新时间|格式 `yyyy-MM-dd HH:mm:ss`。|
