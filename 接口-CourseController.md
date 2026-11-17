---
title: 课程管理 · CourseController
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

# 课程管理 · CourseController

管理端课程主数据的增删改查接口。课程是平台级数据：没有门店维度、没有状态字段；列表不返回课程介绍，详情多返回 `intro`。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/course/controller/CourseController.java`

- 基础路径：`/admin/courses`
- 鉴权方式：需登录。JWT 认证，请求头 `Authorization: Bearer <token>`；类与方法上均无 `@PreAuthorize`，**没有具体权限串**——源码未体现更细的权限控制
- 响应包装类型：列表接口 `TableDataInfo`（`total` / `rows` / `code` / `msg`）；其余接口 `AjaxResult`（`code` / `msg` / `data`）
- Swagger 标签：`管理端-课程管理`
- 接口数：5
- 错误响应约定：业务异常统一由 `GlobalExceptionHandler` 处理，**HTTP 状态码恒为 200**，结果看响应体 `code`：400 参数校验/取值非法、401 未登录、404 不存在、409 冲突、500 内部错误
- 主键序列化：实体中 `id` 为 `Long`；`JacksonConfig` 把 `com.techplant.yoga` 包下对象的 `id` / `*Id` 长整型字段序列化为**字符串**（雪花 ID 防精度丢失）

Base URLs:

# Authentication

- HTTP Authentication, scheme: bearer

管理端接口需在请求头携带 `Authorization: Bearer <token>`（`token.header=Authorization`）。本控制器源码未声明 `@PreAuthorize` 等权限注解，接口级权限串「源码未体现」。

# 课程管理

|#|功能|方法|路径|权限|
|---|---|---|---|---|
|1|查询课程列表|GET|`/admin/courses`|需登录（无权限串）|
|2|查询课程详情|GET|`/admin/courses/{courseId}`|需登录（无权限串）|
|3|新增课程|POST|`/admin/courses`|需登录（无权限串）|
|4|修改课程|PUT|`/admin/courses/{courseId}`|需登录（无权限串）|
|5|删除课程|DELETE|`/admin/courses/{courseId}`|需登录（无权限串）|

<a id="opIdCourseList"></a>

## GET 查询课程列表

GET /admin/courses

分页查询课程，按 `course_type ASC, id DESC` 稳定排序；列表只返回展示字段，**不返回 `intro`**；课种成对返回 `courseType` 与 `courseTypeName`。分页由 service 用 MyBatis-Plus 完成（不是若依的 `PageHelper`）。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|name|query|string|否|课程名称模糊匹配；`null` 或纯空白不参与筛选。校验：`@Size(max = 64)`「课程名称长度不能超过 64」|
|courseType|query|integer|否|课种：1 团课、2 精品课、3 私教课、4 特色课；不传表示不限。校验：`@CourseTypeValid`「课程类型取值为 1~4」|
|pageNum|query|integer|否|页码，从 1 开始，默认 1。校验：`@Min(1)`「页码不能小于 1」|
|pageSize|query|integer|否|每页条数，默认 10，上限 100。校验：`@Min(1)`「每页条数不能小于 1」、`@Max(100)`「每页条数不能超过 100」|

> 返回示例

> 200 Response

```json
{
  "total": 2,
  "rows": [
    {
      "id": "1856739201475235801",
      "name": "哈他瑜伽",
      "courseType": 1,
      "courseTypeName": "团课",
      "coverUrl": "https://cdn.example.com/course/hata.jpg",
      "difficulty": 2,
      "createTime": "2026-09-20 10:12:33",
      "updateTime": "2026-09-21 09:03:11"
    }
  ],
  "code": 200,
  "msg": "查询成功"
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功，`rows` 为当前页课程|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：具体校验提示（如「每页条数不能超过 100」） ｜ 触发条件：查询参数不满足校验注解，抛 `BindException`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[pageNum]格式非法` ｜ 触发条件：参数类型与声明类型不匹配|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/courses，认证失败，无法访问系统资源` ｜ 触发条件：未携带或携带无效 token|None|

### 返回数据结构

状态码 **200**

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|total|integer(int64)|true|none|总记录数|符合条件的总记录数；服务层返回 `null` 时置 0|
|rows|[[CourseListItemVO](#schemacourselistitemvo)]|true|none|课程列表|当前页数据|
|code|integer|true|none|业务码|固定 200|
|msg|string|true|none|提示信息|固定「查询成功」|

<a id="opIdCourseDetail"></a>

## GET 查询课程详情

GET /admin/courses/{courseId}

按 ID 查询单个课程的完整信息（比列表多 `intro`）；课种仍然成对返回；不返回审计人字段。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|courseId|path|integer(int64)|是|课程 ID|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475235801",
    "name": "哈他瑜伽",
    "courseType": 1,
    "courseTypeName": "团课",
    "coverUrl": "https://cdn.example.com/course/hata.jpg",
    "difficulty": 2,
    "intro": "适合零基础的入门课程，注重呼吸与体式配合。",
    "createTime": "2026-09-20 10:12:33",
    "updateTime": "2026-09-21 09:03:11"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|查询成功，`data` 为课程详情|[CourseDetailVO](#schemacoursedetailvo)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`课程不存在或已被删除` ｜ 触发条件：按 ID 查不到记录（含已被物理删除）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[courseId]格式非法` ｜ 触发条件：路径变量不是合法长整型|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：认证失败提示 ｜ 触发条件：未登录|None|

<a id="opIdCourseCreate"></a>

## POST 新增课程

POST /admin/courses

新增一门课程。课程名称全平台唯一（不分课种）；课种取值 1~4。成功**只返回操作结果，不返回新 ID**。

> Body 请求参数

```json
{
  "name": "哈他瑜伽",
  "courseType": 1,
  "coverUrl": "https://cdn.example.com/course/hata.jpg",
  "intro": "适合零基础的入门课程，注重呼吸与体式配合。",
  "difficulty": 2
}
```

请求字段在转换层去除前后空格，空串归一为 `null`。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object|是|请求体 `CourseCreateDTO`（`@Valid @RequestBody`）|
|» name|body|string|是|课程名称，全平台唯一。校验：`@NotBlank`「课程名称不能为空」、`@Size(max = 64)`「课程名称长度不能超过 64」|
|» courseType|body|integer|是|课种：1 团课、2 精品课、3 私教课、4 特色课。校验：`@NotNull`「课程类型不能为空」、`@CourseTypeValid`「课程类型取值为 1~4」|
|» coverUrl|body|string|否|课程封面 URL（单图）。校验：`@Size(max = 255)`「课程封面URL长度不能超过 255」|
|» intro|body|string|否|课程介绍。校验：`@Size(max = 1024)`「课程介绍长度不能超过 1024」|
|» difficulty|body|integer|是|课程难度：1~5 星。校验：`@NotNull`「课程难度不能为空」、`@Min(1)` 与 `@Max(5)`「课程难度取值为 1~5」|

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
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|新增成功，无 `data`，不返回新增的 ID|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：具体校验提示（如「课程名称不能为空」） ｜ 触发条件：请求体不满足校验注解，抛 `MethodArgumentNotValidException`|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`请求体不能为空或格式非法` ｜ 触发条件：请求体缺失或 JSON 无法解析|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`课程类型取值为 1~4` / `课程类型不能为空` ｜ 触发条件：service 内 `CourseTypeEnum.validate` 兜底校验|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`课程名称已存在` ｜ 触发条件：同名课程已存在（全平台唯一，不分课种）|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：`新增课程失败` ｜ 触发条件：插入影响行数不为 1|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：认证失败提示 ｜ 触发条件：未登录|None|

<a id="opIdCourseUpdate"></a>

## PUT 修改课程

PUT /admin/courses/{courseId}

按 ID 全量修改课程（PUT 全量提交），字段与新增一致；成功返回**更新后重新查询**的详情。

- **不做引用检查**：已被排课引用时仍允许修改。
- 改课种**不会**刷新既有排课的课种快照（课种已快照在排课上）；改难度会影响既有排课的展示。
- **清空语义**：`coverUrl` / `intro` 传 `null` 表示**清空**该字段，不是「不更新」（DAO 用显式 SET 列表写 `NULL`）。
- 课程不存在 → 404；名称查重排除自身。

> Body 请求参数

```json
{
  "name": "哈他瑜伽（初级）",
  "courseType": 1,
  "coverUrl": null,
  "intro": null,
  "difficulty": 2
}
```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|courseId|path|integer(int64)|是|课程 ID|
|body|body|object|是|请求体 `CourseUpdateDTO`（`@Valid @RequestBody`）|
|» name|body|string|是|课程名称，全平台唯一（排除自身）。校验：`@NotBlank`「课程名称不能为空」、`@Size(max = 64)`「课程名称长度不能超过 64」|
|» courseType|body|integer|是|课种：1 团课、2 精品课、3 私教课、4 特色课。校验：`@NotNull`「课程类型不能为空」、`@CourseTypeValid`「课程类型取值为 1~4」|
|» coverUrl|body|string|否|课程封面 URL；传 `null` 表示清空。校验：`@Size(max = 255)`「课程封面URL长度不能超过 255」|
|» intro|body|string|否|课程介绍；传 `null` 表示清空。校验：`@Size(max = 1024)`「课程介绍长度不能超过 1024」|
|» difficulty|body|integer|是|课程难度：1~5 星。校验：`@NotNull`「课程难度不能为空」、`@Min(1)` 与 `@Max(5)`「课程难度取值为 1~5」|

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    "id": "1856739201475235801",
    "name": "哈他瑜伽（初级）",
    "courseType": 1,
    "courseTypeName": "团课",
    "coverUrl": null,
    "difficulty": 2,
    "intro": null,
    "createTime": "2026-09-20 10:12:33",
    "updateTime": "2026-09-21 09:03:11"
  }
}
```

### 返回结果

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|修改成功，`data` 为更新后重新查询的课程详情|[CourseDetailVO](#schemacoursedetailvo)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`课程不存在或已被删除` ｜ 触发条件：修改前按 ID 查不到；或更新后重查不到（并发删除）|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`课程名称已存在` ｜ 触发条件：与其它课程的 `name` 重复（排除自身）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：具体校验提示 ｜ 触发条件：请求体不满足校验注解|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`课程类型取值为 1~4` / `课程类型不能为空` ｜ 触发条件：service 内 `CourseTypeEnum.validate` 兜底校验|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：认证失败提示 ｜ 触发条件：未登录|None|

<a id="opIdCourseDelete"></a>

## DELETE 删除课程

DELETE /admin/courses/{courseId}

按 ID **物理删除**课程（`DELETE FROM t_course`，无逻辑删除字段）。删除前做排课引用门禁：存在「未结束且状态为待上架或已上架」的排课 → 409。

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|courseId|path|integer(int64)|是|课程 ID|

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
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|提示：`课程不存在或已被删除` ｜ 触发条件：按 ID 查不到记录|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`该课程仍有 N 节未结束的排课，无法删除` ｜ 触发条件：统计到该课程下未结束且待上架/已上架的排课（统计口径：`end_time > NOW AND status IN (1,2)`）|None|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|提示：`引用检查未完成，已拒绝本次删除` ｜ 触发条件：调排课模块统计异常，**fail-closed** 拒绝删除，不降级放行|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`参数[courseId]格式非法` ｜ 触发条件：路径变量不是合法长整型|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：认证失败提示 ｜ 触发条件：未登录|None|

# 数据模型

<h2 id="tocS_CourseListItemVO">CourseListItemVO</h2>

<a id="schemacourselistitemvo"></a>
<a id="schema_CourseListItemVO"></a>
<a id="tocScourselistitemvo"></a>
<a id="tocscourselistitemvo"></a>

```json
{
  "id": "1856739201475235801",
  "name": "哈他瑜伽",
  "courseType": 1,
  "courseTypeName": "团课",
  "coverUrl": "https://cdn.example.com/course/hata.jpg",
  "difficulty": 2,
  "createTime": "2026-09-20 10:12:33",
  "updateTime": "2026-09-21 09:03:11"
}
```

课程列表项，只含展示字段（不含 `intro`）。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none|课程 ID|雪花 ID 序列化为字符串|
|name|string|true|none|课程名称|全平台唯一|
|courseType|integer|true|none|课种码|1 团课、2 精品课、3 私教课、4 特色课|
|courseTypeName|string|true|none|课种名称|由 `CourseTypeEnum` 翻译；码非法时为 `null`|
|coverUrl|string|true|none|课程封面|单图 URL，可空|
|difficulty|integer|true|none|课程难度|1~5 星|
|createTime|string|true|none|创建时间|格式 `yyyy-MM-dd HH:mm:ss`|
|updateTime|string|true|none|更新时间|格式 `yyyy-MM-dd HH:mm:ss`|

#### 枚举值

|属性|值|
|---|---|
|courseType|1 团课|
|courseType|2 精品课|
|courseType|3 私教课|
|courseType|4 特色课|
|difficulty|1~5 星|

<h2 id="tocS_CourseDetailVO">CourseDetailVO</h2>

<a id="schemacoursedetailvo"></a>
<a id="schema_CourseDetailVO"></a>
<a id="tocScoursedetailvo"></a>
<a id="tocscoursedetailvo"></a>

```json
{
  "id": "1856739201475235801",
  "name": "哈他瑜伽",
  "courseType": 1,
  "courseTypeName": "团课",
  "coverUrl": "https://cdn.example.com/course/hata.jpg",
  "difficulty": 2,
  "intro": "适合零基础的入门课程，注重呼吸与体式配合。",
  "createTime": "2026-09-20 10:12:33",
  "updateTime": "2026-09-21 09:03:11"
}
```

课程详情，比列表项多 `intro`（`AjaxResult.data`）。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|id|string|true|none|课程 ID|雪花 ID 序列化为字符串|
|name|string|true|none|课程名称|全平台唯一|
|courseType|integer|true|none|课种码|1 团课、2 精品课、3 私教课、4 特色课|
|courseTypeName|string|true|none|课种名称|由 `CourseTypeEnum` 翻译；码非法时为 `null`|
|coverUrl|string|true|none|课程封面|单图 URL，可空|
|difficulty|integer|true|none|课程难度|1~5 星|
|intro|string|true|none|课程介绍|列表接口不返回该字段；可空|
|createTime|string|true|none|创建时间|格式 `yyyy-MM-dd HH:mm:ss`|
|updateTime|string|true|none|更新时间|格式 `yyyy-MM-dd HH:mm:ss`|

#### 枚举值

|属性|值|
|---|---|
|courseType|1 团课|
|courseType|2 精品课|
|courseType|3 私教课|
|courseType|4 特色课|
|difficulty|1~5 星|
