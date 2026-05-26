# Computer Use Agent & Vibe Coding UX 现状调研 (2025–2026)

> 面向"监督型外设"设计的前置研究。所有数字截至 2026-05-26。

---

## 1. 主流 Computer Use Agent 的当前状态

| 产品 | 状态 (2026 Q2) | 调用模式 | 中断/确认设计 |
|---|---|---|---|
| **Claude Computer Use** (Anthropic) | API beta，生产可用。Sonnet 4.6 在 OSWorld 跑到 72.5%（2024 年还<15%） | 通过 Agent SDK 远程驱动浏览器/终端，按 token 计费；computer use beta 每次调用多 ~466-499 tokens，每张截图按视觉 token 计 [来源](https://platform.claude.com/docs/en/about-claude/pricing) | 没有内建"打断"，靠开发者实现 tool allowlist + 审计日志；官方明确警告"runaway loop 一晚上可烧掉几百美元 API 费" |
| **Claude in Chrome** | 2026 已正式 beta，对所有付费用户开放。默认 Sonnet 4.6，支持多 Tab 协作 [来源](https://support.claude.com/en/articles/12306336-claude-in-chrome-release-notes) | 浏览器侧 Tab 组接管 | 站点级敏感操作（Slack/Gmail/GitHub）走预设白名单 |
| **ChatGPT Agent** (前身 Operator，已合并) | 正式发布。Plus($20) 给 40 个 agent task/月；Pro($200) 给 400 个 | 单一 agent 模型统一了 Operator 浏览 + Deep Research + 工具调用 [来源](https://openai.com/index/introducing-chatgpt-agent/) | **行业最完善**：消费类动作（购买、发邮件、登录）显式 pause-and-confirm；社区反馈 "Operator constantly asking for permission" 是常见痛点 |
| **Google Project Mariner / Gemini** | **Mariner 已于 2026-05-04 关停**，技术合并入 Gemini Agent + Google Search AI Mode [来源](https://www.androidheadlines.com/2026/05/google-shuts-down-project-mariner-ai-agent.html) | Chrome 原生集成 | 文档未公开标准化的 confirmation gate |
| **Claude Code** (终端) | 自治型 agent，**少监督**，按 outcome review；ESC 中断仍是无确认设计 | CLI + hooks 钩入生命周期，PreToolUse / PermissionRequest 可触发桌面通知 [来源](https://code.claude.com/docs/en/hooks-guide) | 用户自定义，社区 Notifier 类工具流行 |

**典型任务时长**：ChatGPT Agent 任务从几十秒到 10–30 分钟；Claude Code 自治会话可跑数小时。

---

## 2. Vibe Coding 工具的人机分工

**两种范式分化非常清楚**：

- **Supervised**（Cursor / Windsurf / Cline）：每步要批准。Cline 默认每个文件写入、终端命令、浏览器动作都问一次；用户必须开 *Auto-Approve* 白名单才能减少打扰。
- **Autonomous**（Claude Code / Aider / Devin）：跑完再 review，outcome-based。代价是**误按 ESC 即整段工作蒸发**。

**会话长度与节奏数据**：
- 一次 vibe coding 会话**平均 2.3 小时**才切任务，进入 flow 概率 +40% [来源](https://worldmetrics.org/vibe-coding-statistics/)
- **63% 开发者承认"调试 AI 生成代码比自己写还久"**——所以等待中最焦虑的是"它是不是在跑歪路"
- 多 agent 并行场景下，**8 小时工作日里 4 次 context switch 就吞掉 1–1.5 小时**

**等待时用户最想看什么**：
1. **下一步意图**（"正要 rm -rf node_modules"）—— 风险预警 > 进度百分比
2. **当前 token 烧速 + 累计成本**—— Anthropic 自己强调单次失控可上百刀
3. **任务是否被 block / 等待 input**

---

## 3. 代理任务的进度可视化

| 产品 | 关键 UI 元素 |
|---|---|
| **ChatGPT Agent** | 内嵌虚拟浏览器实况 + 显式 pause card + takeover 按钮 |
| **Devin** | "Progress" 标签 + Planner 树。2026 改版后**对同一文件的连续编辑合并成一个 diff entry** |
| **Manus** | 浏览过程中持续截屏，用视觉模型自我校验动作 |
| **v0 / Lovable / Bolt** | 三家都做 **streaming live preview**：左侧聊天、右侧 iframe 实时刷新组件 |

**共性提炼**：任务面板都至少有四块——**计划树、当前动作、产物预览、确认 CTA**。其中 confirm CTA 是唯一会"主动找用户"的元素。

---

## 4. 语音 + 物理键确认范式

**Push-to-Talk 物理键**：Rabbit R1 把 PTT 按钮当作核心交互——评测一致认为**物理键本身是好设计**，但语音识别误判导致体验崩塌。Humane AI Pin 用投影+触控替代物理键，体验更差且 $700 不划算。

**Wake-word 可靠性**：未训练的 "Hey Siri" 在多人家庭误触发率显著；语音训练后单用户家庭 false-positive 下降 38%，但**多人家庭只下降 12%**。对于"confirm 这种破坏性动作"，纯 wake-word 不安全——**业界共识是 PTT > wake-word**。

**蓝牙耳机延迟**：标准蓝牙 150–300ms，aptX LL 降到 ~40ms，2.4GHz 专用无线低于 20ms。对"yes/no"级确认，150ms 可接受；对自然对话指令需要 aptX LL 或 2.4GHz 私链。

---

## 5. 关键设计问题

**① 持续看 vs 偶尔瞥？** —— **偶尔瞥**。vibe coding 单次会话 2.3h 但用户进入 flow，用户不需要全程紧盯。结论：**e-ink 主屏 + 关键事件亮屏唤醒 / LED 边缘灯** 比常亮 LCD 更合理。

**② 一天多少个关键确认？** —— 健康节奏≈**一天 5–15 次硬中断**。结论：通知必须可静默/可批量，否则用户会像对待 Cline 一样直接 auto-approve all——**安全性归零**。

**③ 多 agent 并行能 cope 几个？** —— 业界公开案例显示 2–4 个并行是甜区。结论：**主屏分屏≤3 路（卡片堆叠），其余进队列**；语音播报必须明确说"3 号 agent 需要确认"。

---

## 这种硬件最该解决的 3 个核心 UX 问题

1. **"它现在在干嘛 + 是不是要烧钱跑歪"的环境感知层** —— 用户在 flow 中不会切屏。硬件需要做的是**外周视觉 / 振动 / 极简一行字**告知 agent 当下意图，让用户**不打断 flow** 也能感知风险。

2. **"是/否"级别的可信确认通道，且不能被环境噪声触发** —— **物理 PTT 键 + 短语音 + 可视确认（屏幕显示 agent 完整意图，按键确认）** 是最优解。蓝牙链路应优先 aptX LL 或专用 2.4GHz 以保证 <50ms。

3. **多 agent 并行下的注意力调度器** —— 硬件应承担**仲裁**角色：哪个 agent 阻塞最久、哪个动作风险最高、哪个产物需要 review，由设备排序并**串行推送**给用户，避免同时弹三个 confirm 让用户瞎按。
