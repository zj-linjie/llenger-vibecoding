<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<p align="center">
  <img src="assets/readme/hero.webp" width="100%" alt="llenger-vibecoding 概念插画：How 梳理系统，Feature 完成功能，Debug 追查根因">
</p>

# llenger-vibecoding

**看懂项目，做出功能，修到根因。**

十个轻量开发工作流和三个可选的 **Codex** 子代理快捷入口。PR 和 GPTSeek 当前面向 **Codex**，其余八个工作流支持 **Codex / ZCode**。Feature 和 Debug 以实际验证和独立 Review 收尾。

[选一个入口](#选一个入口) · [安装](#安装) · [宿主与审查](#宿主与审查) · [设计与验证](#设计与验证)

## 选一个入口

### 📋 Agents · 写好项目级指令

为新建或已有项目生成精简的 `AGENTS.md`，也可以更新或只读检查已有文件。用项目实际采用的命令和约定指导后续会话。

```text
$llenger-agents 为当前项目生成精简的 AGENTS.md。
```

### 🧭 How · 先看懂，再决定怎么改

理解陌生开源项目，梳理运行链路、部署关系与后续修改入口。默认只读，在对话里交付。

```text
$llenger-how 帮我理解这个开源项目，重点看部署方式、模型请求链路，
以及接入自定义 provider 应该改哪里。
```

### 🛠️ Feature · 把想法做成可验收的功能

收敛目标、范围和验收条件。开始实现时默认在当前目录创建或复用本地功能分支，再完成开发、验证和独立审查。是否另开 worktree 由你决定。

```text
$llenger-feature 给任务列表增加按状态筛选，先结合现有代码收敛需求。
```

### 🔍 Debug · 从现象追到故障源头

从截图、报错或一句故障描述出发，查证根因，针对性修复并回归验证。

```text
$llenger-debug 搜索结果翻到第二页后切换筛选条件，页面显示为空，
请追查并修复。
```

### 🧾 Review · 独立检查已有改动

接手普通对话、其他 Agent 或自己完成的代码，明确审查范围，交给已有 Reviewer 独立检查并核实证据。默认交付审查发现；说“审查并修复”时，再由主 Agent 修复、验证并复审。

```text
$llenger-review 检查当前分支相对 main 的改动，重点看 provider 接入是否完整。
```

### 🧪 Ablation · 验证一个机制值不值得留

在隔离副本中一次改动一个机制，用相同场景对照行为和成本，再决定保留、删除或合并。

```text
$llenger-ablation 评估第二层缓存是否还有价值，用相同输入对照命中、失败恢复和耗时。
```

### 🔀 Upstream Merge · 同步作者上游

先查目标版本的上游风险，再合并、分层验证并用旧基线归因失败；按授权构建与装机。

```text
$llenger-upstream-merge 把作者上游的目标版本合入当前 fork，先检查回滚和死锁信号，
完成本地合并与验证。
```

### 🧹 Clean · 确认范围后清理构建缓存

只读检查磁盘与项目构建产物，列出具体路径、占用和影响；用户确认要清理的对象后才执行。

```text
$llenger-clean 检查开发项目有哪些构建缓存可以清理。
```

### 📬 PR · 提交与 PR 交付

先核对本地提交、源分支、目标仓库和 PR 状态，再从已有进度继续。在这个入口里，「提交」包含推送和远端核验，「只 commit」止于本地。

```text
$llenger-pr 把这次改动提个 PR，先别合并。
$llenger-pr 把这个工作分支合进 main。
$llenger-pr 提交当前改动。
```

### 🧠 GPTSeek · GPT 拆解和验收，DeepSeek 执行

GPT 主 Agent 制定方案，通过 Codex 原生 `spawn_agent` 派发任务，检查实际改动并运行关键验证。OpenCode Go 的 DeepSeek 子代理负责实现、测试和返工。

```text
$llenger-gptseek 为搜索框增加键盘导航，补上回归测试。
$llenger-gptseek fast 修复搜索结果重复的问题，验证分页场景。
```

每次调用默认使用 **DeepSeek V4.1 Flash**。只有明确指定 `fast` 才使用 **Flash Fast**。同一次任务的所有子代理沿用所选模型，派发失败时会报告原因。

十个工作流各自独立。How 不作为开发的前置步骤；已有 handoff 继续承接工作进度。

### 子代理快捷入口 · 仅限 Codex

用 [`$explore`](skills/explore/SKILL.md) 指定 Explorer，用 [`$deep`](skills/deep/SKILL.md) 指定 DeepExplorer。[`$compare`](skills/compare/SKILL.md) 让两者独立定位同一问题，由主 Agent 核对分歧。

```text
$explore 找出登录入口。
$deep 追踪会话刷新的调用路径。
$compare 核对会话过期后是否重试。
```

三个入口均需显式调用，按需[单独安装并配置角色](docs/multi-agent.md)。

## 安装

克隆仓库，将 Skill 链接到用户级目录。以下适用于 macOS / Linux shell 的首次安装：

```sh
git clone https://github.com/zj-linjie/llenger-vibecoding.git
cd llenger-vibecoding

mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/llenger-agents" "$HOME/.agents/skills/llenger-agents"
ln -s "$PWD/skills/llenger-how" "$HOME/.agents/skills/llenger-how"
ln -s "$PWD/skills/llenger-feature" "$HOME/.agents/skills/llenger-feature"
ln -s "$PWD/skills/llenger-debug" "$HOME/.agents/skills/llenger-debug"
ln -s "$PWD/skills/llenger-review" "$HOME/.agents/skills/llenger-review"
ln -s "$PWD/skills/llenger-ablation" "$HOME/.agents/skills/llenger-ablation"
ln -s "$PWD/skills/llenger-upstream-merge" "$HOME/.agents/skills/llenger-upstream-merge"
ln -s "$PWD/skills/llenger-clean" "$HOME/.agents/skills/llenger-clean"
ln -s "$PWD/skills/llenger-pr" "$HOME/.agents/skills/llenger-pr"
ln -s "$PWD/skills/llenger-gptseek" "$HOME/.agents/skills/llenger-gptseek"
```

已安装的 Skill 跳过对应链接命令；`ln -s` 不覆盖同名目标。链接指向本仓库，移动仓库后需更新链接。若未出现，重启宿主后重试。

从 `llenger-merge` 升级时，安装新链接并移除旧链接，改用 `llenger-upstream-merge`。

在目标项目中使用上面的调用示例。ZCode 的已有入口将调用名称的 `$` 换成 `/`，例如 `/llenger-review`。`$llenger-pr` 和 `$llenger-gptseek` 仅支持 Codex。

## 工作方式

| 入口 | 怎样推进 | 交付到哪里 |
| --- | --- | --- |
| [Agents](skills/llenger-agents/SKILL.md) | 核对项目依据 → 提炼约定 → 检查结果 | 项目级 `AGENTS.md` 或只读建议 |
| [How](skills/llenger-how/SKILL.md) | 问题 → 调用链与部署关系 → 修改建议 | 只读调查结果 |
| [Feature](skills/llenger-feature/SKILL.md) | 任务书 → 实现 → 验证 → 独立 Review | 本地功能变更 |
| [Debug](skills/llenger-debug/SKILL.md) | 现象 → 根因证据 → 修复 → 回归 → 独立 Review | 本地故障修复 |
| [Review](skills/llenger-review/SKILL.md) | 明确范围 → 独立审查 → 核实证据；按需修复并复审 | 审查发现 |
| [Ablation](skills/llenger-ablation/SKILL.md) | 建立基线 → 单变量对照 → 按证据取舍 | 对照结果和取舍建议 |
| [Upstream Merge](skills/llenger-upstream-merge/SKILL.md) | 上游预检 → 合并 → 定向验证 → 基线归因 → 按授权交付 | 上游合入及验证结果 |
| [Clean](skills/llenger-clean/SKILL.md) | 只读盘点 → 列出具体对象 → 用户确认 → 清理核验 | 清理结果和空间变化 |
| [PR](skills/llenger-pr/SKILL.md) | 核对状态与目标 → 继续已授权的操作 → 回读结果 | 本地提交、远端分支或 GitHub PR |
| [GPTSeek](skills/llenger-gptseek/SKILL.md) | GPT 拆解 → DeepSeek 执行 → GPT 验收 | 任务产物、模型分工与验证结果 |

- **范围先清楚。** 查得到的问题先查，影响产品方向和验收的选择再集中讨论。
- **证据能核查。** 区分源码事实、运行观察与推断；测试关注行为，验证确认运行版本和关键副作用。
- **流程保持轻量。** 所有 Skill 都是纯指令，角色示例可选，链接 Skill 不会更改已有角色和模型。

除 Feature 默认准备本地功能分支外，创建分支、commit、push、PR、合并和部署等操作按会话授权执行。缺少验证或独立审查时，会明确报告尚未完成的部分。

## 宿主与审查

**GPTSeek** 需要 Codex 支持指定子代理模型，并能通过 OpenCode Go 访问所选模型。使用 Magpie 时，在 **Agent → Codex → 详情** 开启「Codex 子代理可用任意模型」，然后新建一个 Codex 会话。之后在该会话中调用 Skill 即可，无需为每个子任务手动新建会话。

**How / Feature / Debug / Review** 在大型仓库中初步查找后仍需跨模块定位时，由主 Agent 调用已有的 `Explorer` 只读定位。简单定位或角色不可用时由主 Agent 继续。**Agents / Ablation / Upstream Merge / Clean / PR** 由主 Agent 完成。

**Feature / Debug / Review** 需要宿主提供子 Agent 调用能力及已配置的 `Reviewer` 才能完成独立审查。

- **Codex：** 例如 `~/.codex/agents/Reviewer.toml`，以新鲜上下文独立审查。
- **ZCode：** 复用 `~/.zcode/agents/Reviewer.md`，每次调用使用全新上下文。

Reviewer 只审查，不修改被审代码或派生子代理；主 Agent 处理发现并负责验收。角色不可用时，继续可完成的工作，并明确报告「独立 Review 未完成」。

<details>
<summary>调用策略与宿主说明</summary>

Codex 可以根据自然语言请求调用 How 和 Review。用户明确要求排查或修复具体故障时可隐式调用 Debug，磁盘或构建缓存问题仍可隐式调用 Clean。Agents、Feature、Ablation、Upstream Merge、PR 和 GPTSeek 继续通过 `$` 点名调用。ZCode 的已有入口按斜杠命令调用。

仓库不提供 Reviewer 角色文件，不改变现有角色或模型设置。安装与发现方式参考 [Codex Skill 文档](https://learn.chatgpt.com/docs/build-skills)。

</details>

## 设计与验证

Feature、Debug 已有实战使用反馈。Agents、How、Review、Upstream Merge 的验证范围和真实项目未覆盖项见 [验证记录](docs/validation.md)，确认后的需求见 [任务书](docs/task-spec.md)。

选择性借鉴 [pstack](https://github.com/cursor/plugins/tree/main/pstack) 的项目理解、职责边界、根因判断和行为验证理念，按个人开发习惯重新编写。后续迭代继续围绕实际使用中的问题展开。
