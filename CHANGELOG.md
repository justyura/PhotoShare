# Changelog

本项目的所有重要变更都会记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [Unreleased]

## [1.0.0] - 2026-12-20

首个公开版本。项目从 2025-04 的单体原型，演进为现在这套账号、相册、图片直链和上传 API。

### Added

- **账号**：邮箱 + 密码注册与登录，密码用 bcrypt 哈希，邮箱统一转小写（`132900b`）。
- **会话**：session 存在 Postgres，浏览器只拿到随机 token；同一账号只保留一个有效会话（`36d217d`、`ee0ac8b`）。
- **安全**：网页路由启用 CSRF 保护，写操作要求登录（`28a11ce`、`2737f65`）。
- **密码重置**：通过邮件发送一次性链接，1 小时内有效，使用后立即失效（`aee70c2`）。
- **相册**：创建、改名、删除相册，按用户隔离（`3f3655d`、`de00e62`）。
- **图片**：多图上传，服务端同时校验扩展名和真实内容类型（PNG / JPEG / GIF）（`7ea79e7`、`2f090d0`）。
- **图片**：文件以 128 位随机 UUID 命名，提供公开直链 `GET /i/{uuid}.{ext}`（`1f64aaf`）。
- **分享**：相册可通过 `GET /g/{shareID}` 只读分享，128 位 share ID，可随时关闭（`667afb3`）。
- **API**：每个相册可创建多个 API token，`POST /api/v1/upload` 返回图片 URL 和 Markdown（`5031556`、`0191f39`）。
- **部署**：Dockerfile 与 Compose 配置，Postgres、Adminer 和应用一条命令启动（`a3aede3`）。
- 单次上传限制为 20MB。

### Changed

- HTTP 路由从标准库切换到 Chi（`80618e4`）。
- 图片元数据存 Postgres，文件按相册分目录落在磁盘（`1f64aaf`）。
- 删除相册时一并删除图片记录和磁盘目录（`ab6d3fe`）。
- 重置密码链接改用 `BASE_URL` 拼接，不再依赖请求的 Host（`94d4db8`）。
- 发件人地址从 `SMTP_FROM` 读取，不再硬编码（`333999b`）。

### Removed

- 旧的手写 SQL 文件，改为 goose 迁移（`7adb6d8`）。
- 未使用的 tailwind 构建流程（`0e9b9bb`）。
- `.idea`、`.DS_Store` 移出版本控制（`6e0d782`、`038aacb`）。

### Fixed

- 登录失败时显示友好错误，而不是 500（`1e3439d`）。
- `cmd/` 未纳入版本控制导致项目无法构建（`e9cb550`）。
- `image/jpeg` 被内容类型校验误拒（`a1bfb70`）。
- 图片 URL 中的特殊字符未转义（`c462577`）。
- 登录、登出重定向和「查收邮件」页面（`2f6e3e2`）。

[Unreleased]: https://github.com/justyura/PhotoShare/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/justyura/PhotoShare/releases/tag/v1.0.0
