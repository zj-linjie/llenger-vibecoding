<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center">
  <img src="assets/readme/hero.webp" width="100%" alt="llenger-vibecoding concept illustration: How maps a system, Feature builds a change, Debug traces a root cause">
</p>

# llenger-vibecoding

**Understand the project. Build the feature. Fix the root cause.**

Ten lightweight coding workflows and three optional **Codex** agent shortcuts. PR and GPTSeek are currently available for **Codex**. The other eight workflows support **Codex / ZCode**. Feature and Debug finish with verification and independent review.

[Choose an entry point](#choose-an-entry-point) · [Install](#install) · [Hosts and review](#hosts-and-review) · [Design and validation](#design-and-validation)

## Choose an entry point

### 📋 Agents · Write project instructions

Create a concise `AGENTS.md` for a new or existing project, or update or inspect a file already in place. Ground the instructions in the project's actual commands and conventions.

```text
$llenger-agents Create a concise AGENTS.md for this project.
```

### 🧭 How · Understand before deciding what to change

Explore an unfamiliar open-source project: runtime flow, deployment relationships, and where a future change belongs. Read-only by default, with findings delivered in the conversation.

```text
$llenger-how Walk me through this open-source project: deployment,
the model request path, and where I would add a custom provider.
```

### 🛠️ Feature · Turn an idea into a verifiable change

Settle the goal, scope, and acceptance criteria. When implementation starts, Feature creates or reuses a local feature branch in the current directory by default. You decide whether to open a separate worktree. Feature then implements the change, verifies it, and gets an independent review.

```text
$llenger-feature Add status filtering to the task list.
Use the existing code to clarify the requirements first.
```

### 🔍 Debug · Trace the symptom to its source

Start with a screenshot, error, or short description. Establish the root cause, apply a targeted fix, and check for regressions.

```text
$llenger-debug Search results go blank when I change filters on page two.
Investigate and fix it.
```

### 🧾 Review · Independently check existing changes

Review code from a regular chat, another agent, or your own work. Establish the scope, use the existing Reviewer, and check the evidence. Findings are the default delivery; ask to review and fix when you want the main agent to apply fixes, verify, and obtain a fresh review.

```text
$llenger-review Review this branch against main.
Focus on whether the provider integration is complete.
```

### 🧪 Ablation · Test whether a mechanism earns its place

Change one mechanism at a time in an isolated copy. Compare behavior and cost under the same conditions before deciding what to keep, remove, or combine.

```text
$llenger-ablation Check whether the second cache layer still helps.
Compare cache hits, failure recovery, and latency with the same inputs.
```

### 🔀 Upstream Merge · Integrate the author's upstream changes

Check upstream risks before merging, verify the affected paths, and compare failures with the old baseline. Build and install when authorized.

```text
$llenger-upstream-merge Merge the target upstream version into this fork.
Check for reverts and deadlocks first, then merge and verify locally.
```

### 🧹 Clean · Confirm before clearing build caches

Inspect disk usage and build artifacts, list exact paths and consequences, and clean only the items the user confirms.

```text
$llenger-clean Find build caches I can clean in my development projects.
```

### 📬 PR · Commit changes and deliver pull requests

Check the local commits, source branch, target repository, and PR state, then resume where work stopped. In this skill, “提交” includes pushing and checking the remote. “Local commit only” stops at the local commit.

```text
$llenger-pr Open a PR for these changes. Leave it open for review.
$llenger-pr Merge this work branch into main.
$llenger-pr 提交当前改动。
```

### 🧠 GPTSeek · GPT plans and verifies, DeepSeek executes

The GPT lead plans the work, delegates through Codex’s native `spawn_agent`, inspects the changes, and runs key checks. DeepSeek subagents on OpenCode Go implement, test, and revise the work.

```text
$llenger-gptseek Add keyboard navigation to the search box and cover it with regression tests.
$llenger-gptseek fast Fix duplicate search results and verify pagination.
```

Each invocation defaults to **DeepSeek V4.1 Flash**. Explicitly request `fast` to use **Flash Fast**. All subagents use the selected model throughout the task. GPTSeek reports dispatch failures without switching models.

The ten workflows are independent. How is optional before development, and an existing handoff workflow continues to carry work-in-progress context.

### Agent shortcuts · Codex only

Explicitly invoke [`$explore`](skills/explore/SKILL.md) for Explorer or [`$deep`](skills/deep/SKILL.md) for DeepExplorer. [`$compare`](skills/compare/SKILL.md) sends the same question to both independently and checks conflicting evidence.

```text
$explore Locate the login entry point.
$deep Trace how the session gets refreshed.
$compare Check whether expired sessions trigger a retry.
```

[Optional setup](docs/multi-agent.md) (Chinese) · Link the desired folders from `skills/` into `~/.agents/skills/`. Reuse existing roles or copy missing [examples](examples/codex/agents/) to `~/.codex/agents/`. Choose available model IDs before starting a new thread. The DeepExplorer example uses a Magpie group. Use a read-only parent session when write protection matters.

## Install

Clone the repository and link the skills into your user-level directory. For a first installation in a macOS / Linux shell:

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

Skip links for skills already installed; `ln -s` will not overwrite existing targets. The links point to this checkout, so update them if you move it. Restart the host if the skills do not appear.

When upgrading from `llenger-merge`, install the new link, remove the old link, and use `llenger-upstream-merge`.

Use the examples above inside your target project. Existing ZCode entry points use slash commands such as `/llenger-review`. `$llenger-pr` and `$llenger-gptseek` are currently Codex-only.

## How the work moves

| Entry point | Path | Default delivery |
| --- | --- | --- |
| [Agents](skills/llenger-agents/SKILL.md) | Check project sources → distill conventions → check the result | Project `AGENTS.md` or read-only recommendations |
| [How](skills/llenger-how/SKILL.md) | Question → runtime and deployment map → change suggestions | Read-only findings |
| [Feature](skills/llenger-feature/SKILL.md) | Brief → implementation → verification → independent review | Local feature changes |
| [Debug](skills/llenger-debug/SKILL.md) | Symptom → root-cause evidence → fix → regression checks → independent review | Local bug fix |
| [Review](skills/llenger-review/SKILL.md) | Scope → independent review → evidence checks; fixes and re-review on request | Review findings |
| [Ablation](skills/llenger-ablation/SKILL.md) | Establish a baseline → change one mechanism → decide from evidence | Comparison results and a recommendation |
| [Upstream Merge](skills/llenger-upstream-merge/SKILL.md) | Upstream preflight → merge → targeted checks → baseline comparison → authorized delivery | Upstream integration and verification results |
| [Clean](skills/llenger-clean/SKILL.md) | Read-only inventory → exact items → user confirmation → cleanup and verification | Cleanup results and space recovered |
| [PR](skills/llenger-pr/SKILL.md) | Check state and destination → resume authorized actions → verify the result | A local commit, remote branch, or GitHub PR |
| [GPTSeek](skills/llenger-gptseek/SKILL.md) | GPT plans → DeepSeek executes → GPT verifies | Deliverables, model roles, and verification results |

- **Settle the scope.** Investigate what the repository can answer, then discuss choices that affect product direction or acceptance.
- **Make evidence checkable.** Separate source facts, runtime observations, and inference. Test behavior; verify the running version and important side effects.
- **Keep the workflow small.** All skills are plain instructions. Role examples are optional. Linking a skill leaves existing roles and models unchanged.

Feature prepares a local feature branch by default. All other branch creation, commits, pushes, PRs, merges, and deployments follow the authorization given in the conversation. Missing verification or independent review is reported explicitly.

## Hosts and review

**GPTSeek** requires Codex support for selecting subagent models and access to the selected model through OpenCode Go. If you use Magpie, open **Agents → Codex → Details**, enable **Codex subagents on any model**, and start a new Codex thread. Invoke the skill there. Codex manages the subagents within that thread.

**How / Feature / Debug / Review** use the existing `Explorer` for read-only code discovery when an initial search in a large repository leaves entry points or call paths to trace across modules. The main agent handles straightforward lookups or continues directly when Explorer is unavailable. **Agents / Ablation / Upstream Merge / Clean / PR** run in the main agent.

**Feature / Debug / Review** require a host with subagent support and an existing `Reviewer` role to complete independent review.

- **Codex:** for example, `~/.codex/agents/Reviewer.toml`, invoked with fresh context.
- **ZCode:** reuse `~/.zcode/agents/Reviewer.md`, with a new context on each invocation.

The Reviewer reviews only: it does not edit the code or spawn subagents. The main agent resolves findings and owns acceptance. If the role is unavailable, useful work continues and the agent explicitly reports that independent review is incomplete.

<details>
<summary>Invocation policy and host details</summary>

Codex can select How and Review from natural-language requests. Debug can be selected when the user asks to diagnose or fix a specific failure. Clean remains available for disk space and build cache requests. Agents, Feature, Ablation, Upstream Merge, PR, and GPTSeek use explicit `$` invocation. Existing ZCode entry points use slash commands.

This repository does not supply a Reviewer role file or change existing role or model settings. See the [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills) for installation and discovery.

</details>

## Design and validation

Feature and Debug have positive real-project usage feedback. Validation coverage and remaining real-project checks for Agents, How, Review, and Upstream Merge are recorded in the [validation notes](docs/validation.md); the agreed requirements are in the [task specification](docs/task-spec.md). Both documents are in Chinese.

Selected ideas from [pstack](https://github.com/cursor/plugins/tree/main/pstack)—project understanding, ownership boundaries, root-cause reasoning, and behavioral verification—are rewritten for a personal development workflow. Future changes will follow problems observed in use.
