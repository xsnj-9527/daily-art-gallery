<p align="center">
  <img src="./assets/logo.svg" width="96" height="96" alt="Daily Gallery Logo" />
</p>

<h1 align="center">Daily Gallery</h1>

<p align="center">每天轮换一幅博物馆公有领域名画，同时适配 <strong>DeepSeek Harness（DSH）</strong> 与 <strong>Antigravity</strong> 的暗调暖炭黑主题、实时透明度壁纸与画廊面板。</p>

<p align="center">
  <a href="./README.en.md">English</a> · <a href="./antigravity/README.md">Antigravity 版文档</a> · <a href="./assets/catalog.json">30 幅馆藏清单</a>
</p>

## Overview（概览）

内置 **30 幅** 来自 Wikimedia Commons（Public Domain）与 Cleveland Museum of Art（CC0）的横幅名画，一个月不重样，配套逐幅微调并经 WCAG AA 校验的低饱和暗调配色。

| 版本 | 路径 | 特性 |
|---|---|---|
| **DeepSeek Harness（DSH）** | 仓库根目录 | `webserver/index-inject` 启动第 0 帧即显壁纸（零闪屏）、`state.json` 单一真相源（避免宿主异步恢复主题竞态）、首页渐隐 / 对话底图 / 完整画作三模式预览、实时 **Chat Opacity** 滑块、中英双语自适应（`ctx.locale`）、午夜自动轮换与 `daily_gallery` Agent 工具；零构建、零运行时依赖。 |
| **Antigravity** | [`./antigravity/`](./antigravity/) | 动态主题槽位（`themes/daily-gallery.json`）+ 左侧栏 MCP App 画廊，支持 **Home Fade / Full Painting** 预览、**Chat Opacity** 实时滑块持久化，以及 Windows 每日零 Token 计划任务脚本 `rotate.ps1`。 |

> Git 会自动对两套目录中的相同画作文件去重，因此完整克隆的传输体积仅约 **22 MB**。

## Compatibility（兼容性）

- **DSH**：Web 与 Desktop 通用（实测：DSH CLI `0.1.1-rc.2`、DSH Desktop `0.3.0-rc.4`；`dsh.engines.dsh: ">=0.1.1-rc.1"`），Node.js `>= 20`。
- **Antigravity**：支持插件主题与 MCP App 的桌面端；定时轮换脚本 `rotate.ps1` 适用于 Windows PowerShell `5.1` / `7+`。

## Install / Uninstall（安装与卸载）

### DeepSeek Harness（DSH）

```sh
# 方式 1：直接从 GitHub 安装（推荐）
dsh plugin --profile desktop add github:xsnj-9527/daily-art-gallery

# 方式 2：克隆后本地安装
git clone https://github.com/xsnj-9527/daily-art-gallery.git
dsh plugin --profile desktop add ./daily-art-gallery

# Web profile
dsh plugin --profile web add github:xsnj-9527/daily-art-gallery

# 卸载
dsh plugin --profile desktop remove dsh-daily-art-gallery
```

安装后刷新页面或重启 DSH Desktop 即可生效（若曾安装旧版混装包 `daily-art-gallery`，请先卸载旧包）。`npm pack` 发布包通过 `files` 白名单排除 `antigravity/`，保持纯净。

### Antigravity

克隆本仓库后，将 [`./antigravity/`](./antigravity/) 完整拷贝至 `~/.gemini/config/plugins/daily-art-gallery`，在 **Settings → Appearance → Preset** 中选择 **Daily Gallery** 点击 Apply 即可。可选 Windows 每日轮换任务注册与详细说明见 [antigravity/README.md](./antigravity/README.md)。

## Quick start（快速开始）

- **DSH**：点击左侧栏 **每日画廊 / Daily Gallery**，可切换三种预览模式、拖动 **对话壁纸不透明度**（`0%` 自动停止加载对话底图）、按流派筛选或使用 `← / →` 浏览；也可直接对助手说「查看今天的名画」「切换到下一幅」「把对话壁纸不透明度调到 30%」。
- **Antigravity**：点击左侧栏 **Daily Gallery** 打开画廊面板切换作品或调节 `Chat Opacity`；也可通过 `scripts/rotate.ps1 -Next` / `-Prev` / `-Reset` 控制。

## Configuration（配置）

- **DSH** 无需修改 `cordis.patch.yml`，运行态偏好保存在 `$DSH_HOME/dsh-daily-art-gallery/state.json`：

| 字段 | 默认值 | 说明 |
|---|---|---|
| `offset` | `0` | 手动偏移量（`0` = 按日期自动轮换，以 `2026-12-20` 为 #01《星月夜》） |
| `chatOpacity` | `0.4` | 对话区壁纸不透明度（`0` 到 `1`，`0` 关闭对话壁纸） |
| `themeEnabled` | `true` | 是否启用 Daily Gallery 暗调主题与壁纸 |

- **Antigravity** 运行态保存在 `~/.gemini/config/plugins/daily-art-gallery/assets/state.json`，详见 [antigravity/README.md](./antigravity/README.md)。

## Permissions & data（权限与数据）

- **完全离线**：30 幅名画、缩略图与 WCAG AA 配色全部内置于 `assets/`，运行时零外网请求。
- **DSH 本地安全边界**：路由前缀 `/plugins/dsh-daily-art-gallery` 仅允许 loopback `Host`，拒绝 `sec-fetch-site: cross-site` 与非 loopback `Origin`，POST 强制 `Content-Type: application/json`，图片 slug 严格正则校验防止路径穿越。
- **工具权限**：`daily_gallery` 工具仅读写插件自身的 `state.json` 并广播 UI 状态，不接触用户工作区文件。

## Troubleshooting（常见问题）

- **DSH 重启后未见画廊主题**：确认画廊面板中主题未处于“暂停”态，并确认未同时启用旧版 `daily-art-gallery`。
- **DSH 对话区无壁纸**：确认 **对话壁纸不透明度** 大于 `0%`；若未来 DSH 变更 `data-phase="hero" / "active" / "settling"` 或 `[data-composer-seat]` 选择器，需同步更新 `lib/gallery.js` 与 `client/client.js`。
- **检查 DSH 层是否生效**：运行 `dsh --profile <name> --dump-config` 确认存在 `# == dsh-daily-art-gallery`。

## Development（开发与测试）

```sh
# DSH 版（零构建步骤）
npm run check
npm test

# Antigravity 版（MCP App 构建）
cd antigravity && npm install && npm run build
```

## License & security（许可与安全）

- **代码许可**：MIT License，见 [LICENSE](./LICENSE)（`antigravity/` 同样为 MIT）。
- **画作归属**：30 幅艺术作品均为 Wikimedia Commons Public Domain 扫描或 Cleveland Museum of Art Open Access（CC0），逐幅名称、作者、馆藏与授权见 [assets/catalog.json](./assets/catalog.json)。
- **安全与隐私**：无密钥、无遥测、无外部网络调用；问题反馈请提交至 [GitHub Issues](https://github.com/xsnj-9527/daily-art-gallery/issues)。
