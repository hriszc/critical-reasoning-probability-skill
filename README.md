# Critical Reasoning with Calibrated Probabilities

**版本：1.1.0**

**作者：** [hriszc](https://github.com/hriszc)

**联系方式：** [hriszc@gmail.com](mailto:hriszc@gmail.com)

这是一个可复用的 Agent Skill，用于让 AI：

- 先审查问题前提，而不是顺着用户结论回答
- 给关键判断而非每句话标注概率
- 使用概率区间，避免虚假精确
- 区分事实、推断、假设、预测和价值判断
- 主动提出最强反方观点与可推翻条件
- 将“最可能正确的判断”和“最值得采取的行动”分开

## 安装

将整个 `critical-reasoning-probability-skill` 文件夹复制到支持 `SKILL.md` 的 Agent Skills 目录中即可。

常见的项目内放置方式：

```text
.skills/critical-reasoning-probability/SKILL.md
```

不同 Agent 产品的 Skills 目录可能不同；核心文件是 `SKILL.md`。

## 使用方式

启用该 Skill 后，只需直接提出需要分析的问题，例如：

- 请分析这个产品创意。
- 这个插件半年内做到 100 个付费用户的可能性有多大？
- 帮我判断这次流量增长的原因。

以下要求已经内化为默认强制行为，无需每次重复：

> 不要继承我的结论，先检查前提。为所有承重判断给出概率区间、证据质量和最强反证。

即使用户没有说“不要迎合我”或“给出反方观点”，Skill 也会自动执行这些步骤。

## 设计说明

本 Skill 没有要求 AI 给“每一个判断”机械打分，而是要求给所有会改变结论的 **关键承重判断** 标注概率。这能减少数字幻觉，也能让答案更容易审计。
