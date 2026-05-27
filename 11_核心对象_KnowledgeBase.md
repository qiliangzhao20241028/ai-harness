# Knowledge Base 设计方法论

> **何时加载**：需要为 Agent 配置知识源时。
> **前置阅读**：`06_核心对象_Agent.md`

---

## 1. Knowledge Base 的本质

Knowledge Base 解决的是「此刻应该拿什么依据来支撑判断」的问题。关键原则：

> **Knowledge Base 的重点不是「存得多」，而是「取得到、取得准、可追溯」。**

### 1.1 什么情况下需要建设 Knowledge Base

| 信号 | 说明 |
|------|------|
| 文档和规范经常更新 | 不能靠 System Prompt 硬编码 |
| 任务需要引用具体事实 | 不能依赖模型记忆 |
| 不同阶段需要不同知识 | 需要按阶段按需注入 |
| 输出需要来源可追溯 | 审查和审计需要 |
| 错误代价高 | 不能依赖模型脑补 |

### 1.2 Knowledge Base vs System Prompt

| | Knowledge Base | System Prompt |
|---|---------------|---------------|
| 内容 | 动态更新的知识 | 静态的规则和角色 |
| 注入方式 | 按需检索 | 始终加载 |
| 更新频率 | 随时 | 很少 |
| 大小 | 可以很大 | 受缓存边界限制 |

---

## 2. Knowledge Base 设计字段

```yaml
name: ""                      # 知识源名称
source_type: ""               # document / code / faq / case_library / specification
owner: ""                     # 负责人
freshness:                    # 时效性
  last_updated: ""            # 最后更新时间
  update_frequency: ""        # 更新频率 (daily/weekly/monthly)
  stale_after_days: 30        # 超过多少天标记为陈旧
access_scope: ""              # 哪些 Agent 可以访问
retrieval_mode: ""            # search / vector / graph / hybrid
trust_level: ""               # authoritative / verified / reference / unverified
citation_required: true       # 是否要求引用来源
content_description: ""       # 包含什么内容
typical_queries: []           # 典型查询场景
```

---

## 3. 检索策略设计

| 策略 | 说明 | 适合场景 |
|------|------|---------|
| 关键字搜索 | 基于关键词匹配 | 代码检索、API 文档 |
| 向量搜索 | 基于语义相似度 | 需求文档、设计文档 |
| 图谱检索 | 基于关系遍历 | 依赖分析、影响范围 |
| 混合检索 | 多策略组合 | 复杂项目 |

**注入时机**：

```yaml
injection_strategy:
  mode: on_demand            # on_startup / on_phase_change / on_demand
  max_chunks: 5              # 单次注入的最大文档块数
  max_tokens_per_chunk: 500  # 每个文档块的最大 token
  priority:                  # 检索优先级
    - authoritative          # 权威来源优先
    - fresh                  # 新鲜内容优先
    - context_match          # 上下文匹配度优先
```

---

## 4. 反模式

| 反模式 | 正确做法 |
|--------|---------|
| 全文注入 Knowledge Base | 按需检索，不全文注入 |
| 只有检索没有信任等级 | 标注 trust_level，权威和参考区分 |
| 从不更新 | 设定 freshness 检查和更新机制 |
| 所有 Agent 共享同一个 KB | 按阶段按 Agent 配置访问范围 |
