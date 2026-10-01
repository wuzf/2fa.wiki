# 快速开始

目标：部署自己的实例，添加一个账户，验证取码，并保留一份可恢复的备份。已有实例的用户可从“首次登录”开始。

## 1. 部署实例

准备 GitHub 和 Cloudflare 账户，点击 [Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/?url=https://github.com/wuzf/2fa)，按页面提示授权并完成部署。部署完成后打开 Cloudflare 提供的 HTTPS 地址。

一键部署会创建你自己的 GitHub 仓库和 Worker；部署流程配置 `SECRETS_KV` 存储与 `SECRETS_STORE` 协调存储。手动部署、自己的域名和构建命令见[部署指南](Deployment)。

## 2. 首次登录

新实例首次访问会进入设置页面，选择界面语言，创建管理密码并确认。已有实例直接使用现有管理密码登录。新密码至少 8 位，且必须同时包含大写字母、小写字母、数字和特殊字符；建议用密码管理器生成唯一密码。

这是管理整个实例的密码，与各网站的登录密码、验证密钥、Cloudflare 账户密码都不同。部署完成后应及时完成首次设置，再添加真实账户。

## 3. 配置存储加密

建议在保存真实密钥前设置 `ENCRYPTION_KEY`，并立即保存原始值。可在自己的终端生成 32 字节 Base64 密钥：

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

在 **Cloudflare Dashboard → 你的 Worker → Settings → Variables and Secrets** 中添加同名 **Secret**，保存并使新配置生效。不同 Dashboard 版本的菜单名称可能略有不同。

Cloudflare 保存 Secret 后不会再次显示原始值。将其保存在密码管理器或离线安全位置；管理密码不能代替它解密数据。当前未配置时应用也可运行，但服务端数据以明文保存。详细边界见[安全与隐私](Security)。

## 4. 添加第一个账户

1. 在目标网站的安全设置中启用“验证器应用”或“两步验证”，获取二维码或 Base32 密钥。
2. 在 2FA 页面点击右下角 **➕**，扫码、选择二维码图片、粘贴截图，或填写名称、账户和密钥。
3. 检查识别结果。大多数网站使用默认 TOTP、6 位、30 秒、SHA1；若网站要求不同参数，以网站给出的配置为准。
4. 保存后点击验证码复制，回到目标网站完成首次验证，并保存该网站提供的恢复码。

迁移已有验证器请参阅[导入与导出](Import-and-Export)。确认新实例能成功登录目标网站后，再决定是否停用旧验证器。

## 5. 保存备份

点击悬浮菜单中的 **批量导出**，导出一份自己可以保管和识别的文件。常规导出包含验证密钥，应保存在受保护的位置。

应用还会自动创建备份。进入 **还原配置** 可以查看、预览和导出备份；进入 **设置 → 同步设置** 可以配置远程存储。自动备份与人工导出有不同的加密和恢复方式，详见[备份与恢复](Backup-and-Restore)。

建议记录三类恢复材料：实例访问地址与管理密码、原始 `ENCRYPTION_KEY`（如已配置）、可恢复的账户备份。它们用途不同，不能相互替代。

## 6. 在其他设备上使用

- **另一台电脑或手机**：打开同一个实例地址，使用管理密码登录。
- **手机应用入口**：iOS Safari“分享 → 添加到主屏幕”；Android Chrome 菜单中安装或添加到主屏幕。首次联网登录并加载账户后，才能使用已缓存的离线功能。见 [PWA](PWA)。
- **浏览器填码**：安装“2FA 验证助手”，填写自己的实例地址，并在同一浏览器登录实例。自动填充需要逐个网站授权。见[浏览器扩展](Browser-Extension)。

## 7. 后续维护

更新版本前先导出数据，确认原加密密钥已保存，再按[升级与回滚](Upgrade-and-Rollback)原地升级。不要删除 Worker 或 KV 来处理升级问题。

无法登录、验证码不对、备份不出现等问题可从[常见问题](FAQ)开始排查。

依据：[README](https://github.com/wuzf/2fa/blob/main/README.md)、[密码设置实现](https://github.com/wuzf/2fa/blob/main/src/utils/auth.js)、[部署指南](https://github.com/wuzf/2fa/blob/main/docs/DEPLOYMENT.md)。
