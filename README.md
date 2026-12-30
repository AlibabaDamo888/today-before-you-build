# today-before-you-build

```yaml
skill: before-you-build
repo: https://github.com/AlibabaDamo888/today-before-you-build
for: Today (todayai.cn) local skill
category: product
what: "动手做产品/功能前的风险审查：需求真不真、定位清不清、怎么赚钱、留不留得住、有无信任与合规坑、会不会被一句话抄走。"
use_when:
  - "准备做落地页、MVP、SaaS、小工具或大功能"
  - "怕做完没人用"
  - "想先泼盆冷水"
not_for:
  - "已经决定要做，只缺实现（用 planning 相关技能）"
  - "代码评审"
triggers:
  - "先别急着做，帮我审视一下"
  - "这个点子靠谱吗"
  - "做之前有什么坑"
  - "值不值得做"
skill_path: ~/.today/skills/user/before-you-build/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-before-you-build.git ~/.today/skills/user/before-you-build
commands:
  - "读 references/upstream-skill.md 的完整流程（wshobson/agents）"
input: "点子或产品描述"
output: "风险清单 + 建议 + 最小验证动作"
runtime: "纯提示词"
upstream: https://github.com/wshobson/agents
upstream_stars: "44205"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [wshobson/agents](https://github.com/wshobson/agents)（2026-12-28：44205 ★ · MIT · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-before-you-build.git ~/.today/skills/user/before-you-build
```

「我准备做一个 XX，动手前帮我泼盆冷水」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/risk-checklist.md
references/upstream-skill.md
```

## 致谢

- 上游：[wshobson/agents](https://github.com/wshobson/agents)

## 许可证

MIT，见 `LICENSE`。
