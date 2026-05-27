# Command 设计方法论

> **何时加载**：需要为系统定义对外接口时。
> **前置阅读**：`06_核心对象_Agent.md`、`10_核心对象_Workflow.md`

---

## 1. Command 的本质

Command 是把复杂系统**对外收敛**成少量标准动作的入口。它的核心价值：

- **降低操作复杂度**：用户不需要每次重新描述完整流程
- **提升一致性**：相同动作每次触发方式一致
- **封装内部复杂度**：外部不关心内部有多少 Agent/Skill

### 1.1 Command vs Tool

| | Command | Tool |
|---|--------|------|
| 面向谁 | 用户 / 调度层 / 外部系统 | Agent / Skill / 执行层 |
| 粒度 | 阶段级（完成一个阶段任务） | 动作级（完成一个操作） |
| 示例 | `init`、`propose`、`apply` | `read_file()`、`search_code()` |

---

## 2. Command 设计字段

```yaml
name: ""                      # 命令名（简短、动词或名词）
purpose: ""                   # 一句话用途
trigger: ""                   # 触发方式 (slash_command / api / schedule / message)
allowed_roles: []             # 允许调用的角色
required_inputs:              # 必需输入
  - name: ""
    type: ""
    description: ""
preconditions:                # 前置条件
  - ""                        # 如：状态必须为 READY
mapped_workflow: ""           # 对应的 Workflow 名称
outputs: ""                   # 标准输出描述
side_effects: []              # 外部影响（写文件、发通知等）
audit_log: true               # 是否记录审计日志
```

---

## 3. 粒度设计

| 粒度过细 ✗ | 合适粒度 ✓ | 粒度过粗 ✗ |
|-----------|-----------|-----------|
| `compile_module_A` | `apply` (包含编译) | `do_everything` |
| `format_code` | | |
| `run_lint` | | |

**原则**：
- 一个 Command 对应一个**阶段**，不是对应一个微动作
- Command 数量通常 3-6 个
- 如果一个 Command 内部步骤太多，在 Workflow 中管理，不暴露为更多 Command

---

## 4. 命名规范

| 模式 | 示例 | 适合 |
|------|------|------|
| 动词 | `init`、`propose`、`apply`、`archive` | 阶段推进型 |
| 名词 | `review`、`status`、`report` | 查询/操作型 |
| 动词+对象 | `create_task`、`submit_review` | 需要区分同类操作时 |

**避免**：
- 技术术语：`execute_workflow_step_3` ✗
- 模糊动词：`process`、`handle`、`do` ✗
- 过长的名字：`initialize_task_and_prepare_context` ✗

---

## 5. 典型 Command 集

```yaml
# 最小可用集（4 个 Command）
commands:
  - name: init
    purpose: 初始化任务，检查进入条件
  - name: propose
    purpose: 推进需求和设计阶段（含审查）
  - name: apply
    purpose: 推进开发、编译和测试阶段（含审查）
  - name: archive
    purpose: 归档收口，关闭任务
```
