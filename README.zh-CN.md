# Progressive Investment Research

[English](README.md) | **简体中文**

**将持续性的行业、公司与技术研究维护为可恢复、可审计、可持续迭代的认知模型（Dossier Agent Skill）。**

MIT License · Agent Skill (`SKILL.md`) · Python 校验脚本

## 为什么有用

真实的投资研究不是写完即弃的一次性长文，而是一个持续演化的判断系统：今天吸收一份年报，下周发现产业链调研与原假设冲突，下个月需要回看当初为什么做这个判断。如果研究只散落在聊天记录和零散文档里，跨轮次接续必然丢失上下文与口径。

本 Skill 将研究对象沉淀为一个结构化的轻量 `dossier`，核心产物是人类可直接恢复的 **`Current Model`**——清晰回答：**当前怎么看、知道什么、不知道什么、哪里有冲突、下一步最值得验证什么。**

```mermaid
flowchart LR
    IN["新材料 / 财报 / 调研纪要"] --> ABS["增量吸收与事实核对"]
    ABS --> CM["current-synthesis.md<br/>Current Model（人类恢复入口）"]
    ABS --> MOD["modules/ &amp; models/<br/>证据模块与可复算轻量模型"]
    MOD --> REG["important-signals-assumptions.md<br/>P0/P1 核心信号与假设单一索引"]
    ABS --> OQ["open-questions.md<br/>待验证清单与反证条件"]
    ABS --> LOG["update-log.md<br/>判断演变日志"]
```

## 核心防幻觉与工程边界（Design Guardrails）

1. **数字与计算模型是一等事实源**：关键财务/经营数字禁止只压缩成模糊文字，必须标明来源类型（公司披露 / 公开数据 / 估算 / Agent 推断）与复核状态；依赖公式或传导链的判断独立沉淀在 `models/` 中暴露假设与反证条件。
2. **核心信号与假设单一事实源**：`modules/important-signals-assumptions.md` 仅作为 P0/P1 核心信号索引层，强制引用源文件的 `row_id` 或稳定小节名，严禁创造第二套数字口径。
3. **零黑盒阶段汇报与结构校验**：每轮实质研究更新后输出完整 `Stage Research Report`（无需翻阅零散 Markdown 即可核查推理、证据边界与文件改动），并可通过 `scripts/validate_dossier.py` 做结构完整性检验。

## 核心目录结构

```text
dossier/
├── context.md            # 冷启动接续入口与写入确认边界
├── current-synthesis.md  # Current Model（人类第一入口）
├── model-map.md          # 研究边界、分析轴、模块地图
├── open-questions.md     # 开放问题、追踪清单与已关闭问题
├── update-log.md         # 模型判断变化历史
├── modules/              # 证据模块与 P0/P1 核心信号假设注册表
└── models/               # 公式、参数、情景与可复算推理
```

## 快速开始

### 作为 Agent Skill 安装

通过 `skills.sh` 或任意 `SKILL.md` 宿主安装：

```bash
npx skills add AlphaMao1/progressive-investment-research
```

随后用自然语言即可启动或接续研究：

```text
初始化一个 dossier 研究 [目标公司/赛道]
把这批财报与纪要吸收到 Current Model 里
现在这个研究对象有哪些未解决的核心分歧与反证条件？
```

### 使用内置脚手架与校验工具

```bash
# 初始化空白 dossier 骨架
python scripts/scaffold_dossier.py --target ./my-dossier

# 校验 dossier 结构、索引与链接一致性
python scripts/validate_dossier.py ./my-dossier
```

仓库内附带完整的公开行业样例 [`fixtures/ai-industry-chain-mini/`](./fixtures/ai-industry-chain-mini/) 供参考。

## 对比与常见问题

| 研究方式 | 跨轮次恢复能力 | 核心数字口径 | 结构校验 |
| :--- | :--- | :--- | :--- |
| 一次性 AI 长研报 | 换对话即丢上下文 | 口径易在文本中漂移 | 无 |
| 零散笔记堆砌 | 难以快速看清当前立场 | 冲突数字散落各处 | 纯手工 |
| **Progressive Investment Research** | 人类一眼可恢复的 `Current Model` + `update-log.md` | `row_id` 单一信号索引 + `models/` | `scripts/validate_dossier.py` 自动校验 |

### 常见问题（FAQ）

- **适合哪些投研场景？** 适合需要跨周、跨季度持续吸收财报、纪要与产业链变化的一/二级公司和赛道研究。
- **是否依赖付费接口或数据库？** 不依赖，全部以纯文本 Markdown 落盘，自带零依赖 Python 脚手架与校验脚本。
- **兼容哪些 Agent 宿主？** 支持 Claude Code、OpenAI Codex、Antigravity、Cursor 等所有 `SKILL.md` 宿主。

---

隶属 [investment-ai-lab](https://github.com/AlphaMao1/investment-ai-lab/blob/main/README.zh-CN.md) · 更多项目见 [github.com/AlphaMao1](https://github.com/AlphaMao1) · [MIT License](LICENSE)。
