# Skill 设计卡

> **用途**：完整定义一个 Skill，可被 Developer Agent 直接实现。

---

```yaml
name: ""                      # 唯一标识
purpose: ""                   # 一句话说明
description: ""               # 200-300 字详细说明
applicable_agents: []         # 哪些 Agent 会使用

inputs:
  - name: ""
    type: ""                  # string / path / object
    required: true
    description: ""
    example: ""

outputs:
  format: ""                  # json / markdown / text
  schema: {}                  # 输出结构
  example: ""

dependencies:
  tools: []                   # 依赖的工具
  knowledge: []               # 依赖的知识库

process:                      # 核心执行流程
  steps:
    - step: 1
      action: ""              # 做什么
      tool: ""                # 用什么工具（无则填"纯推理"）
      check: ""               # 如何验证
      on_failure: ""          # 失败了怎么办

validation:
  method: ""                  # auto / semi_auto / manual
  criteria:                   # 验证标准
    - ""

fallback:                     # 降级策略
  degrade_to: ""              # 降级方案名
  when: ""                    # 触发条件
  quality_impact: ""          # 质量影响

examples:                     # 使用示例（至少 1 个 good + 1 个 bad）
  - input: ""
    expected_output: ""
    note: ""                  # good / bad

pitfalls:                     # 已知陷阱
  - description: ""           # 常见错误
    avoidance: ""             # 如何避免
```

---

## 填写示例

```yaml
name: code_search
purpose: "在代码库中检索代码上下文、定位模块、查找参考实现"
description: >
  解析检索意图，提取关键字，使用搜索工具在指定范围执行搜索。
  筛选结果，读取关键文件确认上下文，输出结构化检索摘要。

applicable_agents: [developer_agent, designer_agent]

inputs:
  - name: query
    type: string
    required: true
    description: 自然语言搜索意图
    example: "找到 TokenManager 类的所有使用位置"
  - name: scope
    type: string
    required: false
    description: 搜索范围（文件/模块/全仓库）
    example: "frameworks/base/services/"

outputs:
  format: markdown
  example: |
    ## 检索结果: TokenManager
    ### 定义
    - frameworks/base/core/java/.../TokenManager.java:45
    ### 使用位置
    - services/core/java/.../AuthService.java:128

process:
  steps:
    - step: 1
      action: 解析检索意图，提取关键字和范围
      tool: 纯推理
      check: 关键字列表非空
      on_failure: 无法确定时列出可能意图
    - step: 2
      action: 执行搜索
      tool: search_files
      check: 结果非空
      on_failure: 调整关键字重试 1 次

validation:
  method: auto
  criteria:
    - "搜索结果包含文件路径和行号"
    - "每条结果有相关度说明"

fallback:
  degrade_to: 基础 grep
  when: search_files 不可用
  quality_impact: 缺少文件类型过滤

examples:
  - input: "TokenManager 在哪里定义"
    expected_output: "返回 TokenManager 的完整路径和行号"
    note: good

pitfalls:
  - description: 关键字过于宽泛导致结果过多
    avoidance: 限制搜索范围为当前模块
```
