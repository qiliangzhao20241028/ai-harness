# Rule 设计方法论

> **何时加载**：需要为 Agent 或 Workflow 定义行为边界、安全检查、流程门禁时。
> **前置阅读**：`06_核心对象_Agent.md`

---

## 1. Rule 的本质

Rule 是系统中的**硬约束**。它与 Prompt 中的「建议」有本质区别：

| | Rule | Prompt 中的建议 |
|---|------|----------------|
| 违反后果 | 阻断、打回、升级 | 模型可能忽略 |
| 验证方式 | 可程序化检查 | 依赖模型自觉 |
| 执行主体 | 系统（非模型） | 模型 |
| 示例 | 「编译失败不得进入通过态」 | 「请尽量保持代码简洁」 |

**核心原则**：如果一条规则不能回答「违反后怎么办」，它就还不是 Rule——只是一个愿望。

---

## 2. Rule 的分类体系

### 2.1 按约束对象分类

| 类别 | 约束谁 | 示例 |
|------|--------|------|
| Agent 规则 | 特定 Agent 的行为 | 「需求分析 Agent 不得修改原始文档」 |
| 流程规则 | 状态转移和任务推进 | 「需求未通过审查不得进入设计阶段」 |
| 工具规则 | 工具调用条件和边界 | 「rm 命令必须经过审批」 |
| 输出规则 | 产出物的格式和质量 | 「所有输出文件必须包含元数据头」 |
| 安全规则 | 高风险操作和敏感数据 | 「不得将密钥写入日志」 |

### 2.2 按严重等级分类

| 等级 | 名称 | 违反后果 | 示例 |
|------|------|---------|------|
| P0 | 阻断级 | 立即停止当前操作，系统进入安全状态 | 尝试在生产环境执行 rm -rf |
| P1 | 拒绝级 | 当前动作被拒绝，需要修正后重试 | 编译失败后试图标记为通过 |
| P2 | 打回级 | 产出物被退回上游，需要返工 | 需求文档缺少必需字段 |
| P3 | 警告级 | 操作继续，但记录警告日志 | 代码行数超过建议上限 |

### 2.3 按执行方式分类

| 执行方式 | 说明 | 适合场景 |
|---------|------|---------|
| 硬阻断 (Hard Block) | 系统在操作执行前拦截 | 安全规则、破坏性操作 |
| 软阻断 (Soft Block) | 操作执行后检查，不通过则回退 | 质量门禁、格式检查 |
| 审计告警 (Audit) | 记录违规但不阻断 | 非关键建议、待优化的实践 |
| 升级 (Escalate) | 触发人工审核 | 高影响但需人工判断的场景 |

---

## 3. Rule 设计字段详解

### 3.1 完整字段

```yaml
id: R001                       # 唯一编号
name: "规则名称"                # 简短描述
category: agent/flow/tool/output/security  # 分类
severity: P0/P1/P2/P3          # 严重等级
enforcement: hard_block/soft_block/audit/escalate  # 执行方式
scope:                         # 适用范围
  agents: [agent1, agent2]     # 适用哪些 Agent（空=全局）
  states: [state1, state2]     # 适用哪些状态（空=全部）
  operations: [op1, op2]       # 适用哪些操作（空=全部）
condition: "触发条件表达式"      # 什么情况下触发
description: "规则的详细说明"    # 为什么需要这条规则
violation_message: "违反时的消息" # 给 Agent 或用户的提示
violation_action:                # 违反后的处理
  primary: block/reject/return/warn/escalate
  message_to_agent: "发给 Agent 的消息"
  message_to_user: "发给用户的消息"
  escalation_target: "谁处理升级"  # 仅 escalate 模式
validation:                      # 如何验证规则被遵守
  method: auto/semi_auto/manual
  checker: "检查器名称或脚本路径"
  frequency: every_state_change/on_operation/on_output/periodic
examples:                        # 正确和错误的示例
  compliant: "遵守规则的例子"
  violation: "违反规则的例子"
```

### 3.2 关键字段设计指南

#### condition（触发条件）

必须写成可被程序化判断的表达式。避免模糊的自然语言。

**好的 condition**（可判断）：
```
state == "CODE_REVIEW_PENDING" AND compilation_status != "PASS"
```

**不好的 condition**（模糊）：
```
当代码质量不够好时
```

**condition 的设计模式**：

| 模式 | 语法示例 | 使用场景 |
|------|---------|---------|
| 状态检查 | `state == "X"` | 流程门禁 |
| 属性检查 | `risk_level in ["high", "critical"]` | 风险控制 |
| 组合检查 | `state == "X" AND user_role != "admin"` | 权限控制 |
| 存在性检查 | `required_field missing from output` | 完整性验证 |
| 阈值检查 | `changed_lines > 500` | 规模控制 |

#### violation_action（违反处理）

**block**：阻止操作执行。
```
violation_action:
  primary: block
  message_to_agent: "编译未通过，无法进入代码审查阶段。请修复编译错误后重试。"
  message_to_user: "系统阻止了代码审查：编译状态未通过"
```

**reject**：拒绝产出物。
```
violation_action:
  primary: reject
  message_to_agent: "需求分析文档缺少必需字段「依赖关系」，请补充后重新提交。"
```

**warn**：记录警告，继续执行。
```
violation_action:
  primary: warn
  message_to_agent: "变更行数超过 500 行，建议拆分为更小的提交。当前操作继续。"
```

**escalate**：升级到人工。
```
violation_action:
  primary: escalate
  escalation_target: "模块负责人"
  message_to_agent: "核心模块变更需要人工审批，已将请求发送给模块负责人。"
  message_to_user: "Agent 请求修改核心模块 [module_name]，请审批。"
```

---

## 4. Rule 设计流程

### 4.1 五步设计法

```
Step 1: 识别约束点
  在流程中，哪些地方「绝对不能出错」？
  → 审查节点、高风险操作、安全边界、数据写入

Step 2: 定义条件
  这个约束在什么具体条件下触发？
  → 写成可判断的 condition 表达式

Step 3: 选择执行方式
  违反后的后果是什么？
  → hard_block / soft_block / audit / escalate

Step 4: 设计违反消息
  如果触发了，Agent 和用户分别看到什么？
  → message_to_agent 必须具体可执行

Step 5: 设计验证机制
  如何确认这条规则在运行中真正生效？
  → checker + frequency
```

### 4.2 规则数量原则

| Agent 复杂度 | 建议规则数 | 说明 |
|-------------|-----------|------|
| 简单（1 个 Agent） | 3-5 条 | 覆盖核心安全、流程门禁、输出格式 |
| 中等（3-5 个 Agent） | 8-15 条 | 每个 Agent 2-3 条 + 流程规则 3-5 条 |
| 复杂（6+ 个 Agent） | 15-30 条 | 按 Agent 分组管理 |

**不能验证、不能阻断、不能复盘的规则，只会增加噪音。**

---

## 5. Rule 设计反模式

| 反模式 | 表现 | 正确做法 |
|--------|------|---------|
| 愿望式 Rule | 「代码应该高质量」—— 无法判断、无法阻断 | 定义具体可检查的标准 |
| 过度 Rule | 对不重要的细节设置硬阻断 | 区分 P0-P3，审计即可的不阻断 |
| 冲突 Rule | R3 说可自动推进，R5 说必须人工确认 | 检查规则间的一致性 |
| 孤儿 Rule | 定义了但没有任何 checker 验证 | 每条 Rule 必须有 validation |
| 模糊 Rule | condition 写成自然语言「当风险较高时」 | 写成可判断的表达式 |
| 惩罚式 Rule | violation_message 只有「不允许」，不告诉怎么修正 | 给 Agent 指明修正方向 |

---

## 6. 实战示例：TROM 的完整 Rule 集

### 6.1 流程门禁类

```yaml
- id: R1
  name: 需求未通过不得进入设计
  category: flow
  severity: P1
  enforcement: hard_block
  scope:
    states: [REQUIREMENT_REVIEW_PENDING]
  condition: |
    target_state == "DESIGN_IN_PROGRESS" 
    AND requirement_review_status != "PASSED"
  description: 防止未审查的需求进入方案设计阶段
  violation_message: "需求尚未通过审查，不能进入设计阶段"
  violation_action:
    primary: block
    message_to_agent: "请等待开发 SE 完成需求审查。如果已审查，确认审查状态为 PASSED。"
  validation:
    method: auto
    checker: state_transition_validator
    frequency: every_state_change

- id: R2
  name: 编译失败不得进入代码审查通过态
  category: flow
  severity: P1
  enforcement: soft_block
  scope:
    states: [COMPILE_IN_PROGRESS]
  condition: |
    target_state == "CODE_REVIEW_PENDING" 
    AND compilation_status != "PASS"
  description: 保证进入审查的代码至少编译通过
  violation_message: "编译未通过，不能标记为审查就绪"
  violation_action:
    primary: reject
    message_to_agent: "编译失败。请修复编译错误后重新提交。编译错误信息: {compile_errors}"
```

### 6.2 安全规则类

```yaml
- id: R3
  name: 高风险改动必须人工确认
  category: security
  severity: P0
  enforcement: escalate
  scope:
    agents: [developer_agent]
  condition: |
    risk_level in ["high", "critical"]
  description: 核心模块、公共接口、安全相关代码的修改需要人工审批
  violation_message: "高风险改动需要人工审批"
  violation_action:
    primary: escalate
    escalation_target: "模块负责人"
    message_to_agent: "检测到高风险改动：{changed_modules}。已将变更请求发送给模块负责人审批。"
    message_to_user: |
      Agent 请求对以下高风险模块进行修改：
      {changed_modules}
      变更摘要：{change_summary}
      请审批：[批准] [拒绝] [需要更多信息]
```

### 6.3 输出规则类

```yaml
- id: R4
  name: 需求分析文档必须包含需求点 ID
  category: output
  severity: P2
  enforcement: soft_block
  scope:
    agents: [requirement_analyst]
  condition: |
    output_type == "requirement_analysis" 
    AND any_requirement_missing_id == true
  description: 确保每个需求点有唯一 ID，用于后续追溯
  violation_message: "发现 {N} 个需求点缺少 ID"
  violation_action:
    primary: reject
    message_to_agent: "以下需求点缺少 ID：{missing_list}。请按 REQ-XXX 格式为每个需求点添加唯一 ID。"
```

### 6.4 职责隔离类

```yaml
- id: R5
  name: 产出者不得自审
  category: agent
  severity: P1
  enforcement: hard_block
  scope:
    agents: [se_review_agent]
  condition: |
    review_submitter == review_reviewer
  description: 保证审查独立性，防止「自己写、自己审、自己通过」
  violation_message: "审查者和产出者是同一 Agent，审查无效"
  violation_action:
    primary: block
    message_to_agent: "不能审查自己产出的内容。请将审查任务转交给其他审查 Agent。"
```

---

## 7. Rule 的验证设计

### 7.1 自动化验证模式

| 验证类型 | 实现方式 | 适合的 Rule 类型 |
|---------|---------|----------------|
| 状态转移验证 | 在 State 机中嵌入 guard condition | 流程门禁 (R1, R2) |
| 输入完整性验证 | Schema 校验（JSON Schema / Pydantic） | 输出格式 (R4) |
| 操作前拦截 | Hook 函数在工具调用前执行 | 安全规则 (R3) |
| 操作后审计 | 日志分析 + 模式匹配 | 合规规则 |
| 端到端检查 | Eval Set 中构造违反规则的用例 | 职责隔离 (R5) |

### 7.2 验证器模板

```python
# rule_validators.py

def validate_state_transition(current_state, target_state, context):
    """验证状态转移是否符合规则"""
    violations = []
    for rule in get_rules(category="flow"):
        if evaluate_condition(rule.condition, current_state, target_state, context):
            violations.append(rule)
    return violations

def validate_output(output, output_type, rules):
    """验证输出是否符合规则"""
    violations = []
    for rule in rules:
        if rule.scope.get("output_type") == output_type:
            if not check_compliance(output, rule):
                violations.append(rule)
    return violations

def pre_operation_check(operation, agent, context):
    """操作前安全拦截"""
    for rule in get_rules(enforcement="hard_block"):
        if operation in rule.scope.get("operations", []):
            if evaluate_condition(rule.condition, context):
                raise RuleViolation(rule)
```
