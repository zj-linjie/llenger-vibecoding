# Codex 子代理快捷入口

三个入口都要显式点名。主 Agent 等待子代理返回，核对文件、行号或符号后回答。只把允许交给对应模型的代码和信息放进任务。

| 调用示例 | 派发角色 | 使用方式 |
| --- | --- | --- |
| `$deep 找出登录入口` | DeepExplorer | 默认一个。可指定数量，按模块分工 |
| `$explore 追踪登录后如何刷新令牌` | Explorer | 默认一个。可指定数量，按模块分工 |
| `$compare 核对令牌过期后是否重试` | Explorer 和 DeepExplorer | 同一问题独立定位，主 Agent 回查分歧 |

快捷入口沿用角色的模型和推理强度。角色缺失或派发失败时，报告缺口，保留已有证据。只有一方完成时，不能视为交叉验证。两者使用同一模型时只能称为两个角色的对照。正式代码审查仍用 `$llenger-review`。

## 1. 选择角色

先查看 `~/.codex/agents/`。已有同名角色可以直接复用，确认其模型可用。缺少角色时可从仓库根目录按需复制以下示例，`cp -n` 会跳过已有文件。

```sh
mkdir -p "$HOME/.codex/agents"
cp -n examples/codex/agents/Explorer.toml "$HOME/.codex/agents/"
cp -n examples/codex/agents/DeepExplorer.toml "$HOME/.codex/agents/"
```

[Explorer](../examples/codex/agents/Explorer.toml) 示例使用 `gpt-6-luna`。[DeepExplorer](../examples/codex/agents/DeepExplorer.toml) 示例使用 `group/llenger-explore`。没有 Magpie 时，将示例的 `model` 改为当前 Codex 可派发的模型 ID。只用 `$explore` 时无需配置 DeepExplorer。

两个示例都要求只读。实测中，父会话允许工作区写入时，Codex 子线程仍可能获得写权限。需要强制只读时，用只读父会话并核对子线程实际权限。

### DeepExplorer 处理大输出

新版 DeepExplorer 示例在大范围检索、日志统计时优先用 Context Mode MCP 的 `ctx_execute` 在本地筛选，只返回必要的统计和文件行号。追查本任务已索引的结果时用 `ctx_search`。小文件和精确定位可直接读取。MCP 缺失或调用失败时，限定范围做只读检索、计数或分段读取。

Context Mode 可在宿主机执行命令，仍须遵守授权范围和只读要求。不要依赖 Hook 自动缩减输出。已有同名角色时，按需对照示例更新 `developer_instructions`，保留自己的模型配置。

## 2. 可选的 Magpie 路由组

使用 DeepExplorer 的示例路由时，先确认 OpenCode Go 已提供 Flash Fast 和 Flash，再在 Magpie 的 Agent → Codex → 详情中开启「Codex 子代理可用任意模型」。

运行 `magpie groups` 或查看「路由组」。**同名组可能被替换**，仅在确认不存在时新建。也可在界面按相同顺序添加两个模型。

```sh
magpie group add llenger-explore models=opencode-go/deepseek-v4.1-flash-fast,opencode-go/deepseek-v4.1-flash routing=order stays=off
```

每次请求先尝试 Flash Fast，不可用时再尝试 Flash。可用 `magpie group llenger-explore` 检查顺序。无需重设 Codex 主模型或所有子代理的默认模型。

## 3. 链接快捷入口

在仓库根目录执行需要的行。先检查 `~/.codex/skills` 和 `~/.agents/skills` 是否有同名目录或链接，已有安装时先核对并备份，避免重复发现。保持链接指向的检出目录和分支可用。

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/deep" "$HOME/.agents/skills/deep"
ln -s "$PWD/skills/explore" "$HOME/.agents/skills/explore"
ln -s "$PWD/skills/compare" "$HOME/.agents/skills/compare"
```

新建 Codex 会话后试用上表的命令。核对子线程角色和模型，使用 Magpie 时还可在「路由」中确认实际响应模型。其他工作流仍可按原有规则直接调用 Explorer。
