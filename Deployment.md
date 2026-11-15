# 部署指南

2FA Manager 运行在 Cloudflare Workers 上，账户数据保存在 Workers KV；标准部署同时启用 Durable Object，保护多设备同时修改账户的场景。

第一次使用也可以先读[快速开始](Quick-Start)。已有实例请直接使用[升级与回滚](Upgrade-and-Rollback)，避免误建新的账户库。

## 选择部署方式

| 方式            | 适合谁                                   | 特点                                                                                    |
| --------------- | ---------------------------------------- | --------------------------------------------------------------------------------------- |
| 一键部署        | 希望通过网页完成安装的用户               | 创建自己的 GitHub 仓库并连接 Cloudflare 自动构建                                        |
| 源码 + Wrangler | 需要控制名称、绑定、路由和多个环境的用户 | 使用项目部署脚本构建 Worker、注入缓存版本、核对 KV，并部署完整配置                      |
| 单文件 Worker   | 已有自己的部署流程的用户                 | 需要自行配置 KV、Cron；单独粘贴代码不会自动创建 Durable Object 绑定，没有它不能安装主题 |

## 一键部署

[![部署到 Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/wuzf/2fa)

1. 准备 GitHub 和 Cloudflare 账户，打开上方部署按钮。
2. 按页面提示授权 GitHub，选择仓库名和 Worker 名称，完成部署。
3. 进入 Cloudflare 的 Worker 详情页，记下分配的 `https://<你的 Worker>.<子域>.workers.dev` 地址。
4. 在 **Settings → Bindings** 中核对 `SECRETS_KV` 与 `SECRETS_STORE`。
5. 按下一节配置加密密钥，然后访问应用完成首次密码设置。

仓库的 `wrangler.toml` 已声明存储绑定和迁移，但不含 KV ID。首次部署时 Wrangler 创建并绑定名为 `<Worker 名>-secrets-kv` 的 KV，后续部署按这个名称找到并复用它。Cloudflare 部署页面中的 **Name your KV namespace** 会另外创建一个 KV（默认名为 `2fa`），它不会被绑定，始终为空。实际账户库以 Worker 的 `SECRETS_KV` 绑定为准；要删除那个空 KV，先在 **Settings → Bindings** 确认 `SECRETS_KV` 指向的不是它。不要凭命名猜测、删除或替换账户库。

如果自行设置 Workers Builds，请把部署命令设为：

```bash
npm run deploy
```

它会构建带构建身份的 Worker（页面、主题离线快照和功能模块据此匹配），为 Service Worker 注入新版本，并核对账户库。不要直接写 `npx wrangler deploy`：绕过项目构建器时只提供内置界面，不能发布主题。Cloudflare 实际使用的 Worker 名称可能与 `wrangler.toml` 不同，脚本会读取平台提供的 `WRANGLER_CI_OVERRIDE_NAME` 来定位已有 KV；不需要手工配置这个变量。

## 配置加密密钥

`ENCRYPTION_KEY` **可选，但强烈建议生产环境设置**。未配置时账户密钥、服务器备份及相应远程存储凭据以明文保存在 KV 中；配置后支持 AES-GCM 256 位加密。

生成 32 字节随机密钥：

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

也可以使用 `openssl rand -base64 32`。在 Worker 的 **Settings → Variables and Secrets** 添加：

| 项目 | 值                     |
| ---- | ---------------------- |
| 类型 | Secret                 |
| 名称 | `ENCRYPTION_KEY`       |
| 值   | 刚生成的 Base64 字符串 |

保存并部署后，把原始值单独保存到密码管理器。Cloudflare 不会再次显示 Secret 原值；管理密码无法代替它解密数据。已有加密数据时必须继续使用原密钥，不能通过重新生成来修复解密问题。

设置密钥不会把历史明文备份批量改写为密文；后续账户写入和新建备份才使用新配置。完整说明见[配置参考](Configuration)和[安全说明](Security)。

## 首次访问

首次访问会跳转到 `/setup`。选择语言并设置管理密码，密码至少 8 位，且包含大写字母、小写字母、数字和特殊字符。确认后会自动登录。

每个部署使用一套管理密码和账户库。这里创建的是应用管理密码，服务商的 TOTP/HOTP 密钥稍后在应用中导入或添加。公开地址部署完成后应及时完成初始化。

## 使用命令行部署

准备当前受支持的 Node.js LTS、npm 和 Git。使用项目依赖中的 Wrangler，避免全局版本与项目不一致。

### 1. 获取源码和登录

```bash
git clone https://github.com/wuzf/2fa.git
cd 2fa
npm install
npx wrangler login
```

浏览器打开后完成 Cloudflare 授权。如果未自动打开，可复制终端显示的授权地址。

### 2. 确认 Worker 和存储

在 `wrangler.toml` 顶层修改 `name`，保留 `main`、`SECRETS_KV`、`SECRETS_STORE` 和 `migrations`。同一 Cloudflare 账户下的独立部署请使用不同名称和账户库。

首次部署可保留无 ID 的 `SECRETS_KV` 声明，让部署流程创建资源。希望明确指定存储时，先创建命名空间：

```bash
npx wrangler kv namespace create SECRETS_KV
```

将返回的 ID 填入原有绑定块，勿新增第二个同名绑定：

```toml
[[kv_namespaces]]
binding = "SECRETS_KV"
id = "替换为自己的生产 KV ID"
```

`preview_id` 只在需要远程预览 KV 时另行创建和配置；它不代替独立开发环境，也不是本地开发的必填项。已有部署应从 Dashboard 核对并复用原库。

### 3. 设置 Secret 并部署

```bash
npx wrangler secret put ENCRYPTION_KEY
npm run deploy
```

运行 `secret put` 后交互式粘贴密钥。首次使用时，Wrangler 若提示创建尚不存在的 Worker，确认目标名称后按提示完成。

部署成功后访问输出的地址，完成首次设置。常用脚本如下：

| 命令                     | 行为                                      |
| ------------------------ | ----------------------------------------- |
| `npm run deploy`         | 默认部署顶层生产配置，使用时间戳缓存版本  |
| `npm run deploy:git`     | 使用 Git 提交生成缓存版本                 |
| `npm run deploy:package` | 使用 `package.json` 版本生成缓存版本      |
| `npm run deploy:dev`     | 部署 `development` 环境                   |
| `npm run dev`            | 启动本地开发，默认选择 `development` 环境 |

部署环境按显式 `--env`、环境变量 `CLOUDFLARE_ENV` 的顺序选择，两者均未设置时才使用顶层生产配置。例如 `npm run deploy -- --env development` 与 `deploy:dev` 都明确选择开发环境；执行生产部署前应确认终端或构建平台未设置其他 `CLOUDFLARE_ENV`。

常规重复部署推荐时间戳策略；应用代码改变但包版本不变时，`deploy:package` 可能沿用相同缓存版本。

### 部署脚本如何选择 KV

脚本始终优先保留目标环境中明确填写的 `SECRETS_KV.id`。未填写 ID 时，只复用与实际 Worker 和环境名称精确匹配的唯一账户库；找不到时交给 Wrangler 创建。多个匹配结果、无效 ID、无法获取 KV 列表等情况会停止部署，需要先明确绑定。

脚本不修改原始 `wrangler.toml`。它先构建带内容哈希 `buildId`（构建身份）的 Worker，再把版本号、构建入口和自动解析的 ID 写入根目录的 `wrangler.deploy.<进程号>.tmp.toml`，完成后删除。异常中断留下的同名临时文件可在确认没有部署进程使用后删除。构建产物位于 `.wrangler/` 下，不要提交到仓库。

## 开发环境隔离

项目提供 `development` 环境，默认 Worker 名称为 `2fa-dev`。开发 KV、Durable Object 绑定及 Secrets 应独立配置，不能把生产 ID 复制过去。

```bash
npx wrangler secret put ENCRYPTION_KEY --env development
npm run deploy:dev
```

如生产环境配置了自定义域名，建议在 `[env.development]` 中显式配置 `routes = []` 或独立测试域名，避免开发部署继承生产路由。绑定项不会继承，必须保留开发环境自己的 `SECRETS_KV`、`SECRETS_STORE` 声明；顶层迁移会继承。完整示例见[配置参考](Configuration)。

## 自定义域名

在 Cloudflare Worker 的 **Settings → Domains & Routes**（部分界面位于 **Triggers**）添加 Custom Domain。也可以在 `wrangler.toml` 顶层、任何 `[表]` 之前配置：

```toml
routes = [
  { pattern = "2fa.example.com", zone_name = "example.com", custom_domain = true }
]
```

然后执行 `npm run deploy`。应用的 Cookie、PWA 和浏览器离线数据按域名区分，换域名后通常需要重新登录和安装 PWA。配置 OneDrive / Google Drive 时，同时更新 `OAUTH_REDIRECT_BASE_URL` 和服务商中的回调地址，见[远程存储](Cloud-Storage)。

## 单文件部署的边界

`npm run build` 输出 `dist/worker.js`，同时生成 `worker.metadata.json` 和部署说明 `DEPLOY.md`；`npm run build:minify` 生成压缩版本。GitHub Release 附件中的这三个文件由发布工作流从对应标签执行 `npm run build` 生成（未压缩）。`worker.js` 已内嵌构建身份，可以直接部署，文件开头的注释标明版本。

直接在 Dashboard 粘贴 `worker.js` 时仍需自行绑定 `SECRETS_KV`、配置 Secrets 和 Cron。仅上传 JavaScript 不会创建 `SECRETS_STORE` 及其迁移；应用可运行，但多个 Worker 实例同时修改时仍可能互相覆盖，也只能预览内置主题，不能安装主题或应用外观。要获得标准部署的并发保护和主题功能，应通过带完整 `wrangler.toml` 的源码部署流程安装。

## 部署后检查

1. 首次设置和退出后重新登录均正常。
2. 添加一条测试账户，刷新后仍存在，验证码与原验证器一致。
3. Dashboard 中 `SECRETS_KV` 指向预期账户库，`SECRETS_STORE` 已绑定。
4. 启用加密后，完成一次账户保存，KV 的 `secrets` 值应为 `v1:` 开头的密文。
5. 导出一份本地备份，检查文件内容，并参照[备份与恢复](Backup-and-Restore)验证恢复预览。
6. 需要使用主题时，打开 **设置 → 外观与主题**，确认可以预览和安装主题，见[主题与自定义代码](Themes)。

## 维护与部署排错

| 现象                              | 检查与处理                                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------------------ |
| 一键部署提示 Repository not found | 核对 GitHub 登录状态以及 Cloudflare 对目标仓库的访问授权                                               |
| 无法核对已有 KV                   | 检查 Wrangler 登录/账户，使用 `npx wrangler kv namespace list` 核对；必要时在目标环境明确填写原库 ID   |
| 找到多个可能的账户库              | 在 Dashboard 找到当前 Worker 的实际绑定，明确填写该 ID；不要任选或创建新库                             |
| 服务未配置 / Unknown binding      | 检查 `SECRETS_KV` 名称、ID、环境；检查 `SECRETS_STORE` 与类名 `SecretsStore` 是否配套                  |
| Error 1101 或 500                 | 查看 Cloudflare 日志或 `npx wrangler tail`，按实际异常定位；绑定问题只是可能原因之一                   |
| 刚部署页面仍旧                    | 先核对线上部署的 Git 提交，再关闭所有 2FA 页面后重新打开；仍异常则排查 [PWA 缓存](PWA)                 |
| 主题或自定义代码导致页面无法操作  | 访问 `/?safeMode=1` 使用基础界面修正，保存后点 **退出安全模式**，见[主题与自定义代码](Themes#安全模式) |
| 不能安装主题，提示需要构建应用    | 用 `npm run deploy` 或 `npm run dev` 部署/运行；直接 `wrangler deploy` 源码时只提供内置界面            |
| Cron 没有新备份                   | 确认已部署触发器；没有账户或数据未变化时不会生成新备份                                                 |
| 跨域 / CORS 报错                  | 核对页面域名与回源 Host；优先使用 Cloudflare 原生自定义域名，避免反向代理改写来源                      |

忘记管理密码、加密密钥问题和数据恢复见[常见问题](FAQ)、[安全说明](Security)。排查时可以分享版本、状态码和脱敏日志，勿提交账户密钥、备份内容、Cookie 或 Secret 原值。

依据：[部署文档](https://github.com/wuzf/2fa/blob/main/docs/DEPLOYMENT.md) · [标准配置](https://github.com/wuzf/2fa/blob/main/wrangler.toml) · [部署脚本](https://github.com/wuzf/2fa/blob/main/scripts/deploy.js) · [KV 选择逻辑](https://github.com/wuzf/2fa/blob/main/scripts/deploy-namespace.js)。
