# 场景一：生命周期管理

## 1. 场景概述

生命周期管理覆盖数据库实例从创建到销毁的完整过程，是数据库管控平台最基础的核心能力。AI Agent 驱动的生命周期管理相比传统方式，能够实现智能资源推荐、自动配置优化、风险预评估等高级能力。

---

## 2. 生命周期状态机

```
                    ┌──────────┐
                    │ 申请中    │
                    │ Applying │
                    └────┬─────┘
                         │ 审批通过
                         ▼
                    ┌──────────┐
            ┌──────│ 创建中    │
            │      │ Creating │
            │      └────┬─────┘
            │           │ 创建完成
            │           ▼
            │      ┌──────────┐     扩缩容      ┌──────────┐
            │      │ 运行中    │──────────────→│ 变更中    │
            │      │ Running  │←──────────────│ Scaling  │
            │      └────┬─────┘     完成        └──────────┘
            │           │
            │     ┌─────┼──────────┐
            │     │     │          │
            │     ▼     ▼          ▼
      创建  │ ┌──────┐ ┌──────┐ ┌──────────┐
      失败  │ │已停止 │ │维护中 │ │ 升级中    │
            │ │Stopped│ │Maint.│ │Upgrading │
            │ └──┬───┘ └──┬───┘ └────┬─────┘
            │    │启动     │完成      │完成
            │    └────┬────┘    ┌─────┘
            │         ▼        ▼
            │    ┌──────────┐
            │    │ 运行中    │
            │    │ Running  │
            │    └────┬─────┘
            │         │ 销毁申请
            │         ▼
            │    ┌──────────┐
            │    │ 待销毁    │──→ 回收期(可恢复)
            │    │ Pending  │
            │    │ Destroy  │
            │    └────┬─────┘
            │         │ 确认销毁 / 过期
            ▼         ▼
       ┌──────────┐
       │ 已销毁    │
       │ Destroyed│
       └──────────┘
```

---

## 3. AI Agent 驱动的生命周期管理流程

### 3.1 智能创建实例

```
用户: "帮我创建一个 MySQL 数据库，用于订单系统，预计日活100万"

AI Agent 处理流程:
  │
  ├── 1. 意图识别
  │     └── 识别为: 创建数据库实例
  │
  ├── 2. 上下文补全 (AI 智能推荐)
  │     ├── 引擎: MySQL 8.0 (订单系统推荐)
  │     ├── 规格: 8C32G (基于日活100万估算)
  │     ├── 存储: 500GB SSD (基于历史数据估算)
  │     ├── 高可用: 主从模式 (生产环境必须)
  │     ├── 备份: 每日全备+每6h增备 (推荐策略)
  │     └── 网络: 继承用户默认 VPC
  │
  ├── 3. 资源预检
  │     ├── 检查资源配额是否充足
  │     ├── 检查目标可用区资源可用性
  │     └── 估算费用并告知用户
  │
  ├── 4. 确认与审批
  │     ├── 向用户展示完整配置方案
  │     ├── 用户确认 / 修改
  │     └── 触发审批流 (如需)
  │
  ├── 5. 编排执行
  │     ├── infra.resource.allocate        → 分配资源
  │     ├── infra.storage.provision        → 创建存储卷
  │     ├── mysql.instance.create          → 创建实例
  │     ├── mysql.config.optimize          → 应用推荐配置
  │     ├── mysql.replication.setup        → 搭建主从
  │     ├── mysql.user.create              → 创建业务账号
  │     ├── observe.alert.create           → 配置告警规则
  │     ├── common.schedule.create         → 配置备份计划
  │     └── security.encryption.ssl_config → 启用SSL
  │
  └── 6. 交付报告
        ├── 实例连接信息
        ├── 账号密码 (加密传递)
        ├── 监控面板链接
        └── 运维手册链接
```

### 3.2 智能扩缩容

```
触发方式:
  ├── 用户主动请求: "订单库最近响应变慢，帮我看看是否需要扩容"
  ├── AI 自动识别: 监控发现 CPU 持续 >80%，内存使用 >85%
  └── 容量预测: 基于历史趋势预测 2 周后存储将满

AI Agent 处理流程:
  │
  ├── 1. 现状分析
  │     ├── 采集当前实例指标 (CPU/内存/存储/IOPS/连接数)
  │     ├── 分析性能基线与当前偏差
  │     ├── 排除非资源瓶颈因素 (慢SQL/锁等待)
  │     └── 确认确实需要扩容
  │
  ├── 2. 扩容方案生成
  │     ├── 纵向扩容: 提升规格 (8C32G → 16C64G)
  │     ├── 横向扩容: 增加只读副本
  │     ├── 存储扩容: 扩展磁盘容量
  │     └── 综合建议: 附带成本与风险评估
  │
  ├── 3. 影响评估
  │     ├── 是否需要重启 (在线扩容 vs 离线扩容)
  │     ├── 预计停机时间
  │     ├── 业务影响分析
  │     └── 建议执行窗口
  │
  └── 4. 执行扩容
        ├── 选择最优维护窗口
        ├── 提前通知相关方
        ├── 执行扩容操作
        ├── 验证扩容结果
        └── 更新监控基线
```

### 3.3 安全销毁

```
AI Agent 安全销毁流程:

  1. 依赖检查
     ├── 扫描是否有活跃连接
     ├── 检查是否有下游依赖
     └── 检查是否有定时任务引用

  2. 数据保全
     ├── 创建最终全量备份
     ├── 确认备份完整性
     └── 备份保留策略确认

  3. 多级审批
     ├── 实例 Owner 确认
     ├── DBA 团队审批
     └── (生产环境) 技术负责人审批

  4. 安全回收期
     ├── 实例标记为"待销毁"
     ├── 回收期内可一键恢复
     └── 回收期默认 7 天

  5. 最终清理
     ├── 释放计算资源
     ├── 清理存储卷
     ├── 清理网络资源 (VIP/DNS)
     ├── 注销 Instance Registry 记录
     └── 归档操作日志
```

---

## 4. 调用的 Skill & MCP 清单

| 操作 | 涉及 Skill | 涉及 MCP Server |
|------|-----------|----------------|
| 创建实例 | `mysql.instance.create`, `infra.resource.allocate`, `infra.storage.provision` | Instance Mgmt Server |
| 扩缩容 | `mysql.instance.scale`, `infra.resource.allocate`, `observe.metric.query` | Instance Mgmt Server, Monitor Server |
| 升级 | `mysql.instance.upgrade`, `mysql.backup.full` | Instance Mgmt Server, Backup Server |
| 启停 | `mysql.instance.start/stop` | Instance Mgmt Server |
| 销毁 | `mysql.instance.destroy`, `mysql.backup.full`, `infra.resource.release` | Instance Mgmt Server, Backup Server |
| 迁移 | `mysql.data.export/import`, `mysql.replication.setup` | Instance Mgmt Server |
