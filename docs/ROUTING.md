> **Project Orchestrator v2.5｜单主 Agent 全流程自主交付（默认）**（源提交 `736892859afad88fe66d9498af9d857762c61acb`）
>
> ChatGPT 启动前一次性编排可形成完整成果的全部已授权剩余任务，明确范围、依赖、验收与审批边界；完整要求先存 GitHub Issue/PR，用户只需复制简短执行入口。未授权 backlog 不自动纳入。
>
> 单主 Codex 或 Antigravity 负责完整工作包，按工具、账号和额度实际支持的最大有用并发（`max_supported`）自行分工、隔离工作区、协调依赖并集成；额度不足则降低并发，不重复劳动。自主完成开发、适用测试、诊断整改、必要构建/打包、集成、文档及与实现者职责隔离的内部独立复审；普通发现自行整改并定向复测，简单任务如实记录不适用，不伪造正式 Review。
>
> 默认不安排阶段性 ChatGPT 审核或逐阶段指令。全部已授权未阻塞工作及内部复审整改完成后，一次性回写 GitHub 最新 HEAD、真实验证与残余问题，由 ChatGPT 最终独立终审及合并判断。仅重大需求/架构冲突、安全/隐私风险、权限/费用/生产等保留审批、超授权、真实外部/额度阻塞或整改预算耗尽等例外提前升级；只暂停受影响部分，其他独立安全任务继续。
>
> 保留既定每个失败签名默认最多三轮有实质变化的整改预算、低概率非关键问题暂缓、按需 CI/CircleCI、正式独立 Review、exact-HEAD、原生分支保护和用户审批；项目更严格规则优先。下文旧版阶段性审核或可选自主交付表述仅作历史，现行以本条为准。仅规范迁移，不授权自动派发、跨机自动执行、自动合并、定时器、通知、部署或扩大权限。

> **当前有效路由：Project Orchestrator v2.5**（`e753fa739a4b2c8940735c4788518c76625d73b1`）。新任务由 `agent:chat`（ChatGPT）负责规划、边界决策与 exact-HEAD 独立终审；执行由单主 `agent:codex` 或 `agent:antigravity`（`task-lease/v1` 互斥）按 `max_supported` 并发协调隔离子 Agent 完成，并自主整改 Tier 1 普通工程问题（不得自我批准）。已停用的 WorkBuddy 仅保留历史归档；Runner/CI 仅在任务实际使用或门禁需要时验证（Actions 外部阻塞时可评估已授权 CircleCI，不绕过 required checks）。完整要求存 GitHub 仓库、用户仅用简短入口、结果回写仓库；Tier 2 自动合并默认关闭，Tier 3 高风险/生产/权限/数据变更须用户明确授权；当前阶段边界为 `STAGE_ACCEPTED_READ_ONLY_MANUAL_HANDOFF / AUTONOMOUS_DISPATCH_BLOCKED`。

# filelist-generator — Project Orchestrator v2 工作路由

- **ChatGPT（agent:chat）**：需求、设计、风险、任务编排、独立审核、合并准备度与用户授权事项。
- **单主 Codex（agent:codex）**：在一次已授权工作包内完整开发、普通缺陷自主修复、必要验证和交付报告；按明确文件边界分派 Codex 子 Agent，独立审核不可自批。
- **实际环境**：本机、浏览器、服务器或外部服务只由具备该访问条件且获授权的 Codex/操作方执行。不使用 WorkBuddy 作为新任务角色。
- **Runner/CI**：独立验证，不是 agent；**首次引入 v2 不检查 CI**，实际使用 CI 或 CI 属于当前必要门禁时才检查可用性。若 GitHub Actions 因账单/额度/runner 无法运行，应主动评估已授权 CircleCI，但不得跳过原生 required checks。
- **GitHub**：Issues/PR/当前 HEAD 和检查结果为可追溯事实来源；无真实执行通道不得把准备好的任务称作已经派发。

**交付优先**：首次任务覆盖完整可交付范围，普通缺陷由主 Codex 在同一工作包自主整改；不处理没有现实影响的极端低概率问题（须记录），核心功能、数据安全与权限边界不豁免。迁移不修改本项目应用、测试脚本、部署或发布权限。
