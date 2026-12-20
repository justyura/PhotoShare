# PhotoShare API 文档

PhotoShare 是图片托管与相册服务。对外 HTTP 接口分三类：

- **上传 API**：`POST /api/v1/upload`，用相册的 API token 认证
- **公开直链**：`/i/{key}` 和 `/g/{shareID}`，无需登录
- **网页**：注册、登录、相册管理等，基于 session cookie + CSRF

本文档覆盖前两类，并附网页路由速查。

Base URL 由 `BASE_URL` 决定，本地默认 `http://localhost:3000`。

---

## 1. 通用约定

### 1.1 请求与响应格式

- 上传接口使用 `multipart/form-data`。
- 成功和失败都返回 JSON，`Content-Type: application/json; charset=utf-8`。
- 失败响应统一为：

```json
{ "error": "错误信息" }
```

### 1.2 认证

`POST /api/v1/upload` 只从请求头读取 token，不读 session cookie：

```
Authorization: Bearer <token>
```

token 在相册编辑页（`/galleries/{id}/edit`）创建：

- 只在创建时显示一次，之后数据库只存它的 SHA-256，无法再取回原文
- 绑定创建时的相册和用户，上传时不需要也不能指定相册
- 一个相册可以创建多个 token；撤销某个 token 后它立即失效

缺失或无效 token 返回：

```
HTTP 401
{ "error": "missing bearer token" }
```

或：

```
HTTP 401
{ "error": "invalid token" }
```

### 1.3 限制

| 项 | 值 |
|---|---|
| 单次请求体上限 | 20MB（含 multipart 开销，实际可用文件略小） |
| 允许的扩展名 | `.png`、`.jpg`、`.jpeg`、`.gif` |
| 允许的内容类型 | `image/png`、`image/jpeg`、`image/gif` |

扩展名和真实内容类型都会校验：服务端读取文件前 512 字节做类型探测，两者必须同时通过。

---

## 2. 上传 API

### POST /api/v1/upload — 上传一张图片

请求头：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `Authorization` | string | 是 | `Bearer <token>` |

请求体（`multipart/form-data`）：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `file` | file | 是 | 图片文件 |

目标相册由 token 决定，请求里没有相册参数。

响应 `200`：

```json
{
  "url": "http://localhost:3000/i/kR3nPx7Qw2ZmLvB8dTaYcg.png",
  "markdown": "![photo.png](http://localhost:3000/i/kR3nPx7Qw2ZmLvB8dTaYcg.png)",
  "filename": "photo.png"
}
```

| 字段 | 说明 |
|---|---|
| `url` | 公开直链，由 `BASE_URL` 拼出 |
| `markdown` | 可直接粘贴的 Markdown 图片语法 |
| `filename` | 原始文件名 |

`url` 不依赖登录，拿到就能访问。如果 `BASE_URL` 配置有误，返回的链接也会跟着错，但图片本身已经存好。

错误：

| 状态码 | 响应 | 场景 |
|---|---|---|
| 401 | `{"error":"missing bearer token"}` | 没带 `Authorization` 头，或不是 Bearer 格式 |
| 401 | `{"error":"invalid token"}` | token 不存在，或已被撤销 |
| 413 | `{"error":"file too large"}` | 请求体超过 20MB |
| 400 | `{"error":"invalid multipart form"}` | 请求不是合法的 multipart 表单 |
| 400 | `{"error":"missing \"file\" field"}` | 没有 `file` 字段 |
| 400 | `{"error":"invalid file: invalid extension: .webp"}` | 扩展名不在允许列表 |
| 400 | `{"error":"invalid file: invalid content type: image/webp"}` | 文件内容不是 PNG / JPEG / GIF |
| 500 | `{"error":"upload failed"}` | 写入磁盘或数据库失败 |

示例：

```bash
curl -H "Authorization: Bearer $PHOTOSHARE_TOKEN" \
     -F "file=@photo.png" \
     http://localhost:3000/api/v1/upload
```

---

## 3. 公开直链

这两个接口不需要认证，也不校验 session。

### GET /i/{key} — 图片直链

`key` 形如 `kR3nPx7Qw2ZmLvB8dTaYcg.png`：

- 图片由 UUID 定位，扩展名只是给人和链接预览看的；换一个扩展名仍会返回同一张图
- UUID 为 128 位随机值，无法按 ID 顺序枚举
- 响应带 `Cache-Control: public, max-age=31536000, immutable`，因为 UUID 一旦分配就不会复用
- 响应带 `X-Content-Type-Options: nosniff`，`Content-Type` 按图片实际扩展名设置
- 图片删除后链接立即返回 404，且原 UUID 不会被重新分配

错误：`404`（图片不存在）、`500`（读取文件失败）。

### GET /g/{shareID} — 相册分享页

返回只读的 HTML 相册页，不是 JSON。

- `shareID` 为 128 位随机值，在第一次开启分享时生成
- 关闭分享后，该链接返回 404；重新开启会沿用同一个 `shareID`
- 响应带 `Cache-Control: no-store` 和 `X-Robots-Tag: noindex, nofollow`，避免被搜索引擎收录

错误：`404`（分享不存在或已关闭）、`500`。

---

## 4. 网页路由速查

除特别标注外，网页路由要求登录；所有网页 `POST` 都需要 CSRF token（由模板自动注入）。

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/` | 首页 |
| `GET` | `/contact` | 联系页 |
| `GET` | `/faq` | FAQ |
| `GET` / `POST` | `/signup` | 注册 |
| `GET` / `POST` | `/signin` | 登录 |
| `POST` | `/signout` | 登出 |
| `GET` | `/users/me` | 当前用户（纯文本，需要登录） |
| `GET` / `POST` | `/forgot-pw` | 申请重置密码 |
| `GET` / `POST` | `/reset-pw` | 用邮件里的 token 重置密码 |
| `GET` | `/galleries` | 我的相册 |
| `GET` | `/galleries/new` | 新建相册页面 |
| `POST` | `/galleries` | 创建相册 |
| `GET` | `/galleries/{id}` | 查看相册 |
| `GET` | `/galleries/{id}/edit` | 编辑相册页面 |
| `POST` | `/galleries/{id}` | 修改标题 |
| `POST` | `/galleries/{id}/delete` | 删除相册（级联删除图片） |
| `POST` | `/galleries/{id}/images` | 上传图片（可多选，字段名 `images`） |
| `POST` | `/galleries/{id}/sharing` | 开启 / 关闭链接分享 |
| `POST` | `/galleries/{id}/tokens` | 创建 API token |
| `POST` | `/galleries/{id}/tokens/{tokenID}/delete` | 撤销 API token |
| `POST` | `/images/{key}/delete` | 删除单张图片 |
| `GET` | `/g/{shareID}` | 相册分享页，无需登录 |
| `GET` | `/i/{key}` | 图片直链，无需登录 |
| `POST` | `/api/v1/upload` | 上传 API，Bearer token 认证 |

---

## 5. 相关文档

- [../README.md](../README.md)
- [../CHANGELOG.md](../CHANGELOG.md)
