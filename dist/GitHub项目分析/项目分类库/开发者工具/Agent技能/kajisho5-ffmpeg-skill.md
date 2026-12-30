# kajisho5/ffmpeg-skill

> 给 coding agent 的本地视频编辑器：42 个 FFmpeg 工具 + MCP 服务器，不上云、不要 API key

> 档案建立：2026-11-23 · 首次上榜当日排名 周榜 W#13

## 基本信息

- **仓库链接**：https://github.com/kajisho5/ffmpeg-skill
- **主语言**：Python
- **Star**：总计 12,667 | 本周新增 +3,016
- **Fork**：865
- **首次上榜**：2026-11-23（周榜 W#13）
- **最近上榜**：2026-11-30
- **累计上榜**：2 次
- **创建时间**：2026-09-03
- **主页**：https://www.npmjs.com/package/ffmpeg-skill
- **许可证**：MIT
- **官方描述**：Local video editor for coding agents: 42 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.

## 知识归类

**B-开发者工具 › Agent技能 › 音视频编辑**（子标签：MCP 服务器 / FFmpeg / 本地离线处理）

## 详细介绍

仓库的定位是"给你的 coding agent 配一个视频编辑器"。它提供 42 个基于 FFmpeg 的工具，每个工具带有机器可读的约定（machine-readable contract）并由该约定派生校验，另附一个 MCP 服务器，可直接用于 Claude Code、Cursor、Codex 或任何 MCP 客户端。能力覆盖剪切、字幕、画面重构图、响度归一化以及面向各平台的一键导出。

README 强调三点：全程使用本地 FFmpeg，不上云；不需要任何 API key；只依赖 Python 标准库。它的一句说明是 agent"剪辑你的素材，然后检查自己的输出"（edits your footage with local FFmpeg, then checks its own output）。安装方式是 `npx ffmpeg-skill`；项目 README 的徽章显示持续集成中测试了 FFmpeg 6.1、7.1、8、9 四个版本。topics 中还包含 whisper、subtitles、transcoding、gemini-cli-extension 等，说明语音转写与转码也在能力范围内。

2026-11-23 首次进入分类库，当周以 +3,748 位列 Trending 周榜第 13 位。

## 适用领域

- 需要批量、自动化处理视频的开发者
- 用 coding agent 完成 内容剪辑的工作流
- 本地或离线场景下的音视频处理（字幕、响度、转码、平台导出）

## 背景调研

- 仓库创建于 2026-09-03，至 2026-11-23 仍有持续推送；以 npm 包形式分发，另有项目网站（提供日文版页面）。
- 联网调研（2026-11-23）：除 GitHub 仓库本身外，仅见 MCP 目录站、技能安装指南站与 Trending 统计站的收录转引，暂无更多关于作者团队、融资或社区规模的可核实背景资料。

## 历史上榜记录

| 日期 | 当日排名 | Star 总计 | 今日新增 |
|------|---------|----------|---------|
| 2026-11-23 | W#13 | 9,730 | +3,748 |
| 2026-11-30 | W#15 | 12,667 | +3,016 |
