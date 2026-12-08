Clash for Windows（简称 CFW）是一个管理 Clash 兼容配置和代理规则的桌面客户端。开始前，请准备已有的 Clash 订阅链接或本地 `.yaml` / `.yml` 配置文件。

**维护状态**：原作者于 2023 年 11 月宣布停止更新，最后发布的版本为 `0.20.39`。已安装 CFW 的用户可按本文继续使用或迁移。首次安装可以直接使用仍在维护的 Clash Verge Rev。[原作者更新记录与停更公告](https://t.me/s/fndroid_news?after=719) · [Clash Verge Rev 官方发布页](https://github.com/clash-verge-rev/clash-verge-rev/releases)

## 选择 Windows 安装包

已安装 CFW 的用户可以跳到[导入配置](#导入配置)。需要重装旧版时，先打开 Windows **设置 → 系统 → 关于**，在**设备规格 → 系统类型**中查看系统架构，再按下表选择 `0.20.39` 的安装包。[Microsoft 支持](https://support.microsoft.com/en-us/windows/experience/compatibility/32-bit-and-64-bit-windows-frequently-asked-questions)

| Windows 架构 | `0.20.39` 安装包文件名 |
| --- | --- |
| x64 | `Clash.for.Windows.Setup.0.20.39.exe` |
| ARM64 | `Clash.for.Windows.Setup.0.20.39.arm64.exe` |
| x86（32 位） | `Clash.for.Windows.Setup.0.20.39.ia32.exe` |

原 GitHub 发布入口已失效。原作者频道后来转存了网络上的旧版安装包，并随附 `sha256sum`。如果使用这份归档，请把所选文件的 SHA-256 与清单对应条目比对，一致后再打开安装程序。[Fndroid 频道归档](https://t.me/s/fndroid_news?after=719)

在下载目录打开 PowerShell。以下以 x64 安装包为例，请按实际文件名替换命令中的路径。[Microsoft Learn](https://learn.microsoft.com/zh-cn/powershell/module/microsoft.powershell.utility/get-filehash)

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Clash.for.Windows.Setup.0.20.39.exe'
```

比对通过后，双击 `.exe` 安装包，按向导完成安装。启动后即可在左侧看到 **General**、**Proxies** 和 **Profiles**。

## 导入配置

1. 打开 CFW，进入左侧的 **Profiles**。
2. **订阅链接**：将链接粘贴到页面顶部的输入框，点击 **Download**。请在客户端中使用完整链接，公开截图或日志时遮住其中的令牌。
3. **本地文件**：将 `.yaml` 或 `.yml` 文件拖入 **Profiles** 页面。
4. 等配置出现在列表后，点选该配置使其生效。之后可以右键点远程配置，选择 **Update** 刷新订阅。本地配置需要用更新后的文件替换或重新导入。

## 选择规则并开启系统代理

1. 打开 **Proxies**，选择 **Rule**，再展开配置中的代理组。对于手动选择的代理组，点选一个可用节点。自动选择的代理组按配置自行选节点。
2. 打开 **General**，开启 **System Proxy**。先用采用 Windows 系统代理设置的浏览器访问一个待测试的网站。
3. 回到 **Connections** 查看对应连接，确认它命中了预期规则或代理组。连接出现 `DIRECT` 时，这次请求按规则直连。

| 模式 | 行为 |
| --- | --- |
| **Rule** | 已进入 CFW 的流量按当前配置的规则分别走代理、直连或拒绝。 |
| **Global** | 已进入 CFW 的流量统一交给 **GLOBAL** 组所选的出口。 |
| **Direct** | 已进入 CFW 的流量直连。 |

Windows 系统代理适用于采用该设置的应用。支持手动设置 HTTP 代理的应用，可以在应用内填写 `127.0.0.1`，端口使用 CFW **General → Port** 显示的实际值。[Windows 系统代理说明](https://support.microsoft.com/zh-cn/windows/experience/connectivity-networking/use-a-proxy-server-in-windows)

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| **Download** 或 **Update** 失败 | 检查订阅链接是否完整、过期，以及当前网络能否访问订阅服务器。向配置提供方确认链接能直接返回旧版 Clash 可读取的 YAML 配置。对方提供 YAML 文件时，可以试用本地文件导入。 |
| 配置已导入，但 **Proxies** 里没有预期的组 | 回到 **Profiles** 点选刚导入的配置，再检查 **Logs** 是否有 YAML 解析错误或不支持的字段。可向配置提供方索取兼容旧版 CFW 的配置。 |
| 打开系统代理后网页超时 | 在 **Proxies** 给当前使用的代理组换一个节点，再从 **Connections** 检查请求命中的规则。关闭 **System Proxy** 做一次对照测试，确认基础网络是否正常。 |
| 浏览器可用，某个应用仍然直连 | 检查该应用是否采用系统代理。支持手动代理的应用可按上文填写 CFW 的本地地址和实际端口。 |
| 退出后浏览器无法联网 | 如果 CFW 还能打开，先关闭 **System Proxy**，再从系统托盘退出。否则打开 Windows **设置 → 网络和 Internet → 代理**，检查手动代理是否仍指向 CFW 使用的 `127.0.0.1` 和端口，并恢复到使用前的设置。保留工作或学校要求的代理。 |

## 迁移到 Clash Verge Rev

1. 保存原订阅链接、本地 YAML 和自己维护的规则。先关闭 CFW 的 **System Proxy**。用过 **TUN Mode** 的用户也应关闭它，再从托盘退出 CFW。
2. 从 Clash Verge Rev 的项目发布页选择与 Windows 架构匹配的稳定版安装包。[官方发布页](https://github.com/clash-verge-rev/clash-verge-rev/releases)
3. 在新客户端的**订阅**页面导入原链接或本地配置并启用。旧客户端的自定义规则和代理设置需要在新客户端中逐项核对。若原配置无法加载，请向配置提供方索取兼容 Mihomo 的版本。[Clash Verge Rev 快速入门](https://www.clashverge.dev/guide/quickstart.html)
4. 在新客户端选择代理组，开启系统代理并测试日常使用的应用。确认配置和规则都能正常使用后，再决定是否卸载旧客户端。
