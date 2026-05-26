# Pulse / AC-1

> A display built for watching agents, not driving them.

一个针对 Computer Use Agent 与 Vibe Coding 时代的桌面硬件设计蓝图——
当人和计算机的交互重心从"按键打字"迁移到"语音说意图 + 关键节点 yes/no"，
我们需要的不是更好的键盘鼠标，而是一台**只为监督 Agent 而生**的极简屏。

## 文件结构

- **[index.html](index.html)** — 完整设计蓝图（单页 HTML，含三档 SKU、BOM 表、设备示意图、路线图）
- **research/**
  - [01-market-lessons.md](research/01-market-lessons.md) — 8 款 Agent 硬件市场复盘 (Humane / Rabbit / Friend / Limitless / Plaud / Daylight / reMarkable / Meta Ray-Ban)
  - [02-bom-cost.md](research/02-bom-cost.md) — 显示屏 / SoC / 麦克风 / 外壳的 100K 量级 BOM 调研
  - [03-cua-ux.md](research/03-cua-ux.md) — Claude Computer Use / ChatGPT Agent / Vibe Coding 的 UX 现状

## 三档 SKU

| SKU | 形态 | BOM | 零售 | 用途 |
|-----|------|-----|------|------|
| **Pulse Dev Kit** | 现成模块拼合 / 7″ LCD | $142 | $399 | 开发者早鸟 / Kickstarter 验证 |
| **Pulse Desk** | 8″ Kaleido 3 彩色 e-ink | $186 | $799 | 量产主力 / 桌面常驻 |
| **Pulse Studio** | 13″ OLED + CNC 铝 | $382 | $1299 | 高端 Power User |

软件订阅：Pulse Cloud $15/月 · Pulse Pro $39/月。

## 核心交互

只有三个动作：
1. **瞥屏 (Glance)** — e-ink 主屏常驻显示 agent 卡片，不打扰 flow
2. **按键 (Press)** — 物理 YES / NO 大键确认 agent 意图
3. **说话 (Speak)** — 按住 YES 键 PTT 给 agent 发指令

## Phase 0 落地

不需要先开模具——4 周内用 iPad + Mac mini + 蓝牙耳机搭出"伪 Pulse"，
跑通 Pulse Bridge 后端 (Claude Code hooks + Claude API SSE + ChatGPT Agent webhook 统一事件流)，
自己每天用一周，再决定是否做硬件。详见 [index.html#roadmap](index.html#roadmap)。

## 状态

This is a brainstorm document, not a product announcement.
2026-05-26 · 设计蓝图 v0.1

## License

MIT
