# 导入与导出

批量导入用于把其他验证器中的账户加入当前实例；批量导出用于迁移或保存可读副本。恢复服务器历史快照请使用[备份与还原](Backup-and-Restore)，不要把两种入口混用。

## 导入步骤

1. 从来源验证器导出受支持的文件，保留原始副本。
2. 在本项目中打开悬浮菜单 →“批量导入”，选择文件或粘贴内容。
3. 查看预览中的服务、账户和参数，并与来源文件的条目总数核对。需要密码的格式先解密，再核对预览。预览统计只覆盖解析器交出的条目：部分跳过原因会显示，但 JSON、CSV、HTML 中缺少密钥等条目可能在预览前被丢弃，不计入总数或失败数。
4. 执行导入，等待成功/失败汇总。有失败条目时会弹出“导入结果”，逐条列出名称和原因。大批量导入会分批发送，部分完成后可按界面提示继续剩余项。
5. 对照原始文件核对服务器账户数量及各条目的服务、账户和 OTP 参数，并用真实目标网站完成一次验证。在核对完成前保留原始文件，不要仅凭预览无错误或导入成功就删除来源数据。

导入是添加账户，不会自动把整个列表替换为文件内容。重复项和不合法参数以导入结果为准；网络超时也不必然表示服务器没有保存。遇到中断时先检查当前列表和“未同步更改”，避免反复整批导入。

## 已实现的导入格式

以下范围依据当前解析器，文件必须具备对应的数据结构；仅修改后缀不能使任意文件兼容。

| 来源/格式                           | 可导入内容                                                                | 限制                                                                                             |
| ----------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| 通用 OTPAuth TXT                    | 每行一个 `otpauth://totp/…`、`otpauth://hotp/…` 或 `otpauth://steam/…` URI（亦识别 `?encoder=steam`） | 必须包含有效密钥和服务名称                                                                       |
| 本项目 JSON、CSV、HTML              | 本项目批量导出的文件                                                      | CSV/HTML 支持项目各语言的表头；不是任意网页或任意 CSV                                            |
| Google Authenticator                | `otpauth-migration://` 迁移二维码                                         | 使用扫码/图片识别入口，见下节                                                                    |
| Aegis                               | 明文 JSON，包含 `db.entries`                                              | 不支持其加密保险库的直接解密                                                                     |
| 2FAS                                | 明文 `.2fas` / JSON，包含 `services`                                      | 不支持加密的 `.2fas` 直接解密                                                                    |
| Bitwarden / Bitwarden Authenticator | 含 `items[].login.totp` 的明文 JSON，或 Authenticator 的 `login_totp` CSV | 仅迁移 OTP 项；没有 TOTP 字段的密码库条目会跳过；不导入登录密码                                  |
| LastPass Authenticator              | 明文 JSON，包含 `accounts`                                                | 对应解析路径按 TOTP 导入                                                                         |
| andOTP                              | 明文 JSON 数组或兼容的 `accounts` 包装                                    | 不支持其加密备份直接解密                                                                         |
| FreeOTP+                            | 明文 JSON，包含 `tokens`                                                  | 与 FreeOTP 原版加密备份是不同格式                                                                |
| FreeOTP 原版                        | 支持识别的 Java 序列化加密备份                                            | 需输入该备份的密码；识别与解密成功后才能导入                                                     |
| TOTP Authenticator                  | 支持识别的 Base64 加密备份                                                | 需输入该备份的密码                                                                               |
| Authenticator Pro                   | 明文 `.authpro` / JSON，包含 `Authenticators`                             | 不支持其加密备份直接解密                                                                         |
| Proton Authenticator                | 明文 JSON，包含 `entries[].content.uri`                                   | 对应条目必须提供 OTPAuth URI                                                                     |
| Ente Auth                           | OTPAuth TXT；HTML / `.html.txt` 仅建议用于 TOTP                           | HOTP 请用带 `counter` 的 TXT；TXT URI 中 `codeDisplay.trashed` 为真的条目会跳过，HTML 不作此过滤 |
| Watt Toolkit（Steam++）/ SDA        | `.mpo`（密码保护 `WTA!` 信封或旧版无密码 EmbeddedAes）、`.mafile` / `.mafiles` | 仅限本机保护（DPAPI/本机加密）的 `.mpo` 无法在网页端解密，需在 Watt Toolkit 中勾选密码保护后重新导出 |

文件选择器允许 `.txt`、`.csv`、`.json`、`.html`、`.htm`、`.2fas`、`.xml`、`.authpro`、`.encrypt`、`.mafile`、`.mafiles`、`.mpo` 等后缀，实际支持由内容解析器决定。尤其不能把允许选择 `.xml` 理解成支持所有验证器的 XML 备份。

当前提供密码解密界面的导入实现是 FreeOTP 原版、TOTP Authenticator 和 Watt Toolkit `.mpo`。其他来源若只有加密导出，应先在其原应用中导出受支持的明文格式，再导入本项目。备份密码、管理密码与服务器 `ENCRYPTION_KEY` 是不同用途的凭据。

Ente HTML 解析路径目前不读取 HOTP 的 `counter`，即使源文件列出该值，也会在导入时回落到 0。HOTP 不要通过这一路径迁移，应使用明确包含原计数器的 OTPAuth TXT，并在导入后核对；HTML 来源中的已删除条目也需自行排除。

项目支持 TOTP/HOTP（6/8 位、SHA1/SHA256/SHA512；新增 TOTP 支持 30/60/120 秒）以及 Steam Guard（`STEAM`，固定 5 位字符、30 秒周期、SHA1）。Steam Guard 账户可通过 Watt Toolkit `.mpo`/`.mafile`、本项目 JSON/CSV/TXT/HTML、Authenticator Pro（`Type: 4`）或 `otpauth://steam/` 二维码导入与往返迁移；来源格式里的其他未支持参数不保证能保留或使用。

普通 `otpauth://hotp/` 二维码经扫码或图片识别后按 HOTP 保存（1.12.0 起；之前的版本会误存为 TOTP，处理方法见[日常使用](User-Guide#添加第一个账户)）。HOTP 迁移也可以使用「批量导入」中的标准 OTPAuth TXT 或本项目 JSON，明确保留原 `counter`；无论哪种方式，导入后都应核对类型和计数器。下节 Google 迁移二维码使用另一条解析流程。

### 本项目 JSON 的字段保留

1.13.0 起，包含 `secrets` 数组的本项目 JSON 直接读取服务名和账户字段，不再先转成 OTPAuth 标签再拆分。后端导出的 `name` 和浏览器本地导出的 `issuer` 均可读取：`GitHub` 的空账户保持为空，`ACME:Work` 与账户 `alice` 不会变成 `ACME` 与 `Work:alice`；冒号、百分号、中文等字符也保留。显式的 `account: ""` 不会被旧格式的 `label` 覆盖。服务器仍会按新增账户规则修剪字段两端空白、校验参数并生成新的记录 ID。

TOTP 保留其有效周期，HOTP 保留其有效计数器；与类型无关的 HOTP 周期按 30、TOTP 计数器按 0 提交，避免旧记录携带的无关值导致拒绝。此修复仅针对本项目 JSON，原生 OTPAuth、CSV、HTML 和其他验证器 JSON 仍使用各自的解析规则。以前已经导入的名称、账户不会自动纠正，需要对照来源数据编辑。

## Google Authenticator 迁移二维码

**导入到本项目：** 在 Google Authenticator 中选择导出账户，打开本项目的扫码或图片识别功能。识别 `otpauth-migration://` 后，会展示该二维码内的账户供勾选确认。来源生成多个二维码时，应逐个处理并核对最终数量，不能只扫描第一页。

v1.13.1 起，关闭仍有待导入账户的迁移预览会先询问是否放弃，选择“继续编辑”会保留预览及勾选。另一浏览器标签页切换界面语言时，当前预览与关闭确认框会保留原有层级和操作状态；按 `Esc` 或点击确认框外部只取消这次关闭。通用规则见[关闭弹窗与未保存内容](User-Guide#关闭弹窗与未保存内容)。

**从本项目导出：** 打开“批量导出” → Google Authenticator，勾选需要迁移的账户。当前每个二维码最多装入 10 个账户，超过时分多页；在目标验证器中按页面顺序完成全部扫描。

Google 迁移协议没有自定义 TOTP 周期字段，不能用它完整保存 60/120 秒等非默认周期。需要完整保留这类参数时，优先使用本项目 JSON 或标准 OTPAuth URI。

当前 Google 迁移二维码的 HOTP 计数器编解码使用 32 位位运算，超过 `2147483647` 的值可能被截断或读为负数。这是本项目当前编解码实现的限制；这类账户应使用本项目 JSON 或标准 OTPAuth TXT 迁移，不能依赖 Google 迁移二维码保留计数器。所有 HOTP 迁移后都应核对计数值，不能同时继续在多个验证器中消耗同一账户。

迁移二维码含有长期有效的种子，不能当作一次性验证码分享。不要上传到公共二维码识别网站。

## 选择导出格式

打开悬浮菜单 →“批量导出”，选择格式及导出顺序。标准 TXT/JSON/CSV/HTML 在线时优先使用后端统一生成；离线、网络失败或请求体过大等可回退到浏览器本地兼容导出。登录失效等错误仍需按提示处理。

| 目的                                    | 建议格式                                         |
| --------------------------------------- | ------------------------------------------------ |
| 在本项目中重新导入，保留账户及 OTP 参数 | JSON                                             |
| 迁往支持 OTPAuth 的应用                 | TXT，每行一个标准 URI                            |
| 在表格软件中整理或核对                  | CSV                                              |
| 保存便于阅读、打印或查看二维码的文档    | HTML                                             |
| 用手机直接扫码迁移                      | Google Authenticator 迁移二维码，注意周期限制    |
| 迁往特定应用                            | 选择对应应用的导出选项，并在目标应用核对导入结果 |

特定应用导出包括 Aegis、2FAS、andOTP、FreeOTP+、FreeOTP 原版、LastPass Authenticator、Proton Authenticator、Authenticator Pro、Bitwarden Authenticator，以及供 Ente Auth、WinAuth 等使用的 OTPAuth TXT。部分选项提供原生文件和 TXT 两种子格式。

需要注意的格式限制：

- FreeOTP 原版导出需要指定密码，生成其兼容的加密备份。
- TOTP Authenticator 导出需要指定密码，当前只允许 SHA1 TOTP；包含 HOTP、Steam Guard 或其他算法时会拒绝导出。
- LastPass 导出不能保留 HOTP 计数器或 Steam Guard；列表含 HOTP 或 Steam Guard 时会提示改用 JSON、Aegis 或 FreeOTP。
- 不同应用对名称、图标、文件夹、标签和高级参数的支持不同，本项目的导出不是各应用完整配置的镜像。
- 被页面隐藏的无效/不支持记录不会进入普通批量导出，导出窗口会提示数量；需要原始快照时使用[备份与还原](Backup-and-Restore)。

设置中的“默认导出格式”（设置页标题为“批量导出和备份导出偏好格式”）支持 TXT/JSON/CSV/HTML，既控制批量导出和“导出备份”的默认按钮，也用于之后新建的手动备份、自动备份和远程自动备份文件。已存在的备份不会因为切换设置而自动转换。

## 导出文件的敏感性

普通 TXT、JSON、CSV、HTML、二维码以及多数应用专用导出都包含可恢复的原始密钥，应按密码库级别保存。服务器配置了 `ENCRYPTION_KEY`，也不会使普通批量导出自动变成加密文件。只有明确要求设置导出密码的专用格式才使用对应加密。

服务器自动备份和远程备份的加密规则另见[备份与还原](Backup-and-Restore)：配置 `ENCRYPTION_KEY` 后生成的加密备份需要保留同一个服务器密钥。此类文件应走还原入口，而不是期待普通导入框用管理密码解密。

迁移完成前保留一份可用副本；临时下载到共享设备或普通同步目录中的明文文件，在验证迁移后及时妥善处理。不要把导出文件提交到 Git 仓库。

## 离线批量导入的限制

离线导入先按批次进入当前设备的队列。此时页面提示“操作已保存，网络恢复后自动同步”，与离线新增、编辑账户相同，表示已进入本机队列，页面上方的“未同步更改”栏会列出这些批量导入；部分批次已离线排队、导入随后中途暂停的，点击“继续导入剩余项”完成后同样给出这一提示。Google 迁移导入和扫码添加也是如此。重新联网后，批量接口即使部分条目失败也可能返回 HTTP 200；当前 Service Worker 会将这样的整个批次从队列移除，没有把其中失败条目保留为可逐条处理的队列项。因此，“已同步”或队列清空不能证明所有账户都已导入。

保留原始导入文件，联网后刷新并核对服务器列表、数量和各条目的 OTP 参数，再重新导入缺失项或手动修正。不要在核对前删除来源数据。“编辑后重试”针对单条新增或编辑失败，不适用于批量响应中的逐项失败。流程说明见[PWA 与离线使用](PWA)。

## 排查导入失败

| 提示/现象             | 处理                                                               |
| --------------------- | ------------------------------------------------------------------ |
| 无有效数据、未知 JSON | 核对上表的数据结构；确认不是来源应用的加密导出                     |
| Base32 无效           | 确认是种子而非验证码、恢复码或密码；不要删改来源文件的参数         |
| 个别条目被跳过        | 检查是否缺少 OTP 字段，或被来源标记为已删除                        |
| 参数不支持            | 核对类型、位数、周期、算法和 HOTP 计数器；保留来源原件             |
| 部分导入后中断        | 查看成功/失败汇总，使用“继续导入剩余项”，并检查已保存的条目        |
| 离线时提示操作已保存  | 只进入了本机队列，恢复网络和登录后还需要同步，见[PWA](PWA)         |
| 密码解密失败          | 输入来源备份的密码，确认格式受支持；本项目管理密码不是通用解密密码 |

## 参考来源

- [导入流程与分批处理](https://github.com/wuzf/2fa/blob/main/src/ui/scripts/import/core.js)
- [JSON/CSV 解析器](https://github.com/wuzf/2fa/blob/main/src/ui/scripts/import/parsers.js)
- [HTML 解析器](https://github.com/wuzf/2fa/blob/main/src/ui/scripts/import/htmlParser.js)
- [加密格式解密](https://github.com/wuzf/2fa/blob/main/src/ui/scripts/import/crypto.js)
- [Watt Toolkit .mpo 解析](https://github.com/wuzf/2fa/blob/main/src/ui/scripts/import/mpo.js)
- [导出格式实现](https://github.com/wuzf/2fa/blob/main/src/ui/scripts/export.js)
- [Google 迁移编解码](https://github.com/wuzf/2fa/blob/main/src/ui/scripts/googleMigration.js)
- [普通二维码解析](https://github.com/wuzf/2fa/blob/main/src/ui/scripts/qrcode.js)

[返回首页](Home) · [日常使用](User-Guide) · [备份与还原](Backup-and-Restore)
