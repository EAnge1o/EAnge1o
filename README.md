### E'Angelo

**I build local-first tools that make AI agents controllable, testable, and traceable.**

让 agent 可控、可测、可追溯。

`Fortune favors the shipped.`

[blog](https://eange1o.github.io) · [tape](https://github.com/EAnge1o/tape) · [lore](https://github.com/EAnge1o/lore) · [codex-bridge](https://github.com/EAnge1o/codex-bridge)

---

### ⏺ Now shipping — the agent tooling suite

Five tools, one idea: an agent run should be something you can **record, search, blame, remember, and operate** — locally, in files you own.

| | What it does | |
| --- | --- | --- |
| **[tape](https://github.com/EAnge1o/tape)** | Flight recorder for agent runs: LLM + MCP + HTTP on one timeline, offline $0 replay, `tape ci` names the exact step that drifted in your PR | Rust · [releases](https://github.com/EAnge1o/tape/releases) |
| **[lore](https://github.com/EAnge1o/lore)** | Search every Claude Code / Codex session locally — `lore search "why did we do this?"`, then `lore resume` back into that session | Rust · [releases](https://github.com/EAnge1o/lore/releases) |
| **[agentblame](https://github.com/EAnge1o/agentblame)** | Line-level provenance for agent-authored code, stored in git notes | Rust |
| **[engram](https://github.com/EAnge1o/engram)** | Local-first long-term memory layer for AI agents — single binary, CLI + MCP server | Rust |
| **[codex-bridge](https://github.com/EAnge1o/codex-bridge)** | **Any agent can operate Codex.** Live review, mid-turn steering, approvals, audit logs — an operator in the loop, not blind automation | Python · stdlib only |

The tape suite started as three single-layer recorders — [tapedeck](https://github.com/EAnge1o/tapedeck) (LLM, PyPI), [mcptape](https://github.com/EAnge1o/mcptape) (MCP, PyPI), [mocktape](https://github.com/EAnge1o/mocktape) (HTTP, npm) — now unified in **tape**, which reads all their recordings as-is.

### 🧰 More tools

- **[argus-night](https://github.com/EAnge1o/argus-night)** — coding agent 守夜人：整夜无人值守，配额到点自动续跑，天亮交晨报 · `npx argus-night`
- **[Archy](https://github.com/EAnge1o/Archy)** — architectural sensor for Python codebases; keeps structure honest under AI-assisted development
- **[muse-xkit](https://github.com/EAnge1o/muse-xkit)** — free, login-free X toolkit for AI agents: read, search, track trends. No API key, no cookies, stdlib only
- **[ipscope](https://github.com/EAnge1o/ipscope)** — 干净、无广告、无追踪的 IP 检测与隐私自检
- **[kaggle-lb-watch](https://github.com/EAnge1o/kaggle-lb-watch)** — 每天自动盯 Kaggle 排行榜：名次变化、谁超过你、README 卡片，GitHub Actions 零服务器
- **[star-radar](https://github.com/EAnge1o/star-radar)** — 开源趋势雷达：按真实增速排行，每日快照自动存档

### ⚙️ nimbus — an LLM stack from scratch

Train it here, run it there. 从 autograd 到手写内核，零依赖或纯 std。

- **[nimbus-train](https://github.com/EAnge1o/nimbus-train)** — 纯 NumPy 训练引擎：手写反向传播，LoRA / SFT / DPO，梯度与 torch autograd 对齐到 1e-9；6.4 小时 CPU 训出 TinyStories
- **[nimbus-infer-rs](https://github.com/EAnge1o/nimbus-infer-rs)** — 纯 std Rust 推理引擎：手写 AVX2 / FMA 内核，int4 解码吞吐 +85%
- **[nimbus-infer](https://github.com/EAnge1o/nimbus-infer)** — 纯 NumPy 推理引擎：BPE / KV Cache / int8·int4 量化
- **[nimbus-vm](https://github.com/EAnge1o/nimbus-vm)** · **[nimbus-db](https://github.com/EAnge1o/nimbus-db)** · **[nimbus-kv](https://github.com/EAnge1o/nimbus-kv)** · **[nimbus-git](https://github.com/EAnge1o/nimbus-git)** · **[nimbus-chain](https://github.com/EAnge1o/nimbus-chain)** — 字节码 VM、SQL 引擎、Raft KV、Git 对象模型、零依赖区块链

### 🏆 Competitions

Kaggle Expert 🥈 · 算法竞赛 · 开发者比赛 · Hackathon lover

- **ARC Prize 2026 · ARC-AGI-3** — 🥈 65 / 4,923 队 · 完整参赛笔记
- **ARC Prize 2026 · ARC-AGI-2** — 29.03 分（1,865 / 3,575）· 提交通道机制与踩坑全记录
- **CASMI 2026** — 🥉 493 / 7,275 队
- **[quorix-black-friday-pricing](https://github.com/EAnge1o/quorix-black-friday-pricing)** — 因果弹性估计 → 机制对齐需求模型 → 预算约束多日定价（SHEIN AI 创新挑战赛复盘）
- 华为开发者大赛 — Top 30 · TruLens × 欧莱雅黑客松 — 多 Agent 内容真实性核验

### 🛠 Apps

[ai-study-copilot](https://github.com/EAnge1o/ai-study-copilot)（带引用的 RAG 学习伴侣）· [ai-interview-coach](https://github.com/EAnge1o/ai-interview-coach)（AI 面试陪练）· [careeraid-ai](https://github.com/EAnge1o/careeraid-ai)（大学生职业规划）· [midnight-oracle](https://github.com/EAnge1o/midnight-oracle)（离线塔罗，0 网络请求）

---

🚧 **now** — shipping the agent tooling suite: tape · lore · agentblame · engram · codex-bridge
