# 传送门 (MFiles) 软件源

托管 **传送门 (MFiles)** 正式版，并精选收录部分 iOS 侧载软件源（兼容 **SideStore**、**AltStore** 及其他支持同类 JSON 格式的工具，如 **BariStore**；部分应用亦支持通过 **TrollStore** 直接安装）。

除固定提供的「传送门」正式版源外，本仓库会不定期新增、调整或移除其他第三方软件源，**最新可用列表、说明及一键订阅入口请始终以主页为准**。

> **访问主页：** [https://softmgr.github.io/Sideload/](https://softmgr.github.io/Sideload/)

## 主页功能

- **一键订阅**：直接拉起 SideStore / AltStore 添加软件源
- **一键复制**：快速复制源 JSON 地址，方便粘贴到其他兼容客户端
- **TrollStore 直装**：支持的应用卡片提供直链安装按钮（需在 TrollStore 中开启 `URL Scheme Enabled`）

## 软件源介绍

本仓库主要包含两类内容：

1. **自研应用源**：传送门 (MFiles) 正式版，固定在本仓库维护与分发。
2. **第三方镜像与精简源**：同步自上游开源/官方项目的镜像源，以及面向免费开发者账号优化的精简版源（例如移除小组件等非核心扩展以节省 App ID 额度）。

### 当前收录概览

以下列表仅供参考，第三方收录项可能随上游更新情况增删或调整，请以[源主页](https://softmgr.github.io/Sideload/)实时展示为准：

| 软件源 | 说明 | 订阅地址 / 上游 |
| :--- | :--- | :--- |
| **传送门 (MFiles) 正式版** | 传送门 (MFiles) 正式发布版 | `https://softmgr.github.io/Sideload/source-public.json` · [发布页](https://github.com/softmgr/MFiles-Public/releases) |
| **LiveContainer+SideStore 官方版（精简版）** | 同步自官方 nightly（已移除小组件扩展；与 LinkPass888 分支及 Ultimate 主题版共享 Bundle ID，三选一添加） | `https://softmgr.github.io/Sideload/source-lc-official-lite.json` · [上游仓库](https://github.com/LiveContainer/LiveContainer) |
| **zContainer（第三方镜像源）** | 同步自 [getzeus.app](https://getzeus.app/cn/app/zeus/app.reiko.zcontainer/)（Zeus Team，基于 LiveContainer / AGPL） | `https://softmgr.github.io/Sideload/source-zcontainer.json` · [上游仓库](https://github.com/getzeusapp/LiveContainer) |
| **LiveContainer+SideStore（精简版）** | 含 LinkPass888 分支与 zContainer（已移除小组件扩展，源内两款可共存；与官方版及 Ultimate 精简源三选一添加） | `https://softmgr.github.io/Sideload/source-lc-sidestore-lite.json` · [上游仓库](https://github.com/LinkPass888/LiveContainer) |
| **LiveContainer Ultimate（精简版）** | 含 123huaiyy 主题版与 zContainer（已移除小组件扩展，源内两款可共存；与官方版及 LinkPass888 版精简源三选一添加） | `https://softmgr.github.io/Sideload/source-lc-ultimate-lite.json` · [上游仓库](https://github.com/123huaiyy/LiveContainer-Ultimate) |

## 使用方法

1. **推荐（主页一键添加）**：使用手机浏览器打开 [https://softmgr.github.io/Sideload/](https://softmgr.github.io/Sideload/)，点击对应源卡片下的 **添加到 SideStore** 或 **添加到 AltStore**。
2. **手动添加**：点击源地址右侧的 **复制** 按钮，在 SideStore、AltStore、BariStore 或其他兼容客户端的 **Sources** 中粘贴添加。
3. **TrollStore 直装（仅限支持的应用）**：先在 TrollStore 设置中开启 `URL Scheme Enabled`，再回到主页点击对应卡片的 **安装到 TrollStore** 按钮拉起安装。

## 注意事项

- **免费账号 App ID 限制**：使用免费 Apple ID 侧载通常存在 7 天有效期与每周期 10 个 App ID 的限制。精简源移除了小组件扩展（`LiveWidgetExtension.appex`），以减少名额占用；若此前已安装完整版，旧扩展对应的 App ID 一般需等待到期后自动释放。
- **同 Bundle ID 应用互斥**：不同分支或改版应用若共享相同的 `Bundle Identifier`，iOS 通常只允许保留一个（安装另一个时会覆盖前者），此类源请按主页提示择一添加。
- **更新检测说明**：AltStore / SideStore 通常仅在源内版本号高于设备已装版本时显示更新按钮；若版本号相同、仅重新打包，一般需使用客户端的本地导入覆盖功能（或使用支持重新安装的客户端，如 BariStore）。
- **隐私与来源说明**：本仓库不包含任何个人 Apple ID 或签名证书；第三方 IPA 均来自对应上游项目，仅做源索引、镜像同步或常规扩展精简。

## 仓库结构

- `index.html`：软件源导航与一键订阅主页
- `source-*.json`：各软件源配置文件
- `icons/`：软件源及应用图标资源
- **Releases**：托管各软件源对应的 `.ipa` 安装包附件

## 相关链接

- 源主页：[https://softmgr.github.io/Sideload/](https://softmgr.github.io/Sideload/)
- 传送门发布页：[https://github.com/softmgr/MFiles-Public/releases](https://github.com/softmgr/MFiles-Public/releases)

## 版权与声明

© 2027 [softmgr](https://github.com/softmgr). 保留所有权利。第三方软件归各自原作者所有。
