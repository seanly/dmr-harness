# dmr-harness 集成场景

> 日期: 2026-04-10
> 关联: [harness-architecture.md](harness-architecture.md)

---

## 场景一览

| 场景 | 触发方式 | Agent 类型 | 执行模式 | 复杂度 |
|------|---------|-----------|---------|-------|
| [1. 沙箱命令执行](#1-沙箱命令执行) | API/CLI | direct | 单步 | 低 |
| [2. Claude 自治修复](#2-claude-自治修复) | API | claude | autonomous | 中 |
| [3. GitLab MR 审查](#3-gitlab-mr-审查流水线) | Webhook | dmr + claude | 编排 | 高 |
| [4. Feishu 触发的任务](#4-feishu-触发的运维任务) | IM | claude | autonomous | 中 |
| [5. 定时安全扫描](#5-定时安全扫描) | Cron | direct + dmr | 编排 | 中 |
| [6. 多项目并行重构](#6-多项目并行重构) | API | claude ×N | 并行 | 高 |

---

## 1. 沙箱命令执行

最简场景：在沙箱中执行一条命令。无 AI，无编排。

```
用户 ─── curl POST /v1/tasks ──> Harness ──> dmr-sandbox ──> 命令
```

### 请求

```bash
curl -X POST http://localhost:9780/v1/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "command": "npm test",
    "template": "test-runner",
    "params": {"project_dir": "/home/user/project-A"}
  }'
```

### 内部流程

```
Harness:
  1. 创建 Task (status: running)
  2. 解析 template "test-runner" → 填充 ${project_dir}
     → read_paths: ["/home/user/project-A", "/usr", "/opt/homebrew"]
     → write_paths: ["/tmp"]
     → network: deny_all, ttl: 30m
  3. POST dmr-sandbox /v1/sessions → token
  4. POST dmr-sandbox /v1/exec {
       command: "cd /home/user/project-A && npm test",
       session_id: token,
       timeout: 300
     }
  5. 收集结果 → 更新 Task (status: completed)
  6. DELETE dmr-sandbox /v1/sessions/{token}
```

### 响应

```jsonc
{
  "task_id": "task_001",
  "status": "completed",
  "result": {
    "exit_code": 0,
    "stdout": "Test Suites: 12 passed\nTests: 47 passed\n",
    "stderr": "",
    "duration_ms": 8234
  }
}
```

---

## 2. Claude 自治修复

Harness 在沙箱中启动 Claude Code，Claude 自主决定修复步骤。

```
用户 ──> Harness ──> dmr-sandbox ──> Claude Code ──> MCP sandbox_exec
                                         │                    │
                                         └──── 自主推理循环 ───┘
```

### 请求

```bash
curl -X POST http://localhost:9780/v1/tasks \
  -d '{
    "prompt": "修复 /home/user/project-A 中的 3 个 TypeScript 类型错误",
    "agent": "claude",
    "template": "code-edit",
    "params": {"project_dir": "/home/user/project-A"}
  }'
```

### 内部流程

```
Harness:
  1. 创建 Task + 单 Assignment (agent=claude, mode=autonomous)

  2. 解析 template "code-edit":
     read_paths:  ["/home/user/project-A", "/usr", "/opt/homebrew"]
     write_paths: ["/home/user/project-A"]
     network: deny_all
     ttl: 1h

  3. POST dmr-sandbox /v1/sessions → token="abc123"

  4. 生成 MCP 配置文件:
     /tmp/harness-task_001-mcp.json:
     {
       "mcpServers": {
         "sandbox": {
           "url": "http://localhost:9784/mcp",
           "headers": {"X-Session-Token": "abc123"}
         }
       }
     }

  5. POST dmr-sandbox /v1/exec/stream {
       command: "claude --print \
         --mcp-config /tmp/harness-task_001-mcp.json \
         --allowedTools 'mcp__sandbox__sandbox_exec' \
         '修复 /home/user/project-A 中的 3 个 TypeScript 类型错误'",
       session_id: "abc123",
       timeout: 3600,
       working_dir: "/home/user/project-A"
     }

  6. 监控 SSE 流:
     ├── event:stdout → Claude: "让我先查看 TypeScript 编译错误..."
     ├── (Claude 内部) MCP sandbox_exec("npx tsc --noEmit") → 3 errors
     ├── (Claude 内部) MCP sandbox_exec("cat src/api.ts") → 读取源码
     ├── (Claude 内部) MCP sandbox_exec("sed -i ...") → 修复类型
     ├── (Claude 内部) MCP sandbox_exec("npx tsc --noEmit") → 0 errors
     └── event:completed → exit_code=0

  7. 收集 Claude 输出 → Task result
  8. DELETE dmr-sandbox /v1/sessions/abc123
```

### SSE 流（用户侧）

```
GET /v1/tasks/task_001/stream

event: assignment_started
data: {"id":"assign_001","agent":"claude","mode":"autonomous"}

event: agent_output
data: {"text":"正在分析 TypeScript 编译错误..."}

event: sandbox_exec
data: {"command":"npx tsc --noEmit","exit_code":1}

event: sandbox_exec
data: {"command":"cat src/api.ts","exit_code":0}

event: sandbox_exec
data: {"command":"sed -i 's/string/number/' src/api.ts","exit_code":0}

event: sandbox_exec
data: {"command":"npx tsc --noEmit","exit_code":0}

event: assignment_completed
data: {"id":"assign_001","exit_code":0,"duration_ms":45000}

event: task_completed
data: {"task_id":"task_001","status":"completed"}
```

---

## 3. GitLab MR 审查流水线

多步编排：GitLab webhook 触发 → 获取 MR → 沙箱内审查 → 发布评论。

```
GitLab Webhook
  │
  ▼
dmr (brain) ─── gitlabPlugin ─── harnessPlugin ─── gitlabPlugin
                 获取 diff        沙箱内审查        发布评论
```

### Workflow 定义

```yaml
# ~/.dmr/harness/workflows/mr-review.yaml
name: mr-review
description: "在沙箱内审查 MR 代码"
params:
  project_dir: {type: string, required: true}
  mr_diff: {type: string, required: true}
  mr_meta: {type: string, required: true}

assignments:
  - name: code-review
    agent: claude
    mode: autonomous
    template: code-readonly
    prompt: |
      你是一个代码审查专家。请审查以下 MR：

      ## MR 信息
      ${mr_meta}

      ## Diff
      ${mr_diff}

      请给出：
      1. 代码质量评估
      2. 潜在 bug
      3. 安全问题
      4. 改进建议

      在沙箱中运行 lint 和测试验证你的发现。

  - name: security-scan
    agent: direct
    template: security-scan
    command: "cd ${project_dir} && npm audit --json"

  - name: generate-comment
    agent: dmr
    mode: orchestrated
    depends_on: [code-review, security-scan]
    template: code-readonly
    prompt: |
      根据以下审查结果生成 GitLab MR 评论：

      ## 代码审查
      ${code-review.output}

      ## 安全扫描
      ${security-scan.output}

      生成简洁的中文审查意见。
```

### 触发流程

```
1. GitLab MR 事件 → Feishu/GitLab Plugin → RunAgent()
2. dmr LLM 推理:
   "这是一个 MR 审查请求，我需要获取 diff 然后提交给 Harness"

3. tool: gitlabGetMrDiff({mr_iid: 42})
   → diff_content

4. tool: gitlabGetMrMeta({mr_iid: 42})
   → {title, branch, author}

5. tool: harnessSubmit({
     workflow: "mr-review",
     params: {
       project_dir: "/home/user/project-A",
       mr_diff: diff_content,
       mr_meta: meta_json
     }
   })
   → task_id

6. tool: harnessStatus({task_id, wait: true})
   → {status: "completed", result: {comment_text: "..."}}

7. tool: gitlabPostComment({comment: result.comment_text})
```

---

## 4. Feishu 触发的运维任务

IM 消息触发安全的运维操作。

```
运维人员（Feishu）: "帮我重启 staging 环境的 API 服务"
  │
  ▼
Feishu Plugin → dmr brain → harness_submit → dmr-sandbox → SSH Plugin
```

### 流程

```
1. Feishu 消息 → dmr brain 推理:
   "用户要重启 staging API，这需要在沙箱里执行 SSH 操作"

2. tool: harnessSubmit({
     prompt: "通过 SSH 重启 staging-api-01 的 API 服务",
     agent: "dmr",
     template: "ops-ssh",             # 允许 SSH 出站网络
     params: {
       target_host: "staging-api-01",
       action: "restart api"
     }
   })

3. Harness 内部:
   ├── Session: {network: filtered(staging-api-01:22), ttl: 10m}
   ├── Agent: dmr (orchestrated)
   │   └── dmr 推理:
   │       ├── tool: sshExec({host: "staging-api-01", command: "systemctl restart api"})
   │       ├── tool: sshExec({host: "staging-api-01", command: "systemctl status api"})
   │       └── 返回: "API 服务已重启，当前状态: active (running)"
   └── Task result: "重启成功"

4. dmr brain 将结果发回 Feishu:
   tool: feishuSendText({text: "✅ staging-api-01 API 服务已重启"})
```

### OPA 策略控制

```rego
# 运维操作需要审批
decision := {"action": "require_approval", "reason": "生产环境操作", "risk": "high"} {
    input.tool == "harnessSubmit"
    input.args.template == "ops-ssh"
}

# staging 自动批准
decision := {"action": "allow", "reason": "staging 环境", "risk": "medium"} {
    input.tool == "harnessSubmit"
    input.args.template == "ops-ssh"
    contains(input.args.params.target_host, "staging")
}
```

---

## 5. 定时安全扫描

Cron 触发定期扫描所有项目。

### Workflow 定义

```yaml
# ~/.dmr/harness/workflows/security-scan-all.yaml
name: security-scan-all
description: "扫描所有活跃项目的安全漏洞"
params:
  projects: {type: list, required: true}

assignments:
  # 为每个项目动态生成 assignment（foreach 展开）
  - name: "scan-${item}"
    foreach: "${projects}"
    agent: direct
    template: security-scan
    command: "cd ${item} && npm audit --json 2>/dev/null || pip-audit --json 2>/dev/null || echo '{}'"
    params:
      project_dir: "${item}"

  - name: aggregate-results
    agent: dmr
    mode: orchestrated
    depends_on_all: true    # 等待所有 scan-* 完成
    template: code-readonly
    prompt: |
      汇总以下安全扫描结果，生成报告：
      ${foreach_outputs}
      标注 critical/high 级别的漏洞。
```

### Cron 配置

```toml
# dmr config.toml
[[cron]]
name = "weekly-security-scan"
schedule = "0 9 * * 1"   # 每周一早9点
enabled = true
tape = "cron:security-scan"
prompt = """
执行每周安全扫描：
1. 获取所有活跃项目目录列表
2. 调用 harnessSubmit 提交 security-scan-all workflow
3. 等待完成并将报告发送到 Feishu 安全频道
"""
```

---

## 6. 多项目并行重构

大规模重构场景：同时在多个项目中执行相同的代码迁移。

### 请求

```bash
curl -X POST http://localhost:9780/v1/tasks \
  -d '{
    "workflow": "batch-refactor",
    "params": {
      "projects": [
        "/home/user/project-A",
        "/home/user/project-B",
        "/home/user/project-C"
      ],
      "refactor_prompt": "将所有 console.log 替换为结构化日志 (winston)",
      "max_parallel": 3
    }
  }'
```

### 编排图

```
Task: batch-refactor
  │
  ├── [parallel, max=3] ─────────────────────────────────┐
  │                                                       │
  │   Assignment: refactor-project-A                      │
  │   Agent: claude (autonomous)                          │
  │   Session: {write: ["/project-A"], network: filtered} │
  │   Prompt: "将所有 console.log 替换为 winston..."      │
  │                                                       │
  │   Assignment: refactor-project-B                      │
  │   Agent: claude (autonomous)                          │
  │   Session: {write: ["/project-B"], network: filtered} │  每个项目独立 Session
  │   Prompt: "将所有 console.log 替换为 winston..."      │  互相无法访问
  │                                                       │
  │   Assignment: refactor-project-C                      │
  │   Agent: claude (autonomous)                          │
  │   Session: {write: ["/project-C"], network: filtered} │
  │   Prompt: "将所有 console.log 替换为 winston..."      │
  │                                                       │
  ├── [after all] ────────────────────────────────────────┘
  │
  │   Assignment: verify-all
  │   Agent: direct
  │   Commands: [
  │     "cd /project-A && npm test",
  │     "cd /project-B && npm test",
  │     "cd /project-C && npm test"
  │   ]
  │
  └── Assignment: summary
      Agent: dmr (orchestrated)
      Prompt: "汇总 3 个项目的重构结果和测试状态"
```

**安全隔离：** 每个项目的 Claude Agent 运行在独立的 Session 中。重构 project-A 的 Agent 无法读写 project-B 的代码，即使它们运行在同一台机器上。这是 OS 级沙箱提供的硬隔离。

---

## 场景对比总结

| 维度 | 场景 1 | 场景 2 | 场景 3 | 场景 4 | 场景 5 | 场景 6 |
|------|--------|--------|--------|--------|--------|--------|
| 触发 | API | API | Webhook | IM | Cron | API |
| Agent 数量 | 0 (direct) | 1 | 3 | 1 | N+1 | N+2 |
| Session 数量 | 1 | 1 | 3 | 1 | N+1 | N+2 |
| 编排模式 | 单步 | 单步 | DAG | 单步 | foreach+DAG | parallel+DAG |
| 网络需求 | deny | deny | mixed | SSH only | CVE DB | npm registry |
| 实现 Phase | Phase 1 | Phase 2 | Phase 4 | Phase 4 | Phase 3 | Phase 3 |
