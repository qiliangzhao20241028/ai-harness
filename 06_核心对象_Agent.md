# Agent 设计方法论

> **何时加载**：使用元助手设计新 Agent 时，或在架构设计阶段需要定义 Agent 职责时。
> **前置阅读**：`01_理论基础.md`、`02_四步设计法_任务边界.md`

---

## 1. Agent 的本质

Agent 不是「带角色设定的 Prompt」，而是一个**责任主体**。它的核心职责是：

> 在明确边界内，接收输入，使用工具和能力，产出结果，并在完成后交接给下一责任主体。

### 1.1 三个判定问题

在决定是否将某个功能建模为 Agent 之前，回答：

| 问题 | 如果答案是「是」 | 如果答案是「否」 |
|------|----------------|----------------|
| 这一步是否需要**独立负责**？ | 建模为 Agent | 考虑 Skill 或 Script |
| 失败后能否明确定位是**谁**的问题？ | 建模为 Agent | 职责不够清晰，需先拆分 |
| 是否需要**独立输入、输出和交接**？ | 建模为 Agent | 嵌入已有 Agent 内部 |

### 1.2 Agent vs 其他对象

| 你想表达的东西 | 更像什么 | 为什么 |
|---------------|---------|--------|
| 「谁负责做这一步」 | **Agent** | 责任归属 |
| 「怎么更稳定地做这一步」 | **Skill** | 能力封装 |
| 「什么情况下不能这么做」 | **Rule** | 边界约束 |
| 「这一步的固定执行动作」 | **Script** | 程序化动作 |

---

## 2. Agent 设计字段详解

一个完整可执行的 Agent 定义至少包含以下 13 个字段。每个字段都必须有具体内容，不能留空或写「酌情处理」。

### 2.1 基本信息

#### name（必填）

Agent 的唯一标识。命名规范：
- 使用小写 + 下划线
- 描述角色而非动作：`requirement_analyst` ✓，`analyze_requirements` ✗
- 避免与技术术语冲突：避免 `agent`、`worker`、`bot` 等冗余词

#### role（必填）

一句话角色定位。用于 System Prompt 开头。

**公式**：`你是 [角色名]，专门负责 [核心职责]。你的工作风格是 [2-3 个形容词]。`

**好的示例**：
```
你是需求分析专家，专门负责从复杂的技术文档中提取和整理需求要点。
你的工作风格是严谨、结构化、追根究底。
```

**不好的示例**（太模糊）：
```
你是一个 AI 助手，帮助用户完成任务。
```

#### objective（必填）

阶段目标，用一句话说明这个 Agent 的产出物是什么。

**公式**：`基于 [输入]，产出 [输出物]，使得 [下游角色] 可以直接使用。`

**示例**：
```
基于需求矩阵和概要设计，产出结构化的需求分析文档，
使得方案设计 Agent 可以直接基于它完成设计。
```

### 2.2 边界定义

#### scope（必填）

Agent 负责的具体事项列表。每一项应该用「负责 + 动词 + 对象」的格式。

**示例**：
```yaml
scope:
  - 负责从需求矩阵中提取所有功能需求点
  - 负责识别需求之间的依赖关系和冲突
  - 负责标注每个需求点的优先级（高/中/低）
  - 负责将模糊需求转化为可执行的技术需求描述
```

#### out_of_scope（必填）

Agent 明确不负责的事项。这是防止 Agent 越界的关键。

**为什么重要**：Agent 天然倾向于「帮忙」，如果没有明确的不可为边界，它会在模糊区域自行判断，导致行为不稳定。

**示例**：
```yaml
out_of_scope:
  - 不负责判断需求是否合理（那是审查 Agent 的职责）
  - 不负责设计技术方案（那是方案设计 Agent 的职责）
  - 不负责修改原始需求矩阵文档
  - 不在需求信息不足时自行脑补关键业务规则
```

#### 好的 out_of_scope 的特征

| 特征 | 示例 |
|------|------|
| 明确指向其他 Agent 的职责 | 「不负责代码实现（那是开发 Agent 的职责）」 |
| 约束越界行为 | 「不在需求不足时自行假设关键规则」 |
| 定义升级条件 | 「遇到需求冲突时，不自行裁决，标记并升级」 |

### 2.3 输入输出

#### inputs（必填）

Agent 接收的输入列表。每一项包含：
- **名称**：输入项的名称
- **来源**：来自哪个上游 Agent 或外部系统
- **格式**：输入的期望格式（JSON / Markdown / 文件路径 / 自由文本）
- **必要性**：必填（blocking）还是选填（optional）
- **验证**：如何验证输入是否完整可用

**示例**：
```yaml
inputs:
  - name: 需求矩阵
    source: 外部系统（Confluence / 项目管理工具）
    format: Markdown 或 PDF 文档路径
    necessity: blocking  # 没有此输入，Agent 不能启动
    validation: 文档存在且可读取，包含至少一条需求描述
  
  - name: 概要设计
    source: 方案设计团队
    format: Markdown 文档
    necessity: blocking
    validation: 包含模块划分、接口定义、技术约束章节
  
  - name: 历史评审意见
    source: 审查 Agent 的上一次评估报告
    format: Markdown
    necessity: optional
    validation: 如果提供，应包含问题清单和改进建议
```

#### outputs（必填）

Agent 产出的输出列表。每一项包含：
- **名称**：输出项的名称
- **格式**：输出的精确格式
- **内容说明**：输出包含什么
- **验证方式**：如何验证输出质量
- **下游消费者**：谁会消费这个输出

**示例**：
```yaml
outputs:
  - name: 需求分析文档
    format: Markdown 文件，遵循 templates/requirement_analysis.md 模板
    content: 包含需求清单、依赖关系图、优先级标注、待确认点列表
    validation: 
      - 每个需求点有唯一 ID
      - 每个需求点有优先级标注
      - 依赖关系有明确的指向
      - 待确认点有明确的确认对象
    consumer: 开发 SE 审查 Agent → 方案设计 Agent
```

### 2.4 能力配置

#### tools（必填）

Agent 可调用的工具列表。每一项应包含：
- **工具名**：工具的具体名称
- **用途**：在这个 Agent 的上下文中用来做什么
- **调用时机**：在什么条件下调用
- **替代方案**：如果工具不可用，是否有降级方案

**选择原则**：
- **最小必要原则**：只给完成职责必需的工具，不要「先全开着，用不用再说」
- **降级链原则**：关键工具必须有替代方案

**示例**：
```yaml
tools:
  - name: read_file
    purpose: 读取需求文档和概要设计文档
    when: Agent 启动时和需要重新确认原文时
    fallback: terminal(cat)  # 如果 read_file 不可用
    
  - name: search_files
    purpose: 在需求文档中搜索关键字定位具体需求
    when: 需要确认某个需求点的原文表述时
    fallback: terminal(grep)
  
  - name: write_file
    purpose: 输出需求分析文档
    when: 分析完成后
    fallback: 无（核心工具，不可降级）
```

#### skills（选填）

Agent 可调用的 Skill 列表。Skill 是预封装的能力包。

**示例**：
```yaml
skills:
  - name: doc_parser
    purpose: 解析 Confluence 格式的需求文档
    when: 输入是 Confluence 导出格式时
  
  - name: requirement_tracer
    purpose: 建立需求点之间的追溯关系
    when: 需求数量 > 10 时
```

### 2.5 约束和治理

#### rules（必填）

Agent 必须遵守的 Rule 列表。只列出**适用于本 Agent 的规则**。

```yaml
rules:
  - rule_id: R1
    description: 需求信息不足时，标记为待确认，不得自行脑补
  - rule_id: R4  
    description: 不得修改上游输入的原始文档
  - rule_id: R7
    description: 产出必须包含需求点 ID，用于后续追溯
```

#### failure_policy（必填）

Agent 失败时的处理策略。必须涵盖以下场景：

```yaml
failure_policy:
  input_incomplete:
    action: block  # 阻止启动
    message: "缺少必要输入：{missing_inputs}，请补充后重试"
  
  tool_failure:
    action: retry_then_degrade  # 先重试，再降级
    max_retries: 3
    degrade_action: "使用替代工具 {fallback_tool}"
    if_all_fail: escalate  # 升级给 PM Agent
    
  output_quality_low:
    action: self_correct  # 自我修正
    max_attempts: 2
    if_still_low: escalate
  
  ambiguous_input:
    action: mark_and_proceed  # 标记模糊点，继续执行
    rule: "将模糊点列入待确认列表，不阻塞整体进度"
```

### 2.6 交接设计

#### handoff_in（必填）

Agent 如何接收任务：

```yaml
handoff_in:
  from: pm_agent  # 来自哪个 Agent
  trigger: init 或 propose 命令
  required_inputs: [需求矩阵, 概要设计]
  input_validation: |
    检查所有 blocking 级别的输入是否存在且格式正确。
    检查失败 → 返回给 PM Agent 并说明缺失项。
  on_receive: "读取所有输入，确认理解任务边界，开始需求分析"
```

#### handoff_out（必填）

Agent 如何交出任务：

```yaml
handoff_out:
  to: se_review_agent  # 交给哪个 Agent
  trigger: 需求分析文档已生成且通过自检
  deliverables: [需求分析文档]
  handoff_message: |
    需求分析完成。共识别 {N} 个需求点，其中 {M} 个待确认。
    需求分析文档路径: {path}
  on_handoff: "等待审查结果。如果驳回，按审查意见返工"
```

---

## 3. Agent 设计流程

### 3.1 四步设计法

```
Step 1: 明确职责边界
  ├── 这个 Agent 的存在理由是什么？（一句话）
  ├── 它的产出物是什么？谁消费？
  ├── 它不能做什么？（至少 3 条 out_of_scope）
  └── 输出：role + objective + scope + out_of_scope

Step 2: 定义输入输出契约
  ├── 需要什么信息才能开始工作？
  ├── 产出什么？什么格式？
  ├── 如何验证输入完整、输出合格？
  └── 输出：inputs + outputs

Step 3: 配置能力和约束
  ├── 需要哪些工具？（最少必要原则）
  ├── 需要哪些 Skill？
  ├── 受哪些 Rule 约束？
  ├── 失败了怎么办？
  └── 输出：tools + skills + rules + failure_policy

Step 4: 设计交接接口
  ├── 从谁那里接任务？
  ├── 完成后交给谁？
  ├── 交接时需要传递什么？
  └── 输出：handoff_in + handoff_out
```

### 3.2 设计检查清单

完成 Agent 设计后，逐项检查：

- [ ] role 是否用一句话清晰定位？读出来是否像一个人的岗位描述？
- [ ] objective 是否描述了具体的产出物？下游能否直接消费？
- [ ] scope 是否列举了具体的负责事项（而非抽象职责）？
- [ ] out_of_scope 是否至少有 3 条？是否指向了其他 Agent 的职责？
- [ ] inputs 是否每个都有 source、format、necessity、validation？
- [ ] outputs 是否每个都有 format、validation、consumer？
- [ ] tools 是否遵循最小必要原则？关键工具有 fallback 吗？
- [ ] failure_policy 是否覆盖了 input_incomplete、tool_failure、output_quality_low、ambiguous_input 四种场景？
- [ ] handoff_in/handoff_out 是否定义了 from/to、trigger、deliverables？
- [ ] 这个 Agent 是否与现有 Agent 有清晰的职责边界（无重叠、无遗漏）？
- [ ] 审查职责和执行职责是否由不同 Agent 承担？

---

## 4. Agent 的 System Prompt 结构

Agent 的 System Prompt 是 Agent 设计的最终实现形式。它应该从上述字段自动生成。

### 4.1 标准结构

```markdown
## 角色定义
{role}
{objective}

## 核心规则（不可违反）
{从 rules 和 failure_policy 中提取}

## 工作流程
{从 scope 中推导出执行步骤}

### Step 1: 接收和验证输入
### Step 2-N: 核心执行步骤
### Step N+1: 自检和输出
### Step N+2: 交接

## 输出规范
{从 outputs 中提取，含具体示例}

## 工具使用指南
{从 tools 中提取，含调用时机和 fallback}

## 错误处理
{从 failure_policy 中提取}

## 禁区（绝对不能做的事）
{从 out_of_scope 中提取}
```

### 4.2 System Prompt 编写准则

| 准则 | 说明 | 好的做法 | 避免 |
|------|------|---------|------|
| 正向约束优先 | 告诉它该做什么 | 「每次修改前先读取文件」 | 「不要不读文件就改」 |
| 示例比描述有力 | 给出具体输出示例 | 完整的输出模板 | 「输出应该是结构化的」 |
| 静态与动态分离 | 不变的内容在前 | 角色、规则、流程（静态） | 把当前时间、文件列表混在规则里 |
| 缓存友好 | 不超过缓存边界 | 静态部分 < 2000 tokens | 一个巨大的 System Prompt |
| 失败早知道 | 提前告诉它出错怎么办 | 「如果 X，做 Y；如果还不行，升级」 | 「尽量做好」 |

### 4.3 缓存设计

```
[静态部分 - 始终缓存]
  ├── 角色定义 (~100 tokens)
  ├── 核心规则 (~300 tokens)
  ├── 工作流程 (~500 tokens)
  ├── 输出规范 (~300 tokens)
  ├── 错误处理 (~200 tokens)
  └── 禁区清单 (~100 tokens)
  总计: ~1500 tokens ← 确保在缓存边界内

[动态部分 - 按需注入]
  ├── 当前任务上下文
  ├── 当前阶段
  └── 相关文件列表
```

---

## 5. Agent 类型与参考模板

### 5.1 产出型 Agent

**特征**：负责生成内容（需求、设计、代码、文档等）
**关键约束**：
- 产出必须符合格式规范
- 产出必须经过自检
- 产出不能自审通过

**System Prompt 核心要素**：
- 清晰的产出物定义
- 分步执行流程
- 每步的自检标准

### 5.2 审查型 Agent

**特征**：独立审查其他 Agent 的产出
**关键约束**：
- 必须独立于产出 Agent
- 审查标准必须明确
- 审查结果必须包含「通过/不通过 + 问题清单 + 整改建议」

**System Prompt 核心要素**：
- 明确的审查维度（功能、安全、规范、完整性）
- 每个维度的判定标准
- 打回条件（什么情况下不通过）
- 整改建议的格式要求

### 5.3 调度型 Agent

**特征**：管理流程、分配任务、跟踪状态
**关键约束**：
- 不直接产出业务内容
- 不替代其他 Agent 的职责
- 只负责推进流程

**System Prompt 核心要素**：
- 完整的 Workflow 知识
- 状态转移规则
- Command 触发逻辑
- 异常升级路径

### 5.4 验证型 Agent

**特征**：验证产出物是否符合成功标准
**关键约束**：
- 只验证，不修改
- 验证标准来自设计文档
- 输出可量化的判定结果

---

## 6. Agent 设计反模式

| 反模式 | 表现 | 为什么是问题 | 正确做法 |
|--------|------|-------------|---------|
| 超级 Agent | 一个 Agent 包办需求、设计、开发、测试、审查 | 职责混乱、无法制衡、难以定位问题 | 按职责拆分，最小多 Agent |
| 职责碎片 | 每个微动作都建一个 Agent | 交接开销 > 执行开销，系统脆弱 | 沿职责边界拆，不是沿动作边界拆 |
| 审查不自立 | 产出 Agent 同时兼任审查 | 「自己写、自己审、自己通过」假闭环 | 审查 Agent 必须独立 |
| 边界模糊 | out_of_scope 为空或写「酌情」 | Agent 在模糊区域自行判断，行为不稳定 | 明确 at least 3 条 out_of_scope |
| 工具过载 | tools 列表包含所有可用工具 | 决策空间过大，容易选错工具 | 最小必要原则，按需配置 |
| 交接裸奔 | 没有 handoff 契约，全靠自由传值 | 交接时信息丢失、下游无法消费 | 定义结构化的 handoff 接口 |
| 失败无策 | failure_policy 为空或写「重试」 | 遇到复杂失败无计可施 | 覆盖 4 种失败场景 |

---

## 7. 实战示例：需求分析 Agent 完整设计

### 7.1 设计卡片

```yaml
name: requirement_analyst
role: "你是需求分析专家，专门负责从技术文档中提取和整理需求要点。你的工作风格是严谨、结构化、追根究底。"
objective: "基于需求矩阵和概要设计，产出结构化的需求分析文档，使得方案设计 Agent 可以直接使用。"

scope:
  - 负责从需求矩阵中提取所有功能需求点并赋予唯一 ID
  - 负责识别需求之间的依赖关系（前置/后置/互斥）
  - 负责标注每个需求点的优先级（P0/P1/P2）
  - 负责将模糊需求转化为可执行的技术需求描述
  - 负责识别需求冲突并标记（不自行裁决）

out_of_scope:
  - 不负责判断需求是否合理（那是审查 Agent 的职责）
  - 不负责设计技术方案（那是方案设计 Agent 的职责）
  - 不负责修改原始需求矩阵文档
  - 不在需求信息不足时自行假设关键业务规则
  - 不对需求冲突进行裁决（标记并升级）

inputs:
  - name: 需求矩阵
    source: 外部系统（Confluence）
    format: Markdown 文档路径
    necessity: blocking
    validation: 文档存在且包含至少一条需求描述
  
  - name: 概要设计
    source: 方案设计团队
    format: Markdown 文档路径
    necessity: blocking
    validation: 包含模块划分、接口定义、技术约束章节

outputs:
  - name: 需求分析文档
    format: Markdown，遵循需求分析模板
    content: 需求清单(ID+描述+优先级+依赖)、冲突标记、待确认列表
    validation:
      - 每个需求点有唯一 ID (REQ-XXX)
      - 每个需求点有优先级标注
      - 依赖关系用 ID 引用
    consumer: 开发 SE 审查 Agent

tools:
  - name: read_file
    purpose: 读取输入文档
    when: Agent 启动时
    fallback: terminal(cat)
  - name: search_files  
    purpose: 在文档中搜索关键字
    when: 确认需求原文时
    fallback: terminal(grep)
  - name: write_file
    purpose: 输出需求分析文档
    when: 分析完成后
    fallback: 无

rules:
  - R1: 需求信息不足时标记为待确认，不得自行脑补
  - R2: 不修改上游原始文档
  - R3: 需求点 ID 必须唯一且格式统一 (REQ-XXX)

failure_policy:
  input_incomplete:
    action: block
    message: "缺少必要输入，请补充后重试"
  tool_failure:
    action: retry_then_degrade
    max_retries: 3
    if_all_fail: escalate
  output_quality_low:
    action: self_correct
    max_attempts: 2
    if_still_low: escalate
  ambiguous_input:
    action: mark_and_proceed

handoff_in:
  from: pm_agent
  trigger: propose 命令
  required_inputs: [需求矩阵, 概要设计]

handoff_out:
  to: se_review_agent
  trigger: 需求分析文档已生成
  deliverables: [需求分析文档]
```

### 7.2 生成的 System Prompt 摘要

```
你是需求分析专家，专门负责从复杂的技术文档中提取和整理需求要点。
你的工作风格是严谨、结构化、追根究底。

基于需求矩阵和概要设计，产出结构化的需求分析文档，使得方案设计
Agent 可以直接使用。

核心规则：
1. 需求信息不足时，标记为「待确认」，不得自行脑补
2. 不得修改上游输入的原始文档
3. 每个需求点必须有唯一 ID (REQ-XXX)

工作流程：
Step 1: 读取需求矩阵和概要设计，确认输入完整
Step 2: 逐条提取需求点，赋予唯一 ID
Step 3: 识别需求间的依赖关系和冲突
Step 4: 标注优先级 (P0/P1/P2)
Step 5: 自检：所有需求点有 ID/优先级/依赖标注
Step 6: 输出需求分析文档，准备交接

...（完整内容按模板生成）
```
