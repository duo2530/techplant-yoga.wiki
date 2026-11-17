---
title: 排课管理接口（管理端）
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

# 排课管理接口（管理端）

管理端排课维护接口：分页查询排课、查询详情、新增、修改、状态流转（上架／下架／取消）与物理删除，共 6 个接口。排课状态只能通过状态流转接口维护，新增时固定落「待上架」。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/schedule/controller/ScheduleAdminController.java`

Base URLs:

- 服务根地址（部署时确定）；下文接口路径均以 `/` 开头。

# Authentication

- HTTP Authentication, scheme: bearer

管理端接口需登录：类上无 `@Anonymous`，`SecurityConfig` 的 `anyRequest().authenticated()` 会拦截，请求头需带 `Authorization: Bearer <token>`（`token.header=Authorization`，前缀 `Bearer `）。**源码未体现具体权限串**：本类与方法上都没有 `@PreAuthorize` / `@RequiresPermissions`，登录即可访问。

未带 / 无效 token 时由 `AuthenticationEntryPointImpl` 返回 **HTTP 200 + 业务码 401**，`msg` 为「请求访问：/admin/schedules，认证失败，无法访问系统资源」。

# 排课管理

**通用约定**

| 项 | 值 |
| --- | --- |
| 基础路径 | `/admin/schedules` |
| 鉴权方式 | 需登录，请求头 `Authorization: Bearer <token>`；具体权限串源码未体现（详见 Authentication） |
| 响应包装类型 | 列表：`com.ruoyi.common.core.page.TableDataInfo`（`total` / `rows` / `code` / `msg`）；其余：`com.ruoyi.common.core.domain.AjaxResult`（`code` / `msg` / `data`） |
| 参数校验 | 类上 `@Validated`；`POST` / `PUT` 请求体为 `@Valid @RequestBody`；列表查询条件为 `@Valid ScheduleQuery`（数据绑定校验） |
| HTTP 状态码 | 业务异常统一由 `GlobalExceptionHandler` 转成 `AjaxResult`，**HTTP 状态码仍为 200**，错误码看响应体 `code`（400／404／409／500）；测试 `ScheduleAdminControllerTest` 断言 `status().isOk()` 且 `$.code` 为 400 |
| ID 序列化 | `JacksonConfig` 把 `com.techplant.yoga` 包内对象的 `id`、`*Id`（Long）序列化为**字符串**，本文示例中的 ID 均为字符串；请求体里的 ID 用 JSON 字符串或数字都能绑定到 `Long` |
| 数据模型口径 | 「返回结果」的数据模型列指向业务数据模型（`TableDataInfo.rows[]` 元素或 `AjaxResult.data`），示例代码块展示完整响应体 |

**接口总览**

| # | 功能 | 方法 | 路径 | 权限 |
| --- | --- | --- | --- | --- |
| 1 | 查询排课列表 | `GET` | `/admin/schedules` | 需登录（源码未体现权限串） |
| 2 | 查询排课详情 | `GET` | `/admin/schedules/{scheduleId}` | 需登录（源码未体现权限串） |
| 3 | 新增排课 | `POST` | `/admin/schedules` | 需登录（源码未体现权限串） |
| 4 | 修改排课 | `PUT` | `/admin/schedules/{scheduleId}` | 需登录（源码未体现权限串） |
| 5 | 排课状态流转（上架／下架／取消） | `PUT` | `/admin/schedules/{scheduleId}/status` | 需登录（源码未体现权限串） |
| 6 | 删除排课 | `DELETE` | `/admin/schedules/{scheduleId}` | 需登录（源码未体现权限串） |

<a id="opIdlistSchedules"></a>

## GET 查询排课列表

GET /admin/schedules

分页查询排课。日期区间筛派生列 `schedule_date`（不用 `start_time` 拼），名称字段按 ID 去重后批量补齐；结果按 `start_time DESC, id DESC` 排序（`ScheduleDaoImpl.selectPage` 实际实现）。

> 注意：controller 方法注释写「排序 start_time ASC, id ASC」，而 DAO 实现是 `orderByDesc(startTime)`、`orderByDesc(id)`。以 DAO 实际行为为准。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|storeId|query|integer(int64)|否|门店ID。传了才生效；`@Min(1)`「门店ID必须大于 0」|
|courseId|query|integer(int64)|否|课程ID。传了才生效；`@Min(1)`「课程ID必须大于 0」|
|courseType|query|integer(int32)|否|课种快照：1 团课、2 精品课、3 私教课、4 特色课；`@Min(1)` / `@Max(4)`「课程类型取值为 1~4」|
|coachId|query|integer(int64)|否|教练ID。传了才生效；`@Min(1)`「教练ID必须大于 0」|
|startDate|query|string(date)|否|起始日期（含），按 `schedule_date` 判定；`@DateTimeFormat(pattern = "yyyy-MM-dd")`，格式不合法由绑定失败返回 400「参数[startDate]格式非法」|
|endDate|query|string(date)|否|结束日期（含），按 `schedule_date` 判定；`@DateTimeFormat(pattern = "yyyy-MM-dd")`，格式不合法由绑定失败返回 400「参数[endDate]格式非法」|
|status|query|integer(int32)|否|状态：1 待上架、2 已上架、3 已取消；不传不限（「已结束」不作为筛选值）；`@Min(1)` / `@Max(3)`「排课状态取值为 1~3」|
|pageNum|query|integer(int32)|否|页码，从 1 开始，默认 1；`@Min(1)`「页码不能小于 1」|
|pageSize|query|integer(int32)|否|每页条数，默认 10，最大 100；`@Min(1)`「每页条数不能小于 1」/ `@Max(100)`「每页条数不能超过 100」|

> 返回示例

> 200 Response

```json
{
  "total": 1,
  "rows": [
    {
      "id": "1856739201475239001",
      "storeId": "1856739201475235901",
      "storeName": "徐汇店",
      "courseId": "1856739201475235801",
      "courseName": "哈他瑜伽",
      "courseType": 1,
      "courseTypeName": "团课",
      "coachId": "1856739201475237001",
      "coachName": "王老师",
      "classroomId": "1856739201475236001",
      "classroomName": "瑜伽团课大教室",
      "scheduleDate": "2026-10-03",
      "startTime": "2026-10-03 19:00:00",
      "endTime": "2026-10-03 20:00:00",
      "maxPersons": 20,
      "minPersons": 2,
      "queueLimit": 3,
      "queueStopMinutes": 110,
      "bookedPersons": 0,
      "status": 2,
      "statusText": "已上架",
      "finished": false
    }
  ],
  "code": 200,
  "msg": "查询成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功；`total` 为符合条件的总记录数，`rows` 为当前页数据（无数据时为 `[]`，不是 `null`）|[ScheduleListItemVO](#schemaschedulelistitemvo)|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|情形：未带 / 无效 token ｜ msg：`请求访问：/admin/schedules，认证失败，无法访问系统资源`（`AuthenticationEntryPointImpl`，HTTP 状态仍为 200）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：查询参数越界（如 `pageSize=101`） ｜ msg：对应字段校验消息，如「每页条数不能超过 100」|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：日期格式非法 ｜ msg：`参数[startDate]格式非法`（绑定失败）|None|

<a id="opIdgetSchedule"></a>

## GET 查询排课详情

GET /admin/schedules/{scheduleId}

查询单个排课详情，字段与列表项完全相同（`ScheduleDetailVO extends ScheduleListItemVO`，无新增字段）。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|scheduleId|path|integer(int64)|是|排课ID。源码未加校验注解；类型不匹配返回 400「参数[scheduleId]格式非法」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475239001",
    "storeId": "1856739201475235901",
    "storeName": "徐汇店",
    "courseId": "1856739201475235801",
    "courseName": "哈他瑜伽",
    "courseType": 1,
    "courseTypeName": "团课",
    "coachId": "1856739201475237001",
    "coachName": "王老师",
    "classroomId": "1856739201475236001",
    "classroomName": "瑜伽团课大教室",
    "scheduleDate": "2026-10-03",
    "startTime": "2026-10-03 19:00:00",
    "endTime": "2026-10-03 20:00:00",
    "maxPersons": 20,
    "minPersons": 2,
    "queueLimit": 3,
    "queueStopMinutes": 110,
    "bookedPersons": 0,
    "status": 2,
    "statusText": "已上架",
    "finished": false
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|操作成功；`data` 为排课详情|[ScheduleDetailVO](#schemascheduledetailvo)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：排课不存在或已被删除 ｜ msg：`排课不存在或已被删除`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`scheduleId` 不是数字 ｜ msg：`参数[scheduleId]格式非法`|None|

<a id="opIdcreateSchedule"></a>

## POST 新增排课

POST /admin/schedules

新增一条排课。服务端固定写入 `status=1`（待上架）、`bookedPersons=0`；课种快照从课程复制，`scheduleDate` 由 `startTime` 推导。**成功不返回新 ID**。

请求体**不含** `status`、`bookedPersons`、`courseType`、`scheduleDate`：状态走独立的状态流转接口，课种快照与上课日期由服务端推导。

> Body 请求参数

```json
{
  "storeId": "1856739201475235901",
  "courseId": "1856739201475235801",
  "coachId": "1856739201475237001",
  "classroomId": "1856739201475236001",
  "startTime": "2026-10-03 19:00:00",
  "endTime": "2026-10-03 20:00:00",
  "maxPersons": 20,
  "minPersons": 2,
  "queueLimit": 3,
  "queueStopMinutes": 110
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object|是|请求体（`ScheduleCreateDTO`），JSON 对象；字段见下方 `»` 行|
|» storeId|body|integer(int64)|是|门店ID。`@NotNull`「门店不能为空」；`@Min(1)`「门店ID必须大于 0」|
|» courseId|body|integer(int64)|是|课程ID。`@NotNull`「课程不能为空」；`@Min(1)`「课程ID必须大于 0」|
|» coachId|body|integer(int64)|是|教练ID。`@NotNull`「教练不能为空」；`@Min(1)`「教练ID必须大于 0」|
|» classroomId|body|integer(int64)|是|教室ID（归属门店必须与 `storeId` 一致）。`@NotNull`「教室不能为空」；`@Min(1)`「教室ID必须大于 0」|
|» startTime|body|string(date-time)|是|开始时间（含日期，与结束时间同一自然日）。`@NotNull`「开始时间不能为空」；`@JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")`|
|» endTime|body|string(date-time)|是|结束时间（晚于开始时间且同一自然日）。`@NotNull`「结束时间不能为空」；`@JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")`|
|» maxPersons|body|integer(int32)|是|最大人数（>0）。`@NotNull`「最大人数不能为空」；`>0` 由服务层校验|
|» minPersons|body|integer(int32)|是|最低开课人数（`1<=min<=max`；源码未体现默认值，必须传）。`@NotNull`「最低开课人数不能为空」；区间由服务层校验|
|» queueLimit|body|integer(int32)|是|排队上限（0～999，0 表示不开放排队）。`@NotNull`「排队上限不能为空」；`@Min(0)` / `@Max(999)`「排队上限取值为 0～999」|
|» queueStopMinutes|body|integer(int32)|是|停止排队时间：开课前多少分钟起不能再排队，也不再补位（0～1440）。`@NotNull`「停止排队时间不能为空」；`@Min(0)` / `@Max(1440)`「停止排队时间取值为 0～1440 分钟」|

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
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|操作成功；`data` 为 `null` 时不输出该键，不返回新排课 ID|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：请求体为空 / JSON 非法 ｜ msg：`请求体不能为空或格式非法`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：Bean Validation 失败 ｜ msg：上表对应注解消息（如「排队上限取值为 0～999」）|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：门店不存在或已删除 ｜ msg：`门店不存在或已被删除`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：课程不存在或已删除 ｜ msg：`课程不存在或已被删除`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：教练不存在或已删除 ｜ msg：`教练不存在或已被删除`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：教室不存在或已删除 ｜ msg：`教室不存在或已被删除`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：教室不属于该门店 ｜ msg：`所选教室不属于该门店`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：开始时间不早于结束时间，或跨天 ｜ msg：`开始时间必须早于结束时间且不能跨天`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：最大人数 <= 0 ｜ msg：`最大人数必须大于 0`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：最低开课人数不在 1～最大人数之间 ｜ msg：`最低开课人数必须在 1 与最大人数之间`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：上课日期不在今天起 14 天内（含今天） ｜ msg：`只能排今天起 14 天内的课`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：同门店同课程起止时间完全重复（已取消除外） ｜ msg：`该门店该课程在此时间已有排课`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：同教练时间区间相交（已取消除外） ｜ msg：`该教练在此时间段已有排课`|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|情形：落库失败 ｜ msg：`新增排课失败`|None|

<a id="opIdupdateSchedule"></a>

## PUT 修改排课

PUT /admin/schedules/{scheduleId}

全量修改排课，仅「待上架」状态可改。请求体字段与新增**完全相同**（`ScheduleUpdateDTO extends ScheduleCreateDTO`，无新增字段）；同样不含 `status`、`bookedPersons`、`courseType`、`scheduleDate`。更换课程时刷新课种快照，开始时间变化时刷新上课日期。

> Body 请求参数

```json
{
  "storeId": "1856739201475235901",
  "courseId": "1856739201475235801",
  "coachId": "1856739201475237001",
  "classroomId": "1856739201475236001",
  "startTime": "2026-10-03 19:00:00",
  "endTime": "2026-10-03 20:00:00",
  "maxPersons": 20,
  "minPersons": 2,
  "queueLimit": 3,
  "queueStopMinutes": 110
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|scheduleId|path|integer(int64)|是|排课ID。源码未加校验注解；类型不匹配返回 400「参数[scheduleId]格式非法」|
|body|body|object|是|请求体（`ScheduleUpdateDTO`），字段与「新增排课」的请求体字段表**逐项相同**；字段见下方 `»` 行|
|» storeId|body|integer(int64)|是|门店ID。`@NotNull`「门店不能为空」；`@Min(1)`「门店ID必须大于 0」|
|» courseId|body|integer(int64)|是|课程ID。`@NotNull`「课程不能为空」；`@Min(1)`「课程ID必须大于 0」|
|» coachId|body|integer(int64)|是|教练ID。`@NotNull`「教练不能为空」；`@Min(1)`「教练ID必须大于 0」|
|» classroomId|body|integer(int64)|是|教室ID（归属门店必须与 `storeId` 一致）。`@NotNull`「教室不能为空」；`@Min(1)`「教室ID必须大于 0」|
|» startTime|body|string(date-time)|是|开始时间（含日期，与结束时间同一自然日）。`@NotNull`「开始时间不能为空」；`@JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")`|
|» endTime|body|string(date-time)|是|结束时间（晚于开始时间且同一自然日）。`@NotNull`「结束时间不能为空」；`@JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")`|
|» maxPersons|body|integer(int32)|是|最大人数（>0）。`@NotNull`「最大人数不能为空」；`>0` 由服务层校验|
|» minPersons|body|integer(int32)|是|最低开课人数（`1<=min<=max`；源码未体现默认值，必须传）。`@NotNull`「最低开课人数不能为空」；区间由服务层校验|
|» queueLimit|body|integer(int32)|是|排队上限（0～999，0 表示不开放排队）。`@NotNull`「排队上限不能为空」；`@Min(0)` / `@Max(999)`「排队上限取值为 0～999」|
|» queueStopMinutes|body|integer(int32)|是|停止排队时间：开课前多少分钟起不能再排队，也不再补位（0～1440）。`@NotNull`「停止排队时间不能为空」；`@Min(0)` / `@Max(1440)`「停止排队时间取值为 0～1440 分钟」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475239001",
    "storeId": "1856739201475235901",
    "storeName": "徐汇店",
    "courseId": "1856739201475235801",
    "courseName": "哈他瑜伽",
    "courseType": 1,
    "courseTypeName": "团课",
    "coachId": "1856739201475237001",
    "coachName": "王老师",
    "classroomId": "1856739201475236001",
    "classroomName": "瑜伽团课大教室",
    "scheduleDate": "2026-10-03",
    "startTime": "2026-10-03 19:00:00",
    "endTime": "2026-10-03 20:00:00",
    "maxPersons": 20,
    "minPersons": 2,
    "queueLimit": 3,
    "queueStopMinutes": 110,
    "bookedPersons": 0,
    "status": 1,
    "statusText": "待上架",
    "finished": false
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|操作成功；`data` 为更新后的排课详情|[ScheduleDetailVO](#schemascheduledetailvo)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：排课不存在或已被删除 ｜ msg：`排课不存在或已被删除`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：排课不是「待上架」 ｜ msg：`已上架／已取消／已结束的排课不可修改，请先下架`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：请求体为空 / JSON 非法 ｜ msg：`请求体不能为空或格式非法`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：Bean Validation 失败 ｜ msg：与新增相同的注解消息|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：门店／课程／教练／教室不存在 ｜ msg：同新增接口的对应消息|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：教室不属于该门店 ｜ msg：`所选教室不属于该门店`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：时间范围、人数、14 天窗口、同时段重复、教练冲突 ｜ msg：同新增接口的对应消息（冲突判定排除自身 `scheduleId`）|None|

<a id="opIdchangeScheduleStatus"></a>

## PUT 排课状态流转（上架／下架／取消）

PUT /admin/schedules/{scheduleId}/status

唯一的状态变更入口，合法性校验与幂等都在 `ScheduleService.changeStatus` 内收口。合法流转只有 `1→2`（上架）、`2→1`（下架）、`2→3`（取消）；目标状态等于当前状态按成功处理。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|scheduleId|path|integer(int64)|是|排课ID。源码未加校验注解|
|status|query|integer(int32)|是|目标状态：2 上架、1 下架、3 取消。缺参返回 400「参数[status]不能为空」；取值必须为 1~3，否则 400「排课状态取值为 1~3」|

示例：`PUT /admin/schedules/1856739201475239001/status?status=2`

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
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|操作成功；无 `data`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：缺少 `status` 查询参数 ｜ msg：`参数[status]不能为空`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`status` 不在 1~3 ｜ msg：`排课状态取值为 1~3`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：排课不存在或已被删除 ｜ msg：`排课不存在或已被删除`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：已取消 / 已结束 / 非法流转 ｜ msg：见下方「状态流转规则」表|None|

#### 状态流转规则

|当前状态|目标状态|结果|
|---|---|---|
|1 待上架|2 已上架|成功（上架）|
|2 已上架|1 待上架|成功（下架）|
|2 已上架|3 已取消|成功（取消）|
|任意|与当前相同（1→1、2→2）|幂等成功，返回 200|
|3 已取消|任意|409 `已取消的排课不可再变更状态`|
|2 已上架且已结束（`endTime<=当前时间`）|任意|409 `已结束的排课不可再变更状态`|
|其他非法流转（如 1→3）|—|409 `当前状态不允许该操作`|

<a id="opIddeleteSchedule"></a>

## DELETE 删除排课

DELETE /admin/schedules/{scheduleId}

物理删除排课（`t_schedule` 无 `deleted` 列、无 `@TableLogic`），**仅「待上架」可删**；已上架须先下架，已取消与已结束是终态。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|scheduleId|path|integer(int64)|是|排课ID。源码未加校验注解|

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
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|操作成功；无 `data`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：排课不存在或已被删除 ｜ msg：`排课不存在或已被删除`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：已结束（`endTime<=当前时间`） ｜ msg：`已结束的排课不可删除`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：已上架 ｜ msg：`已上架的排课须先下架才能删除`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：已取消 ｜ msg：`已取消的排课不可删除`|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|情形：状态码异常（理论不可达） ｜ msg：`当前状态不允许该操作`|None|

# 数据模型

<h2 id="tocS_ScheduleListItemVO">ScheduleListItemVO</h2>

<a id="schemaschedulelistitemvo"></a>
<a id="schema_ScheduleListItemVO"></a>
<a id="tocSschedulelistitemvo"></a>
<a id="tocsschedulelistitemvo"></a>

```json
{
  "id": "1856739201475239001",
  "storeId": "1856739201475235901",
  "storeName": "徐汇店",
  "courseId": "1856739201475235801",
  "courseName": "哈他瑜伽",
  "courseType": 1,
  "courseTypeName": "团课",
  "coachId": "1856739201475237001",
  "coachName": "王老师",
  "classroomId": "1856739201475236001",
  "classroomName": "瑜伽团课大教室",
  "scheduleDate": "2026-10-03",
  "startTime": "2026-10-03 19:00:00",
  "endTime": "2026-10-03 20:00:00",
  "maxPersons": 20,
  "minPersons": 2,
  "queueLimit": 3,
  "queueStopMinutes": 110,
  "bookedPersons": 0,
  "status": 2,
  "statusText": "已上架",
  "finished": false
}
```

排课列表项，对应 `TableDataInfo.rows[]` 元素。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|false|none||排课ID（雪花ID，Long 序列化为字符串）|
|storeId|string|false|none||门店ID|
|storeName|string|false|none||门店名称；门店已删除时为空字符串|
|courseId|string|false|none||课程ID|
|courseName|string|false|none||课程名称；课程已删除时为空字符串|
|courseType|integer(int32)|false|none||课种快照：1团课 2精品课 3私教课 4特色课|
|courseTypeName|string|false|none||课种名称（按快照码翻译，非法码为空字符串）|
|coachId|string|false|none||教练ID|
|coachName|string|false|none||教练姓名；教练已删除时为空字符串|
|classroomId|string|false|none||教室ID|
|classroomName|string|false|none||教室名称；教室已删除时为空字符串|
|scheduleDate|string(date)|false|none||上课日期（由开始时间推导，`yyyy-MM-dd`）|
|startTime|string(date-time)|false|none||开始时间（`yyyy-MM-dd HH:mm:ss`）|
|endTime|string(date-time)|false|none||结束时间（`yyyy-MM-dd HH:mm:ss`）|
|maxPersons|integer(int32)|false|none||最大人数|
|minPersons|integer(int32)|false|none||最低开课人数|
|queueLimit|integer(int32)|false|none||排队上限（0 表示不开放排队）|
|queueStopMinutes|integer(int32)|false|none||停止排队时间：开课前多少分钟起不能再排队，也不再补位|
|bookedPersons|integer(int32)|false|none||已预约人数|
|status|integer(int32)|false|none||落库状态：1待上架 2已上架 3已取消|
|statusText|string|false|none||展示文案：待上架／已上架／已取消／已结束|
|finished|boolean|false|none||是否已结束（`status=2` 且 `endTime<=当前时间`）|

#### 枚举值

|属性|值|
|---|---|
|courseType|1 团课|
|courseType|2 精品课|
|courseType|3 私教课|
|courseType|4 特色课|
|status|1 待上架|
|status|2 已上架|
|status|3 已取消|

<h2 id="tocS_ScheduleDetailVO">ScheduleDetailVO</h2>

<a id="schemascheduledetailvo"></a>
<a id="schema_ScheduleDetailVO"></a>
<a id="tocSscheduledetailvo"></a>
<a id="tocsscheduledetailvo"></a>

```json
{
  "id": "1856739201475239001",
  "storeId": "1856739201475235901",
  "storeName": "徐汇店",
  "courseId": "1856739201475235801",
  "courseName": "哈他瑜伽",
  "courseType": 1,
  "courseTypeName": "团课",
  "coachId": "1856739201475237001",
  "coachName": "王老师",
  "classroomId": "1856739201475236001",
  "classroomName": "瑜伽团课大教室",
  "scheduleDate": "2026-10-03",
  "startTime": "2026-10-03 19:00:00",
  "endTime": "2026-10-03 20:00:00",
  "maxPersons": 20,
  "minPersons": 2,
  "queueLimit": 3,
  "queueStopMinutes": 110,
  "bookedPersons": 0,
  "status": 2,
  "statusText": "已上架",
  "finished": false
}
```

排课详情，对应 `AjaxResult.data`；字段与 `ScheduleListItemVO` 完全相同（`ScheduleDetailVO extends ScheduleListItemVO`，无新增字段）。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|false|none||排课ID（雪花ID，Long 序列化为字符串）|
|storeId|string|false|none||门店ID|
|storeName|string|false|none||门店名称；门店已删除时为空字符串|
|courseId|string|false|none||课程ID|
|courseName|string|false|none||课程名称；课程已删除时为空字符串|
|courseType|integer(int32)|false|none||课种快照：1团课 2精品课 3私教课 4特色课|
|courseTypeName|string|false|none||课种名称（按快照码翻译，非法码为空字符串）|
|coachId|string|false|none||教练ID|
|coachName|string|false|none||教练姓名；教练已删除时为空字符串|
|classroomId|string|false|none||教室ID|
|classroomName|string|false|none||教室名称；教室已删除时为空字符串|
|scheduleDate|string(date)|false|none||上课日期（由开始时间推导，`yyyy-MM-dd`）|
|startTime|string(date-time)|false|none||开始时间（`yyyy-MM-dd HH:mm:ss`）|
|endTime|string(date-time)|false|none||结束时间（`yyyy-MM-dd HH:mm:ss`）|
|maxPersons|integer(int32)|false|none||最大人数|
|minPersons|integer(int32)|false|none||最低开课人数|
|queueLimit|integer(int32)|false|none||排队上限（0 表示不开放排队）|
|queueStopMinutes|integer(int32)|false|none||停止排队时间：开课前多少分钟起不能再排队，也不再补位|
|bookedPersons|integer(int32)|false|none||已预约人数|
|status|integer(int32)|false|none||落库状态：1待上架 2已上架 3已取消|
|statusText|string|false|none||展示文案：待上架／已上架／已取消／已结束|
|finished|boolean|false|none||是否已结束（`status=2` 且 `endTime<=当前时间`）|
