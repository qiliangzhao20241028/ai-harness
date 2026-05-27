# Script 设计方法论

> **何时加载**：需要将重复的、固定的操作程序化时。
> **前置阅读**：`07_核心对象_Skill.md`

---

## 1. Script 的本质

Script 是**不应再由模型承担的确定性动作**。它的价值不在智能，而在于**稳定复现**。

### 1.1 Script vs Skill 的决策边界

这是最常被混淆的两个对象。核心决策问题：

| 判断维度 | 用 Script | 用 Skill |
|---------|----------|----------|
| 需要理解上下文吗？ | 不需要 | 需要 |
| 需要判断和决策吗？ | 不需要（步骤固定） | 需要（有分支判断） |
| 需要调用 LLM 吗？ | 不需要 | 需要 |
| 失败后能自动重试吗？ | 可以（纯程序化） | 需要判断重试策略 |
| 典型例子 | 编译、格式化、统计、归档 | 代码检索、需求解读、影响评估 |

**一句话决策**：如果这件事能写成不需要 LLM 调用的纯 Python/Shell 脚本 → Script；如果这件事需要 LLM 的理解、推理或判断 → Skill。

### 1.2 Script 的三大价值

| 价值 | 说明 |
|------|------|
| 确定性 | 相同输入 100% 产生相同输出，不给模型留出错空间 |
| 效率 | 不需要消耗 LLM token，执行速度远快于模型调用 |
| 安全性 | 高风险操作封装后，可以精确控制执行条件和权限 |

---

## 2. Script 设计字段详解

### 2.1 完整字段

```yaml
name: script_name              # 唯一标识
purpose: "执行目的"             # 这个 Script 做什么
trigger: "触发时机"             # 什么时候调用
inputs:                        # 输入参数
  - name: 参数名
    type: string/path/number/boolean
    required: true/false
    default: 默认值
    description: 说明
outputs:                       # 输出
  format: json/text/file
  schema: 输出结构
  exit_codes:                  # 返回码定义
    0: success_description
    1: error_description
    2: error_description
steps:                         # 执行步骤（如果复杂）
  - step: 1
    action: 做什么
    command: 具体命令
    expected: 期望结果
    on_error: 错误处理
dependencies:                  # 依赖
  tools: [required_tools]
  files: [required_files]
  environment: [env_vars]
constraints:                   # 约束
  timeout: 30s
  max_output_size: 1MB
  allowed_directories: [safe_paths]
error_handling:                # 错误处理
  retry:
    max_attempts: 3
    backoff: exponential
    retryable_errors: [timeout, network]
  on_permanent_failure: "行为"
safety_guards:                 # 安全护栏
  - check: 操作前检查
    action: 检查不通过时的行为
examples:                      # 使用示例
  - input: 输入
    command: 完整命令
    expected_output: 期望输出
```

### 2.2 关键字段详解

#### trigger（触发时机）

定义 Script 何时被调用：

| 触发类型 | 说明 | 示例 |
|---------|------|------|
| 状态进入 | 进入某个状态时自动执行 | 进入 COMPILE_IN_PROGRESS → 自动编译 |
| 状态退出 | 离开某个状态时自动执行 | 离开 DEVELOPMENT → 清理临时文件 |
| Agent 请求 | Agent 在流程中显式调用 | 开发 Agent 调用 compile() |
| 定时触发 | 按时间计划执行 | 每小时检查一次磁盘空间 |
| 事件触发 | 特定事件发生时 | 文件变更 → 自动格式化 |

#### exit_codes（返回码）

明确每个返回码的语义，让调用者知道如何处理：

```yaml
exit_codes:
  0: "编译成功，无警告"
  1: "编译失败，有错误信息" → Agent 应读取错误日志并修复
  2: "编译超时" → Agent 应重试或检查死循环
  3: "编译工具不可用" → Agent 应降级到备用编译方法
```

#### error_handling（错误处理）

```yaml
error_handling:
  retry:
    max_attempts: 3
    backoff: exponential  # 1s, 2s, 4s
    retryable_errors: [timeout, network_error, temp_file_locked]
  on_permanent_failure:
    action: return_error_with_context
    include: [exit_code, stderr, execution_time, last_successful_step]
```

---

## 3. Script 的标准化接口

所有 Script 应遵循统一的接口规范，使 Agent 可以一致地调用：

### 3.1 命令行接口

```bash
# 标准调用格式
<script_name> --input <input> --output <output> [options]

# 标准返回
# stdout: JSON 格式的执行结果
# stderr: 错误和警告信息
# exit code: 0=成功, 非0=失败
```

### 3.2 标准输出格式

```json
{
  "success": true,
  "exit_code": 0,
  "execution_time_ms": 1234,
  "output": {
    "result": "具体的执行结果",
    "details": {}
  },
  "warnings": [],
  "errors": []
}
```

### 3.3 Python 函数接口

```python
def script_name(input_param: str, **options) -> dict:
    """
    Script 的简短描述。
    
    Args:
        input_param: 参数说明
    
    Returns:
        dict: {
            "success": bool,
            "output": dict,
            "errors": list[str]
        }
    
    Raises:
        ScriptTimeoutError: 执行超时
        ScriptToolError: 依赖工具不可用
    """
    ...
```

---

## 4. 常见 Script 模式

### 4.1 编译/构建 Script

```yaml
name: compile_target_module
purpose: 编译指定的目标模块
trigger: Agent 在提交代码后调用
inputs:
  - name: target
    type: string
    required: true
    description: 目标模块名
  - name: variant
    type: string
    required: false
    default: userdebug
    description: 构建变体
outputs:
  format: json
  schema:
    success: bool
    target: string
    build_log_path: string
    errors: list[error_summary]
    warnings_count: int
error_handling:
  retry:
    max_attempts: 2
    retryable_errors: [ninja_error, out_of_memory]
  on_permanent_failure:
    action: return_error_with_log
safety_guards:
  - check: target 在白名单内
    action: 拒绝不在白名单内的目标
  - check: 磁盘空间 > 5GB
    action: 警告并询问是否继续
```

### 4.2 数据采集 Script

```yaml
name: collect_change_stats
purpose: 收集代码变更的统计信息
trigger: Agent 完成代码修改后
inputs:
  - name: base_commit
    type: string
    required: true
    description: 基准提交 SHA
outputs:
  format: json
  schema:
    files_changed: int
    lines_added: int
    lines_deleted: int
    modules_affected: list[str]
    file_list: list[{path, change_type, lines_changed}]
```

### 4.3 验证 Script

```yaml
name: validate_output_format
purpose: 验证产出物格式是否符合规范
trigger: Agent 提交产出物后、交接前
inputs:
  - name: output_path
    type: path
    required: true
    description: 产出物文件路径
  - name: schema_path
    type: path
    required: true
    description: 格式规范文件路径
outputs:
  format: json
  schema:
    valid: bool
    violations: list[{field, expected, actual, suggestion}]
```

### 4.4 归档 Script

```yaml
name: archive_task_artifacts
purpose: 收集并归档任务过程产物
trigger: 任务完成、进入归档阶段
inputs:
  - name: task_id
    type: string
    required: true
inputs: ...
outputs:
  format: json
  schema:
    archive_path: string
    files_archived: int
    total_size_mb: float
```

---

## 5. Script 设计反模式

| 反模式 | 表现 | 正确做法 |
|--------|------|---------|
| 模型依赖 Script | Script 内部调用了 LLM | 这种事应该做成 Skill，不是 Script |
| 巨型 Script | 一个 Script 做 5 件不同的事 | 拆分为多个单一职责的 Script |
| 沉默 Script | 失败时不返回任何错误信息 | 使用标准输出格式，包含 errors 字段 |
| 裸 Script | 没有 safety_guards | 每个 Script 至少有一个操作前检查 |
| 硬编码 Script | 路径、参数写死在代码里 | 使用参数化接口 |
| 猜测式 Script | 对结果做「可能成功」的推断 | exit_code 明确，不猜测 |

---

## 6. Script 开发模板

### 6.1 Python 模板

```python
#!/usr/bin/env python3
"""
{script_name}: {purpose}

触发时机: {trigger}
输入: {inputs}
输出: {outputs}
返回码: {exit_codes}
"""

import sys
import json
import time
import argparse
from pathlib import Path

# === 安全配置 ===
ALLOWED_DIRECTORIES = [...]  # 允许操作的目录白名单
MAX_OUTPUT_SIZE = 1_000_000  # 最大输出 1MB
TIMEOUT_SECONDS = 30

# === 安全护栏 ===
def safety_check(args) -> bool:
    """操作前的安全验证。返回 True 表示通过。"""
    # 检查 1: 操作目录在白名单内
    # 检查 2: 磁盘空间充足
    # 检查 3: 不是生产环境
    return True

# === 主逻辑 ===
def execute(args) -> dict:
    """核心执行逻辑。返回标准格式的结果字典。"""
    result = {"success": True, "output": {}, "errors": [], "warnings": []}
    try:
        # Step 1:
        # Step 2:
        # ...
        pass
    except Exception as e:
        result["success"] = False
        result["errors"].append(str(e))
    return result

# === CLI ===
def main():
    parser = argparse.ArgumentParser(description="{purpose}")
    parser.add_argument("--input", required=True, help="输入路径")
    parser.add_argument("--output", default=None, help="输出路径")
    parser.add_argument("--verbose", "-v", action="store_true")
    args = parser.parse_args()
    
    if not safety_check(args):
        print(json.dumps({"success": False, "errors": ["安全检查未通过"]}))
        sys.exit(1)
    
    start = time.time()
    result = execute(args)
    result["execution_time_ms"] = int((time.time() - start) * 1000)
    
    if args.output:
        Path(args.output).write_text(json.dumps(result, indent=2, ensure_ascii=False))
    
    print(json.dumps(result, indent=2, ensure_ascii=False))
    sys.exit(0 if result["success"] else 1)

if __name__ == "__main__":
    main()
```
