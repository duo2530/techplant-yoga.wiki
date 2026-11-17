---
title: 教练排课接口（用户端）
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

# 教练排课接口（用户端）

用户端教练排课查询：按当前门店、所选教练与课种，分页返回近期（今天起 14 天，含今天）的排课卡片，共 1 个接口。免登录只读，日期窗口由服务端计算，客户端不传日期。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/schedule/controller/CoachSchedulePublicController.java`

Base URLs:

- 服务根地址（部署时确定）；下文接口路径均以 `/` 开头。

# Authentication

- HTTP Authentication, scheme: none

本控制器接口公开：类上标注 `@Anonymous`，`PermitAllUrlProperties` 会把这些路径注册为 `permitAll`（路径变量替换为 `*`），免登录、不需要 `Authorization` 头。

# 教练排课

**通用约定**

| 项 | 值 |
| --- | --- |
| 基础路径 | `/api/coaches/{coachId}/schedules` |
| 鉴权方式 | 公开（类上 `@Anonymous`，`permitAll`） |
| 响应包装类型 | `com.ruoyi.common.core.page.TableDataInfo`（`total` / `rows` / `code` / `msg`） |
| 参数校验 | 查询条件为 `@Valid CoachScheduleQuery`（数据绑定校验）；类上**没有** `@Validated`（与 `ScheduleAdminController`、`SchedulePublicController` 的差异），服务层 `validateCoachScheduleQuery` 会按同一口径再校验一次 |
| HTTP 状态码 | 业务异常统一由 `GlobalExceptionHandler` 转成 `AjaxResult`，**HTTP 状态码仍为 200**，错误码看响应体 `code`（400／404） |
| ID 序列化 | `JacksonConfig` 把 `com.techplant.yoga` 包内对象的 `id`、`*Id`（Long）序列化为**字符串** |
| 可见性口径 | 只暴露 `status <> 1`（非待上架）的排课，复用用户端公开可见性、卡片装配与 `bookable` 推导 |
| 数据模型口径 | 「返回结果」的数据模型列指向 `TableDataInfo.rows[]` 元素，示例代码块展示完整响应体 |

**接口总览**

| # | 功能 | 方法 | 路径 | 权限 |
| --- | --- | --- | --- | --- |
| 1 | 查询教练排课列表 | `GET` | `/api/coaches/{coachId}/schedules` | 公开（`@Anonymous`） |

<a id="opIdlistCoachSchedules"></a>

## GET 查询教练排课列表

GET /api/coaches/{coachId}/schedules

当前门店、所选教练与课种的近期排课：固定窗口为今天起 14 天（含今天），按 `start_time ASC, id ASC` 分页。客户端不传日期：窗口固定为 `schedule_date` 落在 `[今天, 今天+13]`。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|coachId|path|integer(int64)|是|教练ID。源码未加校验注解；教练不存在由服务层返回 404|
|storeId|query|integer(int64)|是|当前门店ID；`@NotNull`「门店ID不能为空」；服务层再校验一次，返回 400「门店ID不能为空」|
|courseType|query|integer(int32)|是|课种 Tab：1 团课、2 精品课、3 私教课、4 特色课；`@NotNull`「课程类型不能为空」；`@Min(1)` / `@Max(4)`「课程类型取值为 1~4」；服务层再校验，非法返回 400「课程类型取值为 1~4」|
|pageNum|query|integer(int32)|否|页码，从 1 开始，默认 1；`@Min(1)`「页码不能小于 1」；服务层再校验，返回 400「页码不能小于 1」|
|pageSize|query|integer(int32)|否|每页条数，默认 10，最大 100；`@Min(1)`「每页条数不能小于 1」/ `@Max(100)`「每页条数不能超过 100」；服务层再校验，返回 400「每页条数必须在 1~100 之间」|

示例：`GET /api/coaches/1856739201475237001/schedules?storeId=1856739201475235901&courseType=1&pageNum=1&pageSize=10`

> 返回示例

> 200 Response

```json
{
  "total": 1,
  "rows": [
    {
      "id": "1856739201475239001",
      "courseName": "哈他瑜伽",
      "courseCoverUrl": "https://cdn.example.com/course/5.jpg",
      "courseType": 1,
      "courseTypeName": "团课",
      "difficulty": 2,
      "scheduleDate": "2026-10-03",
      "startTime": "2026-10-03 19:00:00",
      "endTime": "2026-10-03 20:00:00",
      "coachName": "王老师",
      "storeId": "1856739201475235901",
      "storeName": "徐汇店",
      "classroomName": "瑜伽团课大教室",
      "maxPersons": 20,
      "bookedPersons": 0,
      "remainingPlaces": 20,
      "status": 2,
      "statusText": "可约",
      "bookable": true,
      "queueable": false
    }
  ],
  "code": 200,
  "msg": "查询成功"
}
```

### 返回结果

服务层校验顺序：先查教练（404），再校验查询条件（400），最后查门店（404）。

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功；`total` 为总数、`rows` 为当前页数据（空结果返回 `[]`，不是 `null`）|[ScheduleCardVO](#schemaschedulecardvo)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：教练不存在或已删除 ｜ msg：`教练不存在或已被删除`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：缺少或不合法的 `storeId` / `courseType` / `pageNum` / `pageSize`（Bean Validation） ｜ msg：对应注解消息，如「门店ID不能为空」「每页条数不能超过 100」|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：服务层二次校验：`storeId` / `courseType` 为空或越界、页码或每页条数越界 ｜ msg：`门店ID不能为空`／`课程类型不能为空`／`课程类型取值为 1~4`／`页码不能小于 1`／`每页条数必须在 1~100 之间`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：门店不存在或已删除 ｜ msg：`门店不存在或已被删除`|None|

# 数据模型

<h2 id="tocS_ScheduleCardVO">ScheduleCardVO</h2>

<a id="schemaschedulecardvo"></a>
<a id="schema_ScheduleCardVO"></a>
<a id="tocSschedulecardvo"></a>
<a id="tocsschedulecardvo"></a>

```json
{
  "id": "1856739201475239001",
  "courseName": "哈他瑜伽",
  "courseCoverUrl": "https://cdn.example.com/course/5.jpg",
  "courseType": 1,
  "courseTypeName": "团课",
  "difficulty": 2,
  "scheduleDate": "2026-10-03",
  "startTime": "2026-10-03 19:00:00",
  "endTime": "2026-10-03 20:00:00",
  "coachName": "王老师",
  "storeId": "1856739201475235901",
  "storeName": "徐汇店",
  "classroomName": "瑜伽团课大教室",
  "maxPersons": 20,
  "bookedPersons": 0,
  "remainingPlaces": 20,
  "status": 2,
  "statusText": "可约",
  "bookable": true,
  "queueable": false
}
```

排课卡片，对应 `TableDataInfo.rows[]` 元素。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|false|none||排课ID（雪花ID，进详情页用）|
|courseName|string|false|none||课程名称；课程已删除时为空字符串|
|courseCoverUrl|string|false|none||课程封面URL（实时取课程，空值兜底为空字符串）|
|courseType|integer(int32)|false|none||课种（快照）：1团课 2精品课 3私教课 4特色课|
|courseTypeName|string|false|none||课种名称（按快照码翻译）|
|difficulty|integer(int32)|false|none||课程难度 1~5（实时取课程）|
|scheduleDate|string(date)|false|none||上课日期（`yyyy-MM-dd`）|
|startTime|string(date-time)|false|none||开始时间（`yyyy-MM-dd HH:mm:ss`）|
|endTime|string(date-time)|false|none||结束时间（`yyyy-MM-dd HH:mm:ss`）|
|coachName|string|false|none||教练姓名（卡片只给姓名）|
|storeId|string|false|none||门店ID|
|storeName|string|false|none||门店名称|
|classroomName|string|false|none||教室名称；教室已删除时为空字符串|
|maxPersons|integer(int32)|false|none||最大人数|
|bookedPersons|integer(int32)|false|none||已预约人数|
|remainingPlaces|integer(int32)|false|none||剩余名额（最大人数 − 已预约人数，下限 0）|
|status|integer(int32)|false|none||落库状态：2 已上架、3 已取消（待上架对用户端不可见）|
|statusText|string|false|none||用户端展示状态文案：可约／排队／已约满／已结束／已取消／未开放|
|bookable|boolean|false|none||是否可发起预约：展示状态为「可约」|
|queueable|boolean|false|none||是否可加入排队：展示状态为「排队」|

#### 枚举值

|属性|值|
|---|---|
|courseType|1 团课|
|courseType|2 精品课|
|courseType|3 私教课|
|courseType|4 特色课|
|status|1 待上架（用户端不可见）|
|status|2 已上架|
|status|3 已取消|
