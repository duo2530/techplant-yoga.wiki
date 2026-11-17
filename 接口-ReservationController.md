---
title: 预约管理接口（管理端）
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

# 预约管理接口（管理端）

管理端预约查询接口，共 1 个：分页查询预约记录。该接口同时是「按排课查报名名单」的入口（传 `scheduleId` 即可），不传 `status` 时**默认包含已取消记录**（`ReservationController.list` 的注释与 `ReservationMapper.xml` 的 `selectAdminPage` 均未排除任何状态）。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/reservation/controller/ReservationController.java`

Base URLs:

- 服务根地址（部署时确定）；下文接口路径均以 `/` 开头。

# Authentication

- HTTP Authentication, scheme: bearer

管理端接口需登录（管理端框架链）：类上无 `@Anonymous`、无 `@PreAuthorize`，`/admin/**` 落到 `ruoyi-framework` 的 `SecurityConfig` 的 `anyRequest().authenticated()`；请求头 `Authorization: Bearer <token>`（`token.header=Authorization`，前缀常量 `Constants.TOKEN_PREFIX = "Bearer "`）。**具体权限串源码未体现**：本类与方法上都没有 `@PreAuthorize` / `@RequiresPermissions`，登录即可访问。

未登录 / 登录态失效时返回 **HTTP 200 + 业务码 401**，`msg` 为「请求访问：/admin/reservations，认证失败，无法访问系统资源」。

# 预约管理

**通用约定**

| 项 | 值 |
| --- | --- |
| 基础路径 | `/admin/reservations` |
| 鉴权方式 | 需登录，请求头 `Authorization: Bearer <token>`；具体权限串源码未体现（详见 Authentication） |
| 响应包装类型 | `com.ruoyi.common.core.page.TableDataInfo`（`total` / `rows` / `code` / `msg`） |
| 参数校验 | 类上 `@Validated`，查询对象为 `@Valid ReservationAdminQuery`（数据绑定校验）；服务层 `ReservationServiceImpl.validateAdminQuery` 再校验一次状态、卡类型、日期区间与四个可空 ID |
| HTTP 状态码 | 业务异常统一由 `GlobalExceptionHandler` 转成 `AjaxResult`，**HTTP 状态码仍为 200**，错误码看响应体 `code`（400／401／500）。`ReservationControllerTest` 断言 `status().isOk()` 且 `$.code` 为 400 |
| ID 序列化 | `JacksonConfig.BusinessIdToStringModule` 把 `com.techplant.yoga` 包内对象的 `id`、`*Id`（Long）序列化为**字符串**；`TableDataInfo` 的 `code` / `total` 仍是数字 |
| 时间格式 | `startTime` / `endTime` / `reservationTime` / `cancelTime` / `checkInTime` 带 `@JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")`；`scheduleDate` 是字符串 `yyyy-MM-dd` |
| 排序 | DAO 固定 `ORDER BY r.reservation_time DESC, r.id DESC`（最新预约在前），不提供排序参数 |
| 门店范围 | 不限制登录管理员的门店：查询条件里没有任何「当前门店」概念，只有传 `storeId` 才按门店过滤 |
| 接口数 | 1（`@GetMapping` 方法数 1） |
| 数据模型口径 | 「返回结果」的数据模型列指向 `TableDataInfo.rows[]` 元素，示例代码块展示完整响应体 |

**状态口径：落库状态与展示状态**

预约状态码来自 `ReservationStatusEnum`：1 已预约、2 已取消、3 已签到、4 排队中、5 排队失败。

响应里的 `status` / `statusText` 以及 `status` 筛选条件用的是**展示状态**（`ReservationStatusEnum.displayOf`）：落库为 4（排队中）的记录，在排课已删除、排课不再是「已上架」，或已过该排课的「停止排队时间」时，展示为 5（排队失败）——这种降级只影响展示与筛选，**不写库**。

**接口总览**

| # | 功能 | 方法 | 路径 | 权限 |
| --- | --- | --- | --- | --- |
| 1 | 查询预约列表（含按排课查报名名单） | `GET` | `/admin/reservations` | 需登录（源码未体现权限串） |

<a id="opIdlistReservations"></a>

## GET 查询预约列表

GET /admin/reservations

分页查询预约记录。筛选条件全部由 `ReservationAdminQuery` 承载，分页与筛选在 SQL 里完成（`ReservationMapper.selectAdminPage` 会 `LEFT JOIN t_schedule` 与 `t_member_card` 判断门店／课程／卡类型），课程、教练、门店、教室、会员、会员卡的展示字段再由服务层批量补齐。

`status` 的筛选语义（`ReservationMapper.xml`，与展示状态一致）：

- `4`：落库 `status = 4` 且排课仍为 `status = 2`（已上架）且 `start_time >= now + queue_stop_minutes 分钟`；
- `5`：落库 `status = 5`，或落库 `4` 但排课已删除／不再上架／已过停止排队时间；
- 其他值：直接 `r.status = ?`。

> 分页参数**没有默认值**：`pageNum` / `pageSize` 是 `@NotNull`，不传即 400（`ReservationAdminQuery` 未继承 RuoYi 的分页基类，也不读取 `pageNum`/`pageSize` 的框架默认值）。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|storeId|query|integer(int64)|否|门店ID，按排课的 `store_id` 过滤；排课已删除的记录不命中。无注解；服务层 `requirePositiveIdOrNull` 要求正整数，否则 400「门店ID格式非法」|
|courseId|query|integer(int64)|否|课程ID，按排课的 `course_id` 过滤；排课已删除的记录不命中。无注解；服务层要求正整数，否则 400「课程ID格式非法」|
|scheduleId|query|integer(int64)|否|排课ID，按预约的 `schedule_id` 过滤；「按排课查报名名单」用它。无注解；服务层要求正整数，否则 400「排课ID格式非法」|
|memberId|query|integer(int64)|否|会员ID，按预约的 `member_id` 过滤。无注解；服务层要求正整数，否则 400「会员ID格式非法」|
|status|query|integer(int32)|否|预约状态：1 已预约、2 已取消、3 已签到、4 排队中、5 排队失败；不传为全部（含已取消）。4／5 按**展示状态**过滤，见上方说明。`@Min(1)` / `@Max(5)`「预约状态取值为 1～5」；服务层 `ReservationStatusEnum.of` 再校验一次，非法返回 400 同一文案|
|cardType|query|integer(int32)|否|关联会员卡类型：1 次数卡、2 年卡，按 `t_member_card.card_type` 过滤；会员卡已删除的记录不命中。`@Min(1)` / `@Max(2)`「卡类型取值为 1 或 2」；服务层 `MemberCardTypeEnum.of` 再校验一次|
|startDate|query|string(date)|否|起始日期（含），按**预约的 `start_time` 快照**判定，等价于 `start_time >= startDate 00:00:00`。`@DateTimeFormat(pattern = "yyyy-MM-dd")`；格式非法由绑定失败返回 400「参数[startDate]格式非法」；日期区间倒置由服务层返回 400「结束日期不能早于起始日期」|
|endDate|query|string(date)|否|结束日期（含），等价于 `start_time < (endDate + 1 天) 00:00:00`。`@DateTimeFormat(pattern = "yyyy-MM-dd")`；格式非法由绑定失败返回 400「参数[endDate]格式非法」；日期区间倒置由服务层返回 400「结束日期不能早于起始日期」|
|pageNum|query|integer(int32)|是|页码，从 1 开始。`@NotNull`「页码不能为空」；`@Min(1)`「页码不能小于 1」|
|pageSize|query|integer(int32)|是|每页条数，1～100。`@NotNull`「每页条数不能为空」；`@Min(1)`「每页条数不能小于 1」；`@Max(100)`「每页条数不能超过 100」|

示例：`GET /admin/reservations?scheduleId=1856739201475239001&pageNum=1&pageSize=10`

> 返回示例

> 200 Response

```json
{
  "total": 2,
  "rows": [
    {
      "id": "1856739201475240001",
      "scheduleId": "1856739201475239001",
      "courseId": "1856739201475238001",
      "courseName": "哈他瑜伽",
      "courseCoverUrl": "https://cdn.example.com/course/5.jpg",
      "courseType": 1,
      "courseTypeName": "团课",
      "difficulty": 2,
      "coachName": "林教练",
      "storeId": "1856739201475235901",
      "storeName": "徐汇店",
      "storeAddress": "漕溪北路 88 号",
      "classroomName": "瑜伽团课大教室",
      "scheduleDate": "2026-10-15",
      "startTime": "2026-10-15 10:00:00",
      "endTime": "2026-10-15 11:00:00",
      "durationMinutes": 60,
      "persons": 2,
      "memberCardId": "1856739201475235912",
      "cardName": "瑜伽团课次卡",
      "cardType": 1,
      "cardTypeText": "次数卡",
      "deductTimes": 2,
      "status": 1,
      "statusText": "已预约",
      "scheduleStatus": 2,
      "scheduleStatusText": "已上架",
      "reservationTime": "2026-10-14 09:30:00",
      "cancelTime": null,
      "cancelReason": null,
      "checkInTime": null,
      "memberId": "1856739201475235902",
      "memberName": "张小明",
      "memberPhone": "13800138000",
      "cardNo": "202610140001100000",
      "coachId": "1856739201475237001",
      "classroomId": "1856739201475236001"
    },
    {
      "id": "1856739201475240002",
      "scheduleId": "1856739201475239001",
      "courseId": "1856739201475238001",
      "courseName": "哈他瑜伽",
      "courseCoverUrl": "https://cdn.example.com/course/5.jpg",
      "courseType": 1,
      "courseTypeName": "团课",
      "difficulty": 2,
      "coachName": "林教练",
      "storeId": "1856739201475235901",
      "storeName": "徐汇店",
      "storeAddress": "漕溪北路 88 号",
      "classroomName": "瑜伽团课大教室",
      "scheduleDate": "2026-10-15",
      "startTime": "2026-10-15 10:00:00",
      "endTime": "2026-10-15 11:00:00",
      "durationMinutes": 60,
      "persons": 2,
      "memberCardId": "1856739201475235912",
      "cardName": "瑜伽团课次卡",
      "cardType": 1,
      "cardTypeText": "次数卡",
      "deductTimes": 0,
      "status": 2,
      "statusText": "已取消",
      "scheduleStatus": 2,
      "scheduleStatusText": "已上架",
      "reservationTime": "2026-10-14 09:25:00",
      "cancelTime": "2026-10-14 09:26:00",
      "cancelReason": 1,
      "checkInTime": null,
      "memberId": "1856739201475235902",
      "memberName": "张小明",
      "memberPhone": "13800138000",
      "cardNo": "202610140001100000",
      "coachId": "1856739201475237001",
      "classroomId": "1856739201475236001"
    }
  ],
  "code": 200,
  "msg": "查询成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功；`total` 为符合条件的总记录数（页码超出范围时 `total` 仍为总数、`rows` 为 `[]`），`rows` 为当前页数据|[ReservationAdminItemVO](#schemareservationadminitemvo)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：缺少 `pageNum` / `pageSize` ｜ msg：`页码不能为空`／`每页条数不能为空`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`pageNum < 1`、`pageSize < 1` 或 `pageSize > 100` ｜ msg：`页码不能小于 1`／`每页条数不能小于 1`／`每页条数不能超过 100`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`status` 不在 1～5 ｜ msg：`预约状态取值为 1～5`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`cardType` 不在 1～2 ｜ msg：`卡类型取值为 1 或 2`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`startDate` / `endDate` 不是 `yyyy-MM-dd` ｜ msg：`参数[startDate]格式非法`／`参数[endDate]格式非法`（`BindException` 绑定失败分支）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`startDate > endDate` ｜ msg：`结束日期不能早于起始日期`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`storeId` / `courseId` / `scheduleId` / `memberId` 不是正整数 ｜ msg：`门店ID格式非法`／`课程ID格式非法`／`排课ID格式非法`／`会员ID格式非法`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`status` / `cardType` / `pageNum` / `pageSize` 不是数字 ｜ msg：`参数[status]格式非法` 等（查询对象绑定失败的 `BindException` 分支）|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|情形：未登录 / 登录态失效 ｜ msg：`请求访问：/admin/reservations，认证失败，无法访问系统资源`（`AuthenticationEntryPointImpl`，HTTP 200）|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|情形：未预期异常 ｜ msg：`AjaxResult.error(e.getMessage())`，文案取决于异常；源码未体现固定文案|None|

# 数据模型

<h2 id="tocS_ReservationAdminItemVO">ReservationAdminItemVO</h2>

<a id="schemareservationadminitemvo"></a>
<a id="schema_ReservationAdminItemVO"></a>
<a id="tocSreservationadminitemvo"></a>
<a id="tocsreservationadminitemvo"></a>

```json
{
  "id": "1856739201475240001",
  "scheduleId": "1856739201475239001",
  "courseId": "1856739201475238001",
  "courseName": "哈他瑜伽",
  "courseCoverUrl": "https://cdn.example.com/course/5.jpg",
  "courseType": 1,
  "courseTypeName": "团课",
  "difficulty": 2,
  "coachName": "林教练",
  "storeId": "1856739201475235901",
  "storeName": "徐汇店",
  "storeAddress": "漕溪北路 88 号",
  "classroomName": "瑜伽团课大教室",
  "scheduleDate": "2026-10-15",
  "startTime": "2026-10-15 10:00:00",
  "endTime": "2026-10-15 11:00:00",
  "durationMinutes": 60,
  "persons": 2,
  "memberCardId": "1856739201475235912",
  "cardName": "瑜伽团课次卡",
  "cardType": 1,
  "cardTypeText": "次数卡",
  "deductTimes": 2,
  "status": 1,
  "statusText": "已预约",
  "scheduleStatus": 2,
  "scheduleStatusText": "已上架",
  "reservationTime": "2026-10-14 09:30:00",
  "cancelTime": null,
  "cancelReason": null,
  "checkInTime": null,
  "memberId": "1856739201475235902",
  "memberName": "张小明",
  "memberPhone": "13800138000",
  "cardNo": "202610140001100000",
  "coachId": "1856739201475237001",
  "classroomId": "1856739201475236001"
}
```

管理端预约列表项，对应 `TableDataInfo.rows[]` 元素。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|false|none||预约ID（雪花ID，Long 序列化为字符串）|
|scheduleId|string|false|none||排课ID（取预约自身的 `schedule_id`，排课已删除也有值）|
|courseId|string|false|none||关联排课的课程ID；排课已删除时为 `null`|
|courseName|string|false|none||课程名称（实时取课程）；课程已删除或排课已删除时为 `null`|
|courseCoverUrl|string|false|none||课程封面URL（实时取课程）；课程缺失时为 `null`|
|courseType|integer(int32)|false|none||排课课种快照：1 团课、2 精品课、3 私教课、4 特色课；排课已删除时为 `null`|
|courseTypeName|string|false|none||课种名称（`CourseTypeEnum.nameOf`）；课种码非法或排课已删除时为 `null`|
|difficulty|integer(int32)|false|none||课程难度 1～5（实时取课程）；课程缺失时为 `null`|
|coachName|string|false|none||教练姓名；教练已删除或排课已删除时为 `null`|
|storeId|string|false|none||排课门店ID；排课已删除时为 `null`|
|storeName|string|false|none||门店名称（实时取门店）；门店缺失时为 `null`|
|storeAddress|string|false|none||门店地址（实时取门店）；门店缺失时为 `null`|
|classroomName|string|false|none||教室名称；教室缺失或排课已删除时为 `null`|
|scheduleDate|string|false|none||上课日期，由预约的 `start_time` 生成 `yyyy-MM-dd`；`start_time` 为 `null` 时为空字符串 `""`|
|startTime|string(date-time)|false|none||上课开始时间（预约时的排课快照，`yyyy-MM-dd HH:mm:ss`）|
|endTime|string(date-time)|false|none||上课结束时间（预约时的排课快照，`yyyy-MM-dd HH:mm:ss`）|
|durationMinutes|integer(int32)|false|none||`endTime - startTime` 的整分钟数；任一快照为 `null` 时为 `null`|
|persons|integer(int32)|false|none||原预约人数|
|memberCardId|string|false|none||结算会员卡ID|
|cardName|string|false|none||会员卡名称；会员卡已删除时为 `null`|
|cardType|integer(int32)|false|none||会员卡类型：1 次数卡、2 年卡；会员卡已删除时为 `null`|
|cardTypeText|string|false|none||卡类型文案「次数卡」／「年卡」（`MemberCardTypeEnum.nameOf`）；卡类型码非法或卡已删除时为 `null`|
|deductTimes|integer(int32)|false|none||该预约的实际扣次（取扣次流水 `change_times` 的绝对值）；返次后流水仍在，字段不会归零；从未扣次（年卡、排队中／排队失败、取消前未扣次）为 `0`|
|status|integer(int32)|false|none||展示状态：1 已预约、2 已取消、3 已签到、4 排队中、5 排队失败|
|statusText|string|false|none||展示状态文案；状态码非法时为空字符串 `""`|
|scheduleStatus|integer(int32)|false|none||排课落库状态：1 待上架、2 已上架、3 已取消；排课已删除时为 `null`|
|scheduleStatusText|string|false|none||排课状态文案：待上架／已上架／已取消／已结束（`status=2` 且 `end_time <= now` 时推导为「已结束」）；排课存在但状态码非法时为空字符串 `""`，排课已删除时为 `null`|
|reservationTime|string(date-time)|false|none||预约成功时间（`yyyy-MM-dd HH:mm:ss`）；排队中记录为排队时间|
|cancelTime|string(date-time)|false|none||取消时间（`yyyy-MM-dd HH:mm:ss`），未取消为 `null`|
|cancelReason|integer(int32)|false|none||取消原因：1 会员主动取消、2 排课取消，未取消为 `null`|
|checkInTime|string(date-time)|false|none||签到时间（`yyyy-MM-dd HH:mm:ss`），未签到为 `null`|
|memberId|string|false|none||预约会员ID|
|memberName|string|false|none||会员姓名；会员已删除时为 `null`|
|memberPhone|string|false|none||会员手机号；会员已删除时为 `null`|
|cardNo|string|false|none||会员卡卡号；会员卡已删除时为 `null`|
|coachId|string|false|none||排课教练ID；排课已删除时为 `null`|
|classroomId|string|false|none||排课教室ID；排课已删除时为 `null`|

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
|scheduleStatus|1 待上架|
|scheduleStatus|2 已上架|
|scheduleStatus|3 已取消|
|cardType|1 次数卡|
|cardType|2 年卡|
|cancelReason|1 会员主动取消|
|cancelReason|2 排课取消|
