# AI Agent 与 MCP 架构设计

## 1. 设计理念

传统数据库管控平台的核心问题在于"能力封闭、流程固化"。当新的运维场景出现时，需要开发人员硬编码工作流，上线周期长、迭代成本高。

DBPlatform 采用 **AI-Native** 架构，将运维能力 **Skill 化**，通过 **MCP 协议** 暴露为标准工具接口，由 **AI Agent** 动态编排调度。这种架构使得：

- 新能力上线只需注册新 Skill，无需修改调度逻辑
- AI Agent 可根据上下文灵活组合 Skill 完成复杂任务
- 外部 AI 工具链可直接接入 MCP 服务

---

## 2. 分层架构详细设计

### 2.1 整体分层

```
┌─────────────────────────────────────────────────────────────┐
│ Layer 5: 交互层 (Interaction Layer)                         │
│   自然语言对话 · Web Console · API · CLI · Webhook          │
├─────────────────────────────────────────────────────────────┤
│ Layer 4: AI Agent 层 (Agent Orchestration Layer)            │
│   Master Agent · Domain Agents · Guardrails · Memory        │
├─────────────────────────────────────────────────────────────┤
│ Layer 3: MCP 服务层 (MCP Tool Server Layer)                 │
│   MCP Registry · MCP Servers · Protocol Adapter             │
├─────────────────────────────────────────────────────────────┤
│ Layer 2: Skill 能力层 (Skill Capability Layer)              │
│   DB Skills · Infra Skills · Security Skills · Custom       │
├─────────────────────────────────────────────────────────────┤
│ Layer 1: 纳管适配层 (Managed Instance Adapter Layer)         │
│   Instance Registry · Adapters · Agent Probe · Discovery    │
├─────────────────────────────────────────────────────────────┤
│ Layer 0: 基础设施层 (Infrastructure Layer)                   │
│   K8s · MQ · Storage · MetaDB · Observability               │
└─────────────────────────────────────────────────────────────┘
```

---

### 2.2 Layer 4: AI Agent 调度引擎详细设计

#### 2.2.1 Agent 架构

```
                    ┌─────────────────────┐
                    │    Master Agent     │
                    │  (意图路由 & 全局调度) │
                    └──────────┬──────────┘
                               │
            ┌──────────────────┼──────────────────┐
            ▼                  ▼                  ▼
  ┌─────────────────┐ ┌──────────────┐ ┌──────────────────┐
  │ Lifecycle Agent │ │ Monitor Agent│ │ HA Agent         │
  │ 生命周期管理     │ │ 监控运维      │ │ 高可用管理        │
  └────────┬────────┘ └──────┬───────┘ └────────┬─────────┘
           │                 │                  │
  ┌────────▼────────┐ ┌──────▼───────┐ ┌────────▼─────────┐
  │ Backup Agent   │ │ Inspect Agent│ │ Security Agent   │
  │ 备份调度        │ │ 智能巡检      │ │ 安全合规          │
  └────────────────┘ └──────────────┘ └──────────────────┘
```

#### 2.2.2 Master Agent 核心流程

```
用户输入 ──→ 意图识别 ──→ 上下文组装 ──→ 任务规划 ──→ Agent路由
                │              │             │            │
                ▼              ▼             ▼            ▼
           NLU/LLM       实例元数据      Plan生成     Domain Agent
           意图分类      历史上下文      步骤分解      选择与调度
                          权限信息      风险评估
                                       审批流触发
```

#### 2.2.3 Agent 能力注册表

每个 Domain Agent 具备标准化的能力描述：

```yaml
agent:
  name: lifecycle-agent
  description: "管理数据库实例的全生命周期，包括创建、扩缩容、升级、销毁"
  version: "1.0.0"
  capabilities:
    - create_instance
    - scale_instance
    - upgrade_instance
    - destroy_instance
    - migrate_instance
  required_skills:
    - db-provisioning
    - resource-management
    - config-management
  required_mcp_servers:
    - instance-management-server
    - resource-pool-server
  guardrails:
    - require_approval_for: [destroy_instance, migrate_instance]
    - max_concurrent_operations: 5
    - operation_timeout: 3600s
```

#### 2.2.4 Guardrails（安全护栏）

AI Agent 执行运维操作必须经过安全护栏校验：

| 护栏类型 | 说明 | 示例 |
|---------|------|------|
| **操作审批** | 高危操作需人工审批 | 删除实例、主从倒换 |
| **变更窗口** | 仅在维护窗口内执行 | 升级操作限定凌晨 2-6 点 |
| **影响评估** | 预评估操作影响范围 | 扩容前检查资源是否充足 |
| **回退预案** | 执行前必须有回退方案 | 配置变更前自动备份 |
| **频率限制** | 限制操作频率 | 同一实例 1 小时内最多扩容 2 次 |
| **双重确认** | 关键操作二次确认 | 生产环境数据删除 |

#### 2.2.5 Memory 与 Context 管理

```
┌────────────────────────────────────────────┐
│              Memory System                 │
├────────────────────────────────────────────┤
│  ┌──────────────┐  ┌───────────────────┐  │
│  │ Short-term   │  │ Long-term         │  │
│  │ Memory       │  │ Memory            │  │
│  │              │  │                   │  │
│  │ · 会话上下文  │  │ · 运维经验知识库   │  │
│  │ · 执行状态    │  │ · 故障处理案例     │  │
│  │ · 中间结果    │  │ · 最佳实践        │  │
│  └──────────────┘  └───────────────────┘  │
│  ┌──────────────┐  ┌───────────────────┐  │
│  │ Instance     │  │ Operational       │  │
│  │ Context      │  │ Context           │  │
│  │              │  │                   │  │
│  │ · 实例拓扑    │  │ · 当前告警        │  │
│  │ · 配置信息    │  │ · 变更历史        │  │
│  │ · 性能基线    │  │ · SLA 要求        │  │
│  └──────────────┘  └───────────────────┘  │
└────────────────────────────────────────────┘
```

---

### 2.3 Layer 3: MCP 服务层详细设计

#### 2.3.1 MCP Server 架构

```
                ┌─────────────────────────────────┐
                │       MCP Registry              │
                │   (服务注册 & 发现 & 路由)         │
                └──────────────┬──────────────────┘
                               │
       ┌───────────────────────┼───────────────────────┐
       ▼                       ▼                       ▼
┌──────────────┐  ┌─────────────────┐  ┌──────────────────┐
│ Instance     │  │ Monitor         │  │ Backup           │
│ Mgmt Server  │  │ Server          │  │ Server           │
│              │  │                 │  │                  │
│ Tools:       │  │ Tools:          │  │ Tools:           │
│ · create_db  │  │ · get_metrics   │  │ · create_backup  │
│ · delete_db  │  │ · set_alert     │  │ · restore_backup │
│ · scale_db   │  │ · query_logs    │  │ · list_backups   │
│ · list_dbs   │  │ · get_topology  │  │ · set_schedule   │
└──────────────┘  └─────────────────┘  └──────────────────┘
       ▼                       ▼                       ▼
┌──────────────┐  ┌─────────────────┐  ┌──────────────────┐
│ HA           │  │ Inspection      │  │ Security         │
│ Server       │  │ Server          │  │ Server           │
│              │  │                 │  │                  │
│ Tools:       │  │ Tools:          │  │ Tools:           │
│ · failover   │  │ · run_check     │  │ · audit_access   │
│ · switchover │  │ · get_report    │  │ · rotate_creds   │
│ · check_sync │  │ · compare_base  │  │ · check_policy   │
│ · set_policy │  │ · suggest_fix   │  │ · encrypt_data   │
└──────────────┘  └─────────────────┘  └──────────────────┘
```

#### 2.3.2 MCP Tool 定义标准

每个 MCP Tool 遵循统一的定义规范：

```json
{
  "name": "create_database_instance",
  "description": "创建一个新的数据库实例，支持 MySQL、PostgreSQL、Redis 等引擎类型",
  "inputSchema": {
    "type": "object",
    "properties": {
      "engine": {
        "type": "string",
        "enum": ["mysql", "postgresql", "redis", "mongodb", "oceanbase"],
        "description": "数据库引擎类型"
      },
      "version": {
        "type": "string",
        "description": "数据库版本号，如 8.0、15.4"
      },
      "spec": {
        "type": "object",
        "properties": {
          "cpu": { "type": "integer", "description": "CPU 核数" },
          "memory_gb": { "type": "integer", "description": "内存大小(GB)" },
          "storage_gb": { "type": "integer", "description": "存储大小(GB)" },
          "storage_type": {
            "type": "string",
            "enum": ["ssd", "essd", "cloud_disk"],
            "description": "存储类型"
          }
        },
        "required": ["cpu", "memory_gb", "storage_gb"]
      },
      "ha_mode": {
        "type": "string",
        "enum": ["standalone", "primary_standby", "cluster"],
        "description": "高可用模式"
      },
      "network": {
        "type": "object",
        "properties": {
          "vpc_id": { "type": "string" },
          "subnet_id": { "type": "string" },
          "security_group_id": { "type": "string" }
        }
      }
    },
    "required": ["engine", "version", "spec"]
  }
}
```

#### 2.3.3 MCP Server 通信协议

```
┌──────────┐         MCP Protocol           ┌──────────┐
│  AI      │ ──────────────────────────────→ │  MCP     │
│  Agent   │ ← JSON-RPC 2.0 over:           │  Server  │
│          │   · HTTP + SSE (推荐生产环境)    │          │
│          │   · WebSocket (低延迟场景)       │          │
│          │   · Stdio (本地调试)             │          │
└──────────┘                                 └──────────┘

请求生命周期:
1. initialize  → 握手与能力协商
2. tools/list  → 获取可用工具列表
3. tools/call  → 调用具体工具
4. [sampling]  → Server 端需要 LLM 辅助时回调
5. [resources] → 访问上下文资源(实例信息、文档等)
```

#### 2.3.4 MCP Registry — 服务注册与发现

```yaml
registry:
  storage: etcd
  health_check:
    interval: 10s
    timeout: 3s
    unhealthy_threshold: 3
  routing:
    strategy: weighted_round_robin
    affinity: instance_region
  access_control:
    authentication: mTLS
    authorization: RBAC
  metadata:
    version_policy: semantic_versioning
    deprecation_notice: 30d
```

---

### 2.4 Layer 2: Skill 能力层详细设计

#### 2.4.1 Skill 分类体系

```
Skill 能力体系
├── DB Engine Skills (数据库引擎能力)
│   ├── MySQL Skills
│   │   ├── mysql_create_instance
│   │   ├── mysql_configure_params
│   │   ├── mysql_setup_replication
│   │   ├── mysql_execute_sql
│   │   └── mysql_analyze_slow_query
│   ├── PostgreSQL Skills
│   │   ├── pg_create_instance
│   │   ├── pg_configure_params
│   │   ├── pg_setup_streaming_replication
│   │   ├── pg_vacuum_analyze
│   │   └── pg_extension_management
│   ├── Redis Skills
│   │   ├── redis_create_instance
│   │   ├── redis_setup_cluster
│   │   ├── redis_memory_analysis
│   │   └── redis_key_pattern_scan
│   └── ... (更多引擎)
│
├── Infrastructure Skills (基础设施能力)
│   ├── resource_pool_allocate
│   ├── storage_provision
│   ├── network_configure
│   ├── dns_manage
│   └── certificate_manage
│
├── Observability Skills (可观测性能力)
│   ├── metric_collect
│   ├── log_aggregate
│   ├── trace_analyze
│   ├── alert_manage
│   └── dashboard_generate
│
├── Security Skills (安全能力)
│   ├── access_control_manage
│   ├── credential_rotate
│   ├── audit_log_query
│   ├── encryption_manage
│   └── compliance_check
│
└── Common Skills (公共能力)
    ├── workflow_orchestrate
    ├── notification_send
    ├── approval_manage
    ├── report_generate
    └── schedule_manage
```

#### 2.4.2 Skill 接口标准

```go
type Skill interface {
    // 元信息
    Name() string
    Version() string
    Description() string
    
    // 能力声明
    InputSchema() JSONSchema
    OutputSchema() JSONSchema
    
    // 执行
    Execute(ctx context.Context, input SkillInput) (SkillOutput, error)
    
    // 回退
    Rollback(ctx context.Context, executionID string) error
    
    // 预检
    PreCheck(ctx context.Context, input SkillInput) (PreCheckResult, error)
    
    // 健康检查
    HealthCheck(ctx context.Context) error
}

type SkillInput struct {
    InstanceID  string                 
    Parameters  map[string]interface{} 
    Context     *OperationContext      
    Timeout     time.Duration          
}

type SkillOutput struct {
    Success     bool                   
    Data        map[string]interface{} 
    Metrics     *ExecutionMetrics      
    Rollbackable bool                  
}

type PreCheckResult struct {
    Passed      bool                   
    Risks       []Risk                 
    Suggestions []string               
}
```

#### 2.4.3 Skill 生命周期管理

```
开发 → 测试 → 注册 → 审核 → 上线 → 监控 → 版本升级/下线

状态机：
  DRAFT → TESTING → REGISTERED → APPROVED → ACTIVE → DEPRECATED → ARCHIVED
```

---

### 2.5 Layer 1: 统一纳管适配层详细设计

#### 2.5.1 纳管架构

```
                    ┌─────────────────────────┐
                    │    Instance Registry    │
                    │    (统一实例注册表)       │
                    └────────────┬────────────┘
                                 │
            ┌────────────────────┼────────────────────┐
            ▼                    ▼                    ▼
   ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
   │ Standard        │ │ Self-hosted     │ │ Multi-cloud     │
   │ Adapter         │ │ Adapter         │ │ Adapter         │
   │                 │ │                 │ │                 │
   │ 平台标准发放     │ │ 客户自建实例     │ │ 多云环境实例     │
   │ · K8s Operator  │ │ · SSH Agent     │ │ · AWS RDS       │
   │ · 标准化部署     │ │ · 手动接入       │ │ · Azure SQL     │
   │ · 全量管控       │ │ · 渐进式纳管     │ │ · GCP CloudSQL  │
   └─────────────────┘ └─────────────────┘ └─────────────────┘
```

#### 2.5.2 纳管流程（自建实例）

```
Step 1: 实例发现
  ├── 手动录入（IP + Port + 凭证）
  ├── 网络扫描发现
  └── CMDB 同步导入

Step 2: 连通性验证
  ├── 网络可达性探测
  ├── 数据库协议握手
  └── 认证凭证校验

Step 3: 信息采集
  ├── 数据库版本 & 引擎信息
  ├── 实例规格（CPU/内存/存储）
  ├── 部署拓扑（主从/集群）
  ├── 配置参数快照
  └── 运行状态 & 性能基线

Step 4: Agent 部署
  ├── 下发监控采集 Agent
  ├── 下发日志采集 Agent
  └── 下发管理 Agent（可选）

Step 5: 能力评估
  ├── 评估可管控能力范围
  │   ├── 全量管控（部署了管理Agent）
  │   ├── 观测管控（仅部署监控Agent）
  │   └── 只读纳管（仅采集元数据）
  └── 生成纳管报告

Step 6: 正式纳管
  ├── 注册到 Instance Registry
  ├── 分配管理域 & 策略组
  ├── 启动定时巡检
  └── 接入监控告警
```

#### 2.5.3 统一实例模型

```yaml
instance:
  id: "inst-xxxxxxxxxxxx"
  source: "self_hosted | standard | multi_cloud"
  engine:
    type: "mysql"
    version: "8.0.35"
  topology:
    mode: "primary_standby"
    nodes:
      - role: primary
        host: "10.0.1.100"
        port: 3306
        status: running
      - role: standby
        host: "10.0.1.101"
        port: 3306
        status: running
        replication_lag: "0s"
  spec:
    cpu: 8
    memory_gb: 32
    storage_gb: 500
    storage_type: "ssd"
  management:
    level: "full | observe | readonly"
    agent_version: "1.2.0"
    last_heartbeat: "2026-04-08T10:00:00Z"
  tags:
    environment: "production"
    business: "order-system"
    owner: "dba-team"
  policies:
    backup: "daily_full_weekly_archive"
    ha: "auto_failover"
    inspection: "daily_health_check"
```

---

## 3. 公共 Agent 能力清单

以下为平台提炼的公共 Agent 能力，可被各业务场景灵活调度：

| Agent 能力 | 说明 | 调用场景 |
|-----------|------|---------|
| **InstanceDiscoveryAgent** | 实例发现与探测 | 纳管、拓扑感知 |
| **HealthCheckAgent** | 健康状态检查 | 巡检、监控 |
| **MetricCollectorAgent** | 指标采集与分析 | 监控、容量规划 |
| **ConfigAnalyzerAgent** | 配置分析与优化建议 | 巡检、优化 |
| **SQLAnalyzerAgent** | SQL 语句分析与优化 | 性能调优 |
| **BackupSchedulerAgent** | 备份任务编排与调度 | 备份管理 |
| **FailoverControllerAgent** | 高可用倒换控制 | 故障切换 |
| **CapacityPlannerAgent** | 容量规划与扩缩容建议 | 资源管理 |
| **ComplianceAuditorAgent** | 合规审计与检查 | 安全合规 |
| **IncidentResponderAgent** | 故障应急响应 | 故障处理 |
| **ReportGeneratorAgent** | 报告生成（巡检报告、运维报告） | 汇报、审计 |
| **NotificationAgent** | 通知分发（邮件/钉钉/企微/Slack） | 全场景 |
| **WorkflowAgent** | 通用工作流编排 | 复杂运维流程 |

---

## 4. 关键技术挑战与解决方案

| 挑战 | 解决方案 |
|------|---------|
| LLM 幻觉导致误操作 | Guardrails 多级校验 + 预检机制 + 人工审批流 |
| 异构实例管理复杂度 | 适配器模式 + 统一实例模型 + 能力分级 |
| 大规模实例调度性能 | 分域管理 + 异步事件驱动 + 批量操作优化 |
| 操作安全性保障 | 操作审计 + 自动回退 + 变更窗口控制 |
| Skill 版本兼容性 | 语义化版本 + 灰度发布 + 兼容性矩阵 |
| MCP 服务高可用 | 多副本部署 + 健康检查 + 自动故障转移 |
| 经验知识沉淀 | RAG 知识库 + 操作回放 + 案例标注 |
