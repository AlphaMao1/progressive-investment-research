# Progressive Investment Research

[English](README.md) | **简体中文**

**告别一次性 AI 研报——用结构化档案库（Dossier）持续滚动更新公司与行业研究。**

> **维护说明**：本仓库是早期纯 Skill 版本的轻量研究工作流，目前仅保留低频维护作为纯 Markdown 参考实现。如果你需要把「持续演进的研究观点」与「经营假设建模」打通的完整工作台，建议直接看 **[research-studio](https://github.com/AlphaMao1/research-studio/blob/main/README.zh-CN.md)**（[在线沙箱体验](https://research-studio-856206696998.us-central1.run.app)）。

## 为什么叫「渐进式（Progressive）」

过去用 AI 做投资研究，大多数时候是一次性的：聊完一轮、生成一篇长文，过两周出了新财报或新调研纪要，聊天记录早就断了，一切又得重新喂、重新来。

但真正的基本面研究不是一次性的，而是**动态、滚动更新的**——今天看年报，下周听产业链调研，下个季度回看当初为什么做这个判断。

**Progressive Investment Research** 用一套清晰的工作区目录（`dossier/`），把零散对话变成可以长期累积的活档案：

- **随时快速恢复上下文**——打开 `current-synthesis.md`，一眼看清当前核心观点、已知事实、证据冲突和下一步最该验证什么。
- **留住每一次观点演变的来龙去脉**——每次吸收新财报或纪要时，增量更新对应模块，并在 `update-log.md` 里记录立场为什么变了。
- **盯住未解问题与反证条件**——关键分歧和证伪点单独沉淀在清单里，不会埋在几十页历史对话里被忘掉。

```mermaid
flowchart LR
    IN["新财报 / 调研纪要 / 笔记"] --> ABS["增量吸收与事实核对"]
    ABS --> CM["current-synthesis.md<br/>当前最新判断总览"]
    ABS --> MOD["modules/ &amp; models/<br/>分模块证据与可复算模型"]
    MOD --> REG["important-signals-assumptions.md<br/>核心信号与假设总索引"]
    ABS --> OQ["open-questions.md<br/>待验证问题与反证条件"]
    ABS --> LOG["update-log.md<br/>判断演变日志"]
```

## 快速开始

支持 Claude Code、Codex、Cursor 等任意兼容 `SKILL.md` 的 Agent：

```bash
npx skills add AlphaMao1/progressive-investment-research
```

安装后直接用自然语言启动或接续研究：

```text
初始化一个 dossier 研究 [目标公司/赛道]
把这批新财报和纪要吸收到 Current Model 里
现在这个研究对象有哪些还没解决的核心分歧和反证条件？
```

仓库内附带公开行业样例 [`fixtures/ai-industry-chain-mini/`](./fixtures/ai-industry-chain-mini/) 供直接参考。

---

## For AI Agents & Developers

### 工作区目录结构

```text
dossier/
├── context.md            # 冷启动接续入口与写入确认边界
├── current-synthesis.md  # Current Model（人类第一恢复入口）
├── model-map.md          # 研究范围边界、分析轴与模块地图
├── open-questions.md     # 开放问题、追踪清单与已关闭项
├── update-log.md         # 按时间线记录的判断变更日志
├── modules/              # 证据模块与 P0/P1 核心信号假设索引
└── models/               # 公式、参数、情景与可复算推理
```

### 协议与校验纪律

1. **数字与计算显式落盘**：关键财务与经营数据需标明来源类型（公司披露 / 公开数据 / 估算 / Agent 推断）与核验状态；依赖公式或传导链的推导落在 `models/` 中暴露假设与反证条件。
2. **单一事实源信号索引**：`modules/important-signals-assumptions.md` 仅作为索引层引用源文件的 `row_id` 或稳定小节，不另起第二套口径。
3. **阶段汇报与自动校验**：每轮实质更新输出完整 `Stage Research Report`（含证据边界、推理与改动摘要），并可通过 `scripts/validate_dossier.py` 校验结构完整性。

### 脚手架与校验 CLI

纯 Python 3.10+ 标准库、零第三方依赖、纯文本 Markdown 存储：

```bash
# 初始化空白 dossier 工作区骨架
python scripts/scaffold_dossier.py --target ./my-dossier

# 校验目录结构、索引与内部链接一致性
python scripts/validate_dossier.py ./my-dossier
```

### 常见问题（FAQ）

- **需要付费接口或外部数据库吗？** 不需要，全部以本地 Markdown 文件存储，附带零依赖 Python 辅助脚本。
- **本仓库与 `research-studio` 是什么关系？** 本仓库是早期纯 Markdown Skill 版，专注解决多轮滚动研究的档案管理；后续更完整的行业研究与建模工作台已演进至 **[research-studio](https://github.com/AlphaMao1/research-studio/blob/main/README.zh-CN.md)**。

---

隶属 [investment-ai-lab](https://github.com/AlphaMao1/investment-ai-lab/blob/main/README.zh-CN.md) · 更多项目见 [github.com/AlphaMao1](https://github.com/AlphaMao1) · [MIT License](LICENSE)。
