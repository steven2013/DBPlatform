# Skill 能力体系设计

## 1. 概述

Skill 是 DBPlatform 运维能力的最小可复用单元。每个 Skill 封装一个原子化的运维动作，具备标准化的输入输出、预检机制、回退能力和可观测性。Skill 是 MCP Tool 的底层实现，也是 AI Agent 调度的基本执行单元。

---

## 2. Skill 设计原则

### 2.1 ACID-Like 原则

| 原则 | 说明 |
|------|------|
| **原子性 (Atomicity)** | 每个 Skill 完成一个完整的运维动作，不可再拆分 |
| **一致性 (Consistency)** | 执行前后系统状态保持一致，异常时自动回退 |
| **幂等性 (Idempotency)** | 相同输入多次执行产生相同结果 |
| **可追溯性 (Traceability)** | 完整的执行日志和审计轨迹 |

### 2.2 契约式设计

每个 Skill 必须声明：

- **前置条件 (Preconditions)**：执行前必须满足的条件
- **后置条件 (Postconditions)**：执行成功后系统达到的状态
- **不变量 (Invariants)**：执行前后不应改变的约束

---

## 3. Skill 分层详情

### 3.1 数据库引擎 Skills

#### MySQL Skills

| Skill 名称 | 功能 | 危险等级 | 需要审批 |
|------------|------|---------|---------|
| `mysql.instance.create` | 创建 MySQL 实例 | 低 | 否 |
| `mysql.instance.destroy` | 销毁 MySQL 实例 | 高 | 是 |
| `mysql.instance.start` | 启动实例 | 低 | 否 |
| `mysql.instance.stop` | 停止实例 | 中 | 生产环境需要 |
| `mysql.instance.restart` | 重启实例 | 中 | 生产环境需要 |
| `mysql.config.get` | 获取配置参数 | 低 | 否 |
| `mysql.config.set` | 修改配置参数 | 中 | 动态参数否，静态参数是 |
| `mysql.config.optimize` | 配置优化建议 | 低 | 否 |
| `mysql.replication.setup` | 搭建主从复制 | 中 | 是 |
| `mysql.replication.status` | 查看复制状态 | 低 | 否 |
| `mysql.replication.repair` | 修复复制异常 | 中 | 是 |
| `mysql.user.create` | 创建数据库用户 | 中 | 是 |
| `mysql.user.grant` | 授权 | 中 | 是 |
| `mysql.user.revoke` | 回收权限 | 中 | 是 |
| `mysql.backup.full` | 全量备份 | 低 | 否 |
| `mysql.backup.incremental` | 增量备份 | 低 | 否 |
| `mysql.backup.restore` | 备份恢复 | 高 | 是 |
| `mysql.query.slow_analysis` | 慢查询分析 | 低 | 否 |
| `mysql.query.kill` | 终止查询 | 中 | 长事务是 |
| `mysql.schema.compare` | Schema 比对 | 低 | 否 |
| `mysql.data.export` | 数据导出 | 中 | 是 |
| `mysql.data.import` | 数据导入 | 高 | 是 |

#### PostgreSQL Skills

| Skill 名称 | 功能 | 危险等级 |
|------------|------|---------|
| `pg.instance.create` | 创建 PG 实例 | 低 |
| `pg.instance.destroy` | 销毁 PG 实例 | 高 |
| `pg.replication.streaming_setup` | 搭建流复制 | 中 |
| `pg.maintenance.vacuum` | VACUUM 操作 | 中 |
| `pg.maintenance.analyze` | ANALYZE 统计信息更新 | 低 |
| `pg.maintenance.reindex` | 重建索引 | 中 |
| `pg.extension.install` | 安装扩展 | 中 |
| `pg.extension.list` | 列出扩展 | 低 |
| `pg.wal.archive_setup` | 配置 WAL 归档 | 中 |
| `pg.backup.pg_dump` | 逻辑备份 | 低 |
| `pg.backup.pg_basebackup` | 物理备份 | 低 |

#### Redis Skills

| Skill 名称 | 功能 | 危险等级 |
|------------|------|---------|
| `redis.instance.create` | 创建 Redis 实例 | 低 |
| `redis.cluster.create` | 创建集群 | 中 |
| `redis.cluster.reshard` | 集群分片迁移 | 高 |
| `redis.cluster.add_node` | 添加集群节点 | 中 |
| `redis.cluster.remove_node` | 移除集群节点 | 高 |
| `redis.memory.analysis` | 内存分析 | 低 |
| `redis.key.big_key_scan` | 大 Key 扫描 | 低 |
| `redis.key.hot_key_detect` | 热 Key 检测 | 低 |
| `redis.persistence.config` | 持久化配置 | 中 |
| `redis.sentinel.setup` | Sentinel 部署 | 中 |

### 3.2 基础设施 Skills

| Skill 名称 | 功能 | 说明 |
|------------|------|------|
| `infra.resource.allocate` | 资源分配 | 从资源池分配计算/存储/网络资源 |
| `infra.resource.release` | 资源释放 | 归还资源到资源池 |
| `infra.resource.check_quota` | 配额检查 | 检查资源配额是否充足 |
| `infra.storage.provision` | 存储卷供给 | 创建/挂载存储卷 |
| `infra.storage.expand` | 存储扩容 | 在线扩展存储容量 |
| `infra.storage.snapshot` | 存储快照 | 创建存储快照 |
| `infra.network.vip_manage` | VIP 管理 | 分配/漂移虚拟IP |
| `infra.network.dns_update` | DNS 更新 | 更新域名解析 |
| `infra.network.firewall_rule` | 防火墙规则 | 安全组/防火墙规则管理 |
| `infra.os.package_install` | 包安装 | 安装系统依赖包 |
| `infra.os.kernel_tune` | 内核调优 | 操作系统内核参数优化 |
| `infra.os.disk_check` | 磁盘检查 | 磁盘健康与容量检查 |

### 3.3 可观测性 Skills

| Skill 名称 | 功能 |
|------------|------|
| `observe.metric.collect` | 采集数据库实例指标 |
| `observe.metric.query` | 查询历史指标数据 |
| `observe.metric.baseline` | 计算性能基线 |
| `observe.metric.anomaly_detect` | 异常指标检测 |
| `observe.alert.create` | 创建告警规则 |
| `observe.alert.silence` | 告警静默 |
| `observe.alert.ack` | 告警确认 |
| `observe.log.query` | 日志查询 |
| `observe.log.pattern_detect` | 日志模式识别 |
| `observe.trace.analyze` | 链路追踪分析 |
| `observe.dashboard.create` | 创建监控面板 |

### 3.4 安全 Skills

| Skill 名称 | 功能 |
|------------|------|
| `security.auth.credential_rotate` | 凭证轮转 |
| `security.auth.password_check` | 密码强度检查 |
| `security.audit.query` | 审计日志查询 |
| `security.audit.report` | 审计报告生成 |
| `security.encryption.tde_enable` | 启用透明加密 |
| `security.encryption.ssl_configure` | SSL/TLS 配置 |
| `security.compliance.cis_check` | CIS 基准检查 |
| `security.compliance.gdpr_check` | GDPR 合规检查 |
| `security.access.whitelist_manage` | 访问白名单管理 |

### 3.5 公共 Skills

| Skill 名称 | 功能 |
|------------|------|
| `common.workflow.create` | 创建工作流 |
| `common.workflow.execute` | 执行工作流 |
| `common.workflow.pause` | 暂停工作流 |
| `common.workflow.resume` | 恢复工作流 |
| `common.notification.send` | 发送通知 |
| `common.approval.request` | 发起审批 |
| `common.approval.check` | 检查审批状态 |
| `common.report.generate` | 生成报告 |
| `common.schedule.create` | 创建定时任务 |
| `common.schedule.modify` | 修改定时任务 |
| `common.lock.acquire` | 分布式锁获取 |
| `common.lock.release` | 分布式锁释放 |

---

## 4. Skill 执行引擎

### 4.1 执行流程

```
Skill 调用请求
     │
     ▼
┌─────────┐
│ 参数校验  │ ──→ 校验失败 ──→ 返回错误
└────┬────┘
     ▼
┌─────────┐
│ 权限检查  │ ──→ 权限不足 ──→ 返回 403
└────┬────┘
     ▼
┌─────────┐
│ 预检     │ ──→ 预检失败 ──→ 返回风险列表
│(PreCheck)│      (含修复建议)
└────┬────┘
     ▼
┌─────────┐
│ 审批流   │ ──→ 需要审批 ──→ 等待审批结果
│(可选)    │
└────┬────┘
     ▼
┌─────────┐
│ 快照保存  │ ──→ 保存回退点
└────┬────┘
     ▼
┌─────────┐
│ 执行     │ ──→ 执行失败 ──→ 自动回退 ──→ 返回错误
│(Execute) │
└────┬────┘
     ▼
┌─────────┐
│ 后置验证  │ ──→ 验证失败 ──→ 告警 + 人工介入
└────┬────┘
     ▼
┌─────────┐
│ 结果上报  │ ──→ 指标 + 日志 + 审计
└────┬────┘
     ▼
  返回结果
```

### 4.2 执行上下文

```go
type ExecutionContext struct {
    ExecutionID    string
    TraceID        string
    SkillName      string
    SkillVersion   string
    InstanceID     string
    Operator       *Operator
    Environment    string          // dev | staging | production
    DryRun         bool
    Timeout        time.Duration
    RetryPolicy    *RetryPolicy
    ApprovalStatus string
    Snapshot       *StateSnapshot
    StartTime      time.Time
    Metadata       map[string]string
}

type RetryPolicy struct {
    MaxRetries     int
    BackoffType    string  // fixed | exponential
    InitialDelay   time.Duration
    MaxDelay       time.Duration
}

type StateSnapshot struct {
    ID             string
    SnapshotTime   time.Time
    InstanceState  []byte
    ConfigState    []byte
    Restorable     bool
}
```

---

## 5. Skill 开发规范

### 5.1 目录结构

```
skills/
├── db/
│   ├── mysql/
│   │   ├── instance/
│   │   │   ├── create.go
│   │   │   ├── destroy.go
│   │   │   └── create_test.go
│   │   ├── config/
│   │   │   ├── get.go
│   │   │   ├── set.go
│   │   │   └── optimize.go
│   │   └── replication/
│   │       ├── setup.go
│   │       ├── status.go
│   │       └── repair.go
│   ├── postgresql/
│   └── redis/
├── infra/
│   ├── resource/
│   ├── storage/
│   └── network/
├── observe/
│   ├── metric/
│   ├── alert/
│   └── log/
├── security/
│   ├── auth/
│   ├── audit/
│   └── encryption/
└── common/
    ├── workflow/
    ├── notification/
    └── approval/
```

### 5.2 Skill 注册示例

```go
func init() {
    registry.Register(&SkillMeta{
        Name:        "mysql.instance.create",
        Version:     "1.0.0",
        Description: "创建 MySQL 数据库实例",
        Category:    "db.mysql",
        RiskLevel:   RiskLow,
        NeedApproval: false,
        Idempotent:  true,
        Timeout:     10 * time.Minute,
        InputSchema: mysqlCreateInputSchema,
        OutputSchema: mysqlCreateOutputSchema,
        Tags:        []string{"mysql", "instance", "lifecycle"},
        Creator:     &MySQLCreateSkill{},
    })
}
```

### 5.3 测试要求

每个 Skill 必须包含：

| 测试类型 | 说明 | 覆盖率要求 |
|---------|------|-----------|
| 单元测试 | 核心逻辑测试 | ≥ 80% |
| 集成测试 | 与真实数据库交互 | 关键路径 100% |
| 预检测试 | 各种前置条件校验 | 100% |
| 回退测试 | 失败后回退验证 | 100% |
| 幂等性测试 | 重复执行结果一致 | 100% |
| 混沌测试 | 网络故障、超时等异常场景 | 关键 Skill |
