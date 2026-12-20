# 升级与回滚

升级会继续使用现有 Worker、KV 和 Secrets。保留原始 `ENCRYPTION_KEY`、账户库 ID、自定义域名和迁移历史，是数据能够继续读取的前提。

## 操作前准备

1. 在应用中导出一份最新本地备份，按[备份与恢复](Backup-and-Restore)确认能解析，记录账户数量；HOTP 用户同时核对计数器。
2. 记录当前应用版本、线上部署的 Git 提交和 `SECRETS_KV` 绑定；保存本地部署配置和原始 `ENCRYPTION_KEY`。
3. 阅读目标版本的发布说明，检查新增绑定和迁移要求。

正常升级不要删除或重建 Worker、GitHub 仓库和 KV，也不要重新生成加密密钥。备份用于出现问题时恢复，普通升级不需要导入或恢复一次备份。

**从 v1.11.0 之前升级、回滚到 v1.11.0 之前，以及回滚后再次升级时，部署生效的前后各约一分钟内停止所有账户修改。** 包括新增、编辑、删除、导入、恢复，以及复制会推进计数器的 HOTP 验证码。暂停所有设备和标签页上的这些操作，并留意离线队列恢复联网后的提交。

这是因为切换版本时会从 KV 接手数据，而 KV 刚写入的值可能需要约一分钟传播。切换期并发修改可能覆盖刚写入的数据。部署完成稍候，刷新确认列表后再继续使用。v1.11.0 到 v2.1.0 使用相同的 `SecretsStore` 迁移，在这些版本之间切换时继续使用原有数据，没有这一接手过程。

v2.1.0 没有新增 Durable Object 迁移或绑定，新增 Steam Guard（`STEAM`）验证码与 Watt Toolkit `.mpo`/`.mafile` 导入；随源码提供的扩展为 `1.4.0`，手动安装的扩展需单独更新文件并重新加载，商店安装按各商店实际发布进度更新。回滚到 v2.0.x 或更早版本时，旧版不识别 `type: "STEAM"` 账户。变更详见 [v2.1.0 发布说明](https://github.com/wuzf/2fa/blob/v2.1.0/docs/releases/v2.1.0.md)。

v1.13.0 没有新增 Durable Object 迁移，也未改变后端 API 或账户存储格式。从 v1.12.0 升级后，核对默认显示方式和导入数据；此前已被旧版 JSON 导入改写的名称、账户不会自动修正。随源码提供的扩展为 1.3.0，手动安装的扩展需单独更新文件并重新加载，商店安装按各商店实际发布进度更新。变更详见 [v1.13.0 发布说明](https://github.com/wuzf/2fa/blob/v1.13.0/docs/releases/v1.13.0.md)。

## 一键部署用户：Sync Upstream

一键部署产生的是独立仓库，不是普通 Fork，使用 **Sync Upstream** 工作流原地更新。

1. 打开自己的一键部署仓库。
2. 进入 **Actions → Sync Upstream → Run workflow**。
3. `upstream_ref` 使用默认 `main`；需要锁定发布版时，可填存在的标签，例如 `v2.0.0`。不要填 v1.11.0 之前的标签来回滚，见下文[回滚到 v1.11.0 之前的版本](#回滚到-v1110-之前的版本)。
4. 等待工作流完成，查看运行摘要中的部署配置差异。
5. 等待 Cloudflare 自动部署最新提交，再刷新应用核对版本与数据。

如果 Cloudflare 没有触发自动部署，到对应 Worker 的部署页面检查 Git 连接和构建记录，并重新部署最新提交。GitHub Actions 成功只代表源码同步成功，不代表 Cloudflare 部署已经生效。

### 第一次没有工作流入口

Cloudflare 一键导入仓库时不会复制 `.github/workflows`，因此一键部署仓库里没有这个工作流，第一次升级前需要补上。在自己的默认分支（通常为 `main`）创建 `.github/workflows/sync-upstream.yml`，内容如下：

```yaml
name: Sync Upstream

on:
  workflow_dispatch:
    inputs:
      upstream_ref:
        description: Upstream branch or tag to sync
        required: false
        default: main

permissions:
  contents: write

jobs:
  sync:
    uses: wuzf/2fa/.github/workflows/sync-upstream.yml@main
    with:
      upstream_ref: ${{ inputs.upstream_ref }}
```

提交后进入 Actions 手工运行。可直接对照[上游短入口](https://github.com/wuzf/2fa/blob/main/.github/sync-upstream-entry.yml)复制。这个入口调用上游维护的同步流程，后续流程修复会随之生效。

仅提交入口也可能触发 Cloudflare 按原版本重新部署，这是正常行为。已经有可用的完整版入口无需立刻替换。

### 同步会保留什么

同步以目标上游源码为基础，保留顶层 Worker 名称、`SECRETS_KV` ID、路由、Cron 和变量，以及 `development` 环境的名称、`SECRETS_KV` ID、变量与单行 `routes` 配置（如 `routes = []`）。顶层的 `name`、`workers_dev`、`preview_urls`、`route`、`routes` 只从第一个表头之前读取和写入，不会把 `[env.development]` 中的同名设置当成顶层配置。`SW_VERSION` 使用上游值，部署时重新注入。Durable Object 迁移历史单独合并，仓库原有工作流文件会保留。

v1.13.0 的合并支持带行尾注释、空白或引号的 TOML 表头，例如 `[[kv_namespaces]] # production`、`["vars"]`。受支持范围内的变量按完整赋值读取，保留多行字符串和数组，不会把值里的 `#`、`=` 或看似 `name = ...`、`routes = ...` 的文本当作配置；替换时定位实际赋值，多个 KV 表按真实的 `binding = "SECRETS_KV"` 识别。此修复不扩大下文的配置保留范围。

使用过旧版同步时应检查实际配置：v1.13.0 之前可能因表头注释漏掉 KV ID、截断多行变量或误改字符串内的配置示例；v1.12.0 之前还可能把开发环境的 `routes` 写到顶层，使测试域名绑定到正式 Worker。已经丢失的配置不会因升级自动找回，需要对照原配置和 Cloudflare 当前绑定恢复。Cloudflare 上现存的 Secrets 继续供同一个 Worker 使用；只在 Dashboard 添加的文本变量会在部署时被移除，见[配置参考](Configuration#运行时-secrets-和变量)。

它不是保留任意本地源码修改的三方合并：自行修改的应用文件会被上游版本覆盖，上游没有的自建文件也会被删除（`.github/workflows/` 除外）。定制源码应先提交并备份，使用自己的分支合并流程。自建环境（如 `staging`）的完整配置、额外绑定和 `development` 的多行路由不在上述常规保留范围内；使用这些定制项时应先备份并采用手工合并流程，不能仅因工作流成功就认定它们已保留。

## 命令行升级

在部署仓库中先保存自己的配置和源码改动，解决工作树中的未提交修改，再更新：

```bash
git pull origin main
npm install
git diff wrangler.toml
npm run deploy
```

如果 `origin` 指向自己的独立部署仓库，该命令只更新自己的仓库；上游代码需先通过 Sync Upstream 或自己的合并流程同步。

检查 `wrangler.toml` 时，需要同时保留本部署的 KV ID、Worker 名称和路由，以及上游新增的绑定和迁移。不要直接用旧配置覆盖新文件。迁移到 v1.11.0 的关键新增项是 `SECRETS_STORE` 和创建 `SecretsStore` 的 `v1` 迁移。

命令行入口应继续使用 `npm run deploy`，让缓存版本更新和 KV 核对保持有效。

## 升级到 v2.0.0

v2.0.0 加入主题和自定义代码。账户存储格式和账户相关 API 没有变化，不需要迁移数据；也没有新增 Durable Object 类或迁移，不需要 R2 或其他绑定。

- 部署命令必须是 `npm run deploy`。在 Cloudflare Dashboard 中手动配置 Git 构建命令的，也不要直接写 `npx wrangler deploy`：项目构建器会为页面、主题离线快照和功能模块生成一致的构建身份。
- 安装和应用主题需要 `SECRETS_STORE` 绑定，v1.11.0 起的标准配置已包含。没有这个绑定时账户功能照常可用，但只能预览内置主题。
- 升级后确认版本为 `2.0.0`：官方界面看页脚，使用主题时看 **设置 → 关于**。

从 v1.13.1 或更早的版本升级后，浏览器里仍是旧版 Service Worker，它不能运行完整（v2）主题。只开着一个 2FA 页面时，应用或打开 v2 主题会先下载主题，再换成新版 Service Worker 并自动刷新一次；同时开着其他 2FA 页面（包括已安装的应用）时，页面提示先关闭它们，关闭后点 **重试** 即可。官方界面、v1 主题和自定义代码不受影响，详见[主题与自定义代码](Themes#从-1131-或更早的版本升级后)。

由于没有新的迁移，可以在 Dashboard 的 **Deployments** 中直接回滚到 v1.13.1。旧版本没有主题和自定义代码功能，回滚后显示官方界面；已安装的主题、外观设置和自定义代码仍保存在原处，旧版本不会删除它们，再次升级后继续使用。

> ⚠️ 已使用主题时，迁移到新的 Worker、删除 Durable Object 类，或回滚到 v1.11.0 之前（需要删除这个类）都会清空主题库和主题设置，之后需要重新安装主题；保留 KV 也无法恢复它们。账户备份不包含主题。

## v1.11.0 的存储变化

v1.11.0 加入 Durable Object `SecretsStore`，把账户读写及 HOTP 计数器操作交给单个协调对象执行，避免多个设备读到同一旧版本后覆盖彼此的修改。它保留最新值副本，每次写入仍同步到 `SECRETS_KV`。

使用标准配置部署会自动创建 SQLite Durable Object，不需要手动搬迁 KV。升级时保持同一个账户库和原始加密密钥。只粘贴单文件且没有 DO 绑定的部署不会获得相同的跨实例保护，建议改用完整配置部署。

## 回滚到 v1.11.0 之前的版本

v1.11.0 起的版本之间互相回滚（例如 v2.0.0 回到 v1.13.1，或 v1.13.0 回到 v1.12.0）不涉及 Durable Object 类变更，可以直接在 Worker 的 **Deployments** 中回滚。

**已使用主题时注意：** 下面的流程会删除 `SecretsStore` 类，主题库、主题设置和素材随之永久删除，再次升级后需要从社区目录或主题 ZIP 重新安装主题。

Cloudflare 不允许 Dashboard 的常规回滚跨越 Durable Object 类变更，因此不能直接在 **Deployments** 中回到 v1.11.0 之前。需要通过命令行部署旧版，并显式记录类删除迁移。

**一键部署（Git 自动构建）用户另需注意：**

- 不要用 Sync Upstream 填写 v1.11.0 之前的标签来回滚。旧版本的合并脚本不处理迁移，旧版 `wrangler.toml` 也没有 `SECRETS_STORE` 和迁移，同步后的自动部署会失败：Worker 仍停在新版，仓库里却已经是旧代码。请克隆自己的仓库，按下面的步骤用命令行回滚。
- 命令行回滚后，GitHub 仓库里仍是新版代码，迁移只有 `v1`。之后任何推送或 Sync Upstream 触发的自动构建都会按仓库内容重新部署，可能撤销回滚，也可能部署失败。回滚期间在 Worker 的 **Settings → Build** 中断开 Git 仓库连接，或者确保不推送、不运行 Sync Upstream。
- 决定再升级时，先在仓库的 `wrangler.toml` 末尾追加下文「回滚后重新升级」的两段迁移并提交，再恢复连接或运行 Sync Upstream。

以下假设这是第一次回滚，目标是 `v1.10.0`；已存在其他迁移时必须保留完整历史。

1. 先完成备份和暂停修改。保存当前本地配置，检出旧版本：

   ```bash
   git fetch https://github.com/wuzf/2fa.git tag v1.10.0 --no-tags
   git checkout v1.10.0
   ```

   一键部署创建的独立仓库没有上游版本标签，仅从自己的 `origin` 获取标签并不足够；这里显式从上游获取目标标签。命令行部署用户在自己的克隆中执行 `git fetch --tags` 和 `git checkout v1.10.0` 即可。选择其他版本时，同时替换获取与检出命令中的标签。

2. 把旧版 `wrangler.toml` 指向正在运行的 Worker。旧版配置写的是 `name = "2fa"`，也没有 KV ID，原样部署会部署到名为 `2fa` 的 Worker，并绑定按这个名称找到或新建的 KV，而不是回滚当前实例。部署前按当前部署改好：
   - `name`：Cloudflare **Workers & Pages** 列表中这个实例的 Worker 名称。
   - `[[kv_namespaces]]`（`binding = "SECRETS_KV"`）下加上 `id`：在 Worker 的 **Settings → Bindings** 中查看 `SECRETS_KV` 绑定的命名空间，到 KV 页面复制它的 ID，也可以用 `npx wrangler kv namespace list` 查看。
   - `routes`、`[triggers]` 和 `[vars]` 中自己加的变量：与当前部署保持一致。

   确认文件中没有旧代码不导出的 `SECRETS_STORE` 绑定，然后在文件末尾保留/补齐创建记录，再追加删除记录：

   ```toml
   [[migrations]]
   tag = "v1"
   new_sqlite_classes = ["SecretsStore"]

   [[migrations]]
   tag = "rollback-1"
   deleted_classes = ["SecretsStore"]
   ```

3. 安装旧版依赖并部署（未登录 Cloudflare 时先执行 `npx wrangler login`），确认部署输出中的 Worker 名称与 Dashboard 中的实例一致：

   ```bash
   npm ci
   npm run deploy
   ```

4. 部署生效后继续等待约一分钟，刷新检查账户、HOTP 计数器和备份，再恢复使用。

删除该 DO 类会删除它保存的副本；标准流程中账户主数据和计数器仍保存在原 KV，旧版继续读取它们。不要同时删除 KV。回到 v1.8.0 之前时，还必须在部署旧版前完成下面的 HOTP 压实步骤。

### 回滚后重新升级

重新获取目标新版代码，恢复 `SECRETS_STORE` 绑定。新版配置已包含 `v1` 创建记录，继续保留已执行的删除迁移，再追加恢复迁移：

```toml
[[migrations]]
tag = "rollback-1"
deleted_classes = ["SecretsStore"]

[[migrations]]
tag = "restore-1"
new_sqlite_classes = ["SecretsStore"]
```

保留原 KV 和密钥后重新部署，新对象会接手旧版运行期间写入的数据。仍需遵守切换前后暂停修改的要求。

之后不要删掉 `rollback-1`、`restore-1`：它们是线上迁移历史的一部分。再次回滚/升级时追加 `rollback-2`、`restore-2`，不要复用标签，也不要使用可能与上游重名的 `v2`、`v3`。Sync Upstream 会保留本地迁移历史，再接入新的上游迁移；同名迁移内容冲突时会停止，需要手工核对合并。

## 回滚到 v1.8.0 之前：先压实 HOTP 计数器

v1.8.0 起 HOTP 递增值写入独立的 `hotp-counter:*` 键，当前纪元由 `hotp-counter-epoch` 记录。旧版只读 `secrets` 主文档，不认识这些记录。直接回滚可能使计数器退回升级时的值，产生已经使用过的验证码。

**仅有 TOTP 的部署可跳过此步骤。** HOTP 用户必须在当前新版仍运行时，先把有效计数器写回主文档，并从压实开始暂停 HOTP 操作直到回滚完成。

在已登录应用的同源页面打开开发者工具 Console，执行以下维护请求；它使用当前登录 Cookie：

```javascript
const response = await fetch("/api/secrets/counters/compact", {
  method: "POST",
  credentials: "same-origin",
  headers: { "X-Confirm-Maintenance": "compact-hotp-counters" },
});
const result = await response.json();
console.log(response.status, result);
```

应返回 HTTP 200、`success: true`，并在 `data` 中包含 `compactedCount`（HOTP 数量）和 `secretCount`（全部账户数）。没有成功响应就不要继续降级。

若返回 401，先重新登录。若返回 500，保留当前版本，检查日志/存储和密钥问题后重试；压实的主文档写入与纪元轮换可重试，不能把出错响应当作成功。确认成功后等待 KV 传播，再按目标版本的回滚流程部署。

从 v1.11.0 回到 v1.8.0 之前同时涉及两项变化：先压实 HOTP，再执行上节的 DO 删除迁移和命令行部署。接口细节见 [API 参考](API-Reference)。

## 升级故障排查

| 现象                                                    | 处理方式                                                                                            |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Actions 中没有 Sync Upstream                            | 将短入口提交到默认分支，并确认仓库允许 Actions                                                      |
| package.json 已更新，页面或 `src/utils/version.js` 仍旧 | 核对代码内容和 Cloudflare 最新部署提交；旧同步可能按大小/时间漏掉文件，选择 `main` 发起一次新的运行 |
| 提示 GitHub App 无 workflows 权限                       | 使用含修复的 `main` 发起新运行；当前流程保留已有工作流，通常无需 PAT。极老入口应换成短入口          |
| 迁移合并失败或同名标签不同                              | 对照该 Worker 已执行的迁移历史手工合并，保留顺序和标签；不要删除迁移来绕过错误                      |
| 回滚报 Durable Object 类变更限制                        | 采用本页 CLI 删除/恢复迁移流程                                                                      |
| 升级后列表为空或又要求首次设置                          | 优先核对是否部署到了其他环境、换了 Worker 名或绑定了新 KV；不要直接重新导入掩盖绑定错误             |
| 升级后无法解密                                          | 检查环境中是否保留原始 `ENCRYPTION_KEY`，不能用新的随机密钥替代                                     |
| 保存报 503                                              | 先刷新核对是否已保存，再查看 DO/Worker 日志；不要循环重放修改或计数器请求                           |
| 升级到 v2.0.0 后 v2 主题提示无法启动或要求关闭其他页面  | 关闭其他 2FA 页面和已安装的应用后点 **重试**，见[主题与自定义代码](Themes#常见问题)                 |
| 升级后已安装的主题不见了                                | 核对是否换了 Worker、删除过 Durable Object 类或回滚到过 v1.11.0 之前；这些操作会清空主题库          |

旧工作流使用 `rsync -a` 时可能漏掉大小和时间相同但内容不同的文件。当前流程使用 `--checksum`，且自动合并部署配置的旧入口可获得兼容修复。应同步完整代码并检查版本，不要只手工修改版本号。

升级完成后应检查登录、账户数量、测试验证码、HOTP 计数器、备份列表和最新部署提交；备份恢复会覆盖当前数据，不应作为常规升级验证手段。浏览器缓存问题见 [PWA](PWA)，更多排错见[常见问题](FAQ)。

依据：[部署文档](https://github.com/wuzf/2fa/blob/main/docs/DEPLOYMENT.md) · [v1.11.0 发布说明](https://github.com/wuzf/2fa/blob/main/docs/releases/v1.11.0.md) · [v1.12.0 发布说明](https://github.com/wuzf/2fa/blob/main/docs/releases/v1.12.0.md) · [v1.13.0 发布说明](https://github.com/wuzf/2fa/blob/v1.13.0/docs/releases/v1.13.0.md) · [v2.0.0 发布说明](https://github.com/wuzf/2fa/blob/v2.0.0/docs/releases/v2.0.0.md) · [v2.1.0 发布说明](https://github.com/wuzf/2fa/blob/v2.1.0/docs/releases/v2.1.0.md) · [同步工作流](https://github.com/wuzf/2fa/blob/main/.github/workflows/sync-upstream.yml) · [部署配置合并逻辑](https://github.com/wuzf/2fa/blob/main/scripts/merge-wrangler-config.js) · [迁移合并逻辑](https://github.com/wuzf/2fa/blob/main/scripts/merge-migrations.js) · [HOTP 维护接口](https://github.com/wuzf/2fa/blob/main/src/api/secrets/counter.js)。
