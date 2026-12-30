# llenger-vibecoding 任务书

2026-11-04 创建，2026-11-09 新增 How、Review 并增强 Feature、Debug，2026-11-16 按 P-ZJ-5 提案新增 Merge，2026-11-20 新增 Agents，2026-11-28 增加 Codex PR 入口。2026-12-01 将 Merge 更名为 Upstream Merge，并明确 PR 的分支交付规则。

## 目标与范围

提供十个轻量工作流和三个可选的子代理快捷入口。PR、GPTSeek 和三个快捷入口面向 Codex，其余工作流支持 Codex 与 ZCode。

- `$llenger-agents`：核对项目实际约定 → 创建或精简项目级 `AGENTS.md`；只读检查在对话中给出建议。
- `$llenger-how`：只读理解项目或子系统 → 运行链路与部署关系 → 后续迭代入口；与已有 handoff 分工。
- `$llenger-feature`：想法 → 需求讨论 → 任务书 → 开发 → 验证 → 独立 Review → 交付。
- `$llenger-debug`：截图、报错或现象 → 调查与根因证据 → 修复 → 回归验证 → 独立 Review → 交付。
- `$llenger-review`：已有代码或变更 → 明确范围与预期 → 独立审查 → 核实并交付发现；用户要求时修复、验证并复审。
- `$llenger-ablation`：建立基线 → 单变量对照 → 按行为与成本取舍，按授权实施并验证。
- `$llenger-upstream-merge`：将作者上游合入 fork，检查上游风险、分层验证并用基线归因；按授权构建与装机，只读评估请求止于调查。
- `$llenger-clean`：盘点清理候选 → 确认范围 → 清理并核验。
- `$llenger-pr`：核对 Git 与 GitHub 状态，按仓库规则和当前授权交付工作分支、提交或 PR，并核验结果。
- `$llenger-gptseek`：GPT 拆解与验收，DeepSeek 执行。
- `$deep`、`$explore`、`$compare`：分别派 DeepExplorer、Explorer 或两者独立只读探索。模型由角色配置决定，调用失败时报告缺口。

需求明确时直接推进；模糊时先结合项目上下文调查，再讨论影响实现的关键问题。Feature 任务书包含目标、范围、实现思路、验收条件和待定事项；Debug 诊断记录包含现象、复现方式、根因证据、修复方案和验证方法。

## 已确认的共同约束

- Codex 可隐式调用 How、Review 和 Clean。Debug 仅在用户明确要求排查或修复具体故障时隐式调用。Agents、Feature、Ablation、Upstream Merge、PR、GPTSeek 和三个快捷入口保留显式调用。
- Agents 由主 Agent 完成，写入范围限于目标项目指令文件，复用仓库证据和已有约定。
- How 由主 Agent 只读调查，默认在对话交付，不依赖 Reviewer，不作为其他 Skill 的前置步骤。
- How、Feature、Debug、Review 在大型仓库中初步查找后仍需跨模块定位时，由主 Agent 调用一个既有 Explorer 只读定位关键文件与调用路径。简单定位或角色不可用时由主 Agent 继续。
- Upstream Merge 由主 Agent 完成，不强制子 Agent；使用目标项目文档维护环境配方、版本规则和已知失败数据，不把案例与本机数据内嵌到通用 Skill。
- Feature、Debug 由主 Agent 负责实现、验证、修正审查发现的问题与最终验收；现有 Reviewer 以新鲜上下文独立审查稳定后的变更。
- Review 由主 Agent 调度一个既有 Reviewer，默认保持被审代码不变；Explorer 仅定位、ExpertAdvisor 仅专项分析、Executor 仅在获准修复后按需实现，均不代替 Reviewer，也不由 Reviewer 派生。
- 不增加其他强制子 Agent，不启动完整 Team Mode，不新增 Python 脚本或调度器，角色 TOML 仅作可选示例；保留现有 Team Mode。
- Reviewer 只审查相关变更，涵盖相关未跟踪文件；Feature、Debug 或获准修复的 Review 由主 Agent 处理阻塞问题并复审；仅审查时交付发现。
- 无法复现、未执行测试、Reviewer 不可用以及剩余风险均如实报告，不编造成功。
- Feature 仅在开始实现时默认创建或复用本地功能分支，沿用用户选择的工作目录，是否另开 worktree 由用户决定。其他分支操作按当次指令执行。
- Feature、Debug 默认交付止于本地修改、必要验证和独立审查；How 默认交付只读解释，Review 默认交付审查发现。commit、push、PR、合并和其他外部写入按当次指令执行。
- 安装 Skill 不写入模型或角色配置。探索角色可参考 examples/codex/agents，审查复用目标环境已有的 Reviewer。

## 验收

1. Skill 目录符合结构标准，名称与目录一致。Codex 能从自然语言识别只读理解、独立审查和具体故障排查。普通开发请求按当前任务推进。
2. 使用一次真实小型 Feature，覆盖需求收敛、实现、验证、独立 Review 和交付。仅讨论时不建分支，开始实现时默认从明确的基线创建功能分支或复用同一任务的分支。遇到其他任务的分支或可能混入的改动时先确认，不自动创建 worktree 或执行 Git 交付操作。
3. 使用一次真实截图或故障描述：能自主定位，给出可核查的根因证据，修复并验证，完成独立 Review。
4. Reviewer 不可用或证据不足时明确报告受阻环节，不冒充完成。
5. How 围绕具体问题提供可核查的运行链路和修改入口，区分源码事实与部署观察，保持只读边界。
6. Feature 在跨模块修改前确认职责及扩展点；Debug 判断触发状态合法性，并在同一前提下两次修复失败后直接验证该前提。两者按风险验证真实路径及实际构建，以行为契约检验测试质量。
7. Review 能确定并披露审查基线、版本和各类相关改动，使用新鲜上下文 Reviewer，区分运行复现、静态因果证据和待验证风险；默认不修改被审代码。
8. Review 获准修复后由主 Agent 或 Executor 实现、验证，再交 Reviewer 复审；角色不可用时明确独立审查未完成，不以自查替代。
9. Upstream Merge 遇到相关上游回滚/死锁信号、证实的浏览器回归或版本撞号时交用户决策；浏览器检查映射变更影响路径并默认单 worker；失败采用相同条件下的合并前基线对照，基线同样失败不自动判作 flaky；报告实际交付与未验证范围。
10. Agents 能为新项目写入已确认的约定，为已有项目提炼有依据的命令和限制，更新时保留仍有效的规则，并保持检查模式只读。
11. PR 入口能根据现有状态补齐推送、更新或创建 PR，识别 fork 和上游目的地，按仓库规则处理指定目标分支并核验 GitHub 合并结果。合并和提交同时出现时，根据 PR 是否已包含本次交付内容判断从哪一步继续。
12. Ablation 在相同条件下比较单个机制变更前后的结果，覆盖相关失败场景。只评估时在隔离副本实验，按证据交付取舍建议。

快捷入口验收需核对显式选择、未点名对照、实际角色和调用结果。双角色仅一方返回时不得报告交叉验证通过。

结构校验、隔离样例验证与真实项目验收分别记录；前两者不能替代真实使用验收。

## 来源

- [ZJ-24 · Feature Skill](https://linear.app/zjlinjie/issue/ZJ-24)
- [ZJ-25 · Debug Skill](https://linear.app/zjlinjie/issue/ZJ-25)
- [ajiang-ablation](https://github.com/NanmiCoder/ajiang-vibe-coding-skills/blob/1c769858fa635515731260bb58f06ffd17096178/skills/ajiang-ablation/SKILL.md) 提供了单变量对照与按证据退役旧机制的思路。
- [ZJ-30 · pstack 吸收讨论](https://linear.app/zjlinjie/issue/ZJ-30)：此前落实 How 与开发修复规则增强；Review 延续其中证据原则，并按用户确认的角色分工落实，其余候选不在范围内。
- [P-ZJ-5 · llenger-merge 提案](https://linear.app/zjlinjie/document/llenger-merge-skill-提案上游合并经验沉淀03128-回滚事件-11f8c9691044)：采用五段工作流，将案例数据留在目标项目，并收紧失败归因的证据要求。

原任务单中的 `$feature`、`$debug` 已按本次讨论更名；本文件记录确认后的实现范围，不改动 Linear 原任务单。
