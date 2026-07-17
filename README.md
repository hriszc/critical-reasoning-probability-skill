# Critical Reasoning with Calibrated Probabilities

[简体中文](#简体中文) | [English](#english)

---

## 简体中文

一个面向 AI Agent 的批判性推理 Skill：审查前提、校准概率、寻找反证，并把“最可能正确的判断”与“最值得采取的行动”分开。

- **版本：** 1.1.0
- **作者：** [hriszc](https://github.com/hriszc)
- **联系方式：** [hriszc@gmail.com](mailto:hriszc@gmail.com)

### 核心能力

- 不继承用户结论，先把结论还原成待验证的假设
- 只为会改变结论的关键承重判断标注概率
- 默认使用概率区间，避免虚假精确
- 区分事实、推断、假设、预测和价值判断
- 主动提出最强反方观点、竞争解释与可推翻条件
- 分开评估判断真伪、行动收益、风险和可逆性

### 兼容平台

本仓库采用开放的 `SKILL.md` 结构，可用于支持 Agent Skills 的工具。

| 平台 | 用户级目录 | 项目级目录 | 验证方式 |
|---|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/slash-commands) | `~/.claude/skills/` | `.claude/skills/` | 输入 `/critical-reasoning-probability` |
| [OpenAI Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills/` | `.agents/skills/` | 输入 `$critical-reasoning-probability` 或查看 `/skills` |
| [Gemini CLI](https://geminicli.com/docs/cli/using-agent-skills/) | `~/.gemini/skills/` 或 `~/.agents/skills/` | `.gemini/skills/` 或 `.agents/skills/` | 输入 `/skills list` |
| 其他兼容工具 | 请查看对应产品文档 | 请查看对应产品文档 | 确认工具能够发现 `SKILL.md` |

> 网页版聊天产品通常不能仅通过克隆 GitHub 仓库安装本 Skill；是否支持导入取决于具体产品。

### 安装

#### Claude Code

安装到个人目录，对所有项目生效：

```bash
git clone https://github.com/hriszc/critical-reasoning-probability-skill.git "$HOME/.claude/skills/critical-reasoning-probability"
```

仅安装到当前项目：

```bash
git clone https://github.com/hriszc/critical-reasoning-probability-skill.git .claude/skills/critical-reasoning-probability
```

安装后直接输入：

```text
/critical-reasoning-probability
```

Claude Code 也会在用户问题与 `description` 匹配时自动启用本 Skill。

#### OpenAI Codex

安装到个人目录，对所有项目生效：

```bash
git clone https://github.com/hriszc/critical-reasoning-probability-skill.git "$HOME/.agents/skills/critical-reasoning-probability"
```

仅安装到当前项目：

```bash
git clone https://github.com/hriszc/critical-reasoning-probability-skill.git .agents/skills/critical-reasoning-probability
```

安装后通过 `$critical-reasoning-probability` 显式调用，或直接提出符合适用范围的问题，让 Codex 自动选择本 Skill。如果没有立即出现，请重启 Codex。

#### Gemini CLI

直接从 GitHub 安装：

```bash
gemini skills install https://github.com/hriszc/critical-reasoning-probability-skill
```

仅安装到当前工作区：

```bash
gemini skills install https://github.com/hriszc/critical-reasoning-probability-skill --scope workspace
```

安装后运行 `/skills list`；如需刷新，运行 `/skills reload`。

#### 通用手动安装

将整个仓库复制或克隆到目标工具的 Skills 目录中，并保持以下结构：

```text
<skills-directory>/critical-reasoning-probability/
├── SKILL.md
├── README.md
└── examples/
    ├── claim-audit.md
    └── product-analysis.md
```

### 使用方式

安装后可以直接提出需要严格分析的问题，例如：

- 请分析这个产品创意，并检查我忽略了哪些前提。
- 这个插件半年内做到 100 个付费用户的可能性有多大？
- 帮我判断这次流量增长的原因，并给出最强竞争解释。
- 比较这两个方案，不要只给结论，要说明什么证据会改变判断。

本 Skill 会自动应用以下原则：

> 不要继承我的结论，先检查前提。为所有承重判断给出概率区间、证据质量和最强反证。

### 输出内容

根据问题复杂度，输出通常包含：

- 核心结论、成立概率和证据质量
- 前提与承重判断审查
- 最强反方观点或竞争解释
- 相关逻辑风险
- 判断与行动分离后的建议
- 最值得补充、且可能改变结论的新证据

### 示例

- [产品创意分析](examples/product-analysis.md)
- [观点与主张审查](examples/claim-audit.md)

### 更新

进入已经安装的 Skill 目录并拉取最新版本：

```bash
git pull
```

---

## English

An Agent Skill for rigorous reasoning under uncertainty. It audits premises, calibrates probabilities, searches for disconfirming evidence, and separates the most likely belief from the most useful action.

- **Version:** 1.1.0
- **Author:** [hriszc](https://github.com/hriszc)
- **Contact:** [hriszc@gmail.com](mailto:hriszc@gmail.com)

### Core capabilities

- Treat the user's conclusion as a hypothesis rather than an established fact
- Assign probabilities only to load-bearing judgments that could change the conclusion
- Use probability ranges by default and avoid false precision
- Separate facts, inferences, assumptions, forecasts, and value judgments
- Surface the strongest counterargument, competing explanation, and falsifying evidence
- Evaluate truth, expected value, downside, and reversibility separately

### Compatibility

This repository follows the open `SKILL.md` structure and can be used by tools that support Agent Skills.

| Platform | User-level location | Project-level location | Verify |
|---|---|---|---|
| [Claude Code](https://code.claude.com/docs/en/slash-commands) | `~/.claude/skills/` | `.claude/skills/` | Run `/critical-reasoning-probability` |
| [OpenAI Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills/` | `.agents/skills/` | Mention `$critical-reasoning-probability` or open `/skills` |
| [Gemini CLI](https://geminicli.com/docs/cli/using-agent-skills/) | `~/.gemini/skills/` or `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` | Run `/skills list` |
| Other compatible tools | See the product documentation | See the product documentation | Confirm that the tool discovers `SKILL.md` |

> Web-based chat products generally cannot install this Skill merely by cloning the repository. Import support depends on the product.

### Installation

#### Claude Code

Install for your user account and use it across projects:

```bash
git clone https://github.com/hriszc/critical-reasoning-probability-skill.git "$HOME/.claude/skills/critical-reasoning-probability"
```

Install only in the current project:

```bash
git clone https://github.com/hriszc/critical-reasoning-probability-skill.git .claude/skills/critical-reasoning-probability
```

Invoke it directly with:

```text
/critical-reasoning-probability
```

Claude Code may also activate the Skill automatically when a request matches its `description`.

#### OpenAI Codex

Install for your user account and use it across projects:

```bash
git clone https://github.com/hriszc/critical-reasoning-probability-skill.git "$HOME/.agents/skills/critical-reasoning-probability"
```

Install only in the current project:

```bash
git clone https://github.com/hriszc/critical-reasoning-probability-skill.git .agents/skills/critical-reasoning-probability
```

Mention `$critical-reasoning-probability` to invoke it explicitly, or ask a matching question and let Codex select it automatically. Restart Codex if the newly installed Skill does not appear immediately.

#### Gemini CLI

Install directly from GitHub:

```bash
gemini skills install https://github.com/hriszc/critical-reasoning-probability-skill
```

Install only in the current workspace:

```bash
gemini skills install https://github.com/hriszc/critical-reasoning-probability-skill --scope workspace
```

Run `/skills list` after installation. Use `/skills reload` to refresh the discovered Skills.

#### Generic manual installation

Copy or clone the entire repository into your tool's Skills directory and preserve this layout:

```text
<skills-directory>/critical-reasoning-probability/
├── SKILL.md
├── README.md
└── examples/
    ├── claim-audit.md
    └── product-analysis.md
```

### Usage

After installation, ask a question that benefits from rigorous analysis, for example:

- Analyze this product idea and audit the assumptions I may have missed.
- What is the probability that this plugin reaches 100 paying users within six months?
- Diagnose this traffic increase and provide the strongest competing explanation.
- Compare these two options and state what evidence would change the recommendation.

The Skill applies this directive automatically:

> Do not inherit my conclusion. Audit the premises first. For every load-bearing judgment, provide a probability range, an evidence-quality rating, and the strongest counterargument or disconfirming evidence.

### Expected output

Depending on the complexity of the question, the response typically includes:

- A core conclusion, probability range, and evidence-quality rating
- An audit of premises and load-bearing judgments
- The strongest counterargument or competing explanation
- Relevant logical risks
- Recommendations that separate belief from action
- The next evidence most likely to change the conclusion

### Examples

- [Product idea analysis](examples/product-analysis.md)
- [Claim audit](examples/claim-audit.md)

### Updating

Open the installed Skill directory and pull the latest version:

```bash
git pull
```
