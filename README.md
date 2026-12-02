# My 2FA

基于 Cloudflare Workers 的个人 2FA 动态验证码工具，支持：

- **手动解析**：纯浏览器本地 Web Crypto 运算，支持 Base32 密钥与 `otpauth://totp/...` 链接。
- **我的令牌**：服务端加密存储固定 2FA 密钥，密码解锁后由 Worker 实时计算并返回验证码（原始密钥永不下发到前端）。

## 部署到 Cloudflare Workers

1. 在 Cloudflare **Workers 和 Pages** 中创建名为 `my-2fa` 的 Worker，并绑定本仓库。
2. 在 **设置 → 域和路由** 中绑定自定义子域名（例如 `2fa.io70.com`）。
3. 首次部署完成后，在 **设置 → 运行时变量和密钥** 中添加 3 个类型为 **密钥（Secret）** 的变量：
   - `TOTP_PASSWORD`：解锁密码（建议 12 位以上强密码）
   - `SESSION_SECRET`：32 位以上随机字符串（用于签名会话 Cookie）
   - `TOTP_SECRETS`：JSON 数组格式的 2FA 密钥列表，例如：
     ```json
     [
       { "name": "GitHub", "account": "u***@example.com", "secret": "BASE32SECRET" }
     ]
     ```
4. 建议在域名 WAF 的 **速率限制规则** 中为 `/api/login` 添加限流规则以防暴力破解。
