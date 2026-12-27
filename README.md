# Bug Craft Launcher Updates

Bug Craft Launcher（BCL）的公开更新源与安装包。

## 发布检查

- 每次发布先写清新增、修复、移除内容及兼容限制。GitHub Release 正文和 `latest.json` 的 `notes` 使用同一组变更说明，后者会显示在启动器内。
- 先上传并核对应用包、源码包与 SHA-256，再更新清单。确认旧版可看到新版本、公开下载的哈希一致，且新版本不会提示重复更新。

## 最新正式版：v1.1.16

[下载 Mac 应用](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/download/v1.1.16/BCL-macOS-v1.1.16-arm64.zip) · [对应源码](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/download/v1.1.16/BCL-macOS-v1.1.16-source.zip) · [SHA-256](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/download/v1.1.16/BCL-v1.1.16-SHA256SUMS.txt) · [详细更新介绍](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/tag/v1.1.16)

- **下载地区调整：** 按公网 IP 判断，中国大陆地区不提供 Minecraft 和整合包下载及相关补下载。仍可启动已安装游戏、导入文件齐全的本地整合包、单独下载模组。
- 原版游戏依赖和资源最多同时下载 6 个文件。修复大整合包清单读取可能卡住的问题，分批并行查询 CurseForge 文件资料，复用已校验文件。
- 启动器和安装包体积更小。自动更新成功后清理对应的 ZIP；安装失败、需手动替换或文件校验不符时保留原文件。
- 仅支持 Apple Silicon Mac（macOS 14+），非强制更新，内部更新码 53、构建 460。使用临时签名，未经 Apple 公证。请下载上方对应源码附件。

## v1.1.15 历史更新

[下载 Mac 应用](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/download/v1.1.15/BCL-macOS-v1.1.15-arm64.zip) · [对应源码](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/download/v1.1.15/BCL-macOS-v1.1.15-source.zip) · [SHA-256](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/download/v1.1.15/BCL-v1.1.15-SHA256SUMS.txt) · [详细更新介绍](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/tag/v1.1.15)

- 点顶部枫叶，使用小枫查找模组、打开设置、启动实例或朗读文字。内置本机助手，可改用自选服务；Pro 可改名和调节语速。
- 在「设置 → 个性化 → 主题」体验液态玻璃（内测）。修复切页闪空和窗口按钮变形，下载页复用已载入的版本列表。
- 从 macOS 菜单栏控制启动器。在「版本设置 → 图形与视觉」为不同实例分别选择渲染器、启动尺寸和画质预设。
- 本次正式版包含 v1.1.12 之后的累计改动。仅支持 Apple Silicon Mac（macOS 14+），非强制更新，内部更新码 52、构建 459。应用使用临时签名、未经 Apple 公证。源码请使用上方附件。

## v1.1.12 历史更新

[下载 Mac 更新包、对应源码和 SHA-256 校验文件，或查看详细更新介绍](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/tag/v1.1.12)

- 修复 v1.1.11 中部分情况下把整合包拖进启动器会提示「拖入的内容不是文件」的识别问题：现在会依次尝试访达文件、文件承诺、浏览器下载列表等来源解析拖拽内容，单次解析有超时保护；仍无法识别时提示会带上拖拽来源类型，便于定位。
- 拖入 .mrpack/.zip 整合包文件会直接安装到「版本选择」中当前选中的实例，复用已有 Minecraft 与加载器运行时，不再自动新建独立实例、不再为拖入动作下载游戏运行时；请先选中目标实例。
- 拖入或导入整合包不会覆盖目标实例已有存档；目标实例没有存档时仍会导入整合包自带的世界。
- 整合包补下载与本地哈希校验为有界并发（4 路），进度单调推进且可取消；大文件流式哈希。校验通过的文件仍原样复用，只补缺失/损坏/无法校验的文件；补下载失败不覆盖实例原文件。
- 修复并发安装时进度短暂倒退、Modrinth 清单重复路径重复下载、下载中心显示临时文件名等问题；不是整合包、文件不可读、未选实例、缺少 CurseForge API Key 等失败场景给出可操作提示。
- 修复 Modrinth 整合包清单路径冲突（父子路径、大小写/Unicode 等价别名、重叠重复路径）可能导致并行安装漏文件的问题：现在会在下载开始前明确报错或按串行规则处理，optional 无来源条目不再吞掉后续必需文件。
- 修复「设置 → BCL 账户」自动头像上下颠倒；新增顶部导航图标一次性动画（设置齿轮旋转一圈、启动脉冲、下载回弹等，遵循减少动态效果）；窗口失焦时液态玻璃不再整片降级为经典样式。
- 合入 v1.1.10 的本地账户头像、Touch ID 解锁、整合包筛选、下载加载动画、Mac 配置展示与狂飙模式等改动；从 v1.1.8 或更早版本升级会一并获得。

仅发布 Apple Silicon Mac（macOS 14+），非强制更新，内部更新码 49、构建 456。使用 SHA-256 校验；应用为 ad-hoc 签名、未经 Apple 公证。不含 Windows 构建或第三方中文模组词库。

## v1.1.11 历史更新

[下载 Mac 更新包、对应源码和 SHA-256 校验文件，或查看详细更新介绍](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/tag/v1.1.11)

- 拖入 .mrpack/.zip 整合包文件会直接安装到「版本选择」中当前选中的实例，复用已有 Minecraft 与加载器运行时，不再自动新建独立实例、不再为拖入动作下载游戏运行时；请先选中目标实例。
- 拖入或导入整合包不会覆盖目标实例已有存档；目标实例没有存档时仍会导入整合包自带的世界。
- 整合包补下载与本地哈希校验改为有界并发（4 路），进度单调推进且可取消；大文件改为流式哈希。校验通过的文件仍原样复用，只补缺失/损坏/无法校验的文件；补下载失败不覆盖实例原文件。
- 修复并发安装时进度短暂倒退、Modrinth 清单重复路径重复下载、下载中心显示临时文件名等问题；不是整合包、文件不可读、未选实例、缺少 CurseForge API Key 等失败场景给出可操作提示。
- 合入 v1.1.10 的本地账户头像、Touch ID 解锁、整合包筛选、下载加载动画、Mac 配置展示与狂飙模式等改动；从 v1.1.8 或更早版本升级会一并获得。

仅发布 Apple Silicon Mac（macOS 14+），非强制更新，内部更新码 48、构建 455。使用 SHA-256 校验；应用为 ad-hoc 签名、未经 Apple 公证。不含 Windows 构建或第三方中文模组词库。

## v1.1.10 历史更新

[下载 Mac 更新包、对应源码和 SHA-256 校验文件，或查看详细更新介绍](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/tag/v1.1.10)

- 「设置 → BCL 账户」可更换本地头像或恢复正版 Minecraft 头像，并可选用 Touch ID 代替 BCL 密码解锁；密码仍可备用。
- Modrinth 和 CurseForge 整合包可按版本和发布类型筛选，下载后自动安装成独立实例，立即显示在版本选择中；校验通过的现有文件直接复用。
- BCL 账户页显示当前 Mac 配置。启动设置的狂飙模式与 Ultra 互斥，可能增加耗电和发热，不保证提高帧率。
- 合入此前本地版本的无密码账户启动首屏和更新原位替换修复；完整更新介绍随包提供。

仅发布 Apple Silicon Mac（macOS 14+），非强制更新，内部更新码 47、构建 454。使用 SHA-256 校验；应用为 ad-hoc 签名、未经 Apple 公证。不含 Windows 构建或第三方中文模组词库。

## v1.1.8 历史更新

[下载 Mac 更新包、对应源码和 SHA-256 校验文件，或查看详细更新介绍](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/tag/v1.1.8)

- 默认配置储存位置不变。「设置 → 其他 → 启动器」可改为启动器旁边或自选文件夹；切换先备份目标旧配置，重启后保留选择。
- 不同 BCL 副本可用不同配置目录；登录令牌、API Key、存档和素材不随普通配置迁移。
- 修复 Java 自动选择在后台扫描或重启后被固定路径覆盖的问题。
- 新增实验性 Pure Metal 原生渲染接入，仅支持 Minecraft 26.3 与兼容 Fabric/ARM64 Java；在启用前请查看模组冲突说明，不保证提高帧率。

仅发布 Apple Silicon Mac（macOS 14+），非强制更新，内部更新码 45、构建 451。仍使用 SHA-256 校验，应用为 ad-hoc 签名、未经 Apple 公证；不含 Windows 构建或第三方中文模组词库。

## v1.1.7 历史更新

[下载 Mac 补丁、真实启动器源码和 SHA-256 校验文件，或查看详细更新介绍](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/tag/v1.1.7)

- 针对 BCL Pro 启动即退出，取消窗口内容挂接后的重复强制调整尺寸和居中，减少授权状态载入时的原生布局反馈。
- 标题栏、透明背景、系统按钮和窗口外观只在实际变化时更新；浅色、深色及跟随系统保留。
- 保留本地账户、登录配置、Pro 激活、主题及实例数据，不需要为本补丁重新激活。
- 新增普通版 / Pro、有密码 / 无密码四类隔离冷启动回归测试，覆盖更新介绍、外观切换及窗口尺寸稳定性。本机已成功打开已有激活的 BCL Pro。
- 详细说明同时写入应用资源和更新清单，自动更新或手动安装后可在启动器内查看，继续遵循个性化中的更新介绍开关。
- 修正第三方中文模组名词库被旧脚本误带入发行包的问题。v1.1.7 安装包和源码包排除该文件，但不删除本地开发副本；内置中文别名覆盖可能减少，平台搜索与下载保留。

本次仅发布 Apple Silicon macOS 补丁，最低 macOS 14，原生液态玻璃需 macOS 26 或更新系统。非强制更新，内部更新码 44，构建 446，使用 SHA-256 校验；ad-hoc 签名，未经过 Apple 公证。不包含 Windows 构建。本地 BCL 账户和 Pro 激活不代替游戏的 Java 版所有权验证。

Release 的 `BCL-macOS-v1.1.7-source.zip` 为真实启动器源码。原始闪退未在隔离环境稳定复现，不承诺覆盖全部系统状态；可选最小化探针不计入四类启动测试。

## v1.1.6 历史更新

[下载 Mac 构建、真实启动器源码和 SHA-256 校验文件，或查看详细更新介绍](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/tag/v1.1.6)

- 新增本地 BCL 账户、可选密码和浏览器验证的 Minecraft Java 身份绑定。用户名取 Java 玩家名，绑定按 UUID 核对；资料不跨设备同步。
- 新注册只选男或女；没有保存过设置时默认使用枫晴蓝或樱糖粉，已有主题保留。
- BCL Pro 改为作者手动发放密钥、本机离线激活。入口在「设置 → 启动」，赞助按钮打开[作者爱发电主页](https://ifdian.net/a/baifeng233)，不查订单、不要求爱发电授权，也不自动发货。
- **功能范围调整：Ultra 与实验室改为 Pro 功能。** 普通版保留 Air、Pro、Max。激活重启后默认显示 BCL Pro 并隐藏赞助卡片；游戏所有权验证不变。
- 详细介绍随应用打包，升级或手动安装后均可显示，支持滚动并继续遵循更新介绍开关；帮助手册同步更新。
- 共用激活密钥不能防止分享或客户端被修改，不提供云端会员同步、远程撤销或绝对防伪。

本次仅更新 Apple Silicon Mac，最低 macOS 14；原生液态玻璃需 macOS 26 或更新系统。非强制更新，内部更新码 43，构建 444，仍采用 SHA-256 校验；ad-hoc 签名，未经过 Apple 公证。不包含 Windows 构建或第三方中文模组词库。更新不会主动删除既有实例或账户。

Release 的 `BCL-macOS-v1.1.6-source.zip` 才是真实启动器源码，GitHub 自动生成的 Source code 只包含此更新清单仓库。先验签并核对发布包，再推送 `latest.json`。

## v1.1.5 历史更新

[下载 Mac 构建、源码和 SHA-256 校验文件，或查看完整更新介绍](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/tag/v1.1.5)

- 修复 `⌘3` 不响应，数字快捷键按顶部栏顺序排列，自定义键位会检查冲突。
- 新增正版皮肤与披风管理和 Air、Pro、Max、Ultra 启动档位；风扇仍由 macOS 管理。
- 同步系统液态玻璃浓度，调整星光白与深空黑，修复版本及已绑定目录删除。
- 移除房间联机，保留服务器列表、直连和快捷游戏。本版不附第三方中文模组词库，内置中文别名覆盖会减少。

本次仅更新 Apple Silicon Mac，支持 macOS 14 或更高版本，原生液态玻璃需要 macOS 26 或更高版本。应用为 ad-hoc 签名，未经过 Apple 公证；更新非强制，内部更新码 42，构建号 443。启动游戏仍须联网验证 Minecraft Java 版所有权。

仓库已更名为 `Bug-Craft-Launcher-Updates`，历史版本、Issues 和下载资产均保留。更新清单暂时保留历史下载路径，供旧版启动器的下载代理识别；GitHub 会将其重定向到新仓库。请勿重新创建同名的旧仓库，以免破坏重定向。

## v1.1.4 历史更新

[下载 v1.1.4 Mac 构建与源码](https://github.com/baifeng233minecraft/Bug-Craft-Launcher-Updates/releases/tag/v1.1.4)

- 修复浅色模式原生液态玻璃显示，切换深浅外观时即时同步。
- 修复启用玻璃后顶部菜单栏主题色被冲淡的问题。
- 取消原生玻璃卡片的多余外层裁剪，保留系统绘制的边缘折射、光照和阴影。
- 删除登录区长说明文字，正版所有权验证保持生效。
- 移除 Modrinth 启动器实例自动识别、实例列表专用入口，以及后台自动扫描；Modrinth 资源搜索下载与整合包导入保留。
- 移除其他启动器正版账号检测/导入按钮及后台读取代码，正版账号改为通过 BCL 自身的微软浏览器登录。不会删除其他启动器的数据或已保存在 BCL 中的账号。
- Microsoft 登录使用 BCL 自有 AppID 与浏览器 OAuth + PKCE；明确区分应用未获批准和账户/IP 错误。
- 游戏启动和联机房间须通过官方 Java 版所有权与档案验证，离线与第三方身份不能绕过验证；已保存账号也遵守相同要求。

**重要限制：** BCL 的 Minecraft Services AppID 接入申请已于 2026-11-01 提交，目前尚无获批确认，首次正版登录可能返回 `HTTP 403: Invalid app registration`。所有游戏启动均须先联网验证 Java 版所有权；登录或验证失败时无法启动游戏，请了解此限制后更新。本版按维护者要求发布为正式版并推送非强制更新。Windows 版暂停开发，本次不含 Windows 文件。

适用于 Apple Silicon、macOS 14 或更高版本；原生 Liquid Glass 需要 macOS 26 或更高版本。本构建为 ad-hoc 签名，未通过 Apple 公证。发布页附有 SHA-256 校验文件；真正的启动器源码是单独附带的 `BCL-macOS-v1.1.4-source.zip`，不是 GitHub 自动生成的更新仓库源码包。正式版内部更新码为 41，构建号为 442。先前 rc.1 仍为撤回草稿，rc.2 保留为历史预览版。

## v1.1.3 更新介绍

这一版集中改进下载体验、Mod 版本管理、网络测评和界面细节。

### 下载与加载动画

- 下载资源列表不再显示单独的“查看详情”按钮。
- 点击资源卡片任意位置即可直接进入详情页面。
- 下载页面加载时显示真实进度条。
- 加载动画改为猫咪固定在中间，外圈流动线条围绕猫咪旋转。

### Mod 管理

- Mod 管理列表新增“一键切换”。
- 启动器会查找适配当前 Minecraft 版本和加载器的最新模组版本。
- 切换时保持原有启用或停用状态，并自动安装必需前置模组。
- 详情页选择其他版本后立即开始切换，不再需要第二次点击安装。

### 网络测评

- 百宝箱新增完整的网络测评卡片。
- 可检测 Minecraft、Modrinth 和 GitHub 更新服务延迟。
- 下载少量临时数据测量速度，并显示综合评价、平均延迟和 Mbps。
- 测速数据不会保存到本机。

### 界面修复

- 下载资源、原版游戏和 Mod 管理列表统一为更圆润的连续圆角。
- 点击区域、边框和阴影同步适配圆角。
- 修复启动器自定义最小化按钮。
- 改进 macOS 液态玻璃界面，并保留当前主题配色。

### 版本与校验

- 应用版本为 `v1.1.3`，内部更新码为 `38`。
- 更新包继续只使用 SHA-256 校验。
- Apple Silicon 安装包 SHA-256：`6d009a371ee298ecc1fb3b0e83d2b4cf2336396011f70befcfa77e19efd9ddd0`
- 源码包 SHA-256：`42b716cd2bdab1f660e8080e909f49cc2d46b4706fcce0bcb09af18b713722a7`

当前安装包适用于 Apple Silicon 与 macOS 14 或更高版本。
