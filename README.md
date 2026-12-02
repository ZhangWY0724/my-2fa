# My 2FA · Cloudflare Workers 私有 2FA 令牌

一个轻量、零依赖、可一键部署到 **Cloudflare Workers** 的个人 2FA（TOTP）动态验证码工具。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ZhangWY0724/my-2fa)

## 功能特点

- **双模式共存**
  - **手动解析**：纯浏览器本地 Web Crypto 运算，支持 Base32 密钥与 `otpauth://totp/...` 链接，关闭即焚无缓存。
  - **我的令牌**：服务端加密存储固定 2FA 密钥，输入密码解锁后集中查看所有验证码，支持单卡一键复制与自动倒计时刷新。
- **安全架构**
  - **密钥永不下发**：所有 Base32 密钥保存在 Cloudflare 加密机密（Secrets）中，Worker 仅在服务端实时计算并返回当前 6 位验证码与下一组预览。
  - **严格会话保护**：采用 SHA-256 常量时间密码校验、HMAC-SHA256 签名 `HttpOnly + Secure + SameSite=Strict` Cookie，默认 10 分钟自动过期。
  - **零外联与严格 CSP**：前端无第三方 CDN 依赖，禁止外域连接，响应头统一禁用缓存（`Cache-Control: no-store`）。
- **域名无关**：开箱支持 `*.workers.dev`、独立子域名（如 `2fa.example.com`）或顶级域名（如 `example.com`）。

## 一键部署与配置

### 1. 部署到 Cloudflare Workers

点击上方 **Deploy to Cloudflare** 按钮（或在 Cloudflare 控制台 → **Workers 和 Pages** → **创建** → **导入存储库**），完成首次部署。

### 2. 配置 3 个机密变量（Secrets）

首次部署完成后，进入 Cloudflare 控制台 → 你的 Worker → **设置（Settings）** → **运行时变量和密钥（Variables and Secrets）** → **添加**，**类型全部选择「密钥（Secret）」**（请勿选择普通「变量」，也不要写入 `wrangler.jsonc`）：

| 名称 | 说明 |
| --- | --- |
| `TOTP_PASSWORD` | 网页解锁密码（建议使用 12 位以上字母 + 数字 + 符号强密码） |
| `SESSION_SECRET` | 32 位以上随机字符串，用于给登录会话 Cookie 签名 |
| `TOTP_SECRETS` | JSON 数组格式的 2FA 密钥列表（详见下方示例） |

`TOTP_SECRETS` 示例：

```json
[
  { "name": "GitHub", "account": "u***@example.com", "secret": "JBSWY3DPEHPK3PXP" },
  { "name": "Google", "account": "g***@gmail.com", "secret": "NB2HI4DTHIXS653XO4XHS" }
]
```

每个条目支持以下字段：
- `name`（必填）：平台或服务名称
- `secret`（必填）：Base32 密钥（自动兼容空格、连字符、大小写及省略 `=` 填充）
- `account`（可选）：账号或脱敏后的邮箱备注
- `digits`（可选）：验证码位数，`6`（默认）或 `8`
- `period`（可选）：刷新周期（秒），默认 `30`
- `algorithm`（可选）：`SHA-1`（默认）、`SHA-256`、`SHA-512`

## 推荐安全加固

如果你绑定了自己的自定义域名（如 `2fa.example.com`），强烈建议再做两步加固：

1. **配置 WAF 速率限制规则**：在域名 → **安全性 → WAF → 速率限制规则** 中新建规则，匹配 `URI 路径 等于 /api/login`，限制单 IP 每 10 秒超过 3~5 次请求即 **阻止（Block）**。
2. **关闭 `workers.dev` 旁路**：在 Worker → **域** 中关闭生产与预览的 `*.workers.dev` 开关（或在自己 Fork 后的 `wrangler.jsonc` 中添加 `"workers_dev": false` 与 `"preview_urls": false`），确保所有流量必须经过自定义域名的 WAF 保护。

## 社区支持

[![LINUX DO](https://img.shields.io/badge/LINUX_DO-社区支持-1c1c1e?style=for-the-badge&logo=linux&logoColor=FCC624)](https://linux.do/)

欢迎前往 [LINUX DO](https://linux.do/) 社区交流讨论与反馈建议。

## License

[MIT](./LICENSE)
