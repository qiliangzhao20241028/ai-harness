# Agent 设计卡

> **用途**：用此模板完整定义一个 Agent，可被 Developer Agent 直接用于实现。

---

```yaml
# === 基本信息 ===
name: ""                       # 唯一标识，小写+下划线，如 requirement_analyst
role: ""                       # 一句话角色定位
objective: ""                  # 阶段目标：基于[输入]，产出[输出]，使得[下游]可使用

# === 边界定义 ===
scope:                         # 负责的具体事项（至少 3 条）
  - ""
  - ""
  - ""

out_of_scope:                  # 不负责的事项（至少 3 条）
  - ""
  - ""
  - ""

# === 输入输出 ===
inputs:                        # 接收的输入
  - name: ""
    source: ""                 # 来自谁
    format: ""                 # 格式
    necessity: blocking        # blocking / optional
    validation: ""             # 如何验证完整性

outputs:                       # 产出的输出
  - name: ""
    format: ""                 # 格式
    content: ""                # 包含什么
    validation:                # 如何验证质量
      - ""
    consumer: ""               # 下游消费者

# === 能力配置 ===
tools:                         # 可调用工具（最少必要原则）
  - name: ""
    purpose: ""                # 在这个 Agent 的上下文中的用途
    when: ""                   # 调用时机
    fallback: ""               # 不可用时的降级方案

skills:                        # 可调用 Skill（选填）
  - name: ""
    purpose: ""

# === 约束和治理 ===
rules:                         # 受约束的 Rule ID 列表
  - ""

failure_policy:                # 失败处理
  input_incomplete:
    action: block              # block / mark_and_proceed
    message: ""
  tool_failure:
    action: retry_then_degrade
    max_retries: 3
    if_all_fail: escalate      # escalate / abort
  output_quality_low:
    action: self_correct
    max_attempts: 2
    if_still_low: escalate
  ambiguous_input:
    action: mark_and_proceed

# === 交接设计 ===
handoff_in:                    # 如何接收
  from: ""                     # 来自哪个 Agent
  trigger: ""                  # 触发命令
  required_inputs: []          # 必须的输入项

handoff_out:                   # 如何交出
  to: ""                       # 交给哪个 Agent
  trigger: ""                  # 触发条件
  deliverables: []             # 交付物列表
```

---

## 填写示例

```yaml
name: requirement_analyst
role: "需求分析专家，专门从技术文档中提取和整理需求要点。严谨、结构化、追根究底。"
objective: "基于需求矩阵和概要设计，产出需求分析文档，使方案设计 Agent 可直接使用。"

scope:
  - "提取所有功能需求点并赋予唯一 ID (REQ-XXX)"
  - "识别需求之间的依赖关系"
  - "标注每个需求点的优先级 (P0/P1/P2)"

out_of_scope:
  - "不判断需求合理性（审查 Agent 职责）"
  - "不设计技术方案（设计 Agent 职责）"
  - "不在信息不足时自行假设业务规则"

inputs:
  - name: 需求矩阵
    source: 外部系统 (Confluence)
    format: Markdown 文档路径
    necessity: blocking
    validation: "文档存在且包含至少一条需求描述"
  - name: 概要设计
    source: 方案设计团队
    format: Markdown 文档路径
    necessity: blocking
    validation: "包含模块划分、接口定义、技术约束"

outputs:
  - name: 需求分析文档
    format: Markdown（按模板）
    content: "需求清单、依赖关系、优先级、待确认列表"
    validation:
      - "每个需求点有唯一 ID (REQ-XXX)"
      - "每个需求点有优先级"
      - "依赖关系用 ID 引用"
    consumer: "开发 SE 审查 Agent → 方案设计 Agent"

tools:
  - name: read_file
    purpose: 读取输入文档
    when: Agent 启动时
    fallback: terminal(cat)

failure_policy:
  input_incomplete:
    action: block
    message: "缺少必要输入 {missing}，请补充后重试"
  tool_failure:
    action: retry_then_degrade
    max_retries: 3
    if_all_fail: escalate

rules: [R1, R2, R3]

handoff_in:
  from: pm_agent
  trigger: propose 命令
  required_inputs: [需求矩阵, 概要设计]

handoff_out:
  to: se_review_agent
  trigger: 需求分析完成
  deliverables: [需求分析文档]
```
