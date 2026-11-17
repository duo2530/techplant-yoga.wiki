---
title: 会员卡（管理端） · MemberCardAdminController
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

# 会员卡（管理端） · MemberCardAdminController

管理端会员卡接口：分页查询会员卡、查看详情，以及发卡（创建待开卡）、正式开卡、停卡与删除。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/membercard/controller/MemberCardAdminController.java`

- 基础路径：`/admin/member-cards`
- 鉴权方式：需登录（管理端 JWT）。`/admin/**` 不在任何匿名白名单内，由框架 `SecurityConfig` 的 `anyRequest().authenticated()` 拦截；请求头 `Authorization: Bearer <token>`（`token.header=Authorization`，前缀 `Bearer ` 由框架 `TokenService` 去除）。认证失败返回业务码 401、HTTP 200。本控制器源码未声明 `@PreAuthorize` 等权限注解，接口级权限串「源码未体现」
- 响应包装类型：列表 `TableDataInfo`（`code` / `msg` / `total` / `rows`）；其余 `AjaxResult`（`code` / `msg` / `data`）
- 参数校验：类上 `@Validated`，查询对象与请求体均带 `@Valid`；校验失败由 `GlobalExceptionHandler` 返回业务码 400

业务异常（`ServiceException`）与参数校验失败都由 `GlobalExceptionHandler` 包成 `AjaxResult`，**HTTP 状态码仍为 200**，结果看响应体里的 `code`。下文返回结果表中的错误行都是响应体 `code`。

Base URLs:

# Authentication

- HTTP Authentication, scheme: bearer

管理端接口需在请求头携带 `Authorization: Bearer <token>`（`token.header=Authorization`）。本控制器源码未声明 `@PreAuthorize` 等权限注解，接口级权限串「源码未体现」。

# 会员卡管理

|#|功能|方法|路径|权限|
|---|---|---|---|---|
|1|查询会员卡列表|GET|`/admin/member-cards`|需登录，无权限串|
|2|查询会员卡详情|GET|`/admin/member-cards/{cardId}`|需登录，无权限串|
|3|发卡（创建待开卡）|POST|`/admin/member-cards`|需登录，无权限串|
|4|正式开卡|PUT|`/admin/member-cards/{cardId}/activate`|需登录，无权限串|
|5|停卡|PUT|`/admin/member-cards/{cardId}/stop`|需登录，无权限串|
|6|删除会员卡|DELETE|`/admin/member-cards/{cardId}`|需登录，无权限串|

<a id="opIdMemberCardList"></a>

## GET 查询会员卡列表

GET /admin/member-cards

按条件分页查询会员卡。排序由 DAO 固定为 `id DESC`，最新发卡在前；`memberId`、`cardType`、`storeId` 精确匹配，`cardNo` 模糊匹配。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|memberId|query|integer(int64)|否|所属会员 ID，精确匹配|
|cardNo|query|string|否|卡号，模糊匹配；去首尾空格后为空串时该条件不参与筛选。校验：`@Size(max = 64)`「卡号长度不能超过 64」|
|cardType|query|integer|否|卡类型：1 次数卡、2 年卡。校验：`@Min(1)`、`@Max(2)`「卡类型取值为 1 或 2」|
|storeId|query|integer(int64)|否|适用门店 ID，精确匹配（年卡没有适用门店，传此值只会筛出次数卡）|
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
      "id": "1856739201475235911",
      "cardNo": "202610140001100000",
      "openStoreId": "1856739201475235901",
      "openStoreNo": "0001",
      "openStoreName": "徐汇店",
      "cardName": "普拉提次卡",
      "cardType": 1,
      "cardTypeText": "次数卡",
      "courseScope": 1,
      "courseScopeName": "团课类",
      "storeId": "1856739201475235903",
      "storeName": "浦东店",
      "memberId": "1856739201475235902",
      "memberName": "忻会员8000",
      "purchaseTimes": 10,
      "giftTimes": 2,
      "remainingTimes": 12,
      "totalTimes": 12,
      "validStartTime": "2026-10-14 00:00:00",
      "validEndTime": "2027-01-11 23:59:59",
      "remainingDays": null,
      "activateTime": "2026-10-14 10:00:00",
      "stopTime": null,
      "stopReason": null,
      "createTime": "2026-10-14 09:59:00"
    }
  ]
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功，`rows` 为当前页会员卡|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`页码不能为空` / `页码不能小于 1` ｜ 触发条件：页码缺失或小于 1|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`每页条数不能为空` / `每页条数不能小于 1` / `每页条数不能超过 100` ｜ 触发条件：每页条数缺失、小于 1 或大于 100|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`卡号长度不能超过 64` / `卡类型取值为 1 或 2` ｜ 触发条件：cardNo 超长或 cardType 越界|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：{请求路径}，认证失败，无法访问系统资源` ｜ 触发条件：未登录或登录态失效|None|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none|业务码|固定 200|
|msg|string|true|none|提示信息|固定「查询成功」|
|total|integer(int64)|true|none|总记录数|符合条件的会员卡总数；分页结果为空时写 0|
|rows|[[MemberCardListItemVO](#schemamembercardlistitemvo)]|true|none|会员卡列表|会员卡列表项数组；无数据为空数组|

<a id="opIdMemberCardDetail"></a>

## GET 查询会员卡详情

GET /admin/member-cards/{cardId}

按 ID 查一张会员卡的详情，字段与列表项完全一致（`MemberCardDetailVO` 继承 `MemberCardListItemVO`，未新增字段）。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|cardId|path|integer(int64)|是|会员卡 ID；无注解，非数字时由全局处理器返回「参数[cardId]格式非法」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "id": "1856739201475235911",
    "cardNo": "202610140001100000",
    "openStoreId": "1856739201475235901",
    "openStoreNo": "0001",
    "openStoreName": "徐汇店",
    "cardName": "普拉提次卡",
    "cardType": 2,
    "cardTypeText": "年卡",
    "courseScope": 2,
    "courseScopeName": "私教课",
    "storeId": null,
    "storeName": null,
    "memberId": "1856739201475235902",
    "memberName": "忻会员8000",
    "purchaseTimes": null,
    "giftTimes": null,
    "remainingTimes": null,
    "totalTimes": null,
    "validStartTime": "2026-10-14 00:00:00",
    "validEndTime": "2027-10-13 23:59:59",
    "remainingDays": 365,
    "activateTime": "2026-10-14 10:00:00",
    "stopTime": null,
    "stopReason": null,
    "createTime": "2026-10-14 09:59:00"
  }
}
```

示例中的 `remainingDays` 按查询日期等于 `activateTime` 当天计算；实际值随查询日期变化。

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功，`data` 为会员卡详情|[MemberCardListItemVO](#schemamembercardlistitemvo)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`会员卡不存在或已被删除` ｜ 触发条件：会员卡不存在或已被删除|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[cardId]格式非法` ｜ 触发条件：cardId 不是数字|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：{请求路径}，认证失败，无法访问系统资源` ｜ 触发条件：未登录或登录态失效|None|

<a id="opIdMemberCardCreate"></a>

## POST 发卡（创建待开卡）

POST /admin/member-cards

创建一张待开卡：卡号由服务端生成，次数卡的剩余次数初值为「购买 + 赠送」，有效期单位与起止时间留到正式开卡时写入。成功只返回操作结果，**不返回新卡 ID**。

> Body 请求参数

```json
{
  "memberId": 1856739201475235902,
  "openStoreId": 1856739201475235901,
  "cardName": "普拉提次卡",
  "cardType": 1,
  "courseScope": 1,
  "storeId": 1856739201475235903,
  "purchaseTimes": 10,
  "giftTimes": 2,
  "validPeriodCount": 3
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object|是|请求体 `MemberCardCreateDTO`（`@Valid @RequestBody`）|
|» memberId|body|integer(int64)|是|所属会员 ID。校验：`@NotNull`「所属会员不能为空」|
|» openStoreId|body|integer(int64)|是|开卡门店 ID，卡号里的门店编号取自该门店。校验：`@NotNull`「开卡门店不能为空」|
|» cardName|body|string|是|卡名称，入库前去首尾空格。校验：`@NotBlank`「卡名称不能为空」、`@Size(max = 64)`「卡名称长度不能超过 64」|
|» cardType|body|integer|是|卡类型：1 次数卡、2 年卡。校验：`@NotNull`「卡类型不能为空」、`@Min(1)`、`@Max(2)`「卡类型取值为 1 或 2」|
|» courseScope|body|integer|是|适用课种范围：1 团课类、2 私教课。校验：`@NotNull`「适用课种范围不能为空」、`@Min(1)`、`@Max(2)`「适用课种范围取值为 1 或 2」|
|» storeId|body|integer(int64)|否|适用门店 ID：**条件必填**——次数卡必填，年卡必须为空。无注解，由 service 校验（400）|
|» purchaseTimes|body|integer|否|购买次数：**条件必填**——次数卡必填，年卡必须为空。校验：`@Min(0)`「购买次数不能小于 0」；必填与「年卡不可填」由 service 校验（400）|
|» giftTimes|body|integer|否|赠送次数：**条件必填**——次数卡必填，年卡必须为空。校验：`@Min(0)`「赠送次数不能小于 0」；必填与「年卡不可填」由 service 校验（400）|
|» validPeriodCount|body|integer|否|有效期数量：**条件必填**——次数卡只能是 3／6／12（月），年卡不填（服务端固定 1 年）。无注解，由 service 校验（400）|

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
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|发卡成功，无 `data`，不返回新卡 ID|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`请求体不能为空或格式非法` ｜ 触发条件：请求体缺失或 JSON 非法|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：对应注解上的提示语 ｜ 触发条件：注解校验失败（必填项缺失／长度超限／卡类型或课种范围越界）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`次数卡必须选择适用门店` ｜ 触发条件：次数卡未传适用门店|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`次数卡必须填写购买次数与赠送次数` ｜ 触发条件：次数卡未传购买次数或赠送次数|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`购买次数与赠送次数合计必须大于 0` ｜ 触发条件：购买次数与赠送次数合计为 0|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`次数卡有效期数量只能是 3、6 或 12 个月` ｜ 触发条件：次数卡有效期数量不在 3／6／12|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`年卡不能选择适用门店` ｜ 触发条件：年卡传了适用门店|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`年卡不能填写购买次数与赠送次数` ｜ 触发条件：年卡传了购买次数或赠送次数|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`年卡不能填写有效期数量，有效期固定 1 年` ｜ 触发条件：年卡传了有效期数量|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`会员不存在或已被删除` ｜ 触发条件：会员不存在或已被删除|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`开卡门店不存在或已被删除` ｜ 触发条件：开卡门店不存在或已被删除|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`适用门店不存在或已被删除` ｜ 触发条件：次数卡的适用门店不存在或已被删除|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`该门店当前时间已有发卡记录，请稍后重试` ｜ 触发条件：同一开卡门店同一秒已有发卡记录（`uk_card_no` 冲突）|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：`开卡门店编号不是四位数字，无法生成卡号` ｜ 触发条件：开卡门店编号不是 4 位（无法生成卡号）|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：`发卡失败` ｜ 触发条件：入库影响行数不为 1 或 ID 未回填|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：{请求路径}，认证失败，无法访问系统资源` ｜ 触发条件：未登录或登录态失效|None|

<a id="opIdMemberCardActivate"></a>

## PUT 正式开卡

PUT /admin/member-cards/{cardId}/activate

把待开卡的会员卡正式开卡：写入开卡时间、有效期单位与有效期起止。无请求体。

有效期口径：开卡时刻取服务端当前时间；有效期起 = 开卡日 `00:00:00`；有效期止 = 「起始日 + 有效期天数 - 1 天」的 `23:59:59`，含首尾日。有效期天数 = 有效期数量 × 每单位天数：次数卡按月计（30 天／月，数量取发卡时保存的 3／6／12），年卡按年计（365 天，固定 1 年）。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|cardId|path|integer(int64)|是|会员卡 ID；无注解，非数字时返回「参数[cardId]格式非法」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475235911",
    "cardNo": "202610140001100000",
    "cardType": 1,
    "cardTypeText": "次数卡",
    "validStartTime": "2026-10-14 00:00:00",
    "validEndTime": "2027-01-11 23:59:59",
    "activateTime": "2026-10-14 10:00:00",
    "stopTime": null,
    "stopReason": null
  }
}
```

示例只列关键字段；实际 `data` 会返回「MemberCardListItemVO」的全部字段。

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|开卡成功，`data` 为开卡后的会员卡详情|[MemberCardListItemVO](#schemamembercardlistitemvo)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`会员卡不存在或已被删除` ｜ 触发条件：会员卡不存在或已被删除|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`该会员卡已停卡，不能开卡` ｜ 触发条件：卡已停卡|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`该会员卡已开卡，不能重复开卡` ｜ 触发条件：卡已开卡|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`会员卡状态已变更，请刷新后重试` ｜ 触发条件：并发下状态已被改动（更新影响行数不为 1）|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：`卡类型取值非法，无法开卡` ｜ 触发条件：卡类型字段非法|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：`会员卡有效期数量缺失，无法开卡` ｜ 触发条件：次数卡缺少有效期数量|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[cardId]格式非法` ｜ 触发条件：cardId 不是数字|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：{请求路径}，认证失败，无法访问系统资源` ｜ 触发条件：未登录或登录态失效|None|

<a id="opIdMemberCardStop"></a>

## PUT 停卡

PUT /admin/member-cards/{cardId}/stop

给会员卡写停卡时间与停卡原因，剩余次数与有效期原样保留。停卡原因必填，服务端会先去首尾空格，再判断是否为空。

> Body 请求参数

```json
{
  "stopReason": "客户申请停卡"
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|cardId|path|integer(int64)|是|会员卡 ID；无注解，非数字时返回「参数[cardId]格式非法」|
|body|body|object|是|请求体 `MemberCardStopDTO`（`@Valid @RequestBody`）|
|» stopReason|body|string|是|停卡原因，去首尾空格后入库。校验：`@NotBlank`「停卡原因不能为空」、`@Size(max = 255)`「停卡原因长度不能超过 255」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475235911",
    "cardNo": "202610140001100000",
    "stopTime": "2026-10-20 15:30:00",
    "stopReason": "客户申请停卡"
  }
}
```

示例只列关键字段；实际 `data` 会返回「MemberCardListItemVO」的全部字段。

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|停卡成功，`data` 为停卡后的会员卡详情（`stopTime`、`stopReason` 已写入）|[MemberCardListItemVO](#schemamembercardlistitemvo)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`会员卡不存在或已被删除` ｜ 触发条件：会员卡不存在或已被删除|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`该会员卡已停卡，不能重复停卡` ｜ 触发条件：卡已停卡|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`会员卡状态已变更，请刷新后重试` ｜ 触发条件：并发下状态已被改动（更新影响行数不为 1）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`停卡原因不能为空` ｜ 触发条件：停卡原因为空或全为空格|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`停卡原因长度不能超过 255` ｜ 触发条件：停卡原因超过 255 字符|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`请求体不能为空或格式非法` ｜ 触发条件：请求体缺失或 JSON 非法|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[cardId]格式非法` ｜ 触发条件：cardId 不是数字|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：{请求路径}，认证失败，无法访问系统资源` ｜ 触发条件：未登录或登录态失效|None|

<a id="opIdMemberCardDelete"></a>

## DELETE 删除会员卡

DELETE /admin/member-cards/{cardId}

物理删除会员卡（`t_member_card` 无逻辑删除字段），不可恢复。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|cardId|path|integer(int64)|是|会员卡 ID；无注解，非数字时返回「参数[cardId]格式非法」|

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
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`会员卡不存在或已被删除` ｜ 触发条件：会员卡不存在或已被删除|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`会员卡不存在或已被删除` ｜ 触发条件：并发下已被删除（删除影响行数不为 1）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[cardId]格式非法` ｜ 触发条件：cardId 不是数字|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：{请求路径}，认证失败，无法访问系统资源` ｜ 触发条件：未登录或登录态失效|None|

# 数据模型

<h2 id="tocS_MemberCardListItemVO">MemberCardListItemVO</h2>

<a id="schemamembercardlistitemvo"></a>
<a id="schema_MemberCardListItemVO"></a>
<a id="tocSmembercardlistitemvo"></a>
<a id="tocsmembercardlistitemvo"></a>

```json
{
  "id": "1856739201475235911",
  "cardNo": "202610140001100000",
  "openStoreId": "1856739201475235901",
  "openStoreNo": "0001",
  "openStoreName": "徐汇店",
  "cardName": "普拉提次卡",
  "cardType": 1,
  "cardTypeText": "次数卡",
  "courseScope": 1,
  "courseScopeName": "团课类",
  "storeId": "1856739201475235903",
  "storeName": "浦东店",
  "memberId": "1856739201475235902",
  "memberName": "忻会员8000",
  "purchaseTimes": 10,
  "giftTimes": 2,
  "remainingTimes": 12,
  "totalTimes": 12,
  "validStartTime": "2026-10-14 00:00:00",
  "validEndTime": "2027-01-11 23:59:59",
  "remainingDays": null,
  "activateTime": "2026-10-14 10:00:00",
  "stopTime": null,
  "stopReason": null,
  "createTime": "2026-10-14 09:59:00"
}
```

管理端会员卡列表项；详情接口的 `MemberCardDetailVO` 继承本模型、未新增字段，故详情、开卡与停卡响应也引用本模型。业务 ID（`id` / `memberId` / `storeId` / `openStoreId`）由 `JacksonConfig.BusinessIdToStringModule` 序列化为**字符串**；时间字段格式为 `yyyy-MM-dd HH:mm:ss`。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none|会员卡 ID|雪花 ID|
|cardNo|string|true|none|卡号|18 位：发卡日期 `yyyyMMdd` + 门店编号 4 位 + 发卡时间 `HHmmss`|
|openStoreId|string|true|none|开卡门店 ID|门店已删除时仍保留|
|openStoreNo|string|true|none|开卡门店编号|门店已删除时为空字符串|
|openStoreName|string|true|none|开卡门店名称|门店已删除时为空字符串|
|cardName|string|true|none|卡名称|无|
|cardType|integer|true|none|卡类型|1 次数卡、2 年卡|
|cardTypeText|string|true|none|卡类型名称|`次数卡`／`年卡`|
|courseScope|integer|true|none|适用课种范围|1 团课类、2 私教课|
|courseScopeName|string|true|none|课种范围名称|`团课类`／`私教课`|
|storeId|string|true|none|适用门店 ID|年卡为 `null`；门店已删除时仍保留|
|storeName|string|true|none|适用门店名称|年卡为 `null`；门店已删除时为空字符串|
|memberId|string|true|none|所属会员 ID|无|
|memberName|string|true|none|会员显示名|会员已删除时为空字符串|
|purchaseTimes|integer|true|none|购买次数|仅次数卡，年卡为 `null`|
|giftTimes|integer|true|none|赠送次数|仅次数卡，年卡为 `null`|
|remainingTimes|integer|true|none|剩余次数|仅次数卡，年卡为 `null`|
|totalTimes|integer|true|none|总次数|购买 + 赠送（仅次数卡，年卡为 `null`）|
|validStartTime|string|true|none|有效期起|未开卡为 `null`|
|validEndTime|string|true|none|有效期止|未开卡为 `null`|
|remainingDays|integer|true|none|剩余天数|含今天；仅年卡未过期时有值，其余为 `null`|
|activateTime|string|true|none|开卡时间|未开卡为 `null`|
|stopTime|string|true|none|停卡时间|未停卡为 `null`|
|stopReason|string|true|none|停卡原因|未停卡为 `null`|
|createTime|string|true|none|发卡时间|格式 `yyyy-MM-dd HH:mm:ss`|

#### 枚举值

|属性|值|
|---|---|
|cardType|1 次数卡|
|cardType|2 年卡|
|courseScope|1 团课类|
|courseScope|2 私教课|
