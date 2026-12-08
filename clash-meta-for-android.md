Clash Meta for Android（简称 CMFA）是 MetaCubeX 维护的 Android 客户端，使用 Mihomo（原 Clash.Meta）内核。准备一条兼容 Clash 或 Mihomo 的订阅链接，或一份本地 YAML 配置，即可按规则分流。[项目仓库](https://github.com/MetaCubeX/ClashMetaForAndroid) · [Mihomo 文档](https://wiki.metacubex.one/)

## 安装与选择 APK

项目列出的最低系统版本为 Android 5.0，推荐 Android 7.0 或更新版本。可通过 F-Droid 客户端安装，也可在 MetaCubeX 的 GitHub 发布页展开 **Assets**，下载与设备架构匹配的 `cmfa-<版本>-meta-<架构>-release.apk`，再用安卓系统安装器打开。[项目系统要求](https://github.com/MetaCubeX/ClashMetaForAndroid#requirement) · [GitHub 稳定版发布页](https://github.com/MetaCubeX/ClashMetaForAndroid/releases/latest) · [F-Droid 应用页](https://f-droid.org/packages/com.github.metacubex.clash.meta/)

| APK 架构后缀 | 如何选择 |
| --- | --- |
| `arm64-v8a` | 运行 64 位 ARM Android 的手机和平板。 |
| `armeabi-v7a` | 运行 32 位 ARM Android 的设备。 |
| `x86_64`、`x86` | 分别对应 64 位和 32 位 x86 Android 设备或模拟器。 |
| `universal` | 覆盖上述架构，文件较大。设备架构不明时可选。 |

[Android ABI 说明](https://developer.android.com/ndk/guides/abis?hl=zh-cn)

## 导入并启用配置

1. 打开 CMFA，进入**配置**，点击右上角的 **＋**。
2. **订阅链接**：选择**从 URL 导入**，填写**配置名称**和**配置 URL**，点击右上角的**保存**。如果已有订阅二维码，也可选择**从二维码导入**，扫描后确认地址并保存。分享截图或日志时，请遮住完整链接和二维码。[二维码导入实现](https://github.com/MetaCubeX/ClashMetaForAndroid/blob/main/app/src/main/java/com/github/kr328/clash/NewProfileActivity.kt)
3. **本地 YAML**：选择**从文件导入**，填写名称，进入**浏览文件**，打开 `config.yaml` 这一项的操作菜单，选择**导入**。在 Android 文件选择器中选中你的 YAML，返回配置编辑页并点击**保存**。
4. 回到**配置**列表，点选刚保存的条目，把它设为当前配置。远程订阅可在对应条目的菜单中点**更新**，或在编辑页设置**自动更新**间隔。

[配置导入和保存](https://github.com/MetaCubeX/ClashMetaForAndroid/blob/main/app/src/main/java/com/github/kr328/clash/PropertiesActivity.kt) · [本地文件操作](https://github.com/MetaCubeX/ClashMetaForAndroid/blob/main/app/src/main/java/com/github/kr328/clash/FilesActivity.kt) · [界面标签](https://github.com/MetaCubeX/ClashMetaForAndroid/blob/main/design/src/main/res/values-zh/strings.xml)

## 启动 VPN 并选择代理

1. 返回首页，点按**已停止／点此启动**。首次通过系统 VPN 运行时，在 Android 弹出的连接请求中确认。首页会显示**运行中**，系统状态栏会显示 VPN 图标。[Android VPN 帮助](https://support.google.com/android/answer/9089766?hl=zh-Hans)
2. 打开**代理**。日常分流可在菜单中选择**规则模式**。在所用的手动代理组中点选一个节点，自动选择或故障转移组会按配置挑选节点。代理页的模式切换仅在本次会话有效，长期默认模式可用配置文件中的 `mode` 字段设置。[客户端模式菜单](https://github.com/MetaCubeX/ClashMetaForAndroid/blob/main/design/src/main/java/com/github/kr328/clash/design/component/ProxyMenu.kt) · [Mihomo 模式配置](https://wiki.metacubex.one/config/general/)
3. 用浏览器或常用应用测试一条连接。需要确认走向时，在首页打开**日志**，检查请求命中的规则和出口。结束时再次点按首页的运行状态，停止 VPN。

| 模式 | 行为 |
| --- | --- |
| **规则** | 进入 CMFA 的流量按配置规则分流。 |
| **全局** | 进入 CMFA 的流量使用 **GLOBAL** 组所选的出口。 |
| **直连** | 进入 CMFA 的流量直接连接目标。 |

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| 订阅下载失败，或保存时提示配置有误 | 核对链接是否完整、过期，当前网络能否访问订阅服务器。确认链接返回的是兼容 Mihomo 的 YAML 配置，也可用提供方给出的 YAML 文件导入。 |
| 启动失败或没有 VPN 图标 | 先确认首页已有选中的配置。若需要接管设备流量，在应用的**设置 → 网络**检查**自动路由系统流量**，再到系统设置检查 VPN 授权，以及同一用户资料下是否已有其他 VPN 或始终开启的 VPN。若设备由单位管理，请联系管理员。 |
| 已运行，但个别应用无法连接或仍直连 | 测试另一个节点，查看日志是否命中预期规则。如启用了按应用分流，在 **设置 → 网络**核对**访问控制模式**和应用列表。 |
| 停止后无法联网 | 在 Android 的 VPN 设置中检查 CMFA 的**始终开启的 VPN**或**阻止未使用 VPN 的连接**。按使用前的状态恢复自行设置的选项。 |

[客户端网络设置](https://github.com/MetaCubeX/ClashMetaForAndroid/blob/main/design/src/main/java/com/github/kr328/clash/design/NetworkSettingsDesign.kt) · [Android VPN 设置](https://support.google.com/android/answer/9089766?hl=zh-Hans)

## 更新与从旧版迁移

- **更新 CMFA**：优先使用原安装渠道。GitHub 和 F-Droid 构建的签名可能不同，Android 会拒绝签名不兼容的覆盖安装。要更换渠道，先备份订阅链接、本地 YAML 和自定义规则，记录按应用分流设置，再卸载旧包、安装目标渠道的版本并重新导入。[Android 应用签名](https://developer.android.com/studio/publish/app-signing?hl=zh-cn) · [F-Droid 构建信息](https://f-droid.org/packages/com.github.metacubex.clash.meta/)
- **从 Clash for Android 迁移**：保存原订阅链接和本地配置，停止旧客户端的 VPN。在 CMFA 中重新导入并启用配置，核对代理组和按应用分流设置。测试正常后再决定是否移除旧客户端。
