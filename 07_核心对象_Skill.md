# Skill 设计方法论

> **何时加载**：需要为 Agent 创建可复用的能力封装时。
> **前置阅读**：`06_核心对象_Agent.md`

---

## 1. Skill 的本质

Skill 解决的是「这类事怎么做更稳」的问题。它把一项可以被多个 Agent 复用的能力，从 Prompt 中提取出来，封装为一个独立的、可测试、可迭代的模块。

### 1.1 Skill vs Tool vs Prompt

| | Skill | Tool | Prompt 片段 |
|---|-------|------|------------|
| 本质 | 能力封装（方法 + 规则 + 工具组合） | 动作接口（API） | 文本指令 |
| 复杂度 | 高（多步、多分支） | 低（单次调用） | 任意 |
| 可测试性 | 可独立测试 | 可单元测试 | 难以测试 |
| 可复用性 | 跨 Agent | 跨 Agent | 复制粘贴 |
| 版本管理 | 独立版本 | API 版本 | 随 System Prompt 变化 |

**一句话判断**：如果这件事需要「先理解、再判断、再执行、再验证」——它是 Skill。如果只需要「调用、返回」——它是 Tool。

### 1.2 什么值得抽成 Skill

三个必须同时满足的条件：
1. **多 Agent 复用**：至少 2 个 Agent 会用到它
2. **质量影响大**：做不好会显著影响整体输出质量
3. **复杂度高**：不是一句 Prompt 能稳定承载的（需要多步推理、多工具协作）

---

## 2. Skill 设计字段详解

### 2.1 完整字段

```yaml
name: skill_name              # 唯一标识
purpose: "一句话说明作用"      # 解决什么问题
description: "详细说明"        # 200-300 字说明
applicable_agents: [agent1]   # 哪些 Agent 使用
inputs:                        # 输入规范
  - name: 参数名
    type: string/path/object
    required: true/false
    description: 说明
    example: 示例值
outputs:                       # 输出规范
  format: json/markdown/text
  schema: 输出结构
  example: 输出示例
dependencies:                  # 依赖
  tools: [tool1, tool2]       # 依赖的工具
  knowledge: [kb1]             # 依赖的知识库
  rules: [rule1]               # 受哪些规则约束
process:                       # 核心流程
  steps:                       # 分步说明
    - step: 1
      action: 做什么
      tool: 用什么工具
      check: 如何验证
      on_failure: 失败了怎么办
validation:                    # 验证方式
  method: 如何验证结果
  criteria: 验证标准
fallback:                      # 降级策略
  degrade_to: 降级方案
  when: 什么条件下降级
examples:                      # 使用示例
  - input: 输入
    expected_output: 期望输出
pitfalls:                      # 已知陷阱
  - description: 常见错误
    avoidance: 如何避免
```

### 2.2 核心字段说明

#### process（核心流程）

这是 Skill 最重要也最容易被忽视的部分。它定义了 Skill 的**稳定执行路径**。

**设计原则**：
- 每一步只做一件事
- 每一步指定明确工具
- 每一步有验证方式
- 每一步有失败处理

**示例：代码检索 Skill**
```yaml
process:
  steps:
    - step: 1
      action: 解析检索意图，提取关键字和搜索范围
      tool: 无（纯推理）
      check: 关键字列表非空，范围明确（文件/目录/模块）
      on_failure: 无法确定时，列出可能的意图让用户选择
    
    - step: 2
      action: 执行代码搜索
      tool: search_files(pattern=keywords, file_glob=scope)
      check: 搜索结果非空或明确无匹配
      on_failure: 调整关键字（去掉过细的限定词）后重试 1 次
    
    - step: 3
      action: 筛选和排序结果
      tool: 无（纯推理）
      check: 结果按相关度排序，去除明显无关的结果
      on_failure: 保留前 20 条，标注「可能需要人工筛选」
    
    - step: 4
      action: 读取关键文件确认上下文
      tool: read_file(path, offset, limit)
      check: 读取的文件包含搜索关键字相关代码
      on_failure: 标记该文件为「待人工确认」
    
    - step: 5
      action: 输出检索摘要
      tool: write_file 或直接返回
      check: 输出包含文件路径、行号、相关代码片段、关联说明
      on_failure: 返回已收集的部分结果并标注缺失项
```

#### validation（验证方式）

**三种验证策略**：

| 策略 | 说明 | 适用场景 |
|------|------|---------|
| 自动验证 | 程序化检查输出格式和完整性 | 格式固定、字段明确 |
| 半自动验证 | 程序化检查 + 人工确认关键点 | 输出有主观判断成分 |
| 人工验证 | 完全依赖人工判断 | 创意性输出、策略建议 |

```yaml
validation:
  method: 自动验证
  criteria:
    - 输出文件存在且非空
    - 包含所有必需字段（文件路径、行号、代码片段）
    - 每个搜索结果有相关度说明
    - 结果数量在 5-30 之间（太少=没找到，太多=没筛选）
```

#### fallback（降级策略）

每个 Skill 都应考虑：如果核心工具不可用怎么办？

```yaml
fallback:
  degrade_to: 手动搜索模式
  when: search_files 不可用或超时
  description: 回退到 terminal(grep) 进行基础搜索，精度降低但保证可用
  quality_impact: 搜索结果可能缺少文件类型过滤，需要 Agent 额外筛选
```

---

## 3. Skill 创建流程

### 3.1 五步创建法

```
Step 1: 识别候选
  问：哪件事已经反复做了 3 次以上？哪件事出错过 2 次以上？
  答：提取为一个 Skill 候选

Step 2: 定义契约
  问：输入什么？输出什么？成功标准是什么？
  答：写 inputs + outputs + validation

Step 3: 固化流程
  问：这件事的标准操作步骤是什么？每步用什么工具？
  答：写 process.steps，每步指定 tool + check + on_failure

Step 4: 收集示例
  问：有没有做得好和做得不好的案例？
  答：写 examples (good/bad pair)

Step 5: 记录陷阱
  问：这个 Skill 最容易在什么地方出问题？
  答：写 pitfalls
```

### 3.2 Skill 的文件结构

```
skill-name/
├── SKILL.md              # 主文件
│   ├── YAML frontmatter
│   ├── System Prompt 片段（注入到使用此 Skill 的 Agent）
│   ├── 工作流程
│   └── 输出规范
├── templates/            # 输出模板
│   └── output.md
├── scripts/              # 验证脚本
│   └── validate.py
└── references/           # 参考资料
    ├── examples.md       # 好/不好的输出示例
    └── errors.md         # 已知错误和解决方案
```

### 3.3 SKILL.md 编写规范

#### Frontmatter

```yaml
---
name: code-search
description: "在 AOSP 代码库中检索代码上下文、定位模块、查找参考实现"
version: 1.0.0
applicable_agents: [developer, designer, reviewer]
---
```

#### System Prompt 片段

这是注入到 Agent 上下文中的内容：

```markdown
## 代码检索能力

当需要查找代码时，按以下流程执行：

1. **明确检索目标**：提取 2-5 个关键字
2. **执行搜索**：使用 search_files 搜索
3. **筛选结果**：按相关度排序
4. **确认上下文**：读取关键文件的前后 30 行
5. **输出摘要**：格式见输出规范

搜索技巧：
- 先搜函数名，再搜类名，最后搜关键字
- 先搜当前模块，再搜依赖模块，最后搜全仓库
- 结果超过 50 条时，加限定词缩小范围
```

---

## 4. Skill 设计反模式

| 反模式 | 表现 | 正确做法 |
|--------|------|---------|
| Prompt 包装 | 把一段 Prompt 直接复制进 Skill，没有流程和验证 | Skill 必须有 process.steps |
| 万能 Skill | 一个 Skill 试图处理所有场景 | 单一职责，一个 Skill 做一件事 |
| 无验证 Skill | 只有执行步骤，没有验证方式 | 必须有 validation.criteria |
| 无降级 Skill | 核心工具不可用时直接失败 | 必须有 fallback |
| 无示例 Skill | 期望 Agent 自己理解怎么用 | 至少 2 个 good/bad pair |
| 过度抽象 | Skill 描述太通用，无法直接执行 | 具体到工具调用级别 |

---

## 5. 实战示例：完整 Skill 设计

### 5.1 变更摘要生成 Skill

```yaml
name: change_summarizer
purpose: "分析代码变更，生成结构化的变更摘要"
description: >
  读取 git diff 输出，分析变更内容，生成包含变更概述、影响范围、
  风险评估和测试建议的结构化摘要。供开发 Agent 在提交代码后使用，
  帮助审查 Agent 和 PM Agent 快速理解变更。

applicable_agents: [developer_agent]

inputs:
  - name: diff_content
    type: string
    required: true
    description: git diff 输出
    example: "git diff HEAD~1 的输出"
  - name: context
    type: string
    required: false
    description: 额外上下文（如关联需求 ID）
    example: "REQ-1234: 添加用户认证模块"

outputs:
  format: markdown
  schema:
    sections:
      - 变更概述（1-2 句）
      - 文件变更清单（文件路径 + 变更类型 + 行数）
      - 影响范围分析（影响的模块/功能）
      - 风险评估（高/中/低 + 理由）
      - 测试建议（需要关注的测试点）
  example: |
    ## 变更摘要
    ### 变更概述
    为认证模块添加 JWT token 刷新机制...
    
    ### 文件变更
    | 文件 | 类型 | 行数 |
    |------|------|------|
    | auth/token.py | 新增 | +156 |
    | auth/__init__.py | 修改 | +3 -1 |
    
    ### 影响范围
    - 认证模块（直接）
    - API 网关（间接，token 验证流程变更）
    
    ### 风险评估
    - 中：新增 token 刷新端点，需要确保旧客户端兼容
    
    ### 测试建议
    - token 过期后自动刷新
    - 刷新失败时的降级行为

dependencies:
  tools: [read_file]
  knowledge: []
  rules: [R5: 变更摘要必须关联需求 ID]

process:
  steps:
    - step: 1
      action: 解析 diff 内容，统计修改的文件和行数
      tool: 无（纯文本解析）
      check: 文件列表非空
      on_failure: 如果 diff 为空，输出「无变更」并终止
    
    - step: 2
      action: 分类变更类型（新增/修改/删除/重命名）
      tool: 无（纯推理）
      check: 每个文件有明确的变更类型
      on_failure: 标记无法分类的文件为「待人工确认」
    
    - step: 3
      action: 分析变更的影响范围
      tool: read_file（读取被修改文件所在模块的 __init__.py 或 BUILD 文件）
      check: 影响范围分析引用具体的模块名
      on_failure: 基于文件路径推断模块名（精度降低）
    
    - step: 4
      action: 评估风险等级
      tool: 无（基于规则推理）
      check: 每个风险判断有具体理由
      on_failure: 标注「基于有限信息的初步评估」
    
    - step: 5
      action: 生成结构化摘要并输出
      tool: write_file
      check: 输出包含所有必需章节
      on_failure: 降级为直接返回 markdown 文本

validation:
  method: 自动验证
  criteria:
    - 输出包含「变更概述」「文件变更清单」「影响范围分析」「风险评估」「测试建议」五个章节
    - 每个文件变更包含路径、类型、行数
    - 风险评估每条有具体理由
    - 输出文件存在且非空

fallback:
  degrade_to: 简化摘要
  when: git diff 格式异常或超大（>1000 行变更）
  description: 只输出文件清单和行数统计，不做影响范围分析和风险评估
  quality_impact: 审查 Agent 需要更多时间理解变更

examples:
  - input: "git diff 显示 auth/token.py +156 行新代码"
    expected_output: "变更概述提到 token 刷新机制，风险评估标为中"
  - input: "git diff 显示仅修改了注释"
    expected_output: "变更概述说明为文档更新，风险评估标为低"

pitfalls:
  - description: 对大型 diff（>500 行）的分析过于笼统
    avoidance: 对大型变更，先按文件分组，再对每组独立分析
  - description: 风险评估过于保守（所有变更都标「中」）
    avoidance: 明确风险判定标准：核心模块=高，普通模块=中，文档/注释=低
  - description: 跨模块影响被遗漏
    avoidance: Step 3 中强制读取 BUILD 文件检查依赖关系
```

---

## 6. Skill 成熟度评估

| 等级 | 特征 |
|------|------|
| L1: 基础 | 有 SKILL.md，有基本流程描述 |
| L2: 可用 | + 输入输出定义、验证标准、1 个示例 |
| L3: 可靠 | + 每步有 check/on_failure、降级策略、good+bad 示例 |
| L4: 生产 | + 独立可测试、有评估指标、有版本管理 |
| L5: 自适应 | + 自动收集失败案例、自动更新流程、自动调整验证标准 |

**目标**：元助手创建的 Skill 应至少达到 **L3** 级别。
