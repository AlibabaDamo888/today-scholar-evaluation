# today-scholar-evaluation

```yaml
skill: scholar-evaluation
repo: https://github.com/AlibabaDamo888/today-scholar-evaluation
for: Today (todayai.cn) local skill
category: academic
what: "按证据给学术作品做发展性评审：读方法论、证据与写作质量，按打分维度给分数和可操作改善意见（不用于评人）。"
use_when:
  - "帮学生评稿/给建设性意见"
  - "自评一篇论文的强弱点"
  - "审项目/开题稿"
not_for:
  - "给真人排名、绩效评等"
  - "替代正式同行评议"
triggers:
  - "帮我评一下这篇稿"
  - "这论文弱在哪"
  - "按维度打分"
skill_path: ~/.today/skills/user/scholar-evaluation/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-scholar-evaluation.git ~/.today/skills/user/scholar-evaluation
commands:
  - "读 references/upstream-skill.md 的完整流程（K-Dense-AI/scientific-agent-skills）"
input: "稿件/作品全文"
output: "维度评分表 + 改进清单"
runtime: "纯提示词（必要的数据查询可联网）"
upstream: https://github.com/K-Dense-AI/scientific-agent-skills
upstream_stars: "61,987"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)（2026-12-28：61,987 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-scholar-evaluation.git ~/.today/skills/user/scholar-evaluation
```

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词，无本地脚本；YAML 摘要已校验可解析。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)

## 许可证

MIT，见 `LICENSE`。
