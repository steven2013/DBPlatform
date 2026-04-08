# DBPlatform — AI-Native 数据库管控平台

> 以 AI Agent 为核心调度引擎，将数据库运维能力 Skill 化、MCP 化，实现"人机协同、智能自治"的新一代数据库全生命周期管理。

## 项目定位

DBPlatform 不是"传统管控平台 + AI 功能"，而是 **"以 AI Agent 为核心的新一代数据库管控架构"**。

```
传统 = 人工驱动 · 流程固化 · 封闭管控 · 经验依赖
DBPlatform = AI驱动 · Skill编排 · MCP开放 · 知识进化
```

## 核心能力

| 能力 | 说明 |
|------|------|
| **AI Agent 调度引擎** | 意图识别 → 任务规划 → 安全执行 → 观测验证 → 经验记忆 |
| **运维 Skill 化** | 原子化、幂等、可回退、可验证的标准运维能力单元 |
| **MCP 协议标准化** | 通过 MCP 暴露运维能力，支持 AI 工具链原生集成 |
| **多源统一纳管** | 标准发放 + 客户自建 + 多云实例，分级纳管，消除盲区 |
| **多级安全护栏** | 意图校验 → 预检 → 审批 → 执行控制 → 结果验证 |
| **知识自进化** | 运维经验结构化沉淀，RAG 驱动的持续学习 |

## 业务场景

- **生命周期管理** — 智能创建、扩缩容、升级、安全销毁
- **运维监控** — 全量指标采集、AI 异常检测、智能根因分析
- **智能巡检** — AI 驱动的定期健康检查与优化建议
- **备份调度** — 智能备份策略、自动完整性验证、PITR 恢复
- **高可用倒换** — 秒级故障检测、AI 决策切换、自动拓扑重建

## 文档导航

```
docs/
├── architecture/                     # 架构文档
│   ├── project-background.md         # 项目背景与传统架构问题分析
│   ├── key-technical-competitiveness.md # AI-Native 关键技术竞争力
│   └── technical-competitiveness-plan.md # 技术竞争力规划全景
│
├── design/                           # 设计文档
│   ├── ai-agent-mcp-architecture.md  # AI Agent 与 MCP 架构设计
│   ├── skill-system-design.md        # Skill 能力体系设计
│   └── unified-instance-management.md # 统一纳管设计
│
└── scenarios/                        # 业务场景
    ├── lifecycle-management.md       # 生命周期管理
    ├── monitoring-alerting.md        # 运维监控与智能告警
    ├── intelligent-inspection.md     # 智能巡检
    ├── backup-restore.md             # 备份调度与恢复
    └── ha-failover.md                # 高可用自动倒换
```

## 技术竞争力 "12345" 体系

```
① 一个核心   — AI Agent 调度引擎
② 两大标准   — Skill 化 + MCP 化
③ 三层抽象   — 统一纳管 · 安全护栏 · 知识沉淀
④ 四项创新   — AI自主闭环 · 统一纳管 · MCP开放 · 知识进化
⑤ 五大场景   — 生命周期 · 监控 · 巡检 · 备份 · HA
```
