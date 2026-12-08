# Cloud Consumption Copilot (CCC)

**面向企业的 OCI 云消耗分析与规划助手。** CCC 把客户需求、合同进度和账单明细转化为消耗诊断、工作负载方案和决策建议，帮助团队判断：现有消耗花在哪，新增消耗从哪来，什么证据支持扩大用量。

*An Agent Skills suite for OCI Sales and Solution Engineers to help enterprises explain current spend, identify valuable workloads, and decide when to scale.*

CCC 由 7 个遵循 [Agent Skills 规范](https://agentskills.io/specification)的 `SKILL.md` 组成。它辅助分析和决策，不以用完 Universal Credits（UC）为目标，也不会自行连接 OCI 账户、修改资源或执行迁移。

## 快速上手

1. 打开 [GitHub 仓库](https://github.com/nicklcpeng/Cloud-Consumption-Copilot)，在 **Code** 菜单选择 **Download ZIP**，或使用以下任一种命令克隆：

   **GitHub CLI：**

   ```bash
   gh repo clone nicklcpeng/Cloud-Consumption-Copilot
   cd Cloud-Consumption-Copilot
   ```

   **Git（HTTPS）：**

   ```bash
   git clone https://github.com/nicklcpeng/Cloud-Consumption-Copilot.git
   cd Cloud-Consumption-Copilot
   ```

2. 在 **Codex** 中打开仓库根目录；如果用 Codex CLI，在根目录启动 `codex`。Codex 从 `.agents/skills/` 发现这 7 个技能，不需要插件市场，也不需要创建 `.codex/skills/` 联接。
3. 在输入框键入 `$`，选择 `ccc`，再附上下面的示例。在自己的项目使用时，将**全部 7 个子目录**一起复制到目标项目的 `.agents/skills/`，保留并列结构；只复制 `ccc/` 无法保留它对其他技能的引用。

**兼容性：**已在本地 Codex 验证 7 个技能的发现与加载。Claude Code、Qwen Code 等其他客户端的安装和路由未验证。参见 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills)。

### 模拟案例

> **模拟案例：**用 `ccc` 做全流程分析。某连锁零售集团的 OCI UC 年度承诺为 20 万美元，合同有效期 12 个月，已过 8 个月，已核销 6.8 万美元。电商业务目前运行在 AWS，计划在目标 OCI Region 试点多语言导购。交易主数据与个人数据须留在指定数据域，试点只使用获批的商品资料。请区分已知事实、用量估算和待确认项，并列出扩大试点的条件。

默认输出：**UC 健康度与卡点 → 场景、架构和计费项 → 六页 QBR 大纲**。这里的 6.8 万美元只能用于看核销进度；没有账单明细就不推断费用归属。可评估用获批的商品资料做 RAG，再用试点的业务指标和实际用量判断是否扩量。模拟数据不代表真实客户、计费或上线成果。

只给一句「客户想扩大 OCI 用量，帮我看看」也可以测试澄清分支。CCC 根据 **UC 合同与进度、目标区域、当前承载环境、业务目标或数据限制**四类事实判断；**不足两类**时，先问 3–4 个具体问题，而不是编造方案。 默认不推断客户的国别、股权背景或跨境意图；只有案例明确涉及跨境要求或跨司法辖区的数据流时，才追加相关合规问题。

## 为什么使用 CCC

| 痛点 | CCC 提供的帮助 |
| --- | --- |
| **额度闲置，不知道下一个负载在哪** | 诊断 UC 进度、打包额度和到期风险，按业务价值、数据边界与团队就绪度筛选可试工作负载。 |
| **PoC 跑通了，不知道能不能进生产** | 输出可演练的切流与回滚计划、验收门槛和交付分工；客户团队人手不足时，列出需确认的 Oracle 原厂支持选项。 |
| **账单知道总额，不知道由谁、因何产生** | 按 Region、Compartment、Service 和标签拆解实际费用，区分已证实归属、未归属费用和待核查线索。 |
| **技术方案讲得通，CFO 还不能批预算** | 用同口径 TCO 核查 Egress 与归档费用。验证净节省并经财务确认后，再提出将释放的预算投向 OCI 核心负载。 |

## 技能架构

**1 个总控 + 3 个共享核心 + 3 个按需专项。**

**默认全流程：** `ccc` → `scan-consumption` → `match-usecase` → `pitch-qbr`。三个专项按需调用，不会自动混入主线。

| 分工 | Skill | 主要交付物 |
| --- | --- | --- |
| 总控 | [`ccc`](.agents/skills/ccc/SKILL.md) | 信息充足度检查、Sales／SE 分工、按需求路由 |
| 共享核心 | [`scan-consumption`](.agents/skills/scan-consumption/SKILL.md) | UC 健康度表、合同进度与核销缺口、到期风险、运维与资源就绪度 |
| 共享核心 | [`match-usecase`](.agents/skills/match-usecase/SKILL.md) | 分档场景、按实际拓扑绘制的 Mermaid 架构、资源与月度 UC 预估、数据及切流护栏 |
| 共享核心 | [`pitch-qbr`](.agents/skills/pitch-qbr/SKILL.md) | 面向 CIO／CFO 的六页 QBR **大纲**、商业测算与异议应答 |
| 专项 | [`trace-cloud-cost`](.agents/skills/trace-cloud-cost/SKILL.md) | 从已发生的 OCI 费用追溯服务、工作负载和团队，分开列出证据与待核查线索 |
| 专项 | [`counter-competitor`](.agents/skills/counter-competitor/SKILL.md) | 友商同口径 TCO、可验证的预算置换建议、CTO／CFO 对话要点 |
| 专项 | [`plan-migration`](.agents/skills/plan-migration/SKILL.md) | 工具选型与四阶段手册：网络和环境 → 全量导入与 CDC → 双轨只读校验 → 切流与回滚 |

### 专项调用示例

- **账单溯源：**「用 `ccc` 拆解这份脱敏的 OCI 费用 CSV，按 Region、Compartment、Service 和标签找出费用归属。」→ `trace-cloud-cost`
- **竞品防御：**「用 `ccc` 对比客户收到的同区域 AWS 报价，按相同流量、归档恢复要求和合同周期算 TCO。」→ `counter-competitor`
- **迁移规划：**「用 `ccc` 规划将 AWS RDS MySQL 迁往目标 OCI Region，列出停写窗口、CDC 校验、目标端开始写入后的回滚条件和迁移期消耗。」→ `plan-migration`

## 仓库结构

```text
.
├── README.md
└── .agents/
    └── skills/
        ├── ccc/SKILL.md
        ├── scan-consumption/SKILL.md
        ├── match-usecase/SKILL.md
        ├── pitch-qbr/SKILL.md
        ├── trace-cloud-cost/SKILL.md
        ├── counter-competitor/SKILL.md
        └── plan-migration/SKILL.md
```

## 使用边界

- **费用与权益：**把用量、预估费用、实际核销的 UC 和新增现金支出分开。Egress 免费档、Support Rewards 和 UC 适用范围按实际订单、Region、计费项和发票复核，不作默认承诺。预测节省不等于已释放现金预算。
- **迁移与数据：**零停机是待演练的目标，不是保证；Oracle 原厂支援以书面确认的范围和排期为准。未经客户批准，不执行生产切流或数据出域。使用合成或获准脱敏的数据，不提交真实客户账单、内部报价或凭证到公共仓库。

## 获取帮助

- **找不到技能：**确认 Codex 打开的是仓库根目录，且 `.agents/skills/` 下有齐全的 7 个技能目录。
- **发现问题或有使用疑问：**发布后，如仓库已启用 **Issues**，请提交使用的 Codex 版本、相关技能、复现步骤、预期结果和实际结果。示例请使用合成或获准脱敏的数据。如未启用 Issues，请联系仓库所有者或项目联系人。

## 维护与贡献

维护事宜请联系仓库所有者或项目联系人；具体维护者名单尚未公布。仓库发布后，已合并的贡献可在提交记录中查阅。

如仓库接受贡献，可先通过 Issues 说明改动目的，再提交 **Pull Request**。修改技能时，请保留 `SKILL.md` 结构，并随变更提供一个不含敏感数据的验证示例。涉及总控路由时，请说明默认流程和按需调用是否有变化。

## 发布与许可

当前仓库未附开源许可证。对外发布或授权他人复用前，请由有权授权方确认公开范围与许可，并添加获准的 `LICENSE` 文件。
