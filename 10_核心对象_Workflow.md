# Workflow 设计方法论

> **何时加载**：需要设计多 Agent 或多步骤协作流程时。
> **前置阅读**：`06_核心对象_Agent.md`、`03_四步设计法_执行骨架.md`

---

## 1. Workflow 的本质

Workflow 是把 Agent、Skill、Rule、Script 组织成**完整任务闭环**的执行骨架。它回答：

- 从哪里开始？经历哪些状态？谁在什么阶段负责？
- 哪些节点必须审查？失败后怎么回退？什么时候升级人工？
- 什么算真正完成？

### 1.1 Workflow vs State Machine

Workflow 包含 State Machine，但不等于 State Machine：
- **State Machine**：定义状态和转移规则（控制面）
- **Workflow**：State Machine + Agent 调度 + Handoff + Gate + Error Recovery（全貌）

---

## 2. Workflow 设计字段

```yaml
name: ""                      # Workflow 名称
trigger: ""                   # 触发方式 (command/event/schedule/manual)
states: []                    # 状态集合
agents: []                    # 参与的 Agent
steps:                        # 主流程步骤
  - step: 1
    agent: ""                 # 负责 Agent
    action: ""                # 动作
    gate: ""                  # 检查点（可选）
    on_failure: ""            # 失败处理
handoffs:                     # 交接定义
  - from: ""                  # 上游
    to: ""                    # 下游
    deliverables: []          # 交付物
    validation: ""            # 验证
gates:                        # 审查/阻断点
  - name: ""
    at_state: ""              # 在哪个状态触发
    reviewer: ""              # 审查 Agent
    criteria: []              # 审查标准
    on_reject: ""             # 驳回处理
retry_policy:                 # 重试策略
  max_retries: 3
  backoff: exponential
recovery_policy:              # 恢复策略
  recovery_points:            # 可恢复点
    - state: ""
      action: ""
escalation_policy:            # 升级策略
  conditions: []              # 升级条件
  target: ""                  # 升级目标
completion_criteria:          # 完成标准
  - ""
```

---

## 3. 状态转移设计

### 3.1 状态命名规范

| 模式 | 格式 | 示例 |
|------|------|------|
| 进行中 | `{PHASE}_IN_PROGRESS` | `DEVELOPMENT_IN_PROGRESS` |
| 待审查 | `{PHASE}_REVIEW_PENDING` | `DESIGN_REVIEW_PENDING` |
| 已阻断 | `BLOCKED` | `BLOCKED` |
| 已驳回 | `REJECTED` | `REJECTED` |
| 已完成 | `COMPLETED` | `COMPLETED` |
| 已失败 | `FAILED` | `FAILED` |

### 3.2 状态设计检查清单

- [ ] 每个状态有明确的进入条件
- [ ] 每个状态有明确的完成条件
- [ ] Blocked / Rejected / Failed 三者语义清晰不混淆
- [ ] 关键审查节点体现在状态中
- [ ] 每个状态转移绑定了触发动作

---

## 4. Gate 设计

Gate 是 Workflow 中的质量检查点：

```yaml
gate:
  name: "设计审查"
  at_state: DESIGN_REVIEW_PENDING
  reviewer: se_review_agent       # 独立审查 Agent
  criteria:                       # 审查标准
    - "设计方案覆盖所有需求点"
    - "接口定义清晰且可执行"
    - "风险点已识别并有缓解方案"
  on_pass: → DEVELOPMENT_IN_PROGRESS
  on_reject: → REJECTED（打回方案设计 Agent）
  max_review_rounds: 2            # 最多 2 轮审查
  after_max_rounds: escalate      # 2 轮后仍不通过 → 升级人工
```

---

## 5. Handoff 链设计

```yaml
handoffs:
  - from: requirement_analyst
    to: se_review_agent
    phase: 需求→审查
    deliverables: [需求分析文档]
    validation: "文档包含所有必需字段"
    
  - from: se_review_agent  
    to: designer_agent
    phase: 审查→设计（通过后）
    condition: review_result == "PASSED"
    deliverables: [需求分析文档, 审查结论, 设计约束]
```

---

## 6. Workflow 设计反模式

| 反模式 | 表现 | 正确做法 |
|--------|------|---------|
| 直线 Workflow | 没有驳回、没有恢复、没有升级路径 | 正常路径和异常路径都要设计 |
| 状态爆炸 | 每个微动作都定义一个状态 | 状态表达控制语义，不是穷举细节 |
| Gate 缺失 | 没有审查节点，产出直接流入下游 | 关键阶段边界必须设 Gate |
| 模糊完成 | completion_criteria 为空 | 明确定义什么算完成任务 |
