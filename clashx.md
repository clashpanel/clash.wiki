ClashX 是一款在 macOS 菜单栏中运行的代理客户端。开始前，请准备已有的 Clash 订阅链接，或由你维护的 Clash YAML 配置文件。

**维护状态**：原版 ClashX 已停更，原作者的 GitHub 仓库及发布入口已无法访问。已有安装的用户可继续参考下文。首次安装可直接使用仍在维护的 Clash Verge Rev。[项目导航](https://github.com/clashpanel/clash#clashx停更) · [ClashX 历史项目说明](https://github.com/bannedbook/ClashX#clashx) · [Clash Verge Rev 官方发布页](https://github.com/clash-verge-rev/clash-verge-rev/releases)

## 从已有安装开始

如果 ClashX 已在“应用程序”文件夹中，打开它，然后点按菜单栏中的 ClashX 图标。如果需要用自己留存的安装包重装，请确认它的来源、芯片架构和 macOS 版本要求。苹果菜单 → **关于本机**中的“芯片”或“处理器”可用于区分 Apple 芯片与 Intel 机型。[Apple 支持](https://support.apple.com/zh-cn/116943)

确认适用后，打开留存的 `.dmg`，把 ClashX 拖到**应用程序**，再从该文件夹启动。[历史安装步骤](https://github.com/bannedbook/fanqiang/blob/master/macos/ClashX.md#配置-clashx)

手头只有来源无法确认的安装包时，可以直接[迁移到 Clash Verge Rev](#迁移到-clash-verge-rev)。本文的代理步骤适用于原版 ClashX。旧版 ClashX Pro 另有**增强模式**，已有 Pro 安装的用户也可按本文使用系统代理。[ClashX 历史项目说明](https://github.com/bannedbook/ClashX#install)

## 导入配置

### 订阅链接

1. 点按菜单栏中的 ClashX 图标，选择 **配置 → 托管配置 → 管理**。
2. 点按**添加**，在 **URL** 中粘贴订阅链接，在 **Config Name** 中输入易识别的名称，再点按**确定**。分享截图或日志时，请遮住链接中的令牌。
3. 等下载完成后，打开菜单中的**配置**，选择刚添加的配置使其生效。之后可在 **配置 → 托管配置 → 更新**中拉取新内容。[历史界面参考](https://github.com/bannedbook/fanqiang/blob/master/macos/ClashX.md#配置-clashx)

### 本地 YAML 文件

1. 在访达按 `Command + Shift + G`，输入 `~/.config/clash` 并打开该目录。请先启动一次 ClashX，让客户端创建默认配置目录。
2. 将已有的 YAML 文件复制到该目录，使用独立文件名，例如 `my-profile.yaml`。
3. 回到菜单栏，在**配置**中选择新文件。以后需要修改时，先保存文件，再重新点选该配置。[ClashX 历史配置说明](https://github.com/bannedbook/ClashX#config)

## 选择规则并开启系统代理

1. 在 ClashX 菜单中打开**出站模式**，选择**规则**。在当前配置的代理组中，为手动选择的组点选一个可用节点，自动选择的组会按配置运行。
2. 勾选**设置为系统代理**，用采用 macOS 系统代理设置的浏览器访问一个测试网站。
3. 如果需要判断请求使用了哪个出口，可以通过 ClashX 菜单中的**帮助**查看日志，检查请求匹配的规则和策略。规则命中 `DIRECT` 代表该请求直连。[ClashX 历史项目说明](https://github.com/bannedbook/ClashX#get-process-name)

| 出站模式 | 行为 |
| --- | --- |
| **规则（Rule）** | 已进入 ClashX 的流量按配置中的规则分流，可以走代理、直连或拒绝。 |
| **全局（Global）** | 已进入 ClashX 的流量交由全局代理组所选的出口处理。 |
| **直连（Direct）** | 已进入 ClashX 的流量直接连接目标。 |

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| 订阅添加或更新失败 | 确认链接完整且有效、当前网络可以访问订阅服务器，并确认链接返回 Clash 兼容的 YAML。如果配置提供方同时提供本地配置，可以用文件导入。 |
| 换了配置却找不到节点 | 在**配置**菜单确认已点选对应文件。查看日志中的 YAML 解析错误或不受旧版支持的字段，再向配置提供方索取兼容旧版 ClashX 的配置。 |
| 开启系统代理后网页超时 | 换一个可用节点并检查规则匹配情况。然后暂时关闭**设置为系统代理**做一次对照测试，确认基础网络是否正常。 |
| 浏览器正常，个别应用仍直连 | 检查该应用是否采用 macOS 系统代理。若应用支持单独填写 HTTP 或 SOCKS 代理，可按其要求填写 `127.0.0.1` 和 ClashX 实际配置的相应端口。 |
| 退出 ClashX 后仍然无法联网 | 先重新打开 ClashX，取消勾选**设置为系统代理**，再退出。如果问题仍在，到 **系统设置 → 网络 → 当前网络服务 → 详细信息 → 代理**，检查 HTTP、HTTPS 或 SOCKS 代理中是否还留有 ClashX 的 `127.0.0.1` 和端口，恢复使用前的设置。保留公司或学校配置的代理。[Apple 支持](https://support.apple.com/zh-cn/guide/mac-help/mchlp2591/mac) |

## 迁移到 Clash Verge Rev

1. 保存原订阅链接、本地 YAML 和自定义规则。退出前取消 ClashX 的**设置为系统代理**。若在旧版 ClashX Pro 中用过**增强模式**，也请先关闭它。
2. 按官方安装说明核对 macOS 版本要求。从官方发布页选取稳定版 `.dmg`。Apple 芯片选择 `aarch64`，Intel 选择 `x64`。[安装说明](https://www.clashverge.dev/install.html) · [官方发布页](https://github.com/clash-verge-rev/clash-verge-rev/releases)
3. 在新客户端的**订阅**页面添加原订阅，或导入备份的本地配置。启用后检查代理组、规则和本地端口。如果配置无法加载，请向配置提供方索取适配 Mihomo 的版本。[Clash Verge Rev 快速入门](https://www.clashverge.dev/guide/quickstart.html)
4. 在新客户端开启系统代理，测试常用应用。确认配置可用后，再决定是否移除旧应用。
