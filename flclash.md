FlClash 是一款基于 Mihomo（Clash.Meta）的规则分流客户端，支持 Android、Windows、macOS 和 Linux。开始前，请准备可用的 Clash / Mihomo 订阅链接，或本地 `.yaml` / `.yml` 配置文件。

项目现由 `concord-net/FlClash` 发布，旧的 `chen08209/FlClash` 仓库地址会跳转到这里。安装和升级时，请从项目发布页选择标记为 **Latest** 的稳定版本。[官方项目说明](https://github.com/concord-net/FlClash/blob/main/README_zh_CN.md) · [官方发布页](https://github.com/concord-net/FlClash/releases/latest)

## 选择安装包

打开发布页的 **Assets**，按设备系统和架构选包。同一发布若同时提供开发包，稳定包的文件名以 `FlClash-<版本号>-` 开头。资产文件名中的 `amd64` 指 x64，适用于使用 Intel 或 AMD x64 处理器的设备。

| 平台 | 安装包与架构 |
| --- | --- |
| Android | `.apk`。`arm64` 对应 `arm64-v8a`，是多数新手机的选项。`armv7` 对应 `armeabi-v7a`，`amd64` 对应 `x86_64`。 |
| Windows 10 及以上 | `setup.exe` 为安装版，`portable.zip` 为便携版。根据系统类型选择 `amd64` 或 `arm64`。便携版需要先解压整个压缩包。 |
| macOS 12 及以上 | `.dmg`。Apple 芯片选 `arm64`，Intel Mac 选 `amd64`。打开磁盘映像后将 FlClash 拖入**应用程序**。 |
| Linux | 按发行版选择 `.deb` 或 `.rpm`，也可使用 AppImage。选择与设备匹配的 `amd64` 或 `arm64`。 |

Android 用户也可使用项目说明列出的 F-Droid 仓库，并沿用同一渠道更新。FlClash 当前的 macOS 安装包未经 Apple 公证。首次启动若提示无法验证开发者，请核对下载来源，并按 Apple 对该提示的说明处理。[项目下载说明](https://github.com/concord-net/FlClash#download) · [Apple 支持](https://support.apple.com/zh-cn/102445)

## 导入配置

1. 打开 **配置**，点按 **添加配置** 或 **+**。
2. 有订阅链接时选择 **链接**（部分旧版显示 **URL**），填入完整链接后确认。对外分享截图或日志时，遮住链接里的令牌。
3. 有 YAML 文件时选择 **文件**，从系统文件选择器选中它。
4. 导入完成后点按配置卡片，使它成为当前配置。远程订阅有更新时，可使用对应卡片菜单里的 **更新**。本地文件有新版本时，重新导入并点选新配置。[配置导入源码](https://github.com/concord-net/FlClash/blob/v0.9.5/lib/views/profiles/add.dart) · [配置管理源码](https://github.com/concord-net/FlClash/blob/v0.9.5/lib/views/profiles/profiles.dart)

## 选择规则并启动代理

1. 在 **仪表盘 → 出站模式** 选择 **规则**。到 **代理** 页面展开策略组，为手动选择的组点一个可用节点。自动选择组会按配置自行选取节点。
2. **桌面端**在仪表盘开启 **系统代理**，再点击播放形状的 **启动** 按钮。系统代理会让采用系统代理设置的应用经过 FlClash。需要接管忽略系统代理的应用时，可按需使用 **虚拟网卡（TUN）**，并按客户端提示处理所需权限。[桌面网络接管源码](https://github.com/concord-net/FlClash/blob/v0.9.5/lib/views/dashboard/widgets/network_takeover.dart)
3. **Android** 在仪表盘点按 **启动**。首次使用时，确认 Android 系统弹出的 VPN 连接请求。同一用户资料一次只能运行一个 VPN 应用。[Android VPN 帮助](https://support.google.com/android/answer/9089766?hl=zh-Hans) · [Android VPN 开发文档](https://developer.android.com/develop/connectivity/vpn)
4. 打开常用应用或网站测试，再到 **连接** 或 **日志** 检查请求命中的规则和出口。结束使用时，在桌面端关闭已开启的 **系统代理** 或 **虚拟网卡**，然后点击 **暂停**。Android 可直接点 **暂停** 断开 VPN。[启动和暂停控件源码](https://github.com/concord-net/FlClash/blob/v0.9.5/lib/views/dashboard/widgets/current_outbound.dart)

| 出站模式 | 行为 |
| --- | --- |
| **规则** | 进入 FlClash 的流量按当前配置的规则分流，可走代理、直连或拒绝。 |
| **全局** | 进入 FlClash 的流量交给 **GLOBAL** 策略组选择出口。 |
| **直连** | 进入 FlClash 的流量直接连接目标。 |

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| 导入或更新订阅失败 | 确认链接完整且未过期，当前网络能访问订阅服务器。向提供方核对订阅是否返回可用的 Clash / Mihomo 配置。如果提供方提供 YAML，也可尝试从文件导入。 |
| 开了系统代理，浏览器仍没走预期出口 | 先看仪表盘是否显示 **运行中**，再检查浏览器是否使用系统代理。在 **连接** 中找到请求并核对命中规则，确认相关策略组已选到可用节点。 |
| Android 点启动后马上停止 | 到 Android 设置搜索 **VPN**，检查当前用户资料是否已有活动 VPN，或是否启用了其他应用的始终开启 VPN。如果连接由单位管理，请联系管理员。 |
| 暂停后仍无法联网 | 桌面端检查系统代理是否仍指向 FlClash 的本地地址与端口，并恢复原设置。Android 检查 FlClash 对应的 **始终开启的 VPN** 和 **阻止未使用 VPN 的连接** 设置。 |

## 备份和升级

1. 在 **工具 → 备份与恢复** 中选择 **本地 → 备份** 并保存备份文件。备份可能包含订阅地址或配置，请妥善保管。[备份界面源码](https://github.com/concord-net/FlClash/blob/v0.9.5/lib/views/backup_and_restore.dart)
2. 从原安装渠道升级。使用 GitHub 安装包时，先阅读新版本发布说明，再下载对应系统和架构的稳定版。使用便携版或准备换设备时，保留升级前的备份文件。[官方发布记录](https://github.com/concord-net/FlClash/releases)
3. 升级后检查当前配置、策略组和接管方式，重新测试常用应用。需要恢复时，在 **备份与恢复 → 本地 → 恢复** 中选择备份文件和恢复范围。
