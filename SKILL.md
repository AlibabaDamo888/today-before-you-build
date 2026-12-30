---
name: before-you-build
description: "动手做产品/功能前的风险审查：需求真不真、定位清不清、怎么赚钱、留不留得住、有无信任与合规坑、会不会被一句话抄走。用户说「先别急着做，帮我审视一下」时用。"
metadata:
  version: "today.1"
  today:
    category: product
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# before-you-build（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：准备做落地页、MVP、SaaS、小工具或大功能
- **用**：怕做完没人用
- **用**：想先泼盆冷水
- **不用**：已经决定要做，只缺实现（用 planning 相关技能）
- **不用**：代码评审

## 怎么做

1. 述清：给谁、解决什么问题、用户现在怎么凑合。
2. 按清单过风险：需求、定位、变现、留存、信任、分发、被复制的门槛。
3. 每条写结论与证据，标「已验证 / 未验证」。
4. 给总体建议：直接做 / 先验证某个假设 / 换方向，并给最小验证动作。

## 规则

- 别捧场：没证据的假设直说未验证。
- 不承诺收入或爆量。
- 建议要落地成接下来能做的一两个动作。
