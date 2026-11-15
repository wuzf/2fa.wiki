# 系统架构

2FA 是运行于 Cloudflare Workers 的个人验证码管理器。一个 Worker 提供页面、API、PWA 资源和定时备份入口；账户数据持久化到 Workers KV，`SECRETS_STORE` Durable Object 协调账户读写；同一命名空间中的独立对象 `appearance:v1` 保存主题与外观。浏览器获取账户后在本地计算验证码，公开 `/otp/{secret}` 则可由服务端直接计算。

## 请求与数据流

```mermaid
flowchart TD
  Web[网页与 PWA] --> Router[Worker 路由与认证]
  Extension[浏览器扩展后台] -->|来源主机授权与登录 Cookie| Router
  Extension --> ExtensionCache[可选的扩展本地账户缓存]
  Router --> API[账户 API]
  API --> Store[SecretsStore Durable Object 串行队列]
  Store --> Consistent[一致读取适配层]
  Consistent --> KV[Workers KV 完整数据]
  Consistent --> DO[Durable Object 持久副本与修订号]
  Router --> Settings[认证 / 设置 / 远程目标配置]
  Settings --> KV
  Store --> Backup[备份格式化与任务]
  Cron[Worker scheduled 事件] --> Backup
  Backup --> KV
  Backup --> Remote[WebDAV / S3 / OneDrive / Google Drive]
  Web --> Local[本地账户缓存与 OTP 计算]
  Local -. 用户主动恢复已有网页缓存 .-> ExtensionCache
  Web --> SW[Service Worker]
  SW --> Queue[IndexedDB 离线变更队列]
  SW --> Snapshot[按构建身份保存的离线快照]
  Router --> Themes[主题与外观 API]
  Themes --> ThemeDO[appearance:v1 主题对象]
  ThemeDO -.-> KV
```

扩展后台通过 `extension/src/bridge/api.js` 中的请求逻辑，直接向已授权实例的 `/api/secrets` 和 `/api/time` 发起带 `credentials: include` 的请求，复用该浏览器的登录 Cookie；正常在线取码不要求 2FA 网页一直打开。开启离线使用后可读取扩展自己的本地副本；用户主动从已有网页缓存恢复时，才需要读取符合来源检查的标签页本地缓存。来源授权与模式说明见[浏览器扩展](Browser-Extension)。图中的存储协调针对账户文档和 HOTP 状态，不是对所有 KV 键建立全局事务。

## 代码模块

| 目录 / 文件                                         | 职责                                                                              |
| --------------------------------------------------- | --------------------------------------------------------------------------------- |
| `src/worker.js`                                     | `fetch`、`scheduled` 入口，预检、请求日志、监控、定时备份，导出 Durable Object 类 |
| `src/router/handler.js`                             | 设置跳转、认证、页面与 API 路由、令牌刷新提示                                     |
| `src/api/secrets/`                                  | 账户 CRUD、批量新增、HOTP 计数、导出、备份与恢复                                  |
| `src/storage/secrets-store.js`                      | 将账户操作转发到固定 Durable Object，排队执行，定义故障回退                       |
| `src/storage/consistent-kv.js`                      | KV 与 Durable Object 持久副本协调，修订号比较，兼容旧版本写入                     |
| `src/storage/theme-store.js`                        | 主题库、外观、主题目录与自动更新的权威存储（`appearance:v1` 对象）                |
| `src/themes/`                                       | 主题包格式、校验与导入，内置主题，目录读取，素材规范化                            |
| `src/ui/runtime/`                                   | 完整（v2）主题运行时：与 Service Worker 的通信、账户状态、SDK                     |
| `src/otp/generator.js`                              | Base32、HMAC、TOTP 与 HOTP 计算                                                   |
| `src/utils/auth.js`、`security.js`、`encryption.js` | 密码与 JWT、CORS / CSP、加密                                                      |
| `src/utils/backup*.js`、`data-hash.js`              | 备份格式、索引、事件触发和内容变化检测                                            |
| `src/api/{webdav,s3,onedrive,gdrive}.js`            | 远程目标配置及 OAuth 路由                                                         |
| `src/utils/{webdav,s3,onedrive,gdrive,oauth}.js`    | 远程凭证、上传、连接与 OAuth 流程                                                 |
| `src/ui/`                                           | Worker 生成的 HTML、CSS、浏览器脚本和独立页面                                     |
| `src/shared/`                                       | 网页、扩展和独立文档共享的语言、缓存及其他逻辑                                    |
| `extension/`                                        | Chrome、Edge、Firefox 扩展源文件、清单和资源                                      |
| `scripts/`、`tests/`                                | 构建、部署、发布与测试                                                            |

前端主体是由 JavaScript 模块生成的 HTML / CSS / 脚本，不是单独部署的 React / Vue 服务。导入、导出、备份、二维码、工具、Google 迁移和外观编辑器模块在 `/modules/` 按需加载，请求带构建身份，服务器只提供当前构建的模块。修改生成器时应同时检查生成结果，而不只检查源模板的语法。

主题分两层：v1 主题只提供声明式布局、CSS 和静态素材，由主程序渲染，不接收原始密钥；v2 主题是在页面中运行的 ESM，通过 SDK API 1 使用账户与主机功能，和页面同源、不是沙箱。外观编辑器的预览在不带同源权限的 sandbox iframe 中运行，只使用示例数据。外观的修改先核对 `operationId` 回执，再核对 `expectedRevision`，跨设备冲突返回 409。详见[主题与自定义代码](Themes)。

## 为什么需要 Durable Object

账户库是一个整体保存的文档。若两台设备同时读取旧文档、分别添加账户再写回，后写入的一方可能覆盖另一方修改。单独在浏览器或某个 Worker 实例中排队不足以协调来自不同设备和边缘实例的请求。

`SECRETS_STORE` 通过固定名称 `secrets` 定位同一个 Durable Object。账户读取、增删改、批量新增、HOTP 递增、压实、手动备份和恢复在这里按到达次序运行。队列失败后后续任务仍能继续。

Workers KV 是最终一致的，即使先写后读也可能暂时读到旧值。因此 `createConsistentKV()` 除写入 KV 外，还在 Durable Object 存储中保存受管键的最新值和修订号；KV metadata 带有 `storeId`、`storeRevision`。读取时比较两者，避免较旧 KV 值覆盖较新状态，并识别「KV 已写成功但 Durable Object 副本尚未更新」的情况。

该适配层管理账户文档、HOTP epoch 及 counter sidecar。数据较大时持久副本分片保存。KV 仍保留完整数据，便于没有 Durable Object 绑定的部署及旧版本读取；来自旧版本的无当前修订标记写入也会经过兼容协调。它不是通用跨 KV 键原子事务，不能替代备份或维护窗口。

### 缺少绑定与故障行为

- 未绑定 `SECRETS_STORE`：应用仍可工作，变更仅在同一个 Worker isolate 内排队；跨实例同时编辑仍有覆盖风险。
- 已绑定但通信异常：账户写入返回 503，说明无法确认是否保存；不会再改走 KV 重复写入。必须先刷新确认，特别是 HOTP 递增。
- 读取失败回退：账户列表、快照等可直接读 KV，获得的可能是旧视图。手动创建备份在协调层属于不修改账户文档的操作，也可回退读取 KV 后创建备份。

完整绑定与 migration 配置见[部署指南](Deployment)。升级应持续使用原 Worker、原 `SECRETS_KV` 和原 `ENCRYPTION_KEY`，见[升级与回滚](Upgrade-and-Rollback)。

## HOTP sidecar

HOTP 每次使用都要推进计数器。为避免每次只增一个数字也重写整份账户文档，当前实现把有效 counter 写入 `hotp-counter:` 前缀的独立记录。账户 ID、epoch、生成参数哈希和可选 namespace 用于识别其所属计数序列。

读取账户时将主文档与 sidecar 合并；备份使用合并后的计数器。更改密钥、位数、算法等生成参数会切换计数序列的 namespace，恢复和压实会轮换 epoch，使旧 sidecar 不再影响新状态。定时任务通过存储协调器清理没有当前账户引用的记录。

递增 API 验证客户端提交的预期计数器和生成参数，不匹配返回 409。它不接受整个客户端旧账户对象直接覆盖。需要回滚到未实现 sidecar 的版本时，必须先停止写入，调用压实 API 把有效计数器保存回主文档；否则旧版本可能读取较低 counter。协议与维护请求见[API 参考](API-Reference)。

## 浏览器状态与离线工作

在线时浏览器通过受保护接口读取完整账户，并用 Web Crypto 计算验证码。`/api/time` 提供服务器时间，帮助 TOTP 校准。校时在启动、恢复联网、回到页面和定时检查时自动进行，首页不再显示校时横幅或「重新校时」按钮。已读取的账户快照保存在该站点的 localStorage，供离线显示和计算；登录 JWT 使用 HttpOnly Cookie，不再存入 localStorage。

「默认显示方式」保存在 localStorage 的 `2fa-default-view-mode`：可记住上次选择，或固定为智能聚合、全部平铺。它与视图、排序偏好都只作用于当前浏览器，不属于服务端设置 API。页面在首次显示缓存账户前恢复这些偏好；固定默认方式时，菜单切换只改变当前视图，刷新后仍使用固定值。登录后若服务端语言与当前语言相同，不再为语言同步重建账户列表。

Service Worker 管理页面及资源缓存，并将网络传输失败的新增、批量新增、更新和删除账户请求记录到 IndexedDB。接受排队时返回本地 202 与 `queued: true`。收到正常 HTTP 错误不等于断网，也不会简单地把所有失败写请求自动排队。新版 Service Worker 不调用 `skipWaiting` / `clients.claim`，第一次打开或强制刷新的页面要到下次加载才受它控制，在此之前的离线修改不会排队，页面会如实提示。

后台同步和页面交互会尝试重放待处理队列，按结果处理需登录、可重试、永久失败和冲突；界面提供待同步变更的检查与处理。登录、修改密码、恢复备份、云盘配置、HOTP 递增等不属于可离线排队操作。浏览器对 Background Sync 的支持不同，不能把关闭页面后的自动同步视为保证。

本地账户缓存和队列包含敏感数据，并不因为服务端设置了 `ENCRYPTION_KEY` 就自动成为加密的本地保险箱。退出或登录失效时客户端清理账户缓存，待同步变更有独立处理规则；清除整个站点存储可能丢失未同步修改。详见[PWA 与离线](PWA)及[安全说明](Security)。

## 备份与远程上传

备份有手动创建、账户变更触发、定时检查三条入口，统一使用备份格式与索引工具。内容哈希用于判断是否变化，避免每日无变化仍生成重复备份；pending hash 帮助衔接后台备份和分片导入。普通修改的事件备份可放到后台，账户保存成功不保证随后所有备份和远程上传都成功。

KV 备份与 WebDAV、S3、OneDrive、Google Drive 目标的远程副本分开管理。提供方配置和凭证按各自存储流程保存，OAuth 还需要服务端 client 配置与短期授权 state。恢复是全库替换，需要先自行备份当前数据；备份格式、保留策略和恢复步骤见[备份与恢复](Backup-and-Restore)。

## 加密与认证边界

配置有效 `ENCRYPTION_KEY` 时，账户、相关敏感状态及凭证通过服务端 AES-GCM 保护；未配置时存在明文兼容路径，不能宣称所有部署默认已经加密。解密发生在服务端，授权浏览器也会获得明文密钥，因此这不是端到端加密或零知识架构。

访问密码使用 PBKDF2 保存为哈希，JWT 以保存的密码哈希签名。认证、设置和远程目标等 KV 数据不属于账户串行队列的全部保护范围。安全响应头、限流、输入校验提供不同层面的防护，公开 OTP URL、第三方图标请求、下载文件以及设备端缓存仍需按[安全说明](Security)管理。

## 多语言与版本

语言注册表 `src/shared/languages.js` 是网页、API、导出、扩展的共享来源，界面偏好支持 `auto`。具体语言代码见[配置参考](Configuration#支持的语言)。网页字典位于 `src/ui/locales/`，扩展有对应 locales，服务器诊断由 `src/utils/i18n.js` / `server-messages.js` 处理；这些位置只放简体中文、繁体中文和英文源文案，其余 12 种语言的译文以英文原文为键，集中在 `src/shared/locales/*.json`，由三者共用。用户账户名称和密钥是数据，不属于翻译对象。新增语言或文案需检查主页面、设置、独立 OTP、离线、导入导出、备份文档、API 错误和扩展等实际入口。

Worker 应用版本来自根目录 `package.json`，发布脚本同步到页面版本及 README。构建身份（`buildId`）是另一层：开发、部署和单文件发布共用 `scripts/build-runtime.js`，对实际 Worker 产物计算 SHA-256 后内嵌，页面、Service Worker 缓存、离线快照和功能模块都以它区分版本，与展示版本和 `SW_VERSION` 分离。代码改变时即使应用版本未变，构建身份也会改变。浏览器扩展版本独立定义于 `extension/manifest.base.json`，不随 Worker 版本自动递增。详见[开发指南](Development)。

## 源码依据

- [Worker 入口](https://github.com/wuzf/2fa/blob/main/src/worker.js)、[路由](https://github.com/wuzf/2fa/blob/main/src/router/handler.js)
- [串行存储](https://github.com/wuzf/2fa/blob/main/src/storage/secrets-store.js)、[KV 一致读取](https://github.com/wuzf/2fa/blob/main/src/storage/consistent-kv.js)、[HOTP sidecar](https://github.com/wuzf/2fa/blob/main/src/api/secrets/counter-state.js)
- [账户存储与备份触发](https://github.com/wuzf/2fa/blob/main/src/api/secrets/shared.js)、[Service Worker](https://github.com/wuzf/2fa/blob/main/src/ui/serviceworker.js)、[本地账户缓存](https://github.com/wuzf/2fa/blob/main/src/ui/scripts/core.js)
- [主题存储](https://github.com/wuzf/2fa/blob/main/src/storage/theme-store.js)、[主题格式与导入](https://github.com/wuzf/2fa/tree/main/src/themes)、[主题运行时](https://github.com/wuzf/2fa/tree/main/src/ui/runtime)、[构建器](https://github.com/wuzf/2fa/blob/main/scripts/build-runtime.js)
- [语言注册表](https://github.com/wuzf/2fa/blob/main/src/shared/languages.js)、[扩展 API 请求](https://github.com/wuzf/2fa/blob/main/extension/src/bridge/api.js)、[扩展来源选择](https://github.com/wuzf/2fa/blob/main/extension/src/background/source-service.js)、[网页缓存恢复](https://github.com/wuzf/2fa/blob/main/extension/src/background/offline-management.js)

返回[首页](Home) · [API 参考](API-Reference) · [开发指南](Development)
