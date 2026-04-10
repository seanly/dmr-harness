# dmr-harness 架构设计（初版）

> 版本: 0.1.0 draft
> 日期: 2026-04-10

---

## 1. 定位：Harness 是什么

### 1.1 一句话定义

**dmr-harness 是 AI Agent 的执行编排中心**——接收任务，为每个 Agent 划定安全边界，在沙箱内启动 Agent，监控执行过程，收集结果。

### 1.2 在 DMR 生态中的位置

```
                         ┌─────────────────────────┐
                         │     dmr-portal           │
                         │     (Fleet Manager)      │
                         │     管理 Agent 容器集群   │
                         └────────────┬──────────────┘
                                      │ 可选：容器级管理
                                      ▼
┌───────────┐         ┌────────────────────────────────┐         ┌───────────┐
│  触发源    │         │         dmr-harness             │         │  dmr-web  │
│           │ ──────> │         (编排中心)               │ <────── │  (前端)   │
│ Webhook   │  Task   │                                  │  状态    │           │
│ API       │         │  ┌────────┐ ┌────────┐ ┌──────┐ │         └───────────┘
│ CLI       │         │  │TaskMgr │ │Session │ │Agent │ │
│ Cron      │         │  │任务管理│ │Mgr    │ │Mgr   │ │
│ Feishu    │         │  └───┬────┘ └───┬────┘ └──┬───┘ │
│ GitLab MR │         │      │          │         │     │
└───────────┘         └──────┼──────────┼─────────┼─────┘
                             │          │         │
              ┌──────────────┘          │         └──────────────┐
              ▼                         ▼                        ▼
  ┌─────────────────┐      ┌──────────────────┐     ┌─────────────────┐
  │   dmr-sandbox    │      │    dmr (core)     │     │  External Agent │
  │   (沙箱执行)     │      │    (AI 大脑)      │     │  Claude Code    │
  │                  │      │                   │     │  Gemini CLI     │
  │  Session API     │      │  Plugin System    │     │  Lenos          │
  │  Exec API        │      │  LLM + Tools      │     │  (via ACP)      │
  │  MCP Endpoint    │      │  OPA + Tape       │     │                 │
  └─────────────────┘      └───────────────────┘     └─────────────────┘
```

### 1.3 核心价值

| 没有 Harness | 有 Harness |
|-------------|-----------|
| 手动创建 sandbox session | 声明式任务描述，自动创建 session |
| 手动启动 agent 进程 | 自动选择 agent 类型并启动 |
| 手动监控执行 | 实时 violation 监控 + 自动熔断 |
| 单 agent 单任务 | 多 agent 并行 + 编排模式 |
| 结果散落在 stdout | 统一结果收集 + Tape 审计 |
| 权限手动配置 | 基于任务类型的权限模板 |

### 1.4 不是什么

- **不是 LLM**——Harness 不做推理，AI 决策由 dmr core 或外部 Agent 完成
- **不是 Sandbox**——隔离执行委托给 dmr-sandbox
- **不是 Portal**——不管理 Docker 容器，专注 OS 级沙箱编排
- **不是 Plugin**——是独立服务，通过 API 与 dmr core 和 dmr-sandbox 交互

---

## 2. 核心概念模型

### 2.1 四个核心实体

```
Task ──1:N──> Assignment ──1:1──> Session (sandbox)
                  │
                  └──1:1──> Agent (执行者)
```

| 实体 | 说明 | 生命周期 |
|------|------|----------|
| **Task** | 一个完整的工作单元（如"修复 project-A 的 3 个 bug"） | 用户创建 → 完成/失败/超时 |
| **Assignment** | Task 拆分后的子任务，分配给一个 Agent | Task 规划时创建 → Agent 执行完成 |
| **Session** | dmr-sandbox 的权限边界（路径、网络、资源、TTL） | Assignment 开始时创建 → 结束时销毁 |
| **Agent** | 实际执行工作的 AI 进程（dmr/claude/gemini） | Assignment 开始时启动 → 完成时退出 |

### 2.2 实体关系示例

```
Task: "修复 project-A 的 lint 错误并更新文档"
  │
  ├── Assignment-1: "修复 lint 错误"
  │   ├── Session: {write: ["/project-A/src"], network: deny_all}
  │   └── Agent: dmr (subagent, model=claude-sonnet)
  │
  ├── Assignment-2: "更新 API 文档"
  │   ├── Session: {write: ["/project-A/docs"], read: ["/project-A/src"]}
  │   └── Agent: dmr (subagent, model=claude-haiku)
  │
  └── Assignment-3: "运行测试验证"
      ├── Session: {write: [], read: ["/project-A"], network: filtered(npmjs.org)}
      └── Agent: direct-exec (非 AI，直接执行 npm test)

依赖: Assignment-3 依赖 Assignment-1 完成
并行: Assignment-1 和 Assignment-2 可并行
```

### 2.3 状态机

```
Task:
  pending → planning → running → [completed | failed | timeout | cancelled]

Assignment:
  pending → waiting_deps → creating_session → running → [completed | failed | timeout | cancelled]

Session:
  creating → active → [expired | revoked]

Agent:
  starting → running → [completed | failed | killed]
```

---

## 3. 组件设计

### 3.1 组件总览

```
dmr-harness
├── api/              # HTTP API 服务器
│   ├── server.go     # chi router, 中间件
│   ├── task.go       # Task CRUD + 触发
│   ├── status.go     # 状态查询 + SSE 推送
│   └── webhook.go    # 外部 webhook 接入
│
├── core/
│   ├── task.go       # Task 状态机 + 持久化
│   ├── assignment.go # Assignment 生命周期
│   ├── planner.go    # Task → Assignment 拆分（可选 LLM 辅助）
│   └── scheduler.go  # Assignment 调度（依赖解析、并发控制）
│
├── session/
│   ├── manager.go    # Session 生命周期管理
│   ├── template.go   # 权限模板（预定义 Session 配置）
│   └── policy.go     # 权限计算（模板 + Task 覆盖 + mandatory deny）
│
├── agent/
│   ├── manager.go    # Agent 进程管理（启动/监控/停止）
│   ├── dmr.go        # dmr core 集成（Plugin RPC / CLI）
│   ├── acp.go        # ACP 协议集成（Claude Code / Gemini）
│   ├── direct.go     # 直接命令执行（非 AI）
│   └── monitor.go    # 执行监控（violation stream, 超时, 熔断）
│
├── sandbox/
│   ├── client.go     # dmr-sandbox Admin API 客户端
│   └── mcp.go        # MCP token 传递
│
├── store/
│   ├── store.go      # 存储接口
│   └── sqlite.go     # SQLite 实现
│
├── config/
│   └── config.go     # TOML 配置加载
│
└── cmd/
    └── dmr-harness/
        └── main.go   # 入口
```

### 3.2 Session Manager

Session Manager 是 Harness 与 dmr-sandbox 之间的桥梁。

```go
type SessionManager struct {
    sandboxClient *sandbox.Client    // dmr-sandbox Admin API 客户端
    templates     map[string]Template // 权限模板
    active        map[string]*Session // 活跃 session
}

// 从模板创建 Session
func (sm *SessionManager) Create(ctx context.Context, opts SessionOpts) (*Session, error)

// 销毁 Session（回收权限）
func (sm *SessionManager) Destroy(ctx context.Context, token string) error

// 检查 Session 健康状态
func (sm *SessionManager) HealthCheck(ctx context.Context, token string) error
```

**权限模板**——预定义常见场景的权限配置：

```toml
# ~/.dmr/harness/templates.toml

[templates.code-readonly]
description = "只读代码审查"
read_paths_pattern = ["${project_dir}"]
write_paths = []
network_mode = "deny_all"
ttl = "30m"
max_memory_mb = 512

[templates.code-edit]
description = "代码编辑（读写项目目录）"
read_paths_pattern = ["${project_dir}", "/usr", "/opt/homebrew"]
write_paths_pattern = ["${project_dir}"]
network_mode = "deny_all"
ttl = "1h"
max_memory_mb = 1024

[templates.code-with-deps]
description = "代码编辑 + 依赖安装"
read_paths_pattern = ["${project_dir}", "/usr", "/opt/homebrew"]
write_paths_pattern = ["${project_dir}"]
network_mode = "filtered"
allowed_domains = ["registry.npmjs.org", "pypi.org", "proxy.golang.org", "crates.io"]
ttl = "1h"
max_memory_mb = 2048

[templates.test-runner]
description = "测试运行（只读 + 临时写入）"
read_paths_pattern = ["${project_dir}", "/usr", "/opt/homebrew"]
write_paths_pattern = ["/tmp"]
network_mode = "deny_all"
ttl = "30m"

[templates.security-scan]
description = "安全扫描（只读 + 有限网络）"
read_paths_pattern = ["${project_dir}"]
write_paths = []
network_mode = "filtered"
allowed_domains = ["cve.mitre.org", "nvd.nist.gov", "osv.dev"]
ttl = "15m"
```

模板中的 `${project_dir}` 等变量在创建 Session 时由 Task 参数填充。

### 3.3 Agent Manager

Agent Manager 负责启动和监控 Agent 进程。

```go
type AgentManager struct {
    dmrPath    string              // dmr 二进制路径
    acpClients map[string]*ACPConn // ACP 连接池
}

// 支持的 Agent 类型
type AgentType string
const (
    AgentDMR       AgentType = "dmr"        // dmr core（本地 subagent）
    AgentClaude    AgentType = "claude"      // Claude Code（via ACP stdio）
    AgentGemini    AgentType = "gemini"      // Gemini CLI（via ACP tcp）
    AgentDirect    AgentType = "direct"      // 直接命令执行（非 AI）
    AgentCustom    AgentType = "custom"      // 自定义 Agent（via ACP）
)
```

**三种执行模式：**

| 模式 | Agent 类型 | 执行方式 | 适用场景 |
|------|-----------|---------|---------|
| **Orchestrated** | dmr / claude / gemini | Harness 逐步调用 `exec`，Agent 在 Harness 内推理 | Harness 可控的编排任务 |
| **Autonomous** | claude / gemini / custom | Harness 启动 Agent 进程，Agent 通过 MCP 自主操作 | 复杂自适应任务 |
| **Direct** | direct | Harness 直接调用 `exec` 执行命令，无 AI | 确定性步骤（测试、构建、部署） |

### 3.4 Task Planner

Planner 将 Task 拆分为 Assignment。支持两种模式：

**声明式（YAML Workflow）**——用户预定义步骤：

```yaml
# workflows/fix-and-test.yaml
name: fix-and-test
description: "修复代码问题并验证"
params:
  project_dir:
    type: string
    required: true
  issue:
    type: string
    required: true

assignments:
  - name: fix-code
    agent: claude
    mode: autonomous
    template: code-edit
    prompt: "修复以下问题: ${issue}"
    params:
      project_dir: "${project_dir}"

  - name: run-tests
    agent: direct
    template: test-runner
    depends_on: [fix-code]
    command: "cd ${project_dir} && npm test"

  - name: lint-check
    agent: direct
    template: test-runner
    depends_on: [fix-code]
    command: "cd ${project_dir} && npm run lint"
```

**自动规划（LLM 辅助）**——Harness 调用 dmr core 分析任务，生成 Assignment 列表：

```
用户输入: "修复 project-A 的 3 个 lint 错误并确保测试通过"
    │
    ▼  Planner 调用 LLM
    │
自动生成:
  Assignment-1: {agent: claude, template: code-edit, prompt: "修复 lint 错误"}
  Assignment-2: {agent: direct, template: test-runner, command: "npm test", depends_on: [1]}
  Assignment-3: {agent: direct, template: test-runner, command: "npm run lint", depends_on: [1]}
```

### 3.5 Scheduler

Scheduler 负责 Assignment 的执行调度：

```
          ┌── Assignment DAG ──┐
          │                    │
          │   fix-code         │
          │   /        \       │
          │  v          v      │
          │ run-tests  lint    │
          │  \          /      │
          │   v        v       │
          │   report-result    │
          │                    │
          └────────────────────┘

调度规则:
1. 无依赖的 Assignment 立即启动
2. 有依赖的 Assignment 等待前置完成
3. 并发上限由配置控制（默认 max_concurrent = 3）
4. 失败策略: fail-fast（默认）/ continue / retry
```

### 3.6 Monitor

Monitor 实时监控所有运行中的 Agent：

```go
type Monitor struct {
    sandboxClient *sandbox.Client
    alerts        chan Alert
}

type Alert struct {
    AssignmentID string
    Type         AlertType  // ViolationDetected | Timeout | ResourceExhausted | AgentError
    Severity     string     // info | warning | error | critical
    Detail       string
    Action       Action     // Log | Warn | Kill
}
```

**熔断规则：**

| 事件 | 默认动作 | 说明 |
|------|---------|------|
| FILESYSTEM violation (读取 ~/.ssh) | Kill | 可能被 prompt 注入 |
| NETWORK violation (连接未知域) | Warn | 记录但不终止 |
| 执行超时 (>TTL) | Kill | Session 自动过期 |
| 内存超限 | Kill | cgroup OOM |
| 连续 3 次 exec 失败 | Kill | Agent 可能陷入循环 |

---

## 4. 与 dmr 生态的集成

### 4.1 与 dmr-sandbox 的集成

Harness 是 dmr-sandbox 的 **primary consumer**。所有命令执行都通过 sandbox Admin API：

```
Harness                              dmr-sandbox
  │                                       │
  │── GET  /v1/health ──────────────────>│  启动时检查
  │── GET  /v1/toolset ─────────────────>│  了解可用工具
  │── POST /v1/sessions ────────────────>│  创建权限边界
  │── POST /v1/exec ────────────────────>│  执行命令（可多次）
  │── POST /v1/exec/stream ─────────────>│  流式执行（监控）
  │── GET  /v1/violations ──────────────>│  查询违规
  │── DELETE /v1/sessions/{token} ──────>│  回收权限
```

### 4.2 与 dmr core 的集成

两种集成方式，按场景选择：

**方式 A: Harness 作为 dmr 的 Plugin（推荐）**

```
dmr (brain mode)
├── harness plugin（内置）
│   ├── RegisterTools: harness_submit, harness_status
│   └── HostClientSetter: 用于 RunAgent 回调
└── 其他 plugins（gitlab, feishu, ...）
```

dmr 用户直接通过 tool 调用 Harness：

```
LLM: "我需要修复这个项目的 bug，启动一个沙箱 agent 来处理"
  → tool_call: harness_submit({
      workflow: "fix-and-test",
      params: {project_dir: "/project-A", issue: "lint errors"}
    })
  → Harness 创建 Task，调度 Assignments，返回 task_id
  → tool_call: harness_status({task_id: "task_001"})
  → 返回进度和结果
```

**方式 B: Harness 独立运行，dmr 作为 Agent Backend**

```
dmr-harness（独立服务）
├── 接收 Task（API / webhook / CLI）
├── 调用 dmr-sandbox 创建 Session
└── 启动 dmr 进程作为 Agent（或 Claude Code / Gemini）
```

Harness 启动 dmr 子进程：

```bash
dmr run \
  --tape "harness:task_001:assign_1" \
  --config /tmp/harness-agent.toml \
  "修复 /project-A 中的 lint 错误"
```

### 4.3 与 dmr Plugins 的关系

Harness 不直接加载 dmr plugins，但通过 dmr core 间接使用它们：

```
用户 → Feishu 消息 "帮我修复 MR !42 的 lint 问题"
  │
  ▼ Feishu Plugin → RunAgent()
  │
  ▼ dmr core (brain mode)
  │
  ▼ LLM 推理: "需要先看 MR diff，再在沙箱里修复"
  │
  ├── tool: gitlabGetMrDiff({mr_iid: 42})     ← GitLab Plugin
  │   返回: diff 内容
  │
  ├── tool: harness_submit({                   ← Harness Plugin
  │     workflow: "fix-and-test",
  │     params: {project_dir: "/project-A", issue: "lint错误..."}
  │   })
  │   │
  │   └── Harness 内部:
  │       ├── Session: {write: ["/project-A/src"]}
  │       ├── Agent: claude (autonomous)
  │       └── 沙箱内: claude 修复代码 → npm test → npm lint
  │
  ├── tool: harness_status({task_id: ...})     ← Harness Plugin
  │   返回: "3 个 lint 错误已修复，测试全部通过"
  │
  └── tool: gitlabPostComment({comment: ...})  ← GitLab Plugin
      发布修复结果到 MR
```

### 4.4 与 ACP 协议的集成

Harness 的 `agent/acp.go` 复用 dmr 已设计的 ACP 协议连接外部 Agent：

| Agent | Transport | 启动方式 |
|-------|-----------|---------|
| Claude Code | stdio | `Harness → exec(sandbox) → claude --agent --mcp-url ...` |
| Gemini CLI | tcp | `Harness → exec(sandbox) → gemini-cli connect tcp://...` |
| Lenos | unix | `Harness → connect unix:///tmp/lenos.sock` |
| 自定义 Agent | stdio/tcp/unix | 按 ACP 规范实现 |

**关键：ACP Agent 运行在 sandbox 内**。Harness 先创建 Session，再在沙箱内启动 Agent 进程。Agent 的所有文件系统/网络操作都受 Session 权限约束。

---

## 5. API 设计

### 5.1 Harness API（HTTP）

```
dmr-harness API
├── POST   /v1/tasks                    ← 提交任务
├── GET    /v1/tasks                    ← 列举任务
├── GET    /v1/tasks/{id}               ← 查询任务状态
├── GET    /v1/tasks/{id}/stream        ← SSE 实时状态流
├── POST   /v1/tasks/{id}/cancel        ← 取消任务
├── GET    /v1/tasks/{id}/assignments   ← 查询子任务
├── GET    /v1/tasks/{id}/result        ← 获取最终结果
│
├── POST   /v1/workflows                ← 注册 Workflow
├── GET    /v1/workflows                ← 列举 Workflow
├── GET    /v1/workflows/{name}         ← 查询 Workflow 定义
│
├── GET    /v1/templates                ← 列举权限模板
├── GET    /v1/agents                   ← 列举可用 Agent 类型
├── GET    /v1/health                   ← 健康检查
└── GET    /v1/metrics                  ← Prometheus 指标
```

### 5.2 核心端点

#### 提交任务

**POST /v1/tasks**

```jsonc
// Request — 方式 A: 使用预定义 Workflow
{
  "workflow": "fix-and-test",
  "params": {
    "project_dir": "/home/user/project-A",
    "issue": "修复 src/foo.ts 第 42 行的类型错误"
  },
  "priority": "normal",               // "low" | "normal" | "high"
  "callback_url": "https://..."       // 可选，完成时回调
}

// Request — 方式 B: 直接描述（LLM 自动规划）
{
  "prompt": "修复 /home/user/project-A 的 3 个 lint 错误，确保测试通过",
  "agent": "claude",                   // 可选，指定 Agent 类型
  "template": "code-with-deps",        // 可选，指定权限模板
  "params": {
    "project_dir": "/home/user/project-A"
  }
}

// Request — 方式 C: 单步直接执行
{
  "command": "npm test",
  "working_dir": "/home/user/project-A",
  "template": "test-runner",
  "params": {
    "project_dir": "/home/user/project-A"
  }
}
```

```jsonc
// Response 202 Accepted
{
  "task_id": "task_20260410_001",
  "status": "planning",
  "assignments": [],                   // 规划完成后填充
  "created_at": "2026-04-10T10:00:00Z"
}
```

#### 查询任务状态

**GET /v1/tasks/{id}**

```jsonc
// Response 200 OK
{
  "task_id": "task_20260410_001",
  "status": "running",
  "prompt": "修复 lint 错误...",
  "assignments": [
    {
      "id": "assign_001",
      "name": "fix-code",
      "status": "running",
      "agent": "claude",
      "mode": "autonomous",
      "session_token": "a1b2c3...",    // sandbox session
      "started_at": "2026-04-10T10:00:05Z",
      "progress": {
        "exec_count": 3,
        "last_command": "npm run lint",
        "violations": 0
      }
    },
    {
      "id": "assign_002",
      "name": "run-tests",
      "status": "waiting_deps",
      "depends_on": ["assign_001"]
    }
  ],
  "created_at": "2026-04-10T10:00:00Z",
  "updated_at": "2026-04-10T10:00:15Z"
}
```

#### 实时状态流

**GET /v1/tasks/{id}/stream**

```
event: assignment_started
data: {"assignment_id": "assign_001", "agent": "claude", "session_token": "a1b2..."}

event: exec
data: {"assignment_id": "assign_001", "command": "npm run lint", "exit_code": 1}

event: exec
data: {"assignment_id": "assign_001", "command": "sed -i ...", "exit_code": 0}

event: violation
data: {"assignment_id": "assign_001", "type": "FILESYSTEM", "path": "~/.ssh/id_rsa", "action": "blocked"}

event: assignment_completed
data: {"assignment_id": "assign_001", "exit_code": 0, "duration_ms": 15234}

event: assignment_started
data: {"assignment_id": "assign_002", "agent": "direct", "command": "npm test"}

event: task_completed
data: {"task_id": "task_001", "status": "completed", "duration_ms": 23456}
```

### 5.3 作为 dmr Plugin 时的 Tool 定义

```go
// harness_submit — 提交任务给 Harness
{
    Name: "harness_submit",
    Description: "提交任务给 Harness 编排执行（在沙箱中运行 Agent）",
    Parameters: {
        "workflow":    {Type: "string",  Description: "Workflow 名称（可选）"},
        "prompt":      {Type: "string",  Description: "任务描述（与 workflow 二选一）"},
        "agent":       {Type: "string",  Description: "Agent 类型: dmr/claude/gemini/direct"},
        "template":    {Type: "string",  Description: "权限模板名称"},
        "project_dir": {Type: "string",  Description: "项目目录路径"},
        "params":      {Type: "object",  Description: "附加参数"},
    },
}

// harness_status — 查询任务状态
{
    Name: "harness_status",
    Description: "查询 Harness 任务执行状态和结果",
    Parameters: {
        "task_id": {Type: "string", Required: true},
        "wait":    {Type: "boolean", Description: "是否等待完成（默认 false）"},
    },
}

// harness_cancel — 取消任务
{
    Name: "harness_cancel",
    Description: "取消正在执行的 Harness 任务",
    Parameters: {
        "task_id": {Type: "string", Required: true},
        "reason":  {Type: "string", Description: "取消原因"},
    },
}
```

---

## 6. 执行流程详解

### 6.1 完整生命周期

```
用户/系统                 Harness                    dmr-sandbox              Agent
  │                        │                            │                      │
  │  POST /v1/tasks        │                            │                      │
  │  {prompt, template}    │                            │                      │
  │───────────────────────>│                            │                      │
  │                        │                            │                      │
  │  202 {task_id}         │ ① Plan                    │                      │
  │<───────────────────────│   解析 prompt              │                      │
  │                        │   选择 workflow/agent      │                      │
  │                        │   生成 assignments         │                      │
  │                        │                            │                      │
  │                        │ ② Create Session           │                      │
  │                        │   填充模板变量             │                      │
  │                        │   POST /v1/sessions        │                      │
  │                        │──────────────────────────>│                      │
  │                        │   {token, expires_at}      │                      │
  │                        │<──────────────────────────│                      │
  │                        │                            │                      │
  │                        │ ③ Start Agent              │                      │
  │                        │   POST /v1/exec            │                      │
  │                        │   {command: "claude ...",   │                      │
  │                        │    session_id: token}       │                      │
  │                        │──────────────────────────>│  启动 Agent 进程     │
  │                        │                            │─────────────────────>│
  │                        │                            │                      │
  │                        │ ④ Monitor                  │                      │
  │  GET /v1/tasks/stream  │   SSE violations stream    │  Agent 自主操作      │
  │───────────────────────>│<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │  MCP sandbox_exec ──>│
  │  event: exec           │                            │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─│
  │  event: exec           │   检查 violations          │                      │
  │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│   检查超时                │                      │
  │                        │   检查熔断规则             │                      │
  │                        │                            │  Agent 完成           │
  │                        │                            │<─────────────────────│
  │                        │  ⑤ Collect Result         │                      │
  │                        │   读取 exec response       │                      │
  │                        │<──────────────────────────│                      │
  │                        │                            │                      │
  │                        │ ⑥ Schedule Next            │                      │
  │                        │   检查依赖图              │                      │
  │                        │   启动下一个 Assignment    │                      │
  │                        │                            │                      │
  │                        │ ⑦ Cleanup                  │                      │
  │  event: task_completed │   DELETE /v1/sessions      │                      │
  │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│──────────────────────────>│                      │
  │                        │   记录 Tape               │                      │
  │  GET /v1/tasks/result  │   回调 callback_url        │                      │
  │───────────────────────>│                            │                      │
  │  {status, output, ...} │                            │                      │
  │<───────────────────────│                            │                      │
```

### 6.2 Managed Agent 模式（Autonomous）

这是实现 "Claude managed agent" 的核心流程：

```
Harness:
  ① 创建 sandbox session
     POST /v1/sessions → token="abc123"

  ② 在沙箱内启动 Claude Code
     POST /v1/exec/stream {
       command: "claude \
         --print \
         --mcp-config /tmp/mcp-config.json \
         --allowedTools 'mcp__sandbox__sandbox_exec' \
         '修复 /project-A 的 lint 错误'",
       session_id: "abc123",
       timeout: 1800,
       working_dir: "/project-A"
     }

  ③ MCP 配置（Harness 生成，传入沙箱）
     /tmp/mcp-config.json:
     {
       "mcpServers": {
         "sandbox": {
           "url": "http://localhost:9784/mcp",
           "headers": {"X-Session-Token": "abc123"}
         }
       }
     }

  ④ Claude Code 运行在沙箱内:
     - 自主推理: "先看 lint 输出"
     - → MCP sandbox_exec("npm run lint")
     - ← 3 errors in src/foo.ts
     - 自主推理: "修复 foo.ts"
     - → MCP sandbox_exec("sed -i ...")
     - 自主推理: "验证修复"
     - → MCP sandbox_exec("npm run lint")
     - ← 0 errors
     - 输出: "已修复 3 个 lint 错误"

  ⑤ Harness 通过 SSE 实时监控:
     - 每个 sandbox_exec 调用都被记录
     - violation 事件实时推送
     - 可随时 cancel task → kill agent + revoke session
```

### 6.3 多 Agent 并行编排

```
Task: "全面审查 project-A"
  │
  ├── [parallel] ─────────────────────────────────┐
  │   Assignment: code-review                      │   Assignment: security-scan
  │   Agent: claude (autonomous)                   │   Agent: direct
  │   Session: {read: ["/project-A"]}              │   Session: {read: ["/project-A"],
  │   Prompt: "审查代码质量"                        │             network: filtered(osv.dev)}
  │                                                │   Command: "npm audit"
  ├── [parallel] ─────────────────────────────────┤
  │   Assignment: doc-check                        │
  │   Agent: dmr (orchestrated)                    │
  │   Session: {read: ["/project-A"]}              │
  │   Prompt: "检查文档完整性"                      │
  │                                                │
  └── [after all] ────────────────────────────────┘
      Assignment: generate-report
      Agent: dmr (orchestrated)
      Input: 上述 3 个 assignment 的结果
      Prompt: "汇总审查结果生成报告"
      Session: {write: ["/project-A/docs/review.md"]}
```

---

## 7. 配置模型

```toml
# ~/.dmr/harness/config.toml

version = "1.0"

[server]
listen = "127.0.0.1:9780"             # Harness API 监听地址
# unix_socket = "~/.dmr/harness/harness.sock"  # 或 Unix socket

[sandbox]
address = ""                            # 空 = 自动检测 ~/.dmr/sandbox/daemon.sock
health_check_interval = "30s"

[scheduler]
max_concurrent_tasks = 5                # 最大并行 Task 数
max_concurrent_assignments = 10         # 最大并行 Assignment 数
default_timeout = "30m"                 # 默认 Task 超时

[planner]
mode = "declarative"                    # "declarative" | "auto" | "hybrid"
# auto 模式需要 LLM 配置
# llm_model = "claude-sonnet-4-6"
# llm_api_key_env = "ANTHROPIC_API_KEY"

[monitor]
violation_action = "warn"               # "log" | "warn" | "kill"
filesystem_critical_paths = ["~/.ssh", "~/.gnupg", "~/.aws"]
max_consecutive_failures = 3            # 连续失败熔断阈值

[store]
backend = "sqlite"
path = "~/.dmr/harness/harness.db"

[agents.dmr]
enabled = true
binary = "dmr"
default_model = "claude-sonnet-4-6"

[agents.claude]
enabled = true
binary = "claude"
default_args = ["--print", "--dangerously-skip-permissions"]

[agents.gemini]
enabled = false
transport = "tcp://localhost:9800"

# 权限模板文件
templates_path = "~/.dmr/harness/templates.toml"
# Workflow 定义目录
workflows_path = "~/.dmr/harness/workflows/"
```

---

## 8. 与 dmr Plugin 系统对齐

### 8.1 作为 dmr Plugin 的实现

Harness 可以打包为 dmr 外部 plugin，遵循 HashiCorp go-plugin 协议：

```go
// cmd/dmr-plugin-harness/main.go
package main

import (
    goplugin "github.com/hashicorp/go-plugin"
    "github.com/seanly/dmr/pkg/plugin/proto"
)

func main() {
    impl := NewHarnessPlugin()
    goplugin.Serve(&goplugin.ServeConfig{
        HandshakeConfig: proto.Handshake,
        Plugins: map[string]goplugin.Plugin{
            "dmr-plugin": &proto.DMRPlugin{Impl: impl},
        },
    })
}
```

**ProvideTools** 返回：

| Tool | 类型 | 说明 |
|------|------|------|
| `harnessSubmit` | Write | 提交任务到 Harness |
| `harnessStatus` | Read | 查询任务状态 |
| `harnessCancel` | Write | 取消任务 |
| `harnessListWorkflows` | Read | 列举可用 Workflow |

**OPA 策略：**

```rego
package dmr

# 提交任务需要审批
decision := {"action": "require_approval", "reason": "启动沙箱 Agent", "risk": "medium"} {
    input.tool == "harnessSubmit"
}

# 查询状态始终允许
decision := {"action": "allow", "reason": "只读查询", "risk": "low"} {
    input.tool == "harnessStatus"
}

# 取消任务需要审批
decision := {"action": "require_approval", "reason": "终止运行中的 Agent", "risk": "medium"} {
    input.tool == "harnessCancel"
}
```

### 8.2 dmr config.toml 注册

```toml
# ~/.dmr/config.toml
[[plugins]]
name = "harness"
enabled = true
path = "~/.dmr/plugins/dmr-plugin-harness"
[plugins.config]
harness_url = "http://127.0.0.1:9780"
# 或 harness_socket = "~/.dmr/harness/harness.sock"
default_template = "code-edit"
default_agent = "claude"
```

### 8.3 Tape 集成

Harness 的每个 Task/Assignment 对应一条 Tape 记录：

```
Tape 命名规则:
  Task:       harness:task:<task_id>
  Assignment: harness:task:<task_id>:assign:<assign_id>

Tape Lineage:
  feishu:p2p:chat_001                    ← Feishu 触发的对话
    └── harness:task:task_001            ← Harness Task
        ├── harness:task:task_001:assign:fix-code      ← Claude 修复
        ├── harness:task:task_001:assign:run-tests     ← 测试
        └── harness:task:task_001:assign:lint-check    ← Lint
```

---

## 9. 安全模型

### 9.1 权限层级

```
┌─────────────────────────────────────────────────┐
│  Layer 0: Harness 自身安全                       │
│  ├── API 认证（Token / Unix socket 权限）        │
│  └── OPA 策略控制哪些 Task 可以执行              │
├─────────────────────────────────────────────────┤
│  Layer 1: Session 权限边界（dmr-sandbox）         │
│  ├── 文件系统: write_paths + read_paths          │
│  ├── 网络: mode + allowed_domains                │
│  ├── 资源: max_memory_mb + max_cpu_percent       │
│  └── 时间: TTL                                   │
├─────────────────────────────────────────────────┤
│  Layer 2: OS 沙箱强制执行                         │
│  ├── macOS Seatbelt (deny default)               │
│  ├── Linux Bubblewrap (namespace isolation)       │
│  └── Mandatory Deny（~/.ssh, .bashrc 等）        │
├─────────────────────────────────────────────────┤
│  Layer 3: 实时监控                                │
│  ├── Violation 检测                               │
│  ├── 异常行为熔断                                 │
│  └── Tape 审计追踪                                │
└─────────────────────────────────────────────────┘
```

### 9.2 最小权限原则

Harness 的权限模板系统确保每个 Agent 只获得完成任务所需的最小权限：

| 场景 | 给予 | 不给予 |
|------|------|--------|
| 代码审查 | 读项目目录 | 写任何文件、网络 |
| Bug 修复 | 读写项目 src/ | 写 docs/、写 .env、网络 |
| 依赖更新 | 读写项目、npm registry 网络 | 写 src/、其他网络 |
| 安全扫描 | 只读项目、CVE 数据库网络 | 写任何文件、其他网络 |

---

## 10. 技术选型

| 组件 | 选型 | 理由 |
|------|------|------|
| 语言 | Go | 与 dmr 生态一致，复用 dmr plugin proto |
| HTTP 框架 | chi | dmr-sandbox 也用 chi（参考 temenos），轻量 |
| 存储 | SQLite | 与 dmr Tape 一致，零依赖 |
| 配置 | TOML | 与 dmr/dmr-sandbox 一致 |
| 进程管理 | os/exec | 标准库，与 dmr 的 ACP 设计一致 |
| Plugin 协议 | HashiCorp go-plugin | 复用 dmr 现有协议 |
| SSE | 标准库 net/http | 与 dmr-sandbox exec/stream 对齐 |

---

## 11. 实现路线

### Phase 1: 最小可用（MVP）

**目标：** 能通过 CLI/API 提交单步任务，在沙箱中执行，返回结果。

```
实现:
├── sandbox/client.go    — dmr-sandbox Admin API 客户端
├── session/manager.go   — Session 创建/销毁（直接调用，无模板）
├── agent/direct.go      — 直接命令执行（非 AI）
├── core/task.go         — 单 Assignment Task（无规划、无依赖）
├── api/server.go        — POST /v1/tasks + GET /v1/tasks/{id}
├── store/sqlite.go      — Task 持久化
└── cmd/dmr-harness/     — CLI 入口

验证:
  curl -X POST :9780/v1/tasks \
    -d '{"command":"npm test","template":"test-runner","params":{"project_dir":"/project"}}'
  → 返回 task_id，sandbox session 自动创建/销毁
```

### Phase 2: Managed Agent

**目标：** 支持在沙箱中启动 AI Agent（Claude Code / dmr），实现 autonomous 模式。

```
实现:
├── agent/acp.go         — ACP 协议客户端（复用 coder/acp-go-sdk）
├── agent/dmr.go         — dmr 子进程启动
├── agent/monitor.go     — 执行监控 + 熔断
├── session/template.go  — 权限模板系统
├── api/stream.go        — SSE 实时状态推送
└── config/config.go     — 完整配置加载

验证:
  提交任务 → Claude Code 在沙箱中自主修复代码 → 返回结果
```

### Phase 3: 编排

**目标：** 支持多 Assignment、依赖图、并行执行。

```
实现:
├── core/planner.go      — 声明式 Workflow 解析
├── core/scheduler.go    — DAG 调度器
├── core/assignment.go   — Assignment 状态机
└── workflows/           — 预定义 Workflow YAML

验证:
  fix-and-test workflow: 修复代码 → 并行(测试 + lint) → 汇报
```

### Phase 4: dmr 集成

**目标：** 作为 dmr plugin 运行，支持 LLM 自动规划。

```
实现:
├── plugin/harness.go    — dmr Plugin 接口实现
├── plugin/tools.go      — harnessSubmit / harnessStatus / harnessCancel
├── plugin/opa/          — OPA 策略文件
├── core/planner.go      — LLM 辅助规划（hybrid 模式）
└── Makefile             — make install → ~/.dmr/plugins/

验证:
  dmr brain 模式下，LLM 调用 harnessSubmit 在沙箱中运行 Agent
```
