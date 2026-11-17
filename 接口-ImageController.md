---
title: 图片上传 API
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

# 图片上传 API

管理端业务图片上传接口，门店图片、教练头像与相册、课程封面三类业务共用同一个入口。图片直传阿里云 OSS，返回**图片的公网绝对 URL**；后端不落库、不做图片表记录——调用方拿到 URL 后自行写进对应业务字段（门店 `imageUrl`、教练 `avatarUrl` / `gallery`、课程封面）。

源码：`backend/ruoyi-yoga/src/main/java/com/techplant/yoga/image/controller/ImageController.java`

Base URLs:

# Authentication

- HTTP Authentication, scheme: bearer

管理端接口需登录：JWT 认证，请求头 `Authorization: Bearer <token>`（走框架安全链 `anyRequest().authenticated()`）；方法上无 `@PreAuthorize`，**没有具体权限串**。会员 token 与游客都返回业务码 401（集成测试已覆盖）。

业务异常统一由 `GlobalExceptionHandler` 处理，**HTTP 状态码恒为 200**，结果看响应体 `code`：400 文件校验失败、401 未登录、500 存储未配置或上传失败。

# 图片上传

**模块信息**

| 项 | 值 |
| --- | --- |
| 基础路径 | `/admin/images` |
| 鉴权方式 | 需登录：JWT 认证，请求头 `Authorization: Bearer <token>`（走框架安全链 `anyRequest().authenticated()`）；方法上无 `@PreAuthorize`，**没有具体权限串**。会员 token 与游客都返回业务码 401（集成测试已覆盖） |
| 响应包装类型 | `AjaxResult`，成功时**额外带两个顶层字段** `url`、`fileName`（两者值相同） |
| Swagger 标签 | `管理端-图片上传` |
| 类级注解 | `@RestController`、`@RequestMapping`、`@RequiredArgsConstructor`，**不继承** `BaseController`；无 `@Validated` |
| 接口数 | 1 |
| 错误响应约定 | 业务异常统一由 `GlobalExceptionHandler` 处理，**HTTP 状态码恒为 200**，结果看响应体 `code`：400 文件校验失败、401 未登录、500 存储未配置或上传失败 |
| 关联源码 | `image/service/impl/ImageServiceImpl.java`、`image/enums/ImageType.java`、`image/config/OssProperties.java`、`application.yml` 的 `yoga.oss.*` |

**接口总览**

| # | 功能 | 方法 | 路径 | 权限 |
| --- | --- | --- | --- | --- |
| 1 | 上传图片 | POST | `/admin/images` | 需登录（无权限串） |

**相关回归测试**

- `ruoyi-yoga/src/test/java/com/techplant/yoga/image/controller/ImageUploadHttpTest.java`：覆盖游客与会员 401、缺文件/空文件 400、超过 5MB 400、非 png/jpg/jpeg 扩展名 400、内容与扩展名不符 400、未配置密钥时 500「图片存储未配置，暂时无法上传」；配置了 `YOGA_OSS_ACCESS_KEY_ID` 时真实上传 PNG，断言 `url` 与 `fileName` 相同、URL 形如 `{publicBaseUrl}/images/yyyy/MM/dd/{32 位 hex}.png`、匿名 HTTP 读取返回 200 且 Content-Type 为 `image/png`、字节与上传一致，最后删除对象。

<a id="opIduploadImage"></a>

## POST 上传图片

POST /admin/images

接收一张图片（PNG / JPEG），校验通过后写入 OSS，返回公网访问地址。校验链：文件非空 → 不超过 5MB → 扩展名为 png/jpg/jpeg（不区分大小写）→ 文件头签名识别出 PNG/JPEG → 扩展名与真实格式一致 → OSS 已配置 → 上传。请求头必须携带 `Authorization: Bearer <token>`。

> Body 请求参数

```yaml
file: ""

```

### 请求参数

|名称|位置|类型|必选|说明|
|---|---|---|---|---|
|body|body|object| 是 |`multipart/form-data` 表单，只有一个 `file` part。|
|» file|body|string(binary)| 是 |图片文件（`MultipartFile`）。Part 名**必须是 `file`**，用其他名字（如 `image`）等于没传，落 400「请选择要上传的图片」。|

`@RequestParam(value = "file", required = false) MultipartFile file`：注解上 `required = false`，因此缺 part 时不会由 Spring 直接报「参数不能为空」，而是把 `null` 传进 service，最终由 service 返回业务码 400「请选择要上传的图片」——对外表现仍是 400。

#### 文件约束

|约束|规则|违反时业务码/提示|
|---|---|---|
|非空|`file != null && !file.isEmpty()`|400「请选择要上传的图片」|
|大小|≤ 5MB（5 × 1024 × 1024 字节，service 自己判）|400「图片大小不能超过 5MB」|
|扩展名|`png`、`jpg`、`jpeg`（取最后一个 `.` 之后，不区分大小写）|400「仅支持 png、jpg、jpeg 格式的图片」|
|文件头|PNG 签名 `89 50 4E 47 0D 0A 1A 0A` 或 JPEG 签名 `FF D8 FF`|400「文件内容不是有效的 png 或 jpg 图片」|
|一致性|扩展名推断的格式必须与文件头识别出的格式相同（`.jpeg` 视为 JPEG）|400「图片扩展名与文件内容不一致」|

请求示例（curl）：

```bash
curl -X POST "http://127.0.0.1:8080/admin/images" \
  -H "Authorization: Bearer <token>" \
  -F "file=@avatar.png"
```

> 返回示例

> 200 Response

```json
{
  "code": 200,
  "msg": "操作成功",
  "url": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.png",
  "fileName": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.png"
}
```

### 返回结果

以下为响应体 `code`（HTTP 状态码恒为 200）：

|状态码|状态码含义|说明|数据模型|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|上传成功，返回图片公网绝对 URL|[ImageUploadResult](#schemaimageuploadresult)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`请选择要上传的图片` ｜ 触发条件：缺 `file` part、part 名不对、文件 0 字节、或请求根本不是 multipart|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`图片大小不能超过 5MB` ｜ 触发条件：文件大于 5MB（先于格式校验）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`仅支持 png、jpg、jpeg 格式的图片` ｜ 触发条件：扩展名不是 png/jpg/jpeg（如 `.gif`、`.webp`、无扩展名）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`文件内容不是有效的 png 或 jpg 图片` ｜ 触发条件：文件头既不是 PNG 也不是 JPEG（如把文本改名成 `.png`）|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`图片扩展名与文件内容不一致` ｜ 触发条件：例如 `.jpg` 里其实是 PNG 字节|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|提示：`读取上传文件失败` ｜ 触发条件：读取 `MultipartFile` 字节时抛 `IOException`|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：`图片存储未配置，暂时无法上传` ｜ 触发条件：`yoga.oss.access-key-id` / `access-key-secret` 未配置，OSS 客户端为 `null`|None|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|提示：`图片上传失败，请稍后重试` ｜ 触发条件：OSS 返回 `OSSException` / `ClientException`（网络、权限、Bucket 不存在等）；原始异常只进日志|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|提示：`请求访问：/admin/images，认证失败，无法访问系统资源` ｜ 触发条件：游客或会员 token；本接口只接受管理端登录态|None|

补充：Spring 的 multipart 上限配置为单文件 10MB、单请求 20MB（`spring.servlet.multipart.max-file-size` / `max-request-size`）。超过该上限的请求在进入 controller 之前就被框架拒绝，源码未体现该分支的固定文案（按 `GlobalExceptionHandler` 的 `RuntimeException` 兜底返回业务码 500）。

#### 返回地址形式

```
{publicBaseUrl}/images/{yyyy}/{MM}/{dd}/{32 位小写十六进制 UUID}.{png|jpg}
```

- `publicBaseUrl` 取自配置 `yoga.oss.public-base-url`，拼接前会去掉尾部 `/`；仓库内 `application.yml` 的默认值是 `https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com`。
- 对象键为 `images/yyyy/MM/dd/{uuid}.{ext}`，日期取上传当天；`{ext}` 是**识别出的真实格式**，即上传 `Avatar.JPEG` 存成 `.jpg`、上传 `.png` 存成 `.png`。
- `{uuid}` 是 `IdUtils.fastSimpleUUID()` 生成的 32 位小写十六进制串，无连字符。
- 存 OSS 时设置的 Content-Type 为 `image/png` 或 `image/jpeg`，浏览器/小程序可直接按图片渲染。

#### OSS 配置

`yoga.oss.*`，见 `application.yml`：

|配置项|说明|
|---|---|
|`endpoint`|后端访问 OSS 的地域节点，当前取值写死为 `oss-cn-shanghai.aliyuncs.com`；`application.yml` 的注释声称「SAE 上通过环境变量 `YOGA_OSS_ENDPOINT` 改为内网节点」，但取值处当前**没有占位符**——注释与配置值不一致，以实际取值 `oss-cn-shanghai.aliyuncs.com` 为准|
|`bucket`|默认 `techplant-yoga-images`|
|`public-base-url`|拼接图片 URL 的公网前缀，默认 `https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com`|
|`access-key-id`|取环境变量 `YOGA_OSS_ACCESS_KEY_ID`，缺省为空|
|`access-key-secret`|取环境变量 `YOGA_OSS_ACCESS_KEY_SECRET`，缺省为空|

两个密钥都非空才算「已配置」；否则应用照常启动，但上传一律返回 500「图片存储未配置，暂时无法上传」（源码里 OSS 客户端为 `null`）。

#### 调用方约定

1. 先调本接口上传，拿到 `url`（`fileName` 忽略即可）。
2. 把该 URL 原样写进业务字段：
   - 门店图片：`POST/PUT /admin/stores` 的 `imageUrl`；
   - 教练头像：`POST/PUT /admin/coaches` 的 `avatarUrl`；
   - 教练相册：`POST/PUT /admin/coaches` 的 `gallery` 数组（最多 5 张）；
   - 课程封面：`POST/PUT /admin/courses` 的 `coverUrl`。
3. 各业务接口对这些 URL 字段**只做长度校验**（如门店 `imageUrl`、课程 `coverUrl`、教练 `avatarUrl` 都是 `@Size(max = 255)`），没有 URL 格式校验，也不校验地址是否属于本 Bucket——传任意字符串同样能存进业务字段；本接口源码未体现任何「上传凭证 ↔ 业务字段」的绑定校验。

# 数据模型

<h2 id="tocS_ImageUploadResult">ImageUploadResult</h2>

<a id="schemaimageuploadresult"></a>
<a id="schema_ImageUploadResult"></a>
<a id="tocSimageuploadresult"></a>
<a id="tocsimageuploadresult"></a>

```json
{
  "code": 200,
  "msg": "操作成功",
  "url": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.png",
  "fileName": "https://techplant-yoga-images.oss-cn-shanghai.aliyuncs.com/images/2026/11/17/9f2c1d3e4b5a6789abcdef0123456789.png"
}
```

图片上传成功响应；`url` 与 `fileName` 是 `AjaxResult` 之外的顶层额外字段。

### 属性

|名称|类型|必选|约束|中文名|说明|
|---|---|---|---|---|---|
|code|integer|true|none||固定 200。|
|msg|string|true|none||固定「操作成功」。|
|url|string|true|none||图片公网绝对 URL（唯一需要保存的值）。|
|fileName|string|true|none||**与 `url` 完全相同**，不是原始文件名；源码里就是 `result.put("fileName", url)`，原始文件名不返回。|
