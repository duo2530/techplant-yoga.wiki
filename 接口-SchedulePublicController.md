---
title: 排课查询接口（用户端）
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

# 排课查询接口（用户端）

用户端（小程序／H5）排课只读接口：约课页排课列表、首页今日可约团课、首页热门课程、课程详情页排课详情，共 4 个接口。全部免登录，且只暴露「非待上架」的排课。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/schedule/controller/SchedulePublicController.java`

Base URLs:

- 服务根地址（部署时确定）；下文接口路径均以 `/` 开头。

# Authentication

- HTTP Authentication, scheme: none

本控制器接口公开：类上标注 `@Anonymous`，`PermitAllUrlProperties` 会把这些路径注册为 `permitAll`，免登录、不需要 `Authorization` 头。

# 排课查询

**通用约定**

| 项 | 值 |
| --- | --- |
| 基础路径 | `/api/schedules` |
| 鉴权方式 | 公开（类上 `@Anonymous`，`permitAll`） |
| 响应包装类型 | 列表：`com.ruoyi.common.core.page.TableDataInfo`（`total` / `rows` / `code` / `msg`）；其余：`com.ruoyi.common.core.domain.AjaxResult`（`code` / `msg` / `data`） |
| 参数校验 | 类上 `@Validated`；列表查询条件为 `@Valid PublicScheduleQuery`（数据绑定校验）；首页两个接口的 `storeId` 为必填查询参数 |
| HTTP 状态码 | 业务异常统一由 `GlobalExceptionHandler` 转成 `AjaxResult`，**HTTP 状态码仍为 200**，错误码看响应体 `code`（400／404） |
| ID 序列化 | `JacksonConfig` 把 `com.techplant.yoga` 包内对象的 `id`、`*Id`（Long）序列化为**字符串** |
| 可见性口径 | 所有接口只暴露 `status <> 1`（非待上架）的排课；详情接口对「不存在」与「不可见」统一按 404 处理 |
| 数据模型口径 | 「返回结果」的数据模型列指向业务数据模型（`TableDataInfo.rows[]` 元素或 `AjaxResult.data`），示例代码块展示完整响应体 |

**接口总览**

| # | 功能 | 方法 | 路径 | 权限 |
| --- | --- | --- | --- | --- |
| 1 | 查询排课列表（约课页） | `GET` | `/api/schedules` | 公开（`@Anonymous`） |
| 2 | 查询首页今日可约团课 | `GET` | `/api/schedules/today-bookable` | 公开（`@Anonymous`） |
| 3 | 查询首页热门课程 | `GET` | `/api/schedules/hot` | 公开（`@Anonymous`） |
| 4 | 查询排课详情（课程详情页） | `GET` | `/api/schedules/{scheduleId}` | 公开（`@Anonymous`） |

<a id="opIdlistSchedules"></a>

## GET 查询排课列表（约课页）

GET /api/schedules

按当前门店 ＋ 课种快照 ＋ 上课日期分页查询，固定过滤 `status <> 1`；按 `start_time ASC, id ASC` 排序。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|storeId|query|integer(int64)|是|当前门店ID；`@NotNull`「门店ID不能为空」|
|courseType|query|integer(int32)|是|课种 Tab：1 团课、2 精品课、3 私教课、4 特色课；`@NotNull`「课程类型不能为空」；`@Min(1)` / `@Max(4)`「课程类型取值为 1~4」|
|date|query|string(date)|是|日期条选中的日期；`@NotBlank`「日期不能为空」；服务层严格按 `yyyy-MM-dd` 解析且必须落在今天起 14 天内|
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

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功；`total` 为总数、`rows` 为当前页数据（空结果返回 `[]`，不是 `null`）|[ScheduleCardVO](#schemaschedulecardvo)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：必填参数缺失 / 越界（Bean Validation） ｜ msg：对应注解消息，如「门店ID不能为空」「每页条数不能超过 100」|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：课种不在 1~4（服务层再校验一次） ｜ msg：`课程类型取值为 1~4`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`date` 为空串 ｜ msg：`日期不能为空`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`date` 不是 `yyyy-MM-dd` ｜ msg：`日期格式非法，应为 yyyy-MM-dd`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`date` 不在今天起 14 天内（含今天） ｜ msg：`只能查今天起 14 天内的课`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：门店不存在或已删除 ｜ msg：`门店不存在或已被删除`|None|

<a id="opIdlistTodayBookable"></a>

## GET 查询首页今日可约团课

GET /api/schedules/today-bookable

当前门店今天仍可约的团课：`status=2`、课种为团课（1）、`schedule_date=今天`、已开始的不算、`booked_persons < max_persons`，按开始时间升序，**最多 2 条**。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|storeId|query|integer(int64)|是|当前门店ID；`@RequestParam("storeId")`，缺参返回 400「参数[storeId]不能为空」，值为空由服务层返回 400「门店ID不能为空」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": [
    {
      "id": "1856739201475239001",
      "courseName": "扭转排毒",
      "coachName": "岳岳老师",
      "startTime": "2026-10-26 11:00:00",
      "endTime": "2026-10-26 12:00:00",
      "classroomName": "瑜伽团课大教室",
      "bookedPersons": 6,
      "maxPersons": 15
    }
  ]
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|操作成功；`data` 为数组，无符合条件的场次返回 `[]`|[ScheduleHomeItemVO](#schemaschedulehomeitemvo)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：缺少 `storeId` 查询参数 ｜ msg：`参数[storeId]不能为空`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`storeId` 为空值（服务层判定） ｜ msg：`门店ID不能为空`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：门店不存在或已删除 ｜ msg：`门店不存在或已被删除`|None|

<a id="opIdlistHotSchedules"></a>

## GET 查询首页热门课程

GET /api/schedules/hot

当前门店近期预约人数最多的可约排课：今天起 14 天内、`status=2`、未开始、已有预约（`booked_persons > 0`）、仍有名额（`booked_persons < max_persons`）、且非私教课（`courseType <> 3`），按已预约人数降序、开始时间升序，**最多 4 条**。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|storeId|query|integer(int64)|是|当前门店ID；`@RequestParam("storeId")`，缺参返回 400「参数[storeId]不能为空」，值为空由服务层返回 400「门店ID不能为空」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": [
    {
      "id": "1856739201475239005",
      "courseName": "迷人腰线",
      "courseCoverUrl": "https://cdn.example.com/course/5.jpg",
      "courseType": 2,
      "courseTypeName": "精品课",
      "difficulty": 3,
      "coachName": "赵赵老师",
      "startTime": "2026-10-28 19:00:00",
      "endTime": "2026-10-28 20:00:00"
    }
  ]
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|操作成功；`data` 为数组，无符合条件的场次返回 `[]`|[ScheduleHotItemVO](#schemaschedulehotitemvo)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：缺少 `storeId` 查询参数 ｜ msg：`参数[storeId]不能为空`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`storeId` 为空值（服务层判定） ｜ msg：`门店ID不能为空`|None|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：门店不存在或已删除 ｜ msg：`门店不存在或已被删除`|None|

<a id="opIdgetScheduleDetail"></a>

## GET 查询排课详情（课程详情页）

GET /api/schedules/{scheduleId}

用户端排课详情：未删除且 `status <> 1` 才可见，否则**一律按不存在返回 404**（不区分「不存在」与「不可见」）。封面／介绍／难度实时取课程，教练头像与简介只在详情页给。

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
    "queueable": false,
    "courseId": "1856739201475235801",
    "courseIntro": "经典哈他正位练习",
    "coachId": "1856739201475237001",
    "coachAvatarUrl": "https://cdn.example.com/coach/7.jpg",
    "coachIntro": "RYT500，教龄 8 年",
    "storeAddress": "漕溪北路 88 号",
    "storePhone": "021-12345678",
    "storeBusinessHours": "周一至周日 09:00-22:00",
    "minPersons": 2,
    "queueCount": 0,
    "queueLimit": 3,
    "queueStopMinutes": 110,
    "cancelDeadlineMinutes": 120,
    "bookers": ["张*"]
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|操作成功；`data` 为排课详情（`ScheduleCardVO` 全部字段 ＋ 详情追加字段）|[PublicScheduleDetailVO](#schemapublicscheduledetailvo)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|情形：排课不存在、已删除或仍为待上架（`status=1`） ｜ msg：`排课不存在或已被删除`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|情形：`scheduleId` 不是数字 ｜ msg：`参数[scheduleId]格式非法`|None|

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

排课卡片，对应 `TableDataInfo.rows[]` 元素；`PublicScheduleDetailVO` 在其全部字段基础上追加详情字段。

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

<h2 id="tocS_ScheduleHomeItemVO">ScheduleHomeItemVO</h2>

<a id="schemaschedulehomeitemvo"></a>
<a id="schema_ScheduleHomeItemVO"></a>
<a id="tocSschedulehomeitemvo"></a>
<a id="tocsschedulehomeitemvo"></a>

```json
{
  "id": "1856739201475239001",
  "courseName": "扭转排毒",
  "coachName": "岳岳老师",
  "startTime": "2026-10-26 11:00:00",
  "endTime": "2026-10-26 12:00:00",
  "classroomName": "瑜伽团课大教室",
  "bookedPersons": 6,
  "maxPersons": 15
}
```

首页今日可约团课项，对应 `AjaxResult.data[]` 元素。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|false|none||排课ID（进详情页用）|
|courseName|string|false|none||课程名称；课程已删除时为空字符串|
|coachName|string|false|none||教练姓名|
|startTime|string(date-time)|false|none||开始时间（`yyyy-MM-dd HH:mm:ss`）|
|endTime|string(date-time)|false|none||结束时间（`yyyy-MM-dd HH:mm:ss`）|
|classroomName|string|false|none||教室名称；教室已删除时为空字符串|
|bookedPersons|integer(int32)|false|none||已预约人数|
|maxPersons|integer(int32)|false|none||最大人数|

<h2 id="tocS_ScheduleHotItemVO">ScheduleHotItemVO</h2>

<a id="schemaschedulehotitemvo"></a>
<a id="schema_ScheduleHotItemVO"></a>
<a id="tocSschedulehotitemvo"></a>
<a id="tocsschedulehotitemvo"></a>

```json
{
  "id": "1856739201475239005",
  "courseName": "迷人腰线",
  "courseCoverUrl": "https://cdn.example.com/course/5.jpg",
  "courseType": 2,
  "courseTypeName": "精品课",
  "difficulty": 3,
  "coachName": "赵赵老师",
  "startTime": "2026-10-28 19:00:00",
  "endTime": "2026-10-28 20:00:00"
}
```

首页热门课程项，对应 `AjaxResult.data[]` 元素。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|false|none||排课ID（进详情页用）|
|courseName|string|false|none||课程名称；课程已删除时为空字符串|
|courseCoverUrl|string|false|none||课程封面URL；未设置或课程已删除时为 `null`|
|courseType|integer(int32)|false|none||课种快照：1团课／2精品课／4特色课（源码不返回私教课）|
|courseTypeName|string|false|none||课种名称|
|difficulty|integer(int32)|false|none||课程难度 1~5；课程已删除时为 `null`|
|coachName|string|false|none||教练姓名|
|startTime|string(date-time)|false|none||开始时间（`yyyy-MM-dd HH:mm:ss`）|
|endTime|string(date-time)|false|none||结束时间（`yyyy-MM-dd HH:mm:ss`）|

<h2 id="tocS_PublicScheduleDetailVO">PublicScheduleDetailVO</h2>

<a id="schemapublicscheduledetailvo"></a>
<a id="schema_PublicScheduleDetailVO"></a>
<a id="tocSpublicscheduledetailvo"></a>
<a id="tocspublicscheduledetailvo"></a>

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
  "queueable": false,
  "courseId": "1856739201475235801",
  "courseIntro": "经典哈他正位练习",
  "coachId": "1856739201475237001",
  "coachAvatarUrl": "https://cdn.example.com/coach/7.jpg",
  "coachIntro": "RYT500，教龄 8 年",
  "storeAddress": "漕溪北路 88 号",
  "storePhone": "021-12345678",
  "storeBusinessHours": "周一至周日 09:00-22:00",
  "minPersons": 2,
  "queueCount": 0,
  "queueLimit": 3,
  "queueStopMinutes": 110,
  "cancelDeadlineMinutes": 120,
  "bookers": ["张*"]
}
```

排课详情，对应 `AjaxResult.data`；字段 = `ScheduleCardVO` 全部字段（见该模型）＋ 下列详情追加字段。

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
|courseId|string|false|none||课程ID|
|courseIntro|string|false|none||课程介绍（实时取课程）|
|coachId|string|false|none||教练ID|
|coachAvatarUrl|string|false|none||教练头像URL|
|coachIntro|string|false|none||教练简介|
|storeAddress|string|false|none||门店地址（关联门店已删除时为空字符串）|
|storePhone|string|false|none||门店联系电话（关联门店已删除时为空字符串）|
|storeBusinessHours|string|false|none||门店营业时间（关联门店已删除时为空字符串）|
|minPersons|integer(int32)|false|none||最低开课人数（需求里的「开课人数」）|
|queueCount|integer(int32)|false|none||排队中人数|
|queueLimit|integer(int32)|false|none||排队上限（0 表示不开放排队）|
|queueStopMinutes|integer(int32)|false|none||停止排队时间：开课前多少分钟起不能再排队，也不再补位|
|cancelDeadlineMinutes|integer(int64)|false|none||取消截止：开课前多少分钟起不能取消已预约（源码固定取常量 `ReservationStatusEnum.CANCEL_DEADLINE_MINUTES` = 120）|
|bookers|array[string]|false|none||预约会员显示名（脱敏，最多 10 位）；无预约时为空数组 `[]`|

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
