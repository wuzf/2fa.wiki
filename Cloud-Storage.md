# 云存储配置

项目支持将新备份自动推送到 WebDAV、S3 兼容存储、Google Drive 和 OneDrive。入口为「设置 → 同步设置」。每个目标可以独立启用、暂停和编辑，并记录最近成功与错误状态。WebDAV、S3 提供「测试连接」按钮；Google Drive、OneDrive 在授权完成后自动测试连接。界面按每类最多 5 个目标设计。

这是一套**备份推送**功能。它不会双向同步其他验证器的数据，不会自动拉取网盘中的历史文件，也不会因本地 KV 清理而删除远程备份。恢复流程见[备份与恢复](Backup-and-Restore)。

## 所有存储共用的行为

| 项目     | 行为                                                                                                                           |
| -------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 触发     | 手动备份、数据变更备份，以及确实生成新文件的 Cron 备份。                                                                       |
| 推送对象 | 所有已启用目标；新增目标后应手动备份一次（网页界面无按钮，方式见[备份与恢复](Backup-and-Restore)），不会自动补传全部历史文件。 |
| 文件格式 | 使用「设置 → 偏好设置 → 批量导出和备份导出偏好格式」：JSON、TXT、CSV 或 HTML。                                                 |
| 文件加密 | 有 `ENCRYPTION_KEY` 时推送加密原文，远程文件内容以 `v1:` 开头；扩展名仍保留所选格式。                                          |
| 凭据存储 | 配置与令牌存入 KV，有 `ENCRYPTION_KEY` 时加密；未配置时以明文保存并给出提示。                                                  |
| 失败影响 | 远程推送失败不会撤销 KV 备份。应查看每个目标的状态，不能仅凭「备份成功」判断所有副本成功。                                     |
| 历史保留 | 由存储平台或用户管理；站内 `maxBackups` 只影响 KV。                                                                            |

新配置加密密钥不会立即重写所有旧凭据；旧明文配置仍可读取，后续保存、重新授权等写入才使用当前密钥。部署前应先配置并安全备份 `ENCRYPTION_KEY`，参见[安全说明](Security)。

## WebDAV

适用于提供 HTTPS WebDAV 服务的 Nextcloud、Alist、NAS 等。填写的是 WebDAV 服务地址，不是网盘网页地址或分享链接。

| 字段              | 含义与示例                                                                  |
| ----------------- | --------------------------------------------------------------------------- |
| 目标名称 `name`   | 自定义识别名称，最多 30 字符。                                              |
| 服务地址 `url`    | 必须 HTTPS，例如 `https://dav.example.com/remote.php/dav/files/your-user`。 |
| 用户名 `username` | WebDAV 登录用户。                                                           |
| 密码 `password`   | WebDAV 密码或平台专用应用密码；首次保存必填，编辑时留空会沿用已保存的密码。 |
| 路径 `path`       | 相对于服务地址的目录，默认 `/`，例如 `/2FA-Backups`。                       |

1. 在存储服务中启用 WebDAV，并为专用用户授予备份目录的读写权限。
2. 在「WebDAV 同步」添加目标并测试连接。
3. 保存、确认目标开关已启用，然后手动备份一次。
4. 到远程目录确认出现 `backup_*` 文件，并核对站内成功时间。

上传使用 HTTP Basic 身份认证和 `PUT`。目录不存在且服务返回 404/409 时，会尝试 `MKCOL` 创建目录再上传；连接请求设有超时，所以测试失败还需检查外网可达性、证书、目录权限和服务支持的方法。

项目记录过特定 Cloudflare Workers 到坚果云 WebDAV 链路返回 520 的兼容性问题。应从已部署的 Worker 实际测试，不能仅用本地电脑连接成功来判断。该案例不表示所有经过 Cloudflare 的 WebDAV 服务都不支持。详见[WebDAV 520 案例](https://github.com/wuzf/2fa/blob/main/docs/case-cloudflare-workers-webdav-520.md)。

## S3 兼容存储

适用于 Cloudflare R2、AWS S3、MinIO 等具有兼容 API 的服务。先在平台创建 Bucket 和专用访问凭据。

| 字段                                | 含义                                                                                                                             |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 目标名称 `name`                     | 最多 30 字符。                                                                                                                   |
| Endpoint `endpoint`                 | HTTPS API 根地址；不要重复填入 Bucket。R2 形如 `https://<ACCOUNT_ID>.r2.cloudflarestorage.com`，AWS 可用对应区域的 S3 服务端点。 |
| Bucket `bucket`                     | 已创建的桶名。                                                                                                                   |
| Region `region`                     | 默认 `auto`，适用于 R2；AWS 等填写平台实际区域。                                                                                 |
| Access Key ID `accessKeyId`         | 存储服务访问凭据 ID。                                                                                                            |
| Secret Access Key `secretAccessKey` | 对应密钥；首次保存必填，编辑时留空保留已有值。                                                                                   |
| Prefix `prefix`                     | 可选对象前缀，例如 `2fa/backups/`；留空上传到桶根目录。                                                                          |

代码采用路径形式访问：`<Endpoint>/<Bucket>/<Prefix><备份文件名>`，使用 AWS Signature V4。存储服务必须支持这一寻址方式；控制台网页地址不能代替 API Endpoint。

连接测试先执行 `ListObjectsV2`，再写入 `.2fa-s3-test.txt`，所以凭据需能列出目标桶并写入目标路径。测试文件可以在平台手动删除。启用后执行一次实际备份，确认文件出现；按需在存储平台设置生命周期或版本保留策略。

## Google Drive 与 OneDrive：先配置 OAuth 应用

这两种服务需要一次性的部署端配置，再由站内目标授权访问具体账号。两者只用其一时，只需配置对应的一组凭据。

| 服务         | Worker Secret                                          | 精确回调路径                   |
| ------------ | ------------------------------------------------------ | ------------------------------ |
| Google Drive | `GOOGLE_DRIVE_CLIENT_ID`、`GOOGLE_DRIVE_CLIENT_SECRET` | `/api/gdrive/oauth/callback`   |
| OneDrive     | `ONEDRIVE_CLIENT_ID`、`ONEDRIVE_CLIENT_SECRET`         | `/api/onedrive/oauth/callback` |

以站点 `https://2fa.example.com` 为例，注册的完整回调地址是：

```text
https://2fa.example.com/api/gdrive/oauth/callback
https://2fa.example.com/api/onedrive/oauth/callback
```

默认用当前访问域名生成回调地址；可选普通变量 `OAUTH_REDIRECT_BASE_URL=https://2fa.example.com` 用于固定外部地址。协议、主机和路径必须与平台登记完全一致，不要把 callback 路径写进该基础地址变量。该变量应写入 `wrangler.toml` 的 `[vars]` 或添加为 Secret：项目未开启 `keep_vars`，在 Dashboard 添加的 Text 类型变量会在下次部署时被移除，见[配置参考](Configuration#运行时-secrets-和变量)。

在 Cloudflare Worker「Settings → Variables and Secrets」将客户端凭据保存为 Secret，或通过 CLI 逐项设置：

```powershell
npx wrangler secret put GOOGLE_DRIVE_CLIENT_ID
npx wrangler secret put GOOGLE_DRIVE_CLIENT_SECRET
npx wrangler secret put ONEDRIVE_CLIENT_ID
npx wrangler secret put ONEDRIVE_CLIENT_SECRET
```

按所选服务执行对应命令即可；每条命令会提示输入值。不要把真实凭据提交到仓库。完成变量配置并使部署生效后，再回到站内授权。

### Google Drive 初始化

1. 打开 [Google Cloud Console](https://console.cloud.google.com/)，创建或选择项目。
2. 在该项目启用 **Google Drive API**。只创建 OAuth 客户端而未启用 API，会导致授权成功但写入失败。
3. 在 Google Auth Platform 配置应用名称、联系邮箱和 Audience。个人外部账号使用 External；若保持 Testing，将实际登录邮箱加入 Test users，并留意测试状态对刷新令牌有效期的限制。
4. 配置 Data Access，当前代码请求下列三个 scope：

```text
https://www.googleapis.com/auth/drive.file
https://www.googleapis.com/auth/userinfo.email
https://www.googleapis.com/auth/userinfo.profile
```

5. 创建 **Web application** 类型 OAuth Client，添加 Google Drive 的完整回调地址。
6. 把 Client ID 与 Client Secret 保存到对应 Worker Secrets。

`drive.file` 用于应用创建或获授权的文件，两个用户信息 scope 用于展示绑定账号。默认目录 `/2FA-Backups` 从 Google Drive 根目录逐层查找或创建；不要假定该权限能读取整个网盘已有文件。

[查看 Google Drive 回调地址截图](https://github.com/wuzf/2fa/blob/main/docs/images/cloud-drive-setup/gdrive-09-redirect-uri.png) · [完整图文教程](https://github.com/wuzf/2fa/blob/main/docs/CLOUD_DRIVE_SETUP.md)

### OneDrive 初始化

1. 打开 [Microsoft Entra 管理中心](https://entra.microsoft.com/)，进入 App registrations，新建应用。
2. 在“支持的帐户类型”中选择**支持多租户**的选项。需要个人 Microsoft 账号时，选择“任何组织目录中的帐户以及个人 Microsoft 帐户”；仅用于工作或学校账号时，可选择“任何组织目录中的帐户”。当前代码固定使用 Microsoft `common` 端点，不能选择默认的“仅此组织目录中的帐户”（单租户），否则授权可能报 `AADSTS50194`。
3. 添加 **Web** 平台和 OneDrive 的完整回调地址。
4. 添加 Microsoft Graph 委托权限，并根据租户政策完成管理员同意。当前代码请求：

```text
offline_access
User.Read
Files.ReadWrite.AppFolder
```

5. 在 Certificates & secrets 新建 Client secret，立即保存其 **Value**，不要误填 Secret ID；记录到期日。
6. 把 Application (client) ID 与 secret Value 保存到对应 Worker Secrets。

`offline_access` 用于续期，`User.Read` 用于账号信息，`Files.ReadWrite.AppFolder` 用于应用专属目录。`folderPath` 默认 `/2FA-Backups`，实际位于 OneDrive 应用文件夹 `approot` 之下，并非整个网盘的根目录。

[查看 OneDrive 回调配置截图](https://github.com/wuzf/2fa/blob/main/docs/images/cloud-drive-setup/onedrive-07-redirect-uri.png) · [完整图文教程](https://github.com/wuzf/2fa/blob/main/docs/CLOUD_DRIVE_SETUP.md)

### 在站内绑定账号

进入对应同步页，填写目标名称（最多 30 字符）和备份目录 `folderPath`（默认 `/2FA-Backups`，最长 200 字符，不允许 `.`、`..` 路径段），点击「保存并授权」，在弹窗中登录和同意权限。

首次授权保存成功后目标自动启用，然后执行连接测试；重新授权会保留之前的启用/暂停状态。**授权成功和连接测试成功不同**：自动连接测试返回失败时，授权仍保留，但目标会自动暂停。修复问题后重新授权以重试测试，并按需手动启用；如果流程中途异常，还应核对目标实际状态。确认连接成功后，再手动备份一次验证真实文件。

OAuth state 有效期为 10 分钟。授权页停留过久时，从站内重新发起；浏览器拦截弹窗时，允许当前站点弹窗后重试。应用会使用刷新令牌续期访问，客户端密钥过期、用户撤销授权或平台限制均可能导致后续推送失败。

## 常见错误

| 错误或现象                | 排查方向                                                                                  |
| ------------------------- | ----------------------------------------------------------------------------------------- |
| 服务端未配置 OAuth 凭据   | 确认当前部署环境的对应两个 Secret 已生效，名称和大小写正确。                              |
| `redirect_uri_mismatch`   | 对照地址栏域名、`OAUTH_REDIRECT_BASE_URL` 和平台登记的完整回调地址。                      |
| Google `access_denied`    | 检查 Audience、测试用户、账号及组织政策；需要公开应用时按 Google 当前要求配置发布和验证。 |
| Google Drive API 尚未启用 | 在 OAuth 客户端所属的同一个 Google Cloud 项目启用 API。                                   |
| OneDrive 需要管理员批准   | 由租户管理员审核所需委托权限。                                                            |
| WebDAV 401/403            | 检查应用密码、账号权限和目录权限。                                                        |
| S3 403                    | 同时检查 Access Key、区域、桶/路径权限及列举权限。                                        |
| 已备份但网盘没有文件      | 检查目标开关、最近错误；确认新建目标后已实际生成新备份。                                  |
| 远程 JSON 无法打开        | 若文件以 `v1:` 开头，它是加密备份；通过项目恢复/导出并使用原 `ENCRYPTION_KEY`。           |

源码依据：[配置校验](https://github.com/wuzf/2fa/blob/main/src/utils/validation.js)、[WebDAV](https://github.com/wuzf/2fa/blob/main/src/utils/webdav.js)、[S3](https://github.com/wuzf/2fa/blob/main/src/utils/s3.js)、[Google Drive](https://github.com/wuzf/2fa/blob/main/src/utils/gdrive.js)、[OneDrive](https://github.com/wuzf/2fa/blob/main/src/utils/onedrive.js)、[OAuth](https://github.com/wuzf/2fa/blob/main/src/utils/oauth.js)。

[返回首页](Home) · [备份与恢复](Backup-and-Restore) · [配置参考](Configuration) · [安全说明](Security)
