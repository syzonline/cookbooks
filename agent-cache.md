# 用 agent-cache 在多个 Agent 会话之间交接回复

agent-cache 让 Codex、Claude Code 和 Antigravity CLI（`agy`）共享一条消息。你可以让 Codex 写方案，把原文交给 agy 评审，再将评审意见带回原会话。每次交接由你触发，无需复制粘贴，也无需常驻服务或开放端口。

在 **Agent 的对话框**里输入以下指令。

| 指令 | 效果 |
| --- | --- |
| `post-cache` | 发布当前会话**上一条已完成的回复**，覆盖原有消息。 |
| `pull-cache` | 把共享消息原文加入本轮上下文，读取后仍可再次拉取。 |

指令可以和任务写在同一条提示里。例如，`post-cache，然后给出修订版` 发布的是初稿，本轮生成的修订版要等下次发布才会写入。两个指令同时出现时，先发布，后拉取。

## 安装一次

以下假设 agent-cache 仓库位于 `~/projects/agent-cache`，要接入的项目位于 `~/projects/my-project`。请按实际路径替换。agent-cache 需要 Python 3.11 或更高版本，下面用 uv 创建独立的 Python 3.12 环境。

```bash
# 已安装 uv 时跳过前两行
python3 -m pip install --user uv
export PATH="$HOME/.local/bin:$PATH"

cd ~/projects/agent-cache
uv venv --python 3.12 ~/.venvs/agent-cache
source ~/.venvs/agent-cache/bin/activate
uv pip install .
```

## 在自己的项目中用 Codex 和 agy 互传消息

### 1. 将配置合入项目目录

每个项目配置一次。项目里的 Hooks 负责识别 `post-cache` 和 `pull-cache`，`AGENT_CACHE_HOME` 只指定缓存目录。仅安装命令行工具或设置环境变量不会启用 Hooks。

```bash
EXAMPLES="$HOME/projects/agent-cache/examples"
PROJECT="$HOME/projects/my-project"
mkdir -p "$PROJECT/.codex" "$PROJECT/.agents"
cp -n "$EXAMPLES/codex/.codex/"{hooks.json,config.toml} "$PROJECT/.codex/"
cp -n "$EXAMPLES/antigravity/.agents/"{hooks.json,mcp_config.json} "$PROJECT/.agents/"
```

`cp -n` 只复制缺失的文件。**如果项目已有同名文件**，请从对应示例中手动合入下表中的配置项，保留其他设置。已有同名 Hook 事件时，将缺少的处理器追加到该事件的数组中。

| 项目内文件 | 需要合入的内容 |
| --- | --- |
| [`.codex/hooks.json`](../agent-cache/examples/codex/.codex/hooks.json) | `hooks` 下的 `UserPromptSubmit`、`Stop`、`SessionEnd` 三个事件中的 `agent-cache hook codex` 处理器 |
| [`.codex/config.toml`](../agent-cache/examples/codex/.codex/config.toml) | `[mcp_servers.shared_cache]` 配置段 |
| [`.agents/hooks.json`](../agent-cache/examples/antigravity/.agents/hooks.json) | 顶层 `agent-cache` 下的 `PreInvocation` 处理器 |
| [`.agents/mcp_config.json`](../agent-cache/examples/antigravity/.agents/mcp_config.json) | `mcpServers.shared_cache` 配置项 |

### 2. 从同一个项目目录启动两个客户端

用同一台机器上的同一账号打开两个终端，确保 Codex 和 agy 均已安装并登录。两个终端使用相同的演示缓存目录，避免覆盖日常缓存。

**终端 A 启动 Codex**

```bash
source ~/.venvs/agent-cache/bin/activate
export AGENT_CACHE_HOME="$HOME/.local/state/agent-cache-demo"
cd ~/projects/my-project
codex
```

首次启动时按提示信任项目，在 `/hooks` 中确认并信任三条 `agent-cache hook codex`。保持会话打开。

**终端 B 启动 agy**

```bash
source ~/.venvs/agent-cache/bin/activate
export AGENT_CACHE_HOME="$HOME/.local/state/agent-cache-demo"
cd ~/projects/my-project
agy
```

### 3. 验证消息往返

按下表顺序在对应会话里输入，每行一轮，等回复结束再继续。

| 步骤 | 会话 | 输入 | 预期结果 |
| --- | --- | --- | --- |
| 1 | A · Codex | `只回复 n=7` | Codex 回复 `n=7`，缓存不变。 |
| 2 | A · Codex | `post-cache` | 缓存写入 `n=7`。 |
| 3 | B · agy | `pull-cache，把收到的 n 加 1，只按 n=结果 的格式回复` | agy 回复 `n=8`，缓存仍为 `n=7`。 |
| 4 | B · agy | `post-cache` | 缓存更新为 `n=8`。 |
| 5 | A · Codex | `pull-cache，原样显示交接正文` | Codex 读回 `n=8`。 |

在第三个终端查看共享消息。第 3 步和第 4 步之后各看一次，就能看到发布前后的区别。

```bash
cat ~/.local/state/agent-cache-demo/latest
```

### 换成方案评审

1. 在 Codex 输入 `设计一个多 Agent 任务调度器，给出技术方案。`，收到方案后单独输入 `post-cache`。
2. 在 agy 输入 `pull-cache，评审这份方案，列出设计缺陷和改进建议。`，收到评审后单独输入 `post-cache`。
3. 回到原 Codex 会话，输入 `pull-cache，根据评审意见修订原方案。`。此时共享缓存只保留评审意见，原方案仍在 Codex 的会话历史中。

## 可选：让 Claude Code 加入同一项目

将 [Claude 示例配置](../agent-cache/examples/claude/.mcp.json) 中的 `mcpServers.shared_cache` 合入项目根目录的 `.mcp.json`。如果该文件不存在，下面的 `cp -n` 会直接复制。使用支持 Mods 和 `composer` 来源标记的 Claude Code，在新终端加载插件。

```bash
source ~/.venvs/agent-cache/bin/activate
export AGENT_CACHE_HOME="$HOME/.local/state/agent-cache-demo"
cd ~/projects/my-project
CLAUDE_EXAMPLE="$HOME/projects/agent-cache/examples/claude"
cp -n "$CLAUDE_EXAMPLE/.mcp.json" .mcp.json
claude --plugin-dir "$CLAUDE_EXAMPLE/mod"
```

完成上面的第 5 步后，在 Claude Code 输入 `pull-cache，原样显示交接正文`，应读到 `n=8`。

## 只有 Codex 时运行自动演示

安装完成并登录 Codex 后，回到 agent-cache 仓库运行[交接脚本](../agent-cache/examples/codex_handoff.py)。脚本直接加载示例配置，无需配置自己的项目目录。

```bash
source ~/.venvs/agent-cache/bin/activate
cd ~/projects/agent-cache
python examples/codex_handoff.py
```

脚本使用两个临时 Codex 会话和独立的临时缓存。成功时，初稿和修订稿各输出一行，确认源回复、共享槽位和接收会话的正文一致。

## 消息如何进入上下文

[agent_cache.py](../agent-cache/agent_cache.py) 通过 MCP stdio 读写一个 UTF-8 文件。发布时用临时文件原子替换旧内容，只保留最后一次发布的消息。拉取时，宿主在模型调用前将正文附在 `Handoff message (verbatim):` 之后。模型无需主动调用工具，示例中提供给模型的 MCP 连接也只开放读取。

| 客户端 | 上一条回复的来源 | 拉取时的注入方式 |
| --- | --- | --- |
| [Codex](../agent-cache/examples/codex/.codex/hooks.json) | `Stop` 时按会话暂存 | `UserPromptSubmit` 返回 `additionalContext`，作为开发者上下文。 |
| [Claude Code](../agent-cache/examples/claude/mod/hooks/register.js) | `Stop` 时按会话暂存 | Mod 在 `prompt.submit` 中识别终端用户输入，向 `event.context` 追加正文。 |
| [Antigravity CLI](../agent-cache/examples/antigravity/.agents/hooks.json) | 从会话日志提取 | `PreInvocation` 通过 `injectSteps` 插入一条 `userMessage`。 |

默认缓存文件是 `~/.local/state/agent-cache/latest`。设置 `AGENT_CACHE_HOME` 可切换缓存目录。通过 SSH 跨主机共享的配置见 [README](../agent-cache/README.md)。多 Agent 评审可参考[交接格式约定](../agent-cache/examples/AGENTS.md)。
