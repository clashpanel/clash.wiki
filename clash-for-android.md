Clash for Android（简称 CFA）是 Kr328 开发的 Android 客户端，可导入 Clash 订阅或本地 YAML 配置，并通过 Android 的 VPN 接口按规则分流。开始前，请准备已有的 Clash 订阅链接或 `.yaml` / `.yml` 配置文件。

**维护状态**：原项目已停更，原 GitHub 发布入口已失效。本文的界面步骤以存档中可核对的 `2.5.12` 为准。新设备可直接使用仍在维护的 Clash Meta for Android。[旧版源码存档](https://github.com/BackupTime/ClashForAndroid/tree/v2.5.12) · [Clash Meta for Android 官方发布页](https://github.com/MetaCubeX/ClashMetaForAndroid/releases)

## 安装与设备兼容性

已安装 CFA 的用户可以跳到[导入配置](#导入配置)。原项目文档列出的最低系统版本是 Android 5.0，推荐 Android 7.0 或更新版本。重装时，如手头已有来源可核实的旧版 APK，打开文件后按系统提示安装。如果新设备无法安装或运行旧版，可转到[迁移到 Clash Meta for Android](#迁移到-clash-meta-for-android)。[旧版系统要求](https://github.com/BackupTime/ClashForAndroid/tree/v2.5.12#requirement)

选择 APK 时，以设备的 Android ABI 为准。常见名称为 `arm64-v8a`、`armeabi-v7a`、`x86` 和 `x86_64`。如果发布页同时提供 `universal` 包且不确定设备的 ABI，可以选择通用包。[Android ABI 说明](https://developer.android.com/ndk/guides/abis?hl=zh-cn)

## 导入配置

1. 打开 CFA，进入**配置（Profiles）**，点击右上角的 **+**。
2. **订阅链接**：选择**从 URL 导入（Import from URL）**，填写名称和完整的订阅链接，点击右上角的**保存**。公开截图和日志时，请遮住链接中的令牌。
3. **本地文件**：选择**从文件导入（Import from File）**，填写名称，进入**浏览文件（Browse Files）**。如果列表显示 `config.yaml`，打开该文件的操作菜单，选择**导入**，再从 Android 文件选择器选中你的 YAML 文件。返回后点击右上角的**保存**。[旧版文件导入源码](https://github.com/BackupTime/ClashForAndroid/blob/v2.5.12/app/src/main/java/com/github/kr328/clash/FilesActivity.kt)
4. 在配置列表点选刚保存的配置，使其成为当前配置。远程订阅可通过配置项菜单的**更新**重新拉取，本地配置可用更新后的 YAML 重新导入。[旧版配置管理源码](https://github.com/BackupTime/ClashForAndroid/blob/v2.5.12/app/src/main/java/com/github/kr328/clash/ProfilesActivity.kt)

## 启动代理并验证连接

1. 返回首页，点按**已停止（Stopped）**。首次启动时，Android 会弹出 VPN 连接请求，确认后等首页显示运行状态。[Android VPN 连接说明](https://support.google.com/android/answer/9089766?hl=zh-Hans)
2. 进入**代理（Proxy）**。日常分流使用**规则模式（Rule）**。对于手动选择的代理组，点选一个可用节点。自动测速或故障转移组按配置自动选择节点。
3. 打开浏览器或日常使用的应用做一次连接测试。需要确认流量走向时，查看 CFA 首页的**日志（Logs）**，找到对应请求及其命中的规则。`DIRECT` 表示该请求直连。
4. 要停止服务，返回首页再次点按运行状态。Android 的 VPN 图标随连接断开消失。

| 模式 | 行为 |
| --- | --- |
| **规则（Rule）** | 进入 CFA 的流量按当前配置中的规则分流。 |
| **全局（Global）** | 进入 CFA 的流量走 **GLOBAL** 组所选的出口。 |
| **直连（Direct）** | 进入 CFA 的流量直接连接目标。 |

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| 保存链接或更新订阅失败 | 确认链接完整、未过期，当前网络可访问订阅服务器。向配置提供方确认链接会返回旧版 Clash 可读取的 YAML。若提供方另有配置文件，可尝试本地导入。 |
| 已启动但网页打不开 | 核对当前选中的配置和手动代理组，换一个节点测试。再查看日志中的规则命中结果，或暂停 CFA 对照测试基础网络。 |
| 点启动后立即停止 | 在 Android 设置中搜索 **VPN**，检查同一用户资料里是否已有活动的 VPN，或是否绑定了始终开启的 VPN。若是自己设置的连接，可先断开再试。工作资料由管理员管理时，请联系管理员。 |
| 锁屏后连接中断 | 查看系统对 CFA 的电池和后台运行限制，按手机厂商提供的设置允许该应用在后台运行，再测试锁屏和切换网络。 |
| 退出后设备无法联网 | 在 Android 的 VPN 设置中检查属于 CFA 的**始终开启的 VPN**及**阻止未使用 VPN 的连接**选项。根据你原先的设置恢复连接或关闭 CFA 对应的限制。 |

Android 的同一用户或工作资料同一时间只运行一个 VPN 应用。[Android VPN 开发文档](https://developer.android.com/develop/connectivity/vpn) · [Android VPN 设置帮助](https://support.google.com/android/answer/9089766?hl=zh-Hans)

## 迁移到 Clash Meta for Android

1. 保存原订阅链接、本地 YAML 和自定义规则。若用过按应用分流，也记录允许或排除的应用列表。停止 CFA 的 VPN。
2. 从 MetaCubeX 的官方发布页选择与设备架构匹配的稳定版 APK，或通过项目列出的 F-Droid 页面安装。[官方发布页](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) · [F-Droid 应用页面](https://f-droid.org/packages/com.github.metacubex.clash.meta/)
3. 在新客户端的**配置**页面重新导入链接或文件，点选配置后启动服务并确认新的 Android VPN 请求。如果旧配置解析失败，请向提供方索取兼容 Mihomo 的配置。
4. 在新客户端核对代理组、分流规则和按应用设置，测试日常使用的应用。确认连接正常后，再决定是否卸载 CFA。
