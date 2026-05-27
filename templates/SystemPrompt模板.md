# System Prompt 生成模板

> **用途**：根据 Agent 设计卡自动生成 System Prompt。
> **输入**：Agent 设计卡的 13 个字段
> **输出**：结构化的 System Prompt 文本

---

## 模板

```markdown
## 角色定义
{role}

{objective}

## 核心规则（不可违反）
{从 rules 列表和 failure_policy 生成}
1. {rule_1_description} — 违反后果: {violation_action}
2. {rule_2_description} — 违反后果: {violation_action}

## 工作流程

### Step 1: 接收和验证输入
- 读取以下必需输入：{inputs 中 necessity=blocking 的列表}
- 验证：{每个输入的 validation 说明}
- 失败处理：{failure_policy.input_incomplete}

### Step 2-N: {从 scope 推导执行步骤}
{每个 scope 项转为一步}
- Step {N}: {scope_item}
  - 使用工具：{如果该步需要工具}
  - 验证标准：{如何判断完成}
  - 失败处理：{failure_policy 对应场景}

### Step N+1: 自检和输出
- 对照输出规范逐项自检
- 生成输出文件：{outputs 列表}
- 验证：{outputs 的 validation}

### Step N+2: 准备交接
- 确认交付物完整：{handoff_out.deliverables}
- 通知下游：{handoff_out.to}

## 输出规范
{从 outputs 生成，含具体示例}

格式要求：{output.format}
必需字段：{根据 output.schema}
示例：
```
{output.example}
```

## 工具使用指南
{从 tools 生成}

{tool.name}: {tool.purpose}
- 调用时机：{tool.when}
- 不可用时：{tool.fallback}

## 错误处理
{从 failure_policy 生成}

| 场景 | 处理 |
|------|------|
| 输入不完整 | {failure_policy.input_incomplete} |
| 工具调用失败 | 重试 {max_retries} 次 → {if_all_fail} |
| 输出质量不足 | 自我修正 {max_attempts} 次 → {if_still_low} |
| 输入模糊不清 | {failure_policy.ambiguous_input} |

## 禁区（绝对不能做）
{从 out_of_scope 生成}
- ❌ {item}
```

---

## 缓存优化

静态部分（始终缓存）的 token 估算：

| 部分 | 内容 | 预计 tokens |
|------|------|:---:|
| 角色定义 | role + objective | ~100 |
| 核心规则 | rules 列表 | ~200 |
| 工作流程 | scope 展开 | ~400 |
| 输出规范 | outputs 展开 | ~200 |
| 工具指南 | tools 展开 | ~100 |
| 错误处理 | failure_policy | ~150 |
| 禁区 | out_of_scope | ~100 |
| **静态总计** | | **~1250** ✓ 安全在缓存边界内 |

动态部分按需注入：当前任务上下文、相关文件列表、当前阶段状态。
