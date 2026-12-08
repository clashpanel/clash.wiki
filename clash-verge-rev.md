Clash Verge Rev 是基于 Mihomo 的桌面代理客户端，适用于 Windows、macOS 和 Linux。开始前，请准备已有的 Clash / Mihomo 订阅链接或本地 YAML 配置文件。[项目介绍](https://www.clashverge.dev/)

## 下载与安装

打开项目的正式发布页，在 **Assets** 中选择与系统和处理器架构匹配的安装包。下表中的文字用于识别文件名，版本号以发布页为准。[GitHub 正式发布页](https://github.com/clash-verge-rev/clash-verge-rev/releases/latest) · [官方安装说明](https://www.clashverge.dev/install.html)

| 平台 | 常用安装包 | 安装方法 |
| --- | --- | --- |
| Windows 10 / 11 | Intel 或 AMD 64 位选 `x64-setup.exe`，ARM Windows 选 `arm64-setup.exe`。 | 在 Windows **设置 → 系统 → 关于**查看系统类型，再运行安装程序。系统缺少且无法安装 WebView2 时，可选择同架构的 `fixed_webview2` 安装包。 |
| macOS | Apple 芯片选 `aarch64.dmg`，Intel 芯片选 `x64.dmg`。 | 在苹果菜单的**关于本机**确认芯片和系统版本，再打开镜像，把应用拖入**应用程序**文件夹。官方安装文档列出的最低版本是 macOS 12。 |
| Linux | Debian / Ubuntu 选 `.deb`，Fedora 等 RPM 系发行版选 `.rpm`。常见架构为 `amd64` / `x86_64` 和 `arm64` / `aarch64`。 | `uname -m` 可查看架构。在下载目录使用发行版的包管理器安装，例如 Debian / Ubuntu 用 `sudo apt install ./文件名.deb`，Fedora 用 `sudo dnf install ./文件名.rpm`。将示例文件名替换成实际名称。 |

## 导入配置

1. 打开客户端，进入左侧的**订阅**页面。
2. **远程订阅**：把完整链接粘贴到页面顶部的输入框，点击**导入**。公开截图或日志前，请遮住链接中的令牌。
3. **本地配置**：将 `.yaml` 或 `.yml` 文件拖入**订阅**页面，也可以用**新建**选择本地类型，再选择配置文件。客户端会复制导入的文件，之后修改原文件时，需要重新导入或编辑客户端内的副本。[官方订阅导入说明](https://www.clashverge.dev/guide/profile.html)
4. 点选新出现的订阅卡片，使配置生效。远程订阅可用卡片上的更新按钮重新拉取。更新后在**代理**页面确认所需代理组仍可用。[官方快速入门](https://www.clashverge.dev/guide/quickstart.html)

## 选择规则并开启代理

1. 进入**代理**页面，日常使用选**规则**。展开实际使用的代理组，为手动选择组点选一个可用节点。自动选择组会按配置运行。[模式与代理组说明](https://www.clashverge.dev/guide/quickstart.html)
2. 返回**首页**打开**系统代理**，用采用系统代理设置的浏览器测试一个网页。再到**连接**页面查看该请求匹配的规则和出口。显示 `DIRECT` 时，该请求按规则直连。
3. 需要接管不采用系统代理的应用时，可以在首页单独测试 **TUN（虚拟网卡）**。如果界面提示服务未安装，按当前平台的官方说明在**设置 → 服务模式**安装或修复服务，再开启 TUN。切换模式排查时，先只开其中一个开关。[系统代理、TUN 与服务模式](https://www.clashverge.dev/guide/term.html)

| 路由模式 | 行为 |
| --- | --- |
| **规则** | 进入客户端的连接按当前配置匹配规则，可走代理、直连或拒绝。 |
| **全局** | 进入客户端的连接交由全局组所选的出口。 |
| **直连** | 进入客户端的连接直接访问目标。 |

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| 导入或更新订阅失败 | 确认链接完整、未过期，当前网络能访问订阅服务器。向提供方确认服务器会返回兼容 Mihomo 的 YAML。证书错误可先核对系统时间和链接域名，必要时请提供方修复证书。 |
| 配置已导入，但看不到代理组 | 回到**订阅**点选对应卡片。查看**日志**中的配置解析或规则集加载错误，确认配置和依赖文件有效。 |
| 开启代理后浏览器超时 | 确认实际使用的代理组和节点，再到**连接**页面查看请求命中的规则。临时关闭系统代理和 TUN 做一次对照测试，确认基础网络能否连通。 |
| 系统代理正常，TUN 无法连接 | 检查**服务模式**状态。暂停自己启动的其他代理或同类虚拟网卡软件后单独测试 TUN。系统提示服务安装失败时，按对应平台的官方说明处理。[Windows](https://www.clashverge.dev/faq/windows.html) · [macOS](https://www.clashverge.dev/faq/macos.html) · [Linux](https://www.clashverge.dev/faq/linux.html) |
| 退出后应用无法联网 | 重新打开客户端，关闭**系统代理**和 **TUN**，再从托盘或菜单栏退出。如果仍有问题，检查系统代理是否还指向该客户端的本地端口，并恢复到使用前的设置。 |

需要提交故障报告时，可按官方步骤导出日志，并遮住订阅令牌、密码和其他敏感内容。[导出日志](https://www.clashverge.dev/guide/log.html)

## 更新与备份

1. 更新前保存原订阅链接、本地 YAML 和自定义规则。也可从**设置 → Verge 高级设置 → 备份设置**导出配置，将备份保存在自己控制的位置。[官方备份入口说明](https://www.clashverge.dev/faq/windows.html)
2. 阅读新版本的发布说明，再从正式发布页下载匹配的安装包。手动更新前，从托盘或菜单栏完全退出正在运行的客户端，随后运行安装程序或按原渠道更新。[GitHub 正式发布页](https://github.com/clash-verge-rev/clash-verge-rev/releases/latest)
3. 更新后确认原配置仍处于启用状态，检查代理组及系统代理 / TUN 开关，再测试日常使用的应用。
