# Rule 设计卡

> **用途**：完整定义一条 Rule，可直接配置到系统中。

---

```yaml
id: "RXX"                     # 唯一编号
name: ""                      # 简短描述
category: ""                  # agent / flow / tool / output / security
severity: ""                  # P0(阻断) / P1(拒绝) / P2(打回) / P3(警告)
enforcement: ""               # hard_block / soft_block / audit / escalate

scope:                        # 适用范围（空=全局）
  agents: []                  # 适用 Agent
  states: []                  # 适用状态
  operations: []              # 适用操作

condition: ""                 # 触发条件（必须是可判断表达式）
description: ""               # 为什么需要这条规则

violation_message: ""         # 违反时的用户提示

violation_action:             # 违反后的处理
  primary: ""                 # block / reject / warn / escalate
  message_to_agent: ""        # 告诉 Agent 什么、怎么修正
  message_to_user: ""         # 告诉用户什么
  escalation_target: ""       # 升级目标（仅 escalate）

validation:                   # 如何验证规则生效
  method: ""                  # auto / semi_auto / manual
  checker: ""                 # 检查器名称或路径
  frequency: ""               # every_state_change / on_operation / on_output

examples:
  compliant: ""               # 遵守规则的例子
  violation: ""               # 违反规则的例子
```

---

## 填写示例

```yaml
id: "R1"
name: "需求未通过不得进入设计"
category: flow
severity: P1
enforcement: hard_block

scope:
  states: [REQUIREMENT_REVIEW_PENDING]

condition: |
  target_state == "DESIGN_IN_PROGRESS" 
  AND requirement_review_status != "PASSED"

description: >
  防止未审查的需求进入方案设计阶段。需求审查是质量的第一道关口，
  跳过审查会导致后续设计的依据不可靠。

violation_message: "需求尚未通过审查，不能进入设计阶段"

violation_action:
  primary: block
  message_to_agent: >
    请等待开发 SE 完成需求审查。
    如果已完成审查，确认审查状态为 PASSED 后重新提交。
  message_to_user: "系统阻止了阶段推进：需求审查未通过"

validation:
  method: auto
  checker: state_transition_validator
  frequency: every_state_change

examples:
  compliant: "需求审查通过后，系统自动允许进入设计阶段"
  violation: "需求还在审查中，Agent 尝试直接开始设计 → 被 R1 阻止"
```
