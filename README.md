# PhotoShare

上传图片，拿到不可猜测的直链；把图片放进相册，再用一个链接把整个相册分享出去。

Go 实现，单体应用：Chi 路由、服务端渲染模板、Postgres 存元数据、图片落在磁盘。账号体系基于 session cookie 和 CSRF；上传既可以走网页表单，也可以走每个相册独立的 API token。

## 功能

- 邮箱 + 密码注册 / 登录，密码用 bcrypt 哈希，邮箱统一转小写
- 会话存在 Postgres，cookie 里只有随机 token，数据库只存它的 SHA-256；同一账号只保留一个有效会话，重新登录会顶掉旧会话
- 忘记密码：邮件发送一次性链接，1 小时内有效，使用后立即失效
- 相册的创建、改名、删除，只能操作自己的相册
- 多图上传，服务端同时校验扩展名和真实内容类型（PNG / JPEG / GIF），单次请求上限 20MB
- 图片以 128 位随机 UUID 命名，公开直链 `GET /i/{uuid}.{ext}`，可长期缓存
- 相册链接分享：`GET /g/{shareID}`，随时开关，关闭后链接等同于不存在
- 每个相册可创建多个 API token，脚本通过 `POST /api/v1/upload` 上传并拿到 URL 和 Markdown
- 删除相册时级联删除图片记录和磁盘目录
- Docker Compose 一条命令启动，数据库迁移在启动时自动执行

## 一键启动

前置：Docker Desktop（Compose v2）。

```bash
git clone git@github.com:justyura/PhotoShare.git
cd PhotoShare
cp .env.template .env
docker compose up -d --build
```

`.env` 里至少要填 Postgres 的账号密码和 `CSRF_KEY`（32 字节随机串）。SMTP 只在重置密码时用到，可以先留空，但 `SMTP_PORT` 启动时必须能解析成数字。

启动后：

- Web：http://localhost:3000
- Adminer：http://localhost:3333（Server 填 `db`，用户名 / 密码 / 数据库取自 `.env`）
- Postgres：只在 Compose 网络内暴露，宿主机不映射端口

停止：

```bash
docker compose down
```

清空数据（数据库和图片都会删除）：

```bash
docker compose down -v
```

## 配置

| 变量 | 说明 |
|---|---|
| `PSQL_HOST` / `PSQL_PORT` | Postgres 地址；Compose 里是 `db:5432` |
| `PSQL_USER` / `PSQL_PASSWORD` / `PSQL_DATABASE` | Postgres 账号和库名 |
| `PSQL_SSLMODE` | 本地和 Compose 用 `disable` |
| `SMTP_HOST` / `SMTP_PORT` | 发信服务器 |
| `SMTP_USERNAME` / `SMTP_PASSWORD` | SMTP 凭据 |
| `SMTP_FROM` | 发件人地址 |
| `CSRF_KEY` | CSRF 密钥，必须是 32 字节 |
| `CSRF_SECURE` | 只通过 HTTPS 发送 CSRF cookie；线上设为 `true` |
| `SERVER_ADDRESS` | 监听地址，本地开发为 `localhost:3000`；容器里由 Dockerfile 设为 `0.0.0.0:3000` |
| `BASE_URL` | 对外地址，用来拼图片直链、相册分享链接和重置密码链接 |
| `IMAGES_DIR` | 图片目录，容器里是 `/data/images`，本地默认 `images` |

## 架构

```
浏览器 ──HTTP──▶ cmd/server（chi）
                   │  session cookie + CSRF
                   ├──▶ controllers ──▶ models ──▶ PostgreSQL
                   │                       └──▶ images/（磁盘）
                   └──▶ templates（embed）

API 客户端 ──Bearer token──▶ POST /api/v1/upload
```

| 目录 | 职责 |
|---|---|
| `cmd/server` | 入口：读取环境变量、执行迁移、注册路由 |
| `controllers` | HTTP 处理器：账号、相册、图片、上传 API |
| `models` | 数据库与磁盘操作，业务规则集中在这里 |
| `migrations` | goose 迁移，通过 `embed` 打进二进制 |
| `templates` | gohtml 模板，通过 `embed` 打进二进制 |
| `views` | 模板解析与执行 |
| `context` | 请求上下文中的当前用户和 API token |
| `errors` | 可展示给用户的错误信息 |
| `rand` | 加密安全的随机字符串，用于 session、token、UUID |

图片按相册分目录存放：`images/gallery-{id}/{uuid}.{ext}`。文件名是随机 UUID，公开 URL 无法枚举；数据库只记录 UUID、所属相册、扩展名和原始文件名。

## API

在相册编辑页创建 API token，然后用 Bearer 认证上传：

```bash
curl -H "Authorization: Bearer $PHOTOSHARE_TOKEN" \
     -F "file=@photo.png" \
     http://localhost:3000/api/v1/upload
```

图片直链和相册分享链接无需登录。完整接口、参数、错误码和网页路由见 [docs/API.md](docs/API.md)。

## 本地开发

```bash
cp .env.template .env
go run ./cmd/server
```

需要本地 Postgres；启动时会自动执行 `migrations/` 里的迁移。想让代码改动后自动重启，可以用 [modd](https://github.com/cortesi/modd)：

```bash
modd
```

`modd` 会在构建前先跑相关包的测试，然后构建并重启服务。目前项目还没有测试文件。

## 文档

- [CHANGELOG.md](CHANGELOG.md)
- [docs/API.md](docs/API.md)
