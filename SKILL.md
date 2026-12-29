---
name: scholar-evaluation
description: "按证据给学术作品做发展性评审：读方法论、证据与写作质量，按打分维度给分数和可操作改善意见（不用于评人）。用户说「帮我评一下这篇稿」时用。"
metadata:
  version: "today.1"
  today:
    category: academic
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# scholar-evaluation（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：帮学生评稿/给建设性意见
- **用**：自评一篇论文的强弱点
- **用**：审项目/开题稿
- **不用**：给真人排名、绩效评等
- **不用**：替代正式同行评议

## 怎么做

1. 列评价维度（问题意义、方法、证据、分析、写作、伦理）。
2. 逐维度给「证据→判断→分」，并给下一步改法。
3. 给总体判断与最优先的 3 个改进点。

## 规则

- 只评作品不评人；分数要能追溯到文中哪里。
