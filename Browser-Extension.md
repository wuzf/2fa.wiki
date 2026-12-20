# 浏览器扩展

“2FA 验证助手”连接你自己部署的实例，在浏览器中查看、复制和填入 TOTP 验证码，并支持查看和复制 Steam Guard 5 位验证码。当前 Chrome、Edge、Firefox 扩展源码版本均为 `1.4.0`，详见[扩展 1.4.0 更新说明](https://github.com/wuzf/2fa/blob/main/docs/releases/extension-v1.4.0.md)。扩展与主程序独立编号，源码版本不等于各商店此刻已经发布的版本。

## 安装与连接

| 浏览器  | 商店入口                                                                                                                              | 当前源码最低版本                |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| Chrome  | [Chrome 应用商店](https://chromewebstore.google.com/detail/2fa-%E9%AA%8C%E8%AF%81%E5%8A%A9%E6%89%8B/lifeiloiefdlbohelpjajdbopeocalhl) | manifest 声明 127               |
| Edge    | [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/kmchncmoddhdlbpfoejeahdjhieghklm)                          | manifest 声明 Chromium 最低 127 |
| Firefox | [Firefox 附加组件商店](https://addons.mozilla.org/zh-CN/firefox/addon/2fa-%E9%AA%8C%E8%AF%81%E5%8A%A9%E6%89%8B/)                      | 桌面和 Android 均为 153         |

如果这款扩展对你有帮助，欢迎在对应商店留下简短评分或评价：[Chrome 应用商店](https://chromewebstore.google.com/detail/lifeiloiefdlbohelpjajdbopeocalhl/reviews) · [Microsoft Edge 商店](https://microsoftedge.microsoft.com/addons/detail/kmchncmoddhdlbpfoejeahdjhieghklm) · [Firefox 附加组件商店](https://addons.mozilla.org/firefox/addon/2fa-%E9%AA%8C%E8%AF%81%E5%8A%A9%E6%89%8B/reviews/)。

1. 用对应浏览器安装扩展。桌面端可固定到工具栏；移动端使用浏览器扩展菜单。
2. 打开扩展设置，填写自己的 2FA 实例地址并连接，批准对该实例的访问权限。远程地址要求 HTTPS，未填写协议时会自动补全；本机开发地址有例外。
3. 按提示在同一浏览器的普通标签页中登录实例，再返回扩展。桌面 Firefox 使用默认容器中的普通标签页。
4. 确认账户列表出现后即可关闭实例网页。默认模式仍需要网络和有效的网页登录会话。

尚未部署实例时先阅读[快速开始](Quick-Start)。扩展不会创建独立的云端账户库。

## 查看、复制与手动填充

弹窗可搜索服务、用户名和邮箱，也可查看全部账户；星标用于置顶常用账户。

- 点击账户卡片或当前验证码可复制。下一组验证码可单独复制，但应到标注时间后再使用。
- 在目标网站的验证码页面打开扩展，选择正确账户并点击“填充”。识别失败时可复制后粘贴。扩展 `1.4.0` 起，点击工具栏图标打开弹窗始终保持打开，不再自动填充或自动关闭，便于随时换选账户、替换错误绑定或关闭网站自动填充。
- Steam Guard 账户显示在「全部账户」中，支持在线与离线查看和复制（点击或回车复制），填充按钮已禁用，不参与自动填充。
- 桌面 Windows/Linux 默认快捷键为 `Ctrl+Shift+U`，macOS 为 `Command+Shift+U`；账户不能唯一确定时会让你选择。
- Android 使用扩展菜单或已授权的自动填充。Firefox Android 不提供本扩展的快捷键。

多个验证码区域同时出现时，先聚焦正确输入框再填充。短信、邮箱验证码等容易混淆的字段需要先聚焦再填充，同时写明验证器验证码和备用码的输入框需按提示确认后才填充；登录密码、恢复码、备用码等字段不会被填充，确认使用已聚焦的输入框后也不会。

扩展 `1.3.0` 起，单个输入框只写“Code”“Enter code”这类通用说法时，同时满足以下条件即可按身份验证器验证码框识别：

- 附近标题或说明明确要求使用身份验证器验证码，例如“Get your code from your authentication app”；只把身份验证器列为另一种方式、或明确不接受身份验证器验证码的说法不算。
- 输入框通过 `maxlength` 或 `pattern` 限定 6 位或 8 位。
- 附近没有短信或邮件投递说明、发送或重发按钮、发送倒计时等迹象；“Text me a code”这类指定渠道的发送按钮也计入。
- 输入框没有恢复码、备用码等其他用途的标识。

满足条件后可直接手动填充；自动填充仍需网站授权及明确的账户匹配。条件不足或有多个候选输入框时，仍可能需要先聚焦目标输入框并按提示确认。

`1.3.0` 也修复了 `clip-path: inset(0px round 32px)` 一类圆角弹窗中的可见输入框被忽略的问题，例如 Meta 账户中心采用的弹窗样式。这些输入框可参与自动填充、弹窗手动填充和聚焦填充的识别；完全裁掉的输入框仍会被排除。修复范围限带圆角的 `inset()`，不代表支持任意 `clip-path` 形状。

扩展不主动点击提交按钮；网站可能在输入完整后自行提交。自动填充不会覆盖已有内容。通常同一路径在一次页面加载中只自动填入一次完整验证码；Google 登录页面明确切换账号并出现新的验证码输入框后，可按新身份再次自动填充。同一账号的验证码被网站拒绝后，可手动填充或刷新页面重试。

## 按网站开启自动填充

在目标网站选择账户，保留“以后在此网站自动填入 某账户”勾选后点击“填充”，即可同时申请网站访问权限、记住账户并开启自动填充。浏览器权限被拒绝时不会开启自动填充，手动填充及账户记忆的结果以弹窗提示为准。只复制验证码不会保存网站绑定。

也可用弹窗底部的“在此网站自动填充”单独启用自动填充，不指定账户。已经绑定的账户或唯一可靠匹配可自动填入，多候选时显示选择面板。搜索结果只剩一个、账户被星标置顶，都不足以单独触发自动选择。

授权按协议、主机、端口区分网站，默认覆盖该网站的全部页面路径。在设置页“网站设置”可停用、删除账户绑定，或改为“仅限此页面”。页面限定包含 hash 路由；只改变查询参数仍视为同一路径。`1.1.1` 及更早版本已有的页面授权升级后保持原范围，不会自动扩大到整个网站。

HTTP 和 HTTPS 目标验证页面均可显式授权，包括内网 HTTP 地址；连接远程 2FA 实例仍要求 HTTPS。浏览器授予的主机权限可能更宽，扩展会再按已设置的网站/页面范围执行。

## 默认模式与离线模式

| 模式                     | 网络条件                       | 密钥存储                                   |
| ------------------------ | ------------------------------ | ------------------------------------------ |
| 网页登录会话，默认       | 实例可访问且登录有效           | 取码时由扩展后台临时处理，不持久保存种子   |
| 设置中开启“允许离线使用” | 先联网同步建立缓存，之后可离线 | 当前浏览器的扩展存储保留独立的原始密钥副本 |

离线缓存没有额外的密码加密，只在可信设备上启用。建立缓存后，关闭网页、断网或重启浏览器仍可使用已有账户取码；联网时扩展会更新账户并校时。缓存不新鲜或系统时间可信度不足时，按提示联网校时或检查系统时间。

服务器明确确认登录失效时，扩展会清除离线缓存并要求重新登录。Cloudflare 质询或拦截页被视为连接问题，不直接当作登录失效。如果没有扩展缓存且连接失败，可按“从 2FA 网页恢复”尝试读取同一实例已有的网页缓存；没有可用缓存时必须先联网登录。

关闭离线使用、切换实例或撤销实例权限会删除扩展离线缓存。主网页退出登录、清除网页站点数据，不会直接删除扩展副本；断网时也无法立即知道服务器已删除账户或撤销会话。要清理副本，应在扩展内关闭离线使用，或卸载扩展。

## 支持范围与 Android 状态

| 能力           | 范围                                                                       |
| -------------- | -------------------------------------------------------------------------- |
| OTP 类型       | TOTP（6/8 位；SHA1/SHA256/SHA512；30/60/120 秒）支持查看、复制与填充；Steam Guard（5 位字符；SHA1；30 秒）仅在「全部账户」中查看与复制 |
| 输入框         | 单框、6/8 格输入、延迟出现的表单                                           |
| 嵌入结构       | 同源 iframe、开放 Shadow DOM                                               |
| 不支持         | HOTP、Steam Guard 自动填充、跨域 iframe、关闭的 Shadow DOM                 |
| 浏览器隔离模式 | 不支持无痕/InPrivate/Firefox 隐私窗口；Firefox 桌面容器标签页不支持        |
| 跨设备共享配置 | 不自动同步实例地址、绑定、收藏和离线缓存，各设备分别设置                   |
| Chrome Android | 本文不承诺标准 Chrome Android 可安装桌面扩展；请以浏览器提供的扩展能力为准 |

**Android 证据边界：** Firefox Android 与 Edge Android 的测试环境、构建版本、覆盖范围及已知限制见[Android 扩展验证记录](https://github.com/wuzf/2fa/blob/main/docs/ANDROID_EXTENSION_TEST.md)。模拟器测试不能替代真机验证；真正断网、软键盘、长期后台运行和商店签名安装/更新是否经过验证，应以该记录为准。

Firefox Android 用户可从[附加组件商店](https://addons.mozilla.org/zh-CN/firefox/addon/2fa-%E9%AA%8C%E8%AF%81%E5%8A%A9%E6%89%8B/)安装兼容的签名版本，商店自扩展 `1.2.0` 起支持 Android；当前发布版本及浏览器兼容要求以商店页面为准。项目尚未完成 Firefox Android 实机验证。

## 权限与数据流

基础权限为当前标签页访问、脚本执行、本地存储；连接实例、启用网站自动填充时再请求相关主机权限，不默认启用所有网站。Firefox 额外使用剪贴板写入权限，用于用户主动复制验证码，不读取剪贴板。

扩展读取所配置实例的账户库，在后台计算验证码。原始种子不会传给扩展弹窗或目标网站；被填入网站的验证码可由网站读取，多账户选择面板会展示该网站的候选账户名称和账号。扩展没有广告、遥测或开发者中转服务。

服务图标经实例服务器代取，可能请求 Google、Yandex 图标服务和服务域名本身，因此这些服务能看见被请求的服务域名，不会收到账号、密钥或验证码。完整政策见 [Chrome / Edge 隐私说明](https://github.com/wuzf/2fa/blob/main/extension/PRIVACY.md)与 [Firefox 隐私说明](https://github.com/wuzf/2fa/blob/main/extension/PRIVACY_FIREFOX.md)。

## 手动安装与源码构建

[GitHub Releases](https://github.com/wuzf/2fa/releases)提供各浏览器安装包时，其文件名使用扩展自己的版本号。

- **桌面 Chrome / Edge：** 解压 ZIP，在扩展管理页开启开发者模式，选择“加载已解压的扩展程序”，定位直接包含 `manifest.json` 的文件夹。之后保持该文件夹位置不变。
- **桌面 Firefox：** GitHub 构建未经 Mozilla 签名，正式版只能在 `about:debugging#/runtime/this-firefox` 临时载入；浏览器重启后失效，长期使用选商店版。
- **Firefox Android：** 不能照搬桌面临时加载步骤。普通安装需要兼容的签名版本；开发者可通过远程调试与 `web-ext` 验证源码构建，见[开发指南](Development)。

从源码构建 Chrome / Edge：

```bash
npm ci
npm run build:extension
```

输出为 `dist/extension/chrome` 与 `dist/extension/edge`。Firefox 构建：

```bash
npm ci
node scripts/build-firefox-extension.js
```

输出为 `dist/extension/firefox`。更新源码后要重新构建并在浏览器重新加载。手动加载不会获得商店自动更新。

Chrome/Edge 手动版与商店版会分别保存配置，可同时存在，但同一网站应只启用其中一个的自动填充。Firefox 构建使用与商店相同的附加组件 ID，临时加载可能在重启前替代商店版。

## 更新、清理与排查

商店安装由浏览器更新。禁用扩展会停止运行并保留配置；卸载会删除扩展的配置、绑定、收藏与缓存，不影响实例上的账户。浏览器账号同步了扩展安装，不代表同步其数据。

| 现象               | 处理方法                                                    |
| ------------------ | ----------------------------------------------------------- |
| 尚未连接或权限撤销 | 重新保存实例地址并批准访问权限                              |
| 登录失效           | 在同一浏览器普通标签页登录实例后重试                        |
| 无法连接           | 检查实例地址、网络及 Cloudflare 等额外访问验证              |
| 找不到账户         | 查看全部账户，确认所连接实例及 TOTP / Steam Guard 参数在支持范围内 |
| 找不到输入框       | 聚焦正确输入框重试，或复制后粘贴                            |
| 页面变化、请求过期 | 在最终验证码页重新打开扩展                                  |
| 时间异常           | 开启系统自动时间，联网重试校时                              |
| 桌面快捷键冲突     | 在 Chrome/Edge 扩展快捷键页或 Firefox“管理扩展快捷键”中调整 |

反馈时使用测试账户，不提交真实密钥、验证码、管理密码或完整账户库。

## 参考来源

- [安装与使用指南](https://github.com/wuzf/2fa/blob/main/docs/BROWSER_EXTENSION.md)
- [扩展发布记录](https://github.com/wuzf/2fa/tree/main/docs/releases)
- [基础 manifest](https://github.com/wuzf/2fa/blob/main/extension/manifest.base.json)
- [Chrome manifest](https://github.com/wuzf/2fa/blob/main/extension/manifest.chrome.json) / [Edge manifest](https://github.com/wuzf/2fa/blob/main/extension/manifest.edge.json) / [Firefox manifest](https://github.com/wuzf/2fa/blob/main/extension/manifest.firefox.json)
- [Android 验证记录及限制](https://github.com/wuzf/2fa/blob/main/docs/ANDROID_EXTENSION_TEST.md)

[返回首页](Home) · [日常使用](User-Guide) · [安全说明](Security) · [开发指南](Development)
