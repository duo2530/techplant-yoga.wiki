---
title: 会员卡（用户端） · MemberCardPublicController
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

# 会员卡（用户端） · MemberCardPublicController

用户端「我的会员卡」接口：按登录态分页查询当前会员本人的会员卡，会员身份只取登录态。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/membercard/controller/MemberCardPublicController.java`

- 基础路径：`/api/member-cards`
- 鉴权方式：需登录（会员端 JWT）。`/api/**` 由 `MemberSecurityConfig` 的 `@Order(1)` 过滤链处理，`MemberJwtAuthenticationTokenFilter` 校验会员 token 后写登录态；`/api/member-cards` 未列入该链的 `permitAll` 名单，因此要求会员身份。请求头 `Authorization: Bearer <token>`（`token.header=Authorization`）。会员 ID 只取 `MemberContextUtils.requireMemberId()` 的登录态，**客户端传入的会员 ID 不作为访问依据**
- 响应包装类型：`TableDataInfo`（`code` / `msg` / `total` / `rows`）
- 参数校验：类上 `@Validated`，查询对象带 `@Valid`；校验失败由 `GlobalExceptionHandler` 返回业务码 400

未登录有两种拦截点，返回体一致：安全过滤链的 `MemberAuthenticationEntryPointImpl`，以及控制器内 `MemberContextUtils.requireMemberId()`（登录上下文里的 principal 不是会员时抛业务码 401）。两者都是 HTTP 200 + `code: 401`，文案「登录状态已失效，请重新登录」。

Base URLs:

# Authentication

- HTTP Authentication, scheme: bearer

用户端接口需在请求头携带会员 token：`Authorization: Bearer <token>`。会员 ID 只取登录态（`MemberContextUtils.requireMemberId()`），不接受客户端传入的会员 ID。

# 我的会员卡

|#|功能|方法|路径|权限|
|---|---|---|---|---|
|1|查询我的会员卡|GET|`/api/member-cards`|需登录（会员身份，无权限串）|

<a id="opIdMemberCardPublicList"></a>

## GET 查询我的会员卡

GET /api/member-cards

只按登录态会员 ID 过滤，不提供会员 ID、门店、卡类型等筛选条件（会员身份由登录态决定，门店按「查看全部门店」的产品口径返回）。排序由 DAO 固定为 `id DESC`，最新发卡在前。无卡或页码超出范围都返回空 `rows`，`total` 为本人会员卡总数。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|pageNum|query|integer|是|页码，从 1 开始。校验：`@NotNull`「页码不能为空」、`@Min(1)`「页码不能小于 1」|
|pageSize|query|integer|是|每页条数。校验：`@NotNull`「每页条数不能为空」、`@Min(1)`「每页条数不能小于 1」、`@Max(100)`「每页条数不能超过 100」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "查询成功",
  "total": 1,
  "rows": [
    {
      "id": "1856739201475235912",
      "cardNo": "202610140001100001",
      "cardName": "普拉提次卡",
      "cardType": 1,
      "cardTypeText": "次数卡",
      "cardCategoryText": "次数卡",
      "status": 2,
      "statusText": "正常",
      "courseScope": 1,
      "courseScopeName": "团课类",
      "storeId": "1856739201475235903",
      "storeName": "浦东店",
      "storeScopeText": "浦东店",
      "purchaseTimes": 10,
      "giftTimes": 2,
      "totalTimes": 12,
      "remainingTimes": 9,
      "remainingDays": null,
      "activateTime": "2026-10-14 10:00:00",
      "validStartTime": "2026-10-14 00:00:00",
      "validEndTime": "2027-01-11 23:59:59"
    }
  ]
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功，`rows` 为本人会员卡列表|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`登录状态已失效，请重新登录` ｜ 触发条件：未登录、登录态失效，或登录身份不是会员（如管理端身份）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`页码不能为空` / `页码不能小于 1` ｜ 触发条件：页码缺失或小于 1|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`每页条数不能为空` / `每页条数不能小于 1` / `每页条数不能超过 100` ｜ 触发条件：每页条数缺失、小于 1 或大于 100|None|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|提示：`查询成功`（`rows` 为空数组，`total` 为本人卡总数或 0） ｜ 触发条件：无会员卡，或页码超出范围|None|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none|业务码|固定 200|
|msg|string|true|none|提示信息|固定「查询成功」|
|total|integer(int64)|true|none|总记录数|本人会员卡总数；分页结果为空时写 0|
|rows|[[MemberCardPublicItemVO](#schemamembercardpublicitemvo)]|true|none|我的会员卡|我的会员卡列表项数组；无卡或页码超出范围时为空数组|

# 数据模型

<h2 id="tocS_MemberCardPublicItemVO">MemberCardPublicItemVO</h2>

<a id="schemamembercardpublicitemvo"></a>
<a id="schema_MemberCardPublicItemVO"></a>
<a id="tocSmembercardpublicitemvo"></a>
<a id="tocsmembercardpublicitemvo"></a>

```json
{
  "id": "1856739201475235912",
  "cardNo": "202610140001100001",
  "cardName": "普拉提次卡",
  "cardType": 1,
  "cardTypeText": "次数卡",
  "cardCategoryText": "次数卡",
  "status": 2,
  "statusText": "正常",
  "courseScope": 1,
  "courseScopeName": "团课类",
  "storeId": "1856739201475235903",
  "storeName": "浦东店",
  "storeScopeText": "浦东店",
  "purchaseTimes": 10,
  "giftTimes": 2,
  "totalTimes": 12,
  "remainingTimes": 9,
  "remainingDays": null,
  "activateTime": "2026-10-14 10:00:00",
  "validStartTime": "2026-10-14 00:00:00",
  "validEndTime": "2027-01-11 23:59:59"
}
```

用户端「我的会员卡」列表项；业务 ID（`id` / `storeId`）由 `JacksonConfig.BusinessIdToStringModule` 序列化为**字符串**，时间字段格式为 `yyyy-MM-dd HH:mm:ss`。管理端才需要的会员身份、开卡门店、审计与停卡记录字段不在该 VO 中，因此不返回。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none|会员卡 ID|雪花 ID|
|cardNo|string|true|none|卡号|18 位卡号|
|cardName|string|true|none|卡名称|不拼接状态后缀|
|cardType|integer|true|none|卡类型|1 次数卡、2 年卡|
|cardTypeText|string|true|none|卡类型名称|`次数卡`／`年卡`|
|cardCategoryText|string|true|none|卡片分类文案|UI 角标：次数卡→`次数卡`，年卡→`期限卡`|
|status|integer|true|none|展示状态|1 未开卡、2 正常、3 过期、4 停卡、5 已用尽；实时计算、不落库|
|statusText|string|true|none|状态文案|`未开卡`／`正常`／`过期`／`停卡`／`已用尽`|
|courseScope|integer|true|none|适用课种范围|1 团课类、2 私教课|
|courseScopeName|string|true|none|课种范围名称|`团课类`／`私教课`|
|storeId|string|true|none|适用门店 ID|年卡为 `null`；门店已删除时仍保留|
|storeName|string|true|none|适用门店名称|年卡或门店已删除时为 `null`|
|storeScopeText|string|true|none|适用门店文案|门店名称／`适用门店已删除`／`全部门店通用`|
|purchaseTimes|integer|true|none|购买次数|仅次数卡，年卡为 `null`|
|giftTimes|integer|true|none|赠送次数|仅次数卡，年卡为 `null`|
|totalTimes|integer|true|none|初始总次数|购买 + 赠送（仅次数卡，年卡为 `null`）|
|remainingTimes|integer|true|none|当前剩余次数|仅次数卡；不因过期或停卡清零；年卡为 `null`|
|remainingDays|integer|true|none|剩余天数|含今天；仅已开卡且未过期的年卡有值，其余为 `null`|
|activateTime|string|true|none|开卡时间|未开卡为 `null`|
|validStartTime|string|true|none|有效期起|未开卡为 `null`|
|validEndTime|string|true|none|有效期止|未开卡为 `null`；其他状态保留原值|

#### 枚举值

|属性|值|
|---|---|
|cardType|1 次数卡|
|cardType|2 年卡|
|status|1 未开卡|
|status|2 正常|
|status|3 过期|
|status|4 停卡|
|status|5 已用尽|
|courseScope|1 团课类|
|courseScope|2 私教课|

字段口径（来自 service 与枚举，均为实时计算、不落库）：

- `status` 判定优先级：停卡（`stopTime` 非空）→ 未开卡（`activateTime` 为空）→ 过期（`validEndTime` 非空且当前时间晚于它）→ 已用尽（次数卡 `remainingTimes ≤ 0`）→ 正常。
- `remainingDays` = 到期日 − 今天 + 1；年卡 `validEndTime` 为空或今天已晚于到期日时为 `null`。
- `totalTimes` 在购买次数或赠送次数缺失时为 `null`（年卡）。
- `storeScopeText`：`storeId` 为空→`全部门店通用`；适用门店查不到→`适用门店已删除`；否则为门店名称。
