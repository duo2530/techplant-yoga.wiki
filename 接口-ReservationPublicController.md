---
title: 预约接口（用户端）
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

# 预约接口（用户端）

用户端预约接口，共 5 个：预约课程、加入排队、取消预约、预约签到、查询我的预约。会员身份一律取登录态（`MemberContextUtils.requireMemberId()`），请求体与查询参数都**不接受会员 ID**。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/reservation/controller/ReservationPublicController.java`

Base URLs:

- 服务根地址（部署时确定）；下文接口路径均以 `/` 开头。

# Authentication

- HTTP Authentication, scheme: bearer

会员端 JWT：`/api/**` 由 `MemberSecurityConfig` 的 `@Order(1)` 过滤链处理，`MemberJwtAuthenticationTokenFilter` 校验会员 token 后写入登录上下文；`/api/reservations` 及其子路径**不在该链的 `permitAll` 名单**（名单只有 5 个 auth 路径 + 6 个公开 GET），因此一律要求会员身份。请求头 `Authorization: Bearer <token>`（`token.header=Authorization`，前缀常量 `Constants.TOKEN_PREFIX = "Bearer "`）。会员 ID 只取登录态。

未登录／登录态失效（含用管理端身份调用）返回 **HTTP 200 + 业务码 401**，文案「登录状态已失效，请重新登录」。

# 预约

**通用约定**

| 项 | 值 |
| --- | --- |
| 基础路径 | `/api/reservations` |
| 鉴权方式 | 需登录（会员端 JWT），会员 ID 只取登录态（详见 Authentication） |
| 响应包装类型 | 4 个写操作：`com.ruoyi.common.core.domain.AjaxResult`（`code` / `msg`，`AjaxResult.success(String)` 不写 `data` 键）；1 个列表：`com.ruoyi.common.core.page.TableDataInfo`（`total` / `rows` / `code` / `msg`） |
| 参数校验 | 类上 `@Validated`；两个 `POST` 请求体为 `@Valid @RequestBody ReservationCreateDTO`；列表查询为 `@Valid ReservationPublicQuery`（数据绑定校验）；服务层再按业务规则校验一次 |
| HTTP 状态码 | 业务异常统一由 `GlobalExceptionHandler` 转成 `AjaxResult`，**HTTP 状态码仍为 200**，错误码看响应体 `code`（400／401／404／409／500）。`ReservationPublicControllerTest` 断言 `status().isOk()` 且 `$.code` 为 400／404／409 |
| ID 序列化 | `JacksonConfig.BusinessIdToStringModule` 把 `com.techplant.yoga` 包内对象的 `id`、`*Id`（Long）序列化为**字符串**；请求体里的 ID 用 JSON 字符串或数字都能绑定到 `Long`（`ReservationPublicControllerTest.create_withIllegalBody` 用字符串形式的 ID，断言只命中 `requestId` 校验，说明 ID 绑定未失败） |
| 时间格式 | `startTime` / `endTime` 带 `@JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")`；`scheduleDate` 是字符串 `yyyy-MM-dd` |
| 事务口径 | `create` / `joinQueue` / `cancel` / `checkIn` 都在 `@Transactional(rollbackFor = Exception.class, isolation = READ_COMMITTED)` 内，扣次与占位同事务，失败整体回滚 |
| 接口数 | 5（mapping 注解方法数 5：`@PostMapping` ×2、`@PutMapping` ×2、`@GetMapping` ×1） |
| 数据模型口径 | 「返回结果」的数据模型列指向业务数据模型（`TableDataInfo.rows[]` 元素），示例代码块展示完整响应体 |

**预约状态与流转（源码 `ReservationStatusEnum`）**

| 码 | 文案 | 说明 |
| --- | --- | --- |
| 1 | 已预约 | 已占名额；次数卡已扣次，年卡不扣次 |
| 2 | 已取消 | 终态。已预约取消时释放名额并返次；排队中取消不涉及名额与次数 |
| 3 | 已签到 | 终态。不重复扣次 |
| 4 | 排队中 | 不占名额、不扣次；有人取消时按排队顺序补位转 1 |
| 5 | 排队失败 | 补位轮到时会员卡不可用／次数不足，跳过该会员（落库 5） |

允许的流转（`ReservationStatusEnum.targets()`）：

- `1 → 2`（取消）、`1 → 3`（签到）；
- `4 → 1`（补位成功）、`4 → 2`（取消）、`4 → 5`（补位时会员卡不可用）；
- `2`、`3`、`5` 没有目标状态。

**展示状态与落库状态可能不一致**：落库为 4 的排队记录，在排课已删除、排课不再「已上架」或已过该排课的「停止排队时间」（`queue_stop_minutes`）后，接口里展示为 5（排队失败），但库中仍是 4（`ReservationStatusEnum.displayOf`）。

**接口总览**

| # | 功能 | 方法 | 路径 | 权限 |
| --- | --- | --- | --- | --- |
| 1 | 预约课程 | `POST` | `/api/reservations` | 需登录（会员身份，无权限串） |
| 2 | 加入排队 | `POST` | `/api/reservations/queue` | 需登录（会员身份，无权限串） |
| 3 | 取消预约 | `PUT` | `/api/reservations/{reservationId}/cancel` | 需登录（会员身份，无权限串） |
| 4 | 预约签到 | `PUT` | `/api/reservations/{reservationId}/check-in` | 需登录（会员身份，无权限串） |
| 5 | 查询我的预约 | `GET` | `/api/reservations` | 需登录（会员身份，无权限串） |

<a id="opIdcreateReservation"></a>

## POST 预约课程

POST /api/reservations

提交一条「已预约」（status=1）记录，并在同一事务内占名额、扣次：`t_schedule.booked_persons` 增加 `persons`；次数卡扣 `persons` 次并写一条扣次流水，年卡不扣次。

- **幂等**：`requestId` 按会员唯一。同一会员用同一 `requestId` 且 `scheduleId` / `memberCardId` / `persons` 都与首次一致时，**直接返回成功、不新增记录、不重复扣次**；参数不一致返回 409「请求幂等标识已被其他预约使用」。
- 先校验格式，再锁「排课 → 会员」，取得锁后复查幂等键与冲突，最后锁会员卡（`ReservationServiceImpl.submit`）。
- 无路径参数、无查询参数。

> Body 请求参数

```json
{
  "requestId": "2f1a4c1e-6a2b-4c1d-9f0e-1a2b3c4d5e6f",
  "scheduleId": "1856739201475239001",
  "memberCardId": "1856739201475235912",
  "persons": 2
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object|是|请求体（`ReservationCreateDTO`），JSON 对象；字段见下方 `»` 行|
|» requestId|body|string|是|请求幂等标识，客户端 UUID；同一次提交与网络重试沿用同一值。落库前 `trim()`。`@NotBlank`「请求幂等标识不能为空」；`@Size(max = 36)`「请求幂等标识长度不能超过 36」；服务层 `UUID.fromString` 校验，非 UUID 返回 400「请求幂等标识格式非法，应为 UUID」|
|» scheduleId|body|integer(int64)|是|排课ID。`@NotNull`「排课ID不能为空」；服务层要求 `> 0`，否则 400「排课ID格式非法」|
|» memberCardId|body|integer(int64)|是|会员卡ID（结算用卡，必须是本人名下）。`@NotNull`「会员卡ID不能为空」；服务层要求 `> 0`，否则 400「会员卡ID格式非法」|
|» persons|body|integer(int32)|是|预约人数；次数卡不得超过卡剩余次数，年卡只能为 1。`@NotNull`「预约人数不能为空」；`@Min(1)`「预约人数必须大于 0」；服务层再校验一次|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "预约成功"
}
```

### 返回结果

校验顺序即下列顺序（`ReservationServiceImpl.submit`）。

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|预约成功；**没有 `data` 键**（`AjaxResult.success(String msg)` 重载）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：请求体缺失或 JSON 非法 ｜ msg：`请求体不能为空或格式非法`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`requestId` 缺失／空白 ｜ msg：`请求幂等标识不能为空`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`requestId` 不是 UUID ｜ msg：`请求幂等标识格式非法，应为 UUID`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`scheduleId` / `memberCardId` 缺失或 ≤ 0 ｜ msg：`排课ID不能为空`／`排课ID格式非法`／`会员卡ID不能为空`／`会员卡ID格式非法`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`persons` 缺失或 ≤ 0 ｜ msg：`预约人数不能为空`／`预约人数必须大于 0`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：同一 `requestId` 已存在且参数不一致 ｜ msg：`请求幂等标识已被其他预约使用`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：排课不存在或已被物理删除 ｜ msg：`排课不存在或已被删除`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：会员不存在或已被删除 ｜ msg：`会员不存在或已被删除`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：排课为「待上架」 ｜ msg：`排课不存在或已被删除`（待上架按不存在处理）|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：排课已取消 ｜ msg：`排课已取消，不能预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：排课已开始或已结束（`start_time <= now`） ｜ msg：`排课已开始或已结束，不能预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：上课日期超出「今天起 14 天内」窗口 ｜ msg：`只能预约今天起 14 天内的课程`|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|情形：排课最大人数缺失 ｜ msg：`排课最大人数缺失，不能预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：该会员在此排课已有占位记录（1／3／4） ｜ msg：`您已预约该课程`；已有排队中记录时为 `您已在排队中`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：剩余名额不足（`persons > max_persons - booked_persons`） ｜ msg：`剩余名额不足，不能预约`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：会员卡不存在或不属于本人 ｜ msg：`会员卡不存在或不属于本人`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：会员卡未开卡 ｜ msg：`会员卡未开卡，不能预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：会员卡已停卡 ｜ msg：`会员卡已停卡，不能预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：会员卡不在有效期内（当前时间不在 `valid_start_time`～`valid_end_time`） ｜ msg：`会员卡已过期，不能预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：排课起止时间缺失 ｜ msg：`排课时间缺失，不能预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：课程结束时间晚于卡有效期 ｜ msg：`会员卡有效期不覆盖本次课程，不能预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：卡的适用课种范围不覆盖该排课课种 ｜ msg：`会员卡不适用于该课程`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：次数卡门店与排课门店不一致（年卡全店通用） ｜ msg：`会员卡不适用于该门店`|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|情形：卡类型码非法 ｜ msg：`卡类型取值非法，无法预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：年卡带了 `persons != 1` ｜ msg：`年卡预约人数只能为 1`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：次数卡剩余次数不足 ｜ msg：`会员卡剩余次数不足`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：课程不存在或已被删除 ｜ msg：`课程不存在或已被删除`|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|情形：插入失败 ｜ msg：`提交失败，请稍后重试`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：并发重复提交且查不到同一 `requestId` 记录 ｜ msg：`请勿重复提交，请稍后重试`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：占位时名额已被并发占满 ｜ msg：`剩余名额不足，预约失败`|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|情形：扣次流水写入失败 ｜ msg：`会员卡次数流水写入失败`|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|情形：未登录／登录态失效 ｜ msg：`登录状态已失效，请重新登录`|None|

<a id="opIdjoinQueue"></a>

## POST 加入排队

POST /api/reservations/queue

课程满员时使用：只写一条 `status=4`（排队中）的记录，**不占名额、不扣次**。之后有人取消预约时，服务端按排队顺序（`reservation_time ASC, id ASC`）把排队记录转成「已预约」并扣次，直到名额占满或无人排队；轮到的会员卡已不可用或次数不足时，该记录置为「排队失败」（5）并继续下一位。已过该排课的「停止排队时间」后不再补位。

- 与预约共用幂等规则（同一 `requestId` + 同一组参数按成功返回）。
- 排课时间窗口、排课状态、会员状态的校验与预约相同。
- **排队人数固定为 1**。

> Body 请求参数

```json
{
  "requestId": "3f1a4c1e-6a2b-4c1d-9f0e-1a2b3c4d5e70",
  "scheduleId": "1856739201475239001",
  "memberCardId": "1856739201475235912",
  "persons": 1
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object|是|请求体（`ReservationCreateDTO`，与「预约课程」同一个 DTO），JSON 对象；字段见下方 `»` 行|
|» requestId|body|string|是|请求幂等标识（客户端 UUID）。同「预约课程」：`@NotBlank` / `@Size(max = 36)` / 服务层 UUID 格式校验|
|» scheduleId|body|integer(int64)|是|排课ID。同「预约课程」|
|» memberCardId|body|integer(int64)|是|会员卡ID（必须是本人名下，且满足课种／门店／有效期资格）。同「预约课程」|
|» persons|body|integer(int32)|是|排队人数，**只能为 1**。`@NotNull` / `@Min(1)`；服务层额外校验 `persons == 1`，否则 400「排队人数只能为 1」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "排队成功"
}
```

### 返回结果

先执行与预约相同的格式／幂等／排课／会员校验，再执行排队专属校验。

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|排队成功；没有 `data` 键|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：格式、幂等、排课、会员四类错误 ｜ code：400／404／409 ｜ msg：与「预约课程」同表，文案一致|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`persons != 1` ｜ msg：`排队人数只能为 1`（这条在幂等检查**之前**执行）|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：课程仍有空位（`max_persons - booked_persons > 0`） ｜ msg：`课程还有空位，请直接预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：排课的 `queue_limit` 为空或 ≤ 0（不开放排队） ｜ msg：`该课程不开放排队`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：已过停止排队时间（`now > start_time - queue_stop_minutes`，或时间配置缺失） ｜ msg：`已超过停止排队时间，不能排队`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：当前排队人数已达 `queue_limit` ｜ msg：`排队人数已满`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：会员卡资格（开卡／停卡／有效期／课种／门店）不满足 ｜ code：404／409 ｜ msg：与「预约课程」同表|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|情形：未登录／登录态失效 ｜ msg：`登录状态已失效，请重新登录`|None|

<a id="opIdcancelReservation"></a>

## PUT 取消预约

PUT /api/reservations/{reservationId}/cancel

取消本人的预约或排队记录。

- **已预约（1）**：课程开始前 120 分钟（`ReservationStatusEnum.CANCEL_DEADLINE_MINUTES = 120`）以上可取消；取消后释放名额（`booked_persons -= persons`，下限 0）、按原扣次流水返次并写返次流水，再按排队顺序补位。
- **排队中（4，落库值）**：不受 120 分钟限制，也不涉及名额与次数；但要求排课仍是「已上架」。
- **已取消（2）**：重复请求**按成功返回**（幂等）。
- 展示为「排队失败」但落库仍为 4 的记录：走排队中分支；若排课已取消／已结束，则返回 409「排课已取消或已结束，不能取消预约」。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|reservationId|path|integer(int64)|是|预约ID（雪花ID）。无校验注解；非数字 → 400「参数[reservationId]格式非法」；≤ 0 → 400「预约ID格式非法」；不存在或不属于当前会员 → 404|

示例：`PUT /api/reservations/1856739201475240001/cancel`

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "取消预约成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|取消预约成功；没有 `data` 键。重复取消同样返回该结果|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`reservationId` 不是数字 ｜ msg：`参数[reservationId]格式非法`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`reservationId` ≤ 0 ｜ msg：`预约ID格式非法`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：预约不存在、已删除或不属于当前会员 ｜ msg：`预约不存在或已被删除`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：已签到 ｜ msg：`已签到的预约不能取消`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：落库状态为 5（排队失败）或状态码非法 ｜ msg：`排队已失败，无需取消`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：排课已删除、已取消或不是「已上架」 ｜ msg：`排课已取消或已结束，不能取消预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：已预约但在开课前 120 分钟内（含开始时间缺失） ｜ msg：`已超过取消截止时间，不能取消预约`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：状态被并发改动（更新影响行数不是 1） ｜ msg：`预约状态已变更，请刷新后重试`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：释放名额失败 ｜ msg：`名额释放失败，请稍后重试`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：返次失败 ｜ msg：`返次失败，请稍后重试`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：补位时排队记录状态被并发改动 ｜ msg：`排队状态已变更，请稍后重试`|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|情形：未登录／登录态失效 ｜ msg：`登录状态已失效，请重新登录`|None|

<a id="opIdcheckInReservation"></a>

## PUT 预约签到

PUT /api/reservations/{reservationId}/check-in

把自己的「已预约」记录改成「已签到」，写入 `check_in_time`；**不重复扣次**。

- 签到窗口：课程开始前 30 分钟（`CHECK_IN_OPEN_MINUTES = 30`）开放，课程结束时间之前有效，即 `start_time - 30min <= now < end_time`。
- 已有签到记录（状态 3 或 `check_in_time` 非空）的重复请求**按成功返回**。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|reservationId|path|integer(int64)|是|预约ID（雪花ID）。无校验注解；非数字 → 400「参数[reservationId]格式非法」；≤ 0 → 400「预约ID格式非法」；不存在或不属于当前会员 → 404|

示例：`PUT /api/reservations/1856739201475240001/check-in`

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "签到成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|签到成功；没有 `data` 键|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`reservationId` 不是数字 ｜ msg：`参数[reservationId]格式非法`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`reservationId` ≤ 0 ｜ msg：`预约ID格式非法`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：预约不存在、已删除或不属于当前会员 ｜ msg：`预约不存在或已被删除`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：已取消 ｜ msg：`已取消的预约不能签到`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：落库状态为 4（排队中）／5（排队失败）或状态码非法 ｜ msg：`未预约成功，不能签到`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：排课已删除、已取消或不是「已上架」 ｜ msg：`排课已取消，不能签到`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：预约的上课时间快照缺失 ｜ msg：`排课数据异常，不能签到`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：`now < start_time - 30min` ｜ msg：`未到签到时间`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：`now >= end_time` ｜ msg：`课程已结束，不能签到`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：状态被并发改动（更新影响行数不是 1） ｜ msg：`预约状态已变更，请刷新后重试`|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|情形：未登录／登录态失效 ｜ msg：`登录状态已失效，请重新登录`|None|

<a id="opIdlistMyReservations"></a>

## GET 查询我的预约

GET /api/reservations

按登录态会员分页查询本人预约，按 `reservation_time DESC, id DESC` 排序（最新在前）。

- 只有 `status`、`cardType` 两个筛选条件，**没有会员 ID 参数**（会员身份由登录态决定），查询对象 `ReservationPublicQuery` 里也没有门店字段。
- `status` 按**展示状态**筛选：`4` 只返回仍可补位的「排队中」，`5` 额外包含「落库为 4 但已降级为排队失败」的记录。
- `cardType` 先取该会员该类型的会员卡 ID 集合再过滤；会员一张该类型的卡都没有时直接返回空页（`total=0`、`rows=[]`），不查库。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|status|query|integer(int32)|否|预约状态：1 已预约、2 已取消、3 已签到、4 排队中、5 排队失败；不传为全部。`@Min(1)` / `@Max(5)`「预约状态取值为 1～5」；服务层 `ReservationStatusEnum.of` 再校验一次|
|cardType|query|integer(int32)|否|关联会员卡类型：1 次数卡、2 年卡；不传为全部。`@Min(1)` / `@Max(2)`「卡类型取值为 1 或 2」；服务层 `MemberCardTypeEnum.of` 再校验一次，非法返回 400「卡类型取值为 1 或 2」|
|pageNum|query|integer(int32)|是|页码，从 1 开始。`@NotNull`「页码不能为空」；`@Min(1)`「页码不能小于 1」|
|pageSize|query|integer(int32)|是|每页条数，1～100。`@NotNull`「每页条数不能为空」；`@Min(1)`「每页条数不能小于 1」；`@Max(100)`「每页条数不能超过 100」|

示例：`GET /api/reservations?status=4&pageNum=1&pageSize=10`

> 返回示例

> 200 Response

```json
{
  "total": 1,
  "rows": [
    {
      "id": "1856739201475240001",
      "scheduleId": "1856739201475239001",
      "courseId": "1856739201475238001",
      "courseName": "哈他瑜伽",
      "courseCoverUrl": "https://cdn.example.com/course/5.jpg",
      "courseType": 1,
      "courseTypeName": "团课",
      "coachName": "林教练",
      "storeAddress": "漕溪北路 88 号",
      "scheduleDate": "2026-10-15",
      "startTime": "2026-10-15 10:00:00",
      "endTime": "2026-10-15 11:00:00",
      "status": 4,
      "statusText": "排队中",
      "queuePosition": 2
    }
  ],
  "code": 200,
  "msg": "查询成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功；`total` 为符合条件的总记录数、`rows` 为当前页数据（无数据时 `[]`）|[ReservationPublicItemVO](#schemareservationpublicitemvo)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：缺少 `pageNum` / `pageSize` ｜ msg：`页码不能为空`／`每页条数不能为空`（`ReservationPublicControllerTest` 断言两者之一）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`pageNum < 1`、`pageSize < 1` 或 `pageSize > 100` ｜ msg：`页码不能小于 1`／`每页条数不能小于 1`／`每页条数不能超过 100`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`status` 不在 1～5 ｜ msg：`预约状态取值为 1～5`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`cardType` 不在 1～2 ｜ msg：`卡类型取值为 1 或 2`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`pageNum` / `pageSize` / `status` / `cardType` 不是数字 ｜ msg：`参数[status]格式非法` 等（查询对象绑定失败的 `BindException` 分支）|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|情形：未登录／登录态失效 ｜ msg：`登录状态已失效，请重新登录`|None|

# 数据模型

<h2 id="tocS_ReservationPublicItemVO">ReservationPublicItemVO</h2>

<a id="schemareservationpublicitemvo"></a>
<a id="schema_ReservationPublicItemVO"></a>
<a id="tocSreservationpublicitemvo"></a>
<a id="tocsreservationpublicitemvo"></a>

```json
{
  "id": "1856739201475240001",
  "scheduleId": "1856739201475239001",
  "courseId": "1856739201475238001",
  "courseName": "哈他瑜伽",
  "courseCoverUrl": "https://cdn.example.com/course/5.jpg",
  "courseType": 1,
  "courseTypeName": "团课",
  "coachName": "林教练",
  "storeAddress": "漕溪北路 88 号",
  "scheduleDate": "2026-10-15",
  "startTime": "2026-10-15 10:00:00",
  "endTime": "2026-10-15 11:00:00",
  "status": 4,
  "statusText": "排队中",
  "queuePosition": 2
}
```

我的预约列表项，对应 `TableDataInfo.rows[]` 元素。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|false|none||预约ID（雪花ID，Long 序列化为字符串）|
|scheduleId|string|false|none||排课ID（取预约自身的 `schedule_id`，排课已删除也有值）|
|courseId|string|false|none||关联排课的课程ID；排课已删除时为 `null`|
|courseName|string|false|none||课程名称（实时取课程）；课程或排课已删除时为 `null`|
|courseCoverUrl|string|false|none||课程封面URL；课程缺失时为 `null`|
|courseType|integer(int32)|false|none||排课课种快照：1 团课、2 精品课、3 私教课、4 特色课；排课已删除时为 `null`|
|courseTypeName|string|false|none||课种名称；课种码非法或排课已删除时为 `null`|
|coachName|string|false|none||教练姓名；教练或排课已删除时为 `null`|
|storeAddress|string|false|none||门店地址（只给地址，不给门店名）；门店或排课已删除时为 `null`|
|scheduleDate|string|false|none||上课日期，由预约的 `start_time` 生成 `yyyy-MM-dd`；`start_time` 为 `null` 时为空字符串 `""`|
|startTime|string(date-time)|false|none||上课开始时间（预约时的排课快照，`yyyy-MM-dd HH:mm:ss`）|
|endTime|string(date-time)|false|none||上课结束时间（预约时的排课快照，`yyyy-MM-dd HH:mm:ss`）|
|status|integer(int32)|false|none||展示状态：1 已预约、2 已取消、3 已签到、4 排队中、5 排队失败|
|statusText|string|false|none||展示状态文案；状态码非法时为空字符串 `""`|
|queuePosition|integer(int32)|false|none||排队名次，从 1 开始（同名次按 `reservation_time ASC, id ASC` 统计）；**仅展示状态为 4 时返回**，其余状态为 `null`|

#### 枚举值

|属性|值|
|---|---|
|courseType|1 团课|
|courseType|2 精品课|
|courseType|3 私教课|
|courseType|4 特色课|
|status|1 已预约|
|status|2 已取消|
|status|3 已签到|
|status|4 排队中|
|status|5 排队失败|
