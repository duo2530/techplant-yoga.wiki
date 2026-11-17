---
title: 用户端账号 API · AuthController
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

# 用户端账号 API · AuthController

用户端（微信小程序）账号接口：发送短信验证码、注册、登录、忘记密码与退出登录，共 5 个接口。本类接口全部免登录，登录态由 `MemberTokenService` 以 JWT ＋ Redis 会话维护。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/member/controller/AuthController.java`

Base URLs:

- 基础路径：`/api/auth`
- Swagger 标签：`用户端-账号`
- 接口数：5
- 鉴权方式：公开（免登录）。`MemberSecurityConfig` 对本文档 5 个路径全部 `permitAll`
- 响应包装类型：`AjaxResult`（`code` / `msg` / `data` 三个键；`data` 为空时不出现）
- HTTP 状态码：恒为 200，业务结果放在响应体 `code`（异常由 `GlobalExceptionHandler` 统一装配）
- 令牌请求头：`Authorization`（`token.header` 配置），`Bearer ` 前缀可带可不带，服务端会去掉该前缀
- 令牌有效期：默认 10080 分钟（`member.token.expireTime`），登录时一次性签发，不自动续期

**接口总览**

| # | 功能 | 方法 | 路径 | 权限 |
|---:|---|---|---|---|
| 1 | 发送短信验证码 | POST | `/api/auth/sms-code` | 公开 |
| 2 | 注册 | POST | `/api/auth/register` | 公开 |
| 3 | 登录 | POST | `/api/auth/login` | 公开 |
| 4 | 忘记密码 | POST | `/api/auth/reset-password` | 公开 |
| 5 | 退出登录 | POST | `/api/auth/logout` | 公开（token 可选，仅用于定位会话） |

# Authentication

- HTTP Authentication, scheme: bearer

用户端接口（`/api/**` 走 `MemberSecurityConfig` 的 `@Order(1)` 过滤链）在请求头携带 `Authorization: Bearer <token>`；token 由 `POST /api/auth/login` 签发。本文档 5 个接口都在免登录名单内，不会因缺少 token 返回 401。

# 用户端账号

接口调用顺序为：发码 → 注册／忘记密码 → 登录 → 退出登录。前 4 个接口的请求体为 `application/json`，退出登录不接收请求体。

<a id="opIdsendSmsCode"></a>

## POST 发送短信验证码

POST /api/auth/sms-code

按场景发送 6 位数字短信验证码。同一手机号同一场景的发送间隔默认 60 秒（`sms.code.intervalSeconds`），验证码有效期默认 300 秒（`sms.code.expireSeconds`）；发送新码覆盖旧码，响应中不返回验证码内容。`register` 场景只允许未注册手机号，`reset` 场景只允许已注册手机号，两者的验证码在 Redis 中分场景存放、互不串用。短信下发由 `SmsSender` 实现完成，源码默认实现为日志发送。

> Body 请求参数

```json
{
  "phone": "13800138000",
  "scene": "register"
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|SmsCodeSendDTO|是|发送短信验证码请求体，字段见下。|
|» phone|body|string|是|手机号。约束：`@NotBlank`（手机号不能为空）、`@Size(max = 32)`（手机号长度不能超过 32）、`@Pattern("^1[3-9]\\d{9}$")`（手机号格式不正确）|
|» scene|body|string|是|验证码场景：`register` 注册／`reset` 忘记密码。约束：`@NotBlank`（验证码场景不能为空）、`@Pattern("register\|reset")`（验证码场景取值为 register 或 reset）|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "验证码已发送"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|验证码已发送。响应体不含 `data`。|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：手机号不能为空／手机号长度不能超过 32／手机号格式不正确 ｜ 触发条件：`phone` 未通过 `@Valid` 校验|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：验证码场景不能为空／验证码场景取值为 register 或 reset ｜ 触发条件：`scene` 未通过 `@Valid` 校验|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：请求体不能为空或格式非法 ｜ 触发条件：请求体缺失或 JSON 解析失败|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示语：该手机号已注册，请直接登录 ｜ 触发条件：`scene=register` 且该手机号已注册|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示语：手机号未注册 ｜ 触发条件：`scene=reset` 且该手机号不存在或尚未注册|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示语：验证码发送过于频繁，请稍后再试 ｜ 触发条件：同一手机号同一场景在发送间隔内重复请求|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示语：源码未体现（异常由全局处理器兜底） ｜ 触发条件：短信下发实现抛出未预期异常|None|

<a id="opIdregister"></a>

## POST 注册

POST /api/auth/register

校验 `register` 场景验证码与密码强度后建档，成功**不签发 token**，由前端跳回登录页。若该手机号此前在管理端已建档但未注册，则只补密码，保留原会员 ID、手机号、显示名、性别、等级与既有业务关联；注册成功不刷新最后登录时间。密码明文只经 HTTPS 提交，服务端只保存 BCrypt 哈希、永不回显。

> Body 请求参数

```json
{
  "phone": "13800138000",
  "smsCode": "888888",
  "password": "yoga1234"
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|RegisterDTO|是|注册请求体，字段见下。|
|» phone|body|string|是|手机号。约束：`@NotBlank`、`@Size(max = 32)`、`@Pattern("^1[3-9]\\d{9}$")`|
|» smsCode|body|string|是|6 位数字验证码。约束：`@NotBlank`（验证码不能为空）、`@Pattern("^\\d{6}$")`（验证码为 6 位数字）|
|» password|body|string|是|登录密码。约束：`@NotBlank`、`@Size(min = 8, max = 20)`（密码长度需为 8～20 位）、`@Pattern("^(?=.*[A-Za-z])(?=.*\\d).{8,20}$")`（密码需同时包含字母与数字）|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "注册成功，请登录"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|注册成功。响应体不含 `data`，不签发 token。|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：手机号不能为空／手机号格式不正确／验证码不能为空／验证码为 6 位数字／密码长度需为 8～20 位／密码需同时包含字母与数字 ｜ 触发条件：请求体字段未通过 `@Valid` 校验|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：请求体不能为空或格式非法 ｜ 触发条件：请求体缺失或 JSON 解析失败|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示语：验证码已过期，请重新获取 ｜ 触发条件：`register` 场景验证码不存在或已过期|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示语：验证码错误 ｜ 触发条件：验证码不匹配（未过期，允许继续重试）|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示语：该手机号已注册 ｜ 触发条件：手机号已注册，或并发下唯一键冲突（`uk_member_phone`）|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示语：注册失败，请稍后重试 ｜ 触发条件：新增会员影响行数不为 1|None|

<a id="opIdlogin"></a>

## POST 登录

POST /api/auth/login

手机号 ＋ 密码登录。成功后先刷新最后登录时间，再签发会员令牌；手机号不存在、未注册、密码不匹配三种情况统一提示，不区分原因。登录时只校验密码非空，不重复执行设置密码时的强度规则。

> Body 请求参数

```json
{
  "phone": "13800138000",
  "password": "yoga1234"
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|LoginDTO|是|登录请求体，字段见下。|
|» phone|body|string|是|手机号。约束：`@NotBlank`、`@Size(max = 32)`、`@Pattern("^1[3-9]\\d{9}$")`|
|» password|body|string|是|登录密码（仅校验非空）。约束：`@NotBlank`（密码不能为空）|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "登录成功",
  "data": {
    "token": "eyJhbGciOiJIUzUxMiJ9.eyJtZW1iZXJfbG9naW5fdXNlcl9rZXkiOiI0YjFkIn0.示例签名",
    "expireTime": 1795478400000,
    "memberId": "1856739201475235901",
    "memberName": "忻会员8000"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|登录成功；`data` 为 [LoginVO](#schemaloginvo)。|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：手机号不能为空／手机号格式不正确／密码不能为空 ｜ 触发条件：请求体字段未通过 `@Valid` 校验|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：请求体不能为空或格式非法 ｜ 触发条件：请求体缺失或 JSON 解析失败|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示语：手机号或密码错误 ｜ 触发条件：手机号不存在、未注册（无密码）或密码不匹配|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示语：源码未体现（异常由全局处理器兜底） ｜ 触发条件：刷新最后登录时间或写 Redis 会话时抛出未预期异常|None|

<a id="opIdresetPassword"></a>

## POST 忘记密码

POST /api/auth/reset-password

用已注册手机号 ＋ `reset` 场景验证码重置密码，直接覆盖 BCrypt 哈希，**不需要旧密码**。执行顺序为：校验密码强度 → 查会员（不存在或未注册返回 404）→ 消费验证码 → 写新哈希。

> Body 请求参数

```json
{
  "phone": "13800138000",
  "smsCode": "888888",
  "password": "new12345"
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|ResetPasswordDTO|是|忘记密码请求体，字段见下。|
|» phone|body|string|是|已注册手机号。约束：`@NotBlank`、`@Size(max = 32)`、`@Pattern("^1[3-9]\\d{9}$")`|
|» smsCode|body|string|是|6 位数字验证码。约束：`@NotBlank`、`@Pattern("^\\d{6}$")`（验证码为 6 位数字）|
|» password|body|string|是|新密码。约束：`@NotBlank`、`@Size(min = 8, max = 20)`、`@Pattern("^(?=.*[A-Za-z])(?=.*\\d).{8,20}$")`（密码需同时包含字母与数字）|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "密码已重置"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|密码已重置。响应体不含 `data`。|[AjaxResult](#schemaajaxresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：手机号不能为空／手机号格式不正确／验证码为 6 位数字／密码长度需为 8～20 位／密码需同时包含字母与数字 ｜ 触发条件：请求体字段未通过 `@Valid` 校验|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示语：请求体不能为空或格式非法 ｜ 触发条件：请求体缺失或 JSON 解析失败|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示语：手机号未注册 ｜ 触发条件：手机号不存在或尚未注册|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示语：验证码已过期，请重新获取 ｜ 触发条件：`reset` 场景验证码不存在或已过期|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示语：验证码错误 ｜ 触发条件：验证码不匹配（未过期，允许继续重试）|None|

<a id="opIdlogout"></a>

## POST 退出登录

POST /api/auth/logout

撤销当前请求头 token 对应的会员会话（Redis 键为 `member_tokens:<uuid>`），**不影响该会员的其他会话**。接口幂等：token 缺失、签名非法、已过期或会话已被删除都直接返回成功；只有 Redis 删除本身失败才会抛异常。本接口不需要请求体与业务参数，只读取可选的 `Authorization` 请求头。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|Authorization|header|string|否|会员令牌，`Bearer ` 前缀可带可不带；token 只用于定位待清理的会话，缺失或失效同样返回成功。|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "退出成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|退出成功。响应体不含 `data`；token 缺失或失效不视为错误，仍返回 `code = 200`。|[AjaxResult](#schemaajaxresult)|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示语：源码未体现（取 Redis 异常自身消息） ｜ 触发条件：删除 Redis 会话失败，异常由全局处理器兜底|None|

# 数据模型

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

<h2 id="tocS_LoginVO">LoginVO</h2>

<a id="schemaloginvo"></a>
<a id="schema_LoginVO"></a>
<a id="tocSloginvo"></a>
<a id="tocsloginvo"></a>

```json
{
  "token": "eyJhbGciOiJIUzUxMiJ9.eyJtZW1iZXJfbG9naW5fdXNlcl9rZXkiOiI0YjFkIn0.示例签名",
  "expireTime": 1795478400000,
  "memberId": "1856739201475235901",
  "memberName": "忻会员8000"
}

```

登录结果：会员令牌、过期时间戳与会员身份。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|token|string|true|none|用户端 JWT|后续放在 `Authorization` 请求头。|
|expireTime|integer|true|none|过期时间戳|毫秒时间戳。|
|memberId|string|true|none|会员 ID|雪花 ID，按业务对象 ID 规则序列化为字符串。|
|memberName|string|true|none|会员显示名|会员显示名。|
