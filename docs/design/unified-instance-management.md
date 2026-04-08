# 统一纳管设计

## 1. 概述

DBPlatform 的统一纳管层是整个平台的基础，负责将不同来源、不同类型的数据库实例统一接入到管理平面。纳管后的实例拥有统一的标识、统一的管理接口和统一的策略体系。

---

## 2. 纳管模式

### 2.1 三种实例来源

| 来源类型 | 说明 | 管控深度 | 典型场景 |
|---------|------|---------|---------|
| **标准发放** | 由平台直接创建和交付的实例 | 全量管控 | 新业务申请数据库 |
| **自建纳管** | 客户自行搭建的数据库实例 | 分级管控 | 存量系统迁移上管 |
| **多云接入** | 第三方云服务商的托管实例 | 受限管控 | 多云统一管理 |

### 2.2 管控级别

```
Level 3: 全量管控 (Full Control)
  ├── 生命周期管理（创建/扩缩/销毁）
  ├── 配置管理（参数调优/模板应用）
  ├── 数据管理（备份/恢复/迁移）
  ├── 高可用管理（自动故障切换）
  ├── 监控告警（全量指标采集）
  ├── 安全管控（账号/审计/加密）
  └── 智能巡检（定期健康检查）

Level 2: 观测管控 (Observe & Operate)
  ├── 配置管理（只读 + 建议）
  ├── 数据管理（备份调度）
  ├── 监控告警（指标采集）
  ├── 安全管控（审计日志）
  └── 智能巡检（健康检查）

Level 1: 只读纳管 (Read Only)
  ├── 元数据同步
  ├── 基础监控（连通性/可用性）
  └── 资产台账
```

---

## 3. 纳管流程详细设计

### 3.1 标准发放流程

```
申请提交 → 资源校验 → 审批流程 → 资源分配 → 实例部署 → 初始化配置
    │                                            │
    ▼                                            ▼
  工单系统                               ┌── Agent 安装
  记录申请                               ├── 监控接入
                                         ├── 备份策略
                                         ├── 告警规则
                                         └── 纳管注册
```

### 3.2 自建实例纳管流程

```
┌─────────────────────────────────────────────────────────┐
│                  Phase 1: 接入准备                       │
├─────────────────────────────────────────────────────────┤
│  1. 收集目标实例信息                                     │
│     · 数据库类型 & 版本                                  │
│     · 连接地址（IP:Port）                                │
│     · 管理员凭证                                        │
│     · 部署拓扑描述                                       │
│                                                         │
│  2. 网络准备                                             │
│     · 确保管理网络与目标实例互通                           │
│     · 开放必要的管理端口                                  │
│     · 配置安全组/防火墙规则                               │
├─────────────────────────────────────────────────────────┤
│                  Phase 2: 探测验证                       │
├─────────────────────────────────────────────────────────┤
│  3. 连通性探测                                          │
│     · TCP 端口探测                                      │
│     · 数据库协议握手验证                                  │
│     · 凭证认证测试                                       │
│                                                         │
│  4. 兼容性检查                                          │
│     · 数据库版本是否支持                                  │
│     · 操作系统兼容性                                     │
│     · 必要的系统依赖检查                                  │
├─────────────────────────────────────────────────────────┤
│                  Phase 3: 信息采集                       │
├─────────────────────────────────────────────────────────┤
│  5. 自动发现                                             │
│     · 实例基本信息（版本/字符集/时区）                     │
│     · 运行参数快照                                       │
│     · 数据库列表 & 大小                                  │
│     · 用户权限矩阵                                       │
│     · 主从复制关系                                       │
│     · 资源使用情况                                       │
├─────────────────────────────────────────────────────────┤
│                  Phase 4: Agent 部署                     │
├─────────────────────────────────────────────────────────┤
│  6. 部署管理组件                                         │
│     · 监控采集 Agent（必须）                              │
│     · 日志采集 Agent（推荐）                              │
│     · 管理执行 Agent（可选，决定管控深度）                  │
│     · 配置通信加密（mTLS）                                │
├─────────────────────────────────────────────────────────┤
│                  Phase 5: 正式纳管                       │
├─────────────────────────────────────────────────────────┤
│  7. 注册与策略绑定                                       │
│     · 分配全局唯一实例 ID                                 │
│     · 录入 Instance Registry                             │
│     · 绑定管理策略（备份/监控/巡检）                       │
│     · 生成纳管报告                                       │
│     · 触发首次巡检                                       │
└─────────────────────────────────────────────────────────┘
```

---

## 4. 统一实例模型详细设计

### 4.1 核心数据模型

```
┌────────────────────────────────────────────────────────┐
│                    Instance                            │
├────────────────────────────────────────────────────────┤
│  id              : string     (全局唯一标识)            │
│  name            : string     (实例名称)                │
│  source          : enum       (standard/self_hosted/   │
│                                multi_cloud)            │
│  status          : enum       (running/stopped/error/  │
│                                maintaining/unknown)    │
│  management_level: enum       (full/observe/readonly)  │
│  created_at      : timestamp                           │
│  managed_at      : timestamp  (纳管时间)                │
├────────────────────────────────────────────────────────┤
│                    Engine Info                          │
├────────────────────────────────────────────────────────┤
│  engine_type     : string     (mysql/pg/redis/...)     │
│  engine_version  : string     (8.0.35)                 │
│  engine_edition  : string     (community/enterprise)   │
├────────────────────────────────────────────────────────┤
│                    Topology                            │
├────────────────────────────────────────────────────────┤
│  topology_mode   : enum       (standalone/primary_     │
│                                standby/cluster/mgr)    │
│  nodes[]         :                                     │
│    ├── node_id   : string                              │
│    ├── role      : enum  (primary/standby/arbiter)     │
│    ├── host      : string                              │
│    ├── port      : int                                 │
│    ├── status    : enum  (running/stopped/syncing)     │
│    ├── az        : string     (可用区)                  │
│    └── labels    : map                                 │
├────────────────────────────────────────────────────────┤
│                    Specification                       │
├────────────────────────────────────────────────────────┤
│  cpu_cores       : int                                 │
│  memory_gb       : int                                 │
│  storage_gb      : int                                 │
│  storage_type    : enum  (ssd/essd/hdd)                │
│  iops_limit      : int                                 │
│  bandwidth_mbps  : int                                 │
├────────────────────────────────────────────────────────┤
│                    Network                             │
├────────────────────────────────────────────────────────┤
│  vpc_id          : string                              │
│  subnet_id       : string                              │
│  security_group  : string                              │
│  endpoints[]     :                                     │
│    ├── type      : enum  (read_write/read_only/mgmt)   │
│    ├── address   : string                              │
│    ├── port      : int                                 │
│    └── protocol  : string                              │
├────────────────────────────────────────────────────────┤
│                    Management                          │
├────────────────────────────────────────────────────────┤
│  agent_status    : enum  (online/offline/upgrading)    │
│  agent_version   : string                              │
│  last_heartbeat  : timestamp                           │
│  policy_group    : string     (策略组ID)                │
│  maintenance_win : cron_expr  (维护窗口)                │
├────────────────────────────────────────────────────────┤
│                    Metadata                            │
├────────────────────────────────────────────────────────┤
│  tags            : map[string]string                   │
│  labels          : map[string]string                   │
│  annotations     : map[string]string                   │
│  owner           : string     (所属团队)                │
│  project         : string     (所属项目)                │
│  environment     : enum  (production/staging/dev)      │
│  region          : string                              │
│  description     : string                              │
└────────────────────────────────────────────────────────┘
```

### 4.2 策略模型

```yaml
policy_group:
  name: "production-mysql-standard"
  description: "生产环境MySQL标准策略组"
  
  backup_policy:
    full_backup:
      schedule: "0 2 * * *"          # 每日凌晨2点全量备份
      retention_days: 30
      storage_class: "standard"
    incremental_backup:
      schedule: "0 */6 * * *"        # 每6小时增量备份
      retention_days: 7
    archive:
      schedule: "0 3 * * 0"          # 每周日凌晨3点归档
      retention_days: 365
      storage_class: "archive"
  
  monitor_policy:
    metric_collect_interval: 10s
    slow_query_threshold: 1s
    alert_rules:
      - name: "cpu_high"
        condition: "cpu_usage > 80%"
        duration: "5m"
        severity: "warning"
        notify: ["dba-oncall"]
      - name: "disk_full"
        condition: "disk_usage > 90%"
        duration: "1m"
        severity: "critical"
        notify: ["dba-oncall", "infra-oncall"]
        auto_action: "storage.expand"
      - name: "replication_lag"
        condition: "repl_lag_seconds > 30"
        duration: "3m"
        severity: "warning"
        notify: ["dba-oncall"]
  
  inspection_policy:
    schedule: "0 8 * * *"            # 每日早8点巡检
    check_items:
      - "instance_health"
      - "replication_status"
      - "slow_query_trend"
      - "storage_capacity"
      - "security_compliance"
      - "parameter_drift"
      - "backup_integrity"
    report_to: ["dba-team"]
  
  ha_policy:
    mode: "auto_failover"
    detection:
      heartbeat_interval: 1s
      failure_threshold: 3
      detection_timeout: 5s
    failover:
      auto_enabled: true
      max_data_loss: "0s"            # RPO=0
      max_downtime: "30s"            # RTO≤30s
      require_approval: false        # 自动切换不需审批
      notification: ["dba-oncall", "app-owner"]
    post_failover:
      rebuild_standby: true
      run_inspection: true
      notify_stakeholders: true
  
  security_policy:
    password_rotation_days: 90
    tls_required: true
    audit_log_enabled: true
    access_whitelist_enabled: true
    cis_benchmark_check: "weekly"
```

---

## 5. Adapter 适配器设计

### 5.1 Adapter 接口

```go
type InstanceAdapter interface {
    // 发现与探测
    Discover(ctx context.Context, target DiscoveryTarget) (*DiscoveryResult, error)
    Probe(ctx context.Context, endpoint Endpoint) (*ProbeResult, error)
    
    // 信息采集
    CollectMetadata(ctx context.Context, conn Connection) (*InstanceMetadata, error)
    CollectTopology(ctx context.Context, conn Connection) (*TopologyInfo, error)
    CollectConfig(ctx context.Context, conn Connection) (*ConfigSnapshot, error)
    
    // Agent 管理
    DeployAgent(ctx context.Context, target DeployTarget) error
    UpgradeAgent(ctx context.Context, instanceID string) error
    UninstallAgent(ctx context.Context, instanceID string) error
    
    // 纳管生命周期
    Register(ctx context.Context, instance *Instance) error
    Deregister(ctx context.Context, instanceID string) error
    UpdateManagementLevel(ctx context.Context, instanceID string, level ManagementLevel) error
    
    // 能力查询
    SupportedSkills(instanceID string) []string
    SupportedEngineVersions() []string
}
```

### 5.2 Adapter 实现矩阵

| 功能 | Standard Adapter | Self-hosted Adapter | Multi-cloud Adapter |
|------|-----------------|--------------------|--------------------|
| 自动发现 | K8s Label 发现 | 手动录入/网络扫描 | API 查询 |
| 拓扑感知 | 自动 | 自动探测 | API 查询 |
| Agent 部署 | 自动（DaemonSet） | SSH 推送 | 受限/不支持 |
| 生命周期管理 | 全支持 | 部分支持 | 通过云API |
| 配置管理 | 全支持 | 需要管理Agent | 通过云API |
| 监控采集 | 自动 | 需要Agent | 云监控对接 |
| 备份管理 | 全支持 | 需要Agent | 通过云API |
| 高可用切换 | 自动 | 需要Agent | 通过云API |

---

## 6. 多引擎支持矩阵

| 引擎 | 支持版本 | 纳管模式 | 高可用模式 | 优先级 |
|------|---------|---------|-----------|--------|
| MySQL | 5.7, 8.0, 8.4 | 全部 | 主从/MGR/InnoDB Cluster | P0 |
| PostgreSQL | 14, 15, 16, 17 | 全部 | 流复制/Patroni | P0 |
| Redis | 6.x, 7.x | 全部 | Sentinel/Cluster | P0 |
| MongoDB | 5.0, 6.0, 7.0 | 全部 | ReplicaSet/Sharding | P1 |
| OceanBase | 4.x | 标准/自建 | 原生分布式 | P1 |
| TiDB | 7.x, 8.x | 标准/自建 | 原生分布式 | P1 |
| openGauss | 5.x | 标准/自建 | 主从 | P2 |
| ClickHouse | 23.x, 24.x | 全部 | ReplicatedMergeTree | P2 |
| Elasticsearch | 8.x | 全部 | 原生集群 | P2 |
