> **Antigravity 模型分配规范（v1）**：本项目仅在授权的软件开发工作包由 Antigravity 单主执行时，读取并遵循 Project Orchestrator 中央[《Antigravity 模型分配与额度管理规范》](https://github.com/yrgpcn/project-orchestrator/blob/d2c6c5c96da573183dc0948cd441f74ef2e66791/docs/ANTIGRAVITY-MODEL-ROUTING.md)（已审核合并源提交 `d2c6c5c96da573183dc0948cd441f74ef2e66791`）。沿用既有 `manual-pr` 更新机制，不复制全文；项目更严格门禁优先。执行器设置不保证所有子 Agent 的默认模型，按中央规范分配并核实实际模型。无法核实时如实记录。运行中的任务继续按原授权及租约执行，安全交接后才采用；不启动额外任务、不擅自切换正在运行的模型、不触发部署或扩大权限。

> **Project Orchestrator v2.5｜单主 Agent 全流程自主交付（默认）**（源提交 `736892859afad88fe66d9498af9d857762c61acb`）
>
> ChatGPT 启动前一次性编排可形成完整成果的全部已授权剩余任务，明确范围、依赖、验收与审批边界；完整要求先存 GitHub Issue/PR，用户只需复制简短执行入口。未授权 backlog 不自动纳入。
>
> 单主 Codex 或 Antigravity 负责完整工作包，按工具、账号和额度实际支持的最大有用并发（`max_supported`）自行分工、隔离工作区、协调依赖并集成；额度不足则降低并发，不重复劳动。自主完成开发、适用测试、诊断整改、必要构建/打包、集成、文档及与实现者职责隔离的内部独立复审；普通发现自行整改并定向复测，简单任务如实记录不适用，不伪造正式 Review。
>
> 默认不安排阶段性 ChatGPT 审核或逐阶段指令。全部已授权未阻塞工作及内部复审整改完成后，一次性回写 GitHub 最新 HEAD、真实验证与残余问题，由 ChatGPT 最终独立终审及合并判断。仅重大需求/架构冲突、安全/隐私风险、权限/费用/生产等保留审批、超授权、真实外部/额度阻塞或整改预算耗尽等例外提前升级；只暂停受影响部分，其他独立安全任务继续。
>
> 保留既定每个失败签名默认最多三轮有实质变化的整改预算、低概率非关键问题暂缓、按需 CI/CircleCI、正式独立 Review、exact-HEAD、原生分支保护和用户审批；项目更严格规则优先。下文旧版阶段性审核或可选自主交付表述仅作历史，现行以本条为准。仅规范迁移，不授权自动派发、跨机自动执行、自动合并、定时器、通知、部署或扩大权限。

# AGENTS.md — filelist-generator

当前采用 [Project Orchestrator v2](https://github.com/yrgpcn/project-orchestrator/tree/c1838a3e67b01ff5e1fc756fdd594270391af5d5)。接手先读 `README.md`、`docs/STATE.md`、`docs/ROUTING.md` 和当前 Issue/PR。

只在已授权范围内由单主 Codex 完整交付并自主修复普通问题；可用隔离子 Agent，ChatGPT 最终审核。WorkBuddy 不参与新分派。**引入项目时不做 CI 预检；仅实际使用 CI 或当前门禁要求 CI 时检查 CircleCI/Actions 可用性**。保留本仓库既有业务、安全、隐私、数据、发布与环境许可限制。没有额外授权不得执行外部或生产操作。

## Project Orchestrator v2.5 治理规范（source commit `e753fa739a4b2c8940735c4788518c76625d73b1`）

- **执行引擎与并发**：支持单主 **OpenAI Codex**（`agent:codex`）或 **Google Antigravity**（`agent:antigravity`），通过 `task-lease/v1` 互斥；主 Agent 按运行环境实际支持的最大并发数（`max_supported`，不设固定上限）协调隔离子 Agent；**ChatGPT**（`agent:chat`）负责规划与 exact-HEAD 独立终审，严禁自我批准。
- **历史兼容**：旧 WorkBuddy / v1.4 / v2.0 描述保留只读归档，新任务路由至 `agent:codex` 或 `agent:antigravity`。
- **仓库权威与简短入口**：完整任务规格、授权范围、验收标准与证据存放在 GitHub Issue/PR；用户仅需提供简短入口指令；结果与证据回写仓库。
- **分级预授权**：Tier 1 常规工程与普通缺陷在单工作包内自主交付（不影响核心功能与数据安全的极低概率边界问题可记录暂缓）；Tier 2 低风险自动合并默认关闭（`tier2_low_risk_merge: false`）；Tier 3 高风险、付费、生产、权限及敏感数据变更须经 Chat 明确用户授权。
- **CI 策略**：仅当任务实际使用 CI 或 CI 为当前门禁时核查可用性及 CircleCI 备选，不修改 workflow 规避真实 required checks。
- **阶段自动化边界**：当前基线为 `STAGE_ACCEPTED_READ_ONLY_MANUAL_HANDOFF / AUTONOMOUS_DISPATCH_BLOCKED`（`PREPARED_NOT_DISPATCHED`）；准备好的文档/评论不自动唤醒代理，未安装本地调度器，不启用实验性 `execution-dispatch` 或自动合并。
