# dmr-harness 实施路线图

> 日期: 2026-04-10
> 关联: [harness-architecture.md](harness-architecture.md), [harness-integration-scenarios.md](harness-integration-scenarios.md)

---

## 总览

```
Phase 1          Phase 2              Phase 3           Phase 4
MVP              Managed Agent        编排引擎           dmr 集成
(2-3 周)          (2-3 周)             (2-3 周)          (2 周)
─────────────── ──────────────────── ───────────────── ────────────────
单步沙箱执行     Claude/dmr Agent     多 Assignment     dmr Plugin
Session 管理     MCP Token 传递       DAG 调度          LLM 自动规划
HTTP API         SSE 实时流           Workflow YAML     Tape 集成
SQLite 存储      监控 + 熔断          foreach 展开      OPA 策略
权限模板         ACP 协议              并发控制          Feishu/GitLab 联动
```

---

## 前置条件

dmr-harness 依赖 dmr-sandbox 的以下能力。标注 `(stub)` 的表示当前 sandbox 尚未实现：

| Harness Phase | 依赖的 Sandbox 能力 | Sandbox 当前状态 |
|--------------|---------------------|-----------------|
| Phase 1 | `POST /v1/sessions` | (stub) |
| Phase 1 | `DELETE /v1/sessions/{token}` | (stub) |
| Phase 1 | `POST /v1/exec` | CLI 可用，daemon (stub) |
| Phase 1 | `GET /v1/health` | (stub) |
| Phase 2 | `POST /v1/exec/stream` (SSE) | (stub) |
| Phase 2 | MCP `sandbox_exec` tool | (stub) |
| Phase 2 | `X-Session-Token` 认证 | (stub) |
| Phase 3 | `GET /v1/violations` | (stub) |

**建议：** Harness Phase 1 和 Sandbox Phase 1 并行开发。Harness 可以先用 mock sandbox client 测试，Sandbox 实现后切换到真实连接。

---

## Phase 1: MVP — 单步沙箱执行

**目标：** 通过 API 提交命令，自动在沙箱中执行并返回结果。

### 交付物

```
dmr-harness/
├── cmd/dmr-harness/main.go        # 入口，启动 HTTP 服务器
├── internal/
│   ├── api/
│   │   ├── server.go              # chi router + 中间件
│   │   └── task.go                # POST /v1/tasks, GET /v1/tasks/{id}
│   ├── core/
│   │   └── task.go                # Task 状态机（pending→running→completed/failed）
│   ├── session/
│   │   ├── manager.go             # Session 生命周期
│   │   └── template.go            # 权限模板加载 + 变量填充
│   ├── sandbox/
│   │   ├── client.go              # dmr-sandbox Admin API HTTP 客户端
│   │   └── mock.go                # Mock 客户端（用于 sandbox 未就绪时）
│   ├── store/
│   │   ├── store.go               # 存储接口
│   │   └── sqlite.go              # SQLite 实现
│   └── config/
│       └── config.go              # TOML 配置加载
├── configs/
│   ├── config.example.toml        # 示例配置
│   └── templates.example.toml     # 示例权限模板
├── go.mod
├── Makefile
└── README.md
```

### 核心接口

```go
// internal/sandbox/client.go
type Client interface {
    Health(ctx context.Context) (*HealthResponse, error)
    SessionCreate(ctx context.Context, req SessionCreateRequest) (*SessionCreateResponse, error)
    SessionDelete(ctx context.Context, token string) error
    Exec(ctx context.Context, req ExecRequest) (*ExecResponse, error)
}

// internal/session/manager.go
type Manager struct {
    client    sandbox.Client
    templates map[string]Template
}
func (m *Manager) Create(ctx context.Context, templateName string, vars map[string]string) (*Session, error)
func (m *Manager) Destroy(ctx context.Context, token string) error

// internal/core/task.go
type Task struct {
    ID        string
    Status    TaskStatus  // pending | running | completed | failed | cancelled
    Command   string
    Template  string
    Params    map[string]string
    Result    *ExecResult
    SessionID string
    CreatedAt time.Time
    UpdatedAt time.Time
}
```

### API 端点

```
POST /v1/tasks
  Request:  {"command": "...", "template": "...", "params": {...}}
  Response: 202 {"task_id": "...", "status": "pending"}

GET /v1/tasks/{id}
  Response: 200 {"task_id": "...", "status": "...", "result": {...}}

GET /v1/tasks
  Response: 200 [{"task_id": "...", ...}, ...]

POST /v1/tasks/{id}/cancel
  Response: 200 {"task_id": "...", "status": "cancelled"}

GET /v1/health
  Response: 200 {"ok": true, "sandbox_connected": true}

GET /v1/templates
  Response: 200 [{"name": "test-runner", ...}, ...]
```

### 验证场景

```bash
# 1. 启动 harness
dmr-harness --config config.toml

# 2. 健康检查
curl http://localhost:9780/v1/health
# → {"ok": true, "sandbox_connected": true}

# 3. 提交任务
curl -X POST http://localhost:9780/v1/tasks \
  -d '{"command":"echo hello","template":"test-runner","params":{"project_dir":"/tmp"}}'
# → {"task_id": "task_001", "status": "pending"}

# 4. 查询结果
curl http://localhost:9780/v1/tasks/task_001
# → {"status": "completed", "result": {"exit_code": 0, "stdout": "hello\n"}}
```

---

## Phase 2: Managed Agent

**目标：** 在沙箱中启动 AI Agent（Claude Code / dmr），支持 autonomous 模式。

### 新增交付物

```
internal/
├── agent/
│   ├── manager.go        # Agent 进程管理
│   ├── direct.go         # 直接命令执行（Phase 1 extract）
│   ├── claude.go         # Claude Code 集成（ACP stdio）
│   ├── dmr.go            # dmr 子进程集成
│   └── monitor.go        # 执行监控 + 熔断
├── api/
│   └── stream.go         # SSE 实时状态推送
└── mcp/
    └── config.go         # MCP 配置生成（per-task）
```

### 核心新增

```go
// internal/agent/manager.go
type AgentType string
const (
    AgentDirect AgentType = "direct"
    AgentClaude AgentType = "claude"
    AgentDMR    AgentType = "dmr"
)

type AgentManager struct {
    configs map[AgentType]AgentConfig
}

func (am *AgentManager) Start(ctx context.Context, opts StartOpts) (*AgentHandle, error)

type AgentHandle struct {
    ID     string
    Type   AgentType
    Cancel context.CancelFunc
    Output <-chan OutputEvent     // stdout/stderr/exec events
    Done   <-chan AgentResult     // 完成信号
}

// internal/agent/claude.go
// 生成 MCP 配置 → 在沙箱内启动 claude --print
func (c *ClaudeAgent) Start(ctx context.Context, opts StartOpts) (*AgentHandle, error)

// internal/agent/monitor.go
type Monitor struct {
    sandboxClient sandbox.Client
    rules         []CircuitBreakerRule
}
func (m *Monitor) Watch(ctx context.Context, handle *AgentHandle) <-chan Alert
```

### MCP 配置生成

Harness 为每个 autonomous Agent 自动生成 MCP 配置：

```go
func GenerateMCPConfig(mcpAddr string, sessionToken string) (string, error) {
    config := map[string]any{
        "mcpServers": map[string]any{
            "sandbox": map[string]any{
                "url": fmt.Sprintf("http://%s/mcp", mcpAddr),
                "headers": map[string]string{
                    "X-Session-Token": sessionToken,
                },
            },
        },
    }
    // 写入临时文件，返回路径
}
```

### 新增 API

```
POST /v1/tasks
  扩展 Request body:
  {
    "prompt": "...",                  // 替代 command（AI 模式）
    "agent": "claude",                // Agent 类型
    "mode": "autonomous",             // "autonomous" | "orchestrated"
    ...
  }

GET /v1/tasks/{id}/stream            # SSE 实时事件流
  Events: assignment_started, agent_output, sandbox_exec, violation,
          assignment_completed, task_completed, task_failed
```

### 验证场景

```bash
# Claude 自治修复
curl -X POST http://localhost:9780/v1/tasks \
  -d '{
    "prompt": "修复 TypeScript 类型错误",
    "agent": "claude",
    "template": "code-edit",
    "params": {"project_dir": "/home/user/project-A"}
  }'

# SSE 实时监控
curl -N http://localhost:9780/v1/tasks/task_002/stream
# event: assignment_started
# event: sandbox_exec {"command":"npx tsc --noEmit"}
# event: sandbox_exec {"command":"sed -i ..."}
# event: task_completed
```

---

## Phase 3: 编排引擎

**目标：** 支持多 Assignment、依赖图、并行执行、Workflow YAML。

### 新增交付物

```
internal/
├── core/
│   ├── assignment.go     # Assignment 状态机
│   ├── planner.go        # Workflow 解析 → Assignment 列表
│   └── scheduler.go      # DAG 调度器（依赖解析、并发控制）
├── workflow/
│   ├── parser.go         # YAML Workflow 解析
│   ├── validator.go      # Workflow 校验
│   └── foreach.go        # foreach 展开
└── api/
    └── workflow.go       # Workflow CRUD 端点

workflows/                # 预定义 Workflow
├── fix-and-test.yaml
├── mr-review.yaml
├── security-scan-all.yaml
└── batch-refactor.yaml
```

### 核心新增

```go
// internal/core/scheduler.go
type Scheduler struct {
    maxConcurrent int
    sandboxClient sandbox.Client
    agentMgr      *agent.AgentManager
    sessionMgr    *session.Manager
}

// 执行 Assignment DAG
func (s *Scheduler) Execute(ctx context.Context, task *Task, assignments []*Assignment) error

// internal/core/assignment.go
type Assignment struct {
    ID         string
    Name       string
    Status     AssignmentStatus
    Agent      AgentType
    Mode       string          // "autonomous" | "orchestrated" | "direct"
    Template   string
    DependsOn  []string        // 前置 Assignment ID
    Prompt     string
    Command    string
    Params     map[string]string
    Result     *AssignmentResult
    SessionID  string
}

// internal/workflow/parser.go
type Workflow struct {
    Name        string
    Description string
    Params      map[string]ParamDef
    Assignments []AssignmentDef
}

func Parse(path string) (*Workflow, error)
func (w *Workflow) Expand(params map[string]string) ([]*Assignment, error)
```

### DAG 调度算法

```
1. 构建依赖图（邻接表）
2. 计算入度（in-degree）
3. 初始化队列 = 所有入度为 0 的 Assignment
4. while 队列非空:
   a. 从队列取出 Assignment（受 maxConcurrent 限制）
   b. 并行启动: 创建 Session → 启动 Agent → 等待完成
   c. 完成后: 更新后续 Assignment 的入度
   d. 入度变为 0 的 Assignment 入队
5. 检查是否所有 Assignment 都完成（检测循环依赖）
```

### 新增 API

```
POST   /v1/workflows              # 注册 Workflow
GET    /v1/workflows              # 列举 Workflow
GET    /v1/workflows/{name}       # 查看定义
DELETE /v1/workflows/{name}       # 删除 Workflow

GET    /v1/tasks/{id}/assignments # 查看子任务列表

POST /v1/tasks
  扩展:
  {
    "workflow": "fix-and-test",     // 使用预定义 Workflow
    "params": {...}
  }
```

### 验证场景

```bash
# 注册 Workflow
curl -X POST http://localhost:9780/v1/workflows \
  -F "file=@workflows/fix-and-test.yaml"

# 使用 Workflow 执行
curl -X POST http://localhost:9780/v1/tasks \
  -d '{"workflow":"fix-and-test","params":{"project_dir":"/project-A","issue":"lint errors"}}'

# 查看子任务
curl http://localhost:9780/v1/tasks/task_003/assignments
# → [
#   {"name":"fix-code","status":"completed"},
#   {"name":"run-tests","status":"running","depends_on":["fix-code"]},
#   {"name":"lint-check","status":"running","depends_on":["fix-code"]}
# ]
```

---

## Phase 4: dmr 生态集成

**目标：** 作为 dmr plugin 运行，支持 LLM 自动规划，与 Tape/OPA/Feishu/GitLab 联动。

### 新增交付物

```
cmd/dmr-plugin-harness/
├── main.go               # go-plugin 入口
├── plugin.go             # DMRPluginInterface 实现
├── tools.go              # harnessSubmit/Status/Cancel Tool 定义
└── handler.go            # Tool 调用处理

policies/
└── harness.rego          # OPA 策略

internal/
├── core/
│   └── planner.go        # 扩展: LLM 辅助规划（hybrid 模式）
└── tape/
    └── recorder.go       # Tape 集成（记录 Task/Assignment 到 Tape）
```

### dmr Plugin 实现

```go
// cmd/dmr-plugin-harness/plugin.go
type HarnessPlugin struct {
    client *harness.Client  // 连接 dmr-harness 服务
    tools  []proto.ToolDef
}

func (p *HarnessPlugin) Init(req proto.InitRequest, resp *proto.InitResponse) error {
    // 解析 config: harness_url, default_template, default_agent
    p.client = harness.NewClient(config.HarnessURL)
    return nil
}

func (p *HarnessPlugin) ProvideTools(req proto.ProvideToolsRequest, resp *proto.ProvideToolsResponse) error {
    resp.Tools = []proto.ToolDef{
        {
            Name:        "harnessSubmit",
            Description: "提交任务给 Harness 在沙箱中编排执行",
            Group:       "extended",
            SearchHint:  "harness,sandbox,沙箱,agent,执行,编排,任务",
        },
        {
            Name:        "harnessStatus",
            Description: "查询 Harness 任务执行状态和结果",
            Group:       "extended",
            SearchHint:  "harness,status,状态,进度,结果",
        },
        {
            Name:        "harnessCancel",
            Description: "取消正在执行的 Harness 任务",
            Group:       "extended",
            SearchHint:  "harness,cancel,取消,终止,停止",
        },
    }
    return nil
}

func (p *HarnessPlugin) CallTool(req proto.CallToolRequest, resp *proto.CallToolResponse) error {
    switch req.Name {
    case "harnessSubmit":
        return p.handleSubmit(req, resp)
    case "harnessStatus":
        return p.handleStatus(req, resp)
    case "harnessCancel":
        return p.handleCancel(req, resp)
    }
    resp.Error = "unknown tool: " + req.Name
    return nil
}
```

### LLM 自动规划

hybrid 模式下，Planner 可以调用 LLM 将自然语言拆分为 Assignment 列表：

```go
// internal/core/planner.go
func (p *Planner) AutoPlan(ctx context.Context, prompt string, params map[string]string) ([]*Assignment, error) {
    // 构造 system prompt:
    // "你是一个任务规划器。将用户请求拆分为可执行的子任务。
    //  可用的 Agent 类型: direct, claude, dmr
    //  可用的权限模板: code-edit, code-readonly, test-runner, security-scan, ...
    //  输出 JSON 格式的 Assignment 列表。"
    //
    // 调用 LLM → 解析 JSON → 校验 → 返回 []*Assignment
}
```

### Tape 集成

```go
// internal/tape/recorder.go
type Recorder struct {
    hostClient proto.HostService  // 通过 go-plugin reverse RPC
}

func (r *Recorder) RecordTaskStart(task *Task) error {
    // 在 Tape 中创建 anchor: harness:task:<task_id>
    return r.hostClient.AddTapeEvent(...)
}

func (r *Recorder) RecordAssignmentResult(assign *Assignment) error {
    // 记录 Assignment 结果到 Tape
    return r.hostClient.AddTapeEvent(...)
}
```

### 验证场景

```bash
# 1. 构建插件
cd cmd/dmr-plugin-harness && make install
# → ~/.dmr/plugins/dmr-plugin-harness

# 2. 注册到 dmr
# ~/.dmr/config.toml:
# [[plugins]]
# name = "harness"
# enabled = true
# path = "~/.dmr/plugins/dmr-plugin-harness"
# [plugins.config]
# harness_url = "http://127.0.0.1:9780"

# 3. dmr brain 模式下使用
dmr brain

# 4. Feishu 消息: "帮我修复 project-A 的 lint 错误"
#    → dmr 推理
#    → tool: harnessSubmit({prompt: "...", template: "code-edit", ...})
#    → Harness 创建 Task → 沙箱内 Claude 修复
#    → tool: harnessStatus({task_id: "...", wait: true})
#    → tool: feishuSendText({text: "已修复 3 个 lint 错误"})
```

---

## Phase 依赖关系

```
                    dmr-sandbox Phase 1
                    (Session + Exec API)
                          │
                          ▼
Harness Phase 1 ─────────────────────── Harness Phase 2
(MVP: 单步执行)                          (Managed Agent)
                                            │
              dmr-sandbox Phase 2 ──────────┤
              (SSE + MCP endpoint)          │
                                            ▼
                                      Harness Phase 3
                                      (编排引擎)
                                            │
                                            ▼
                                      Harness Phase 4
                                      (dmr Plugin)
```

**可并行的工作：**
- Harness Phase 1 Mock Client + dmr-sandbox Phase 1 实现 → 可同时开发
- Harness Phase 3 Workflow 解析 + Harness Phase 2 Agent 管理 → 可部分并行
- Harness Phase 4 Plugin 适配 → 依赖 Phase 2+3 完成

---

## 技术决策记录

| 决策 | 选项 | 选择 | 理由 |
|------|------|------|------|
| 语言 | Go / Rust / TypeScript | **Go** | 与 dmr 生态一致，复用 go-plugin 协议 |
| HTTP 框架 | chi / gin / echo | **chi** | 与 temenos/dmr-sandbox 一致，轻量无魔法 |
| 存储 | SQLite / PostgreSQL | **SQLite** | 与 dmr Tape 一致，零依赖，够用 |
| 配置 | TOML / YAML / JSON | **TOML** | 与 dmr/dmr-sandbox 一致 |
| Workflow 格式 | TOML / YAML | **YAML** | 更适合嵌套结构和列表 |
| ACP SDK | 自研 / coder/acp-go-sdk | **coder/acp-go-sdk** | dmr ACP 插件设计已选定 |
| Plugin 协议 | HTTP / gRPC / go-plugin | **go-plugin (net/rpc)** | 复用 dmr 现有协议 |
| Session 模板 | 硬编码 / TOML 文件 | **TOML 文件** | 运维可修改，无需重编译 |
