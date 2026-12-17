# 通过 SSH 拉取和推送 GitHub 仓库

本机的 `/root/projects/agent-cache` 已关联 [syzonline/agent-cache](https://github.com/syzonline/agent-cache)，本地 `main` 跟踪 `origin/main`。配置 SSH 认证后，切换现有远程地址即可，无需重新克隆或安装 `gh`。

## 1. 在 Ubuntu 上生成密钥

如果已有可用于 GitHub 的 `~/.ssh/id_ed25519`，直接进入第 2 步。不要覆盖已有私钥。

```bash
ssh-keygen -t ed25519 -C "syzonline"
```

按回车接受默认路径 `~/.ssh/id_ed25519`，按提示设置密钥口令。已有的 `~/.ssh/id_mac` 可继续用于连接 Mac。

## 2. 将公钥添加到 GitHub

```bash
cat ~/.ssh/id_ed25519.pub
```

复制以 `ssh-ed25519` 开头的完整一行。**只上传 `.pub` 公钥，私钥留在本机。** 根据授权范围选择一种方式。

- **账号授权**。登录 `syzonline`，打开 [New SSH key](https://github.com/settings/ssh/new)。Title 填 `Ubuntu-Server`，Key type 选 `Authentication Key`，将公钥粘贴到 Key，点击 **Add SSH key**。
- **仅授权此仓库**。打开 [agent-cache → Deploy keys](https://github.com/syzonline/agent-cache/settings/keys)，点击 **Add deploy key**，填写标题并粘贴公钥。需要推送时勾选 **Allow write access**。

## 3. 验证 SSH 连接

```bash
ssh -T git@github.com
```

首次连接时，将终端显示的指纹与 [GitHub 官方主机指纹](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) 核对，一致后再输入 `yes`。

看到 `successfully authenticated` 表示认证成功。账号密钥应显示 `Hi syzonline!`，部署密钥会显示仓库名。GitHub 不提供交互式 Shell，此测试认证成功时也会返回退出码 `1`。

## 4. 将现有仓库切换到 SSH

```bash
cd /root/projects/agent-cache
git remote set-url origin git@github.com:syzonline/agent-cache.git
git remote -v
git pull --ff-only
git push --dry-run
```

确认 `origin` 的 fetch 和 push 都显示 SSH 地址。`--dry-run` 只预演推送，不会写入远端。实际推送还需满足分支保护规则。

## 5. 日常提交和同步

printf '/.claude/\n/.mcp.json\n' >> .gitignore

在项目目录执行 `git pull --ff-only` 获取更新。修改完成后，先检查变更，再提交需要的文件。以下命令只暂存 README 的修改。

```bash
git status
git add README.md
git commit -m "更新使用说明"
git push
```

## 6. 切换分支
git branch # 查看当前分支
git branch <name> # Create branch
git checkout <name> # Create and switch
git switch -c <name>
git branch -d <name> # Delete branch

如需恢复原 HTTPS 地址，在项目目录运行 `git remote set-url origin https://github.com/syzonline/agent-cache`。

## 7. 只读访问与分析远端协作分支

在 `qk_theory` 中，Codex 使用 `agent/yinnet-codex`，Mac 上的 Claude Code 使用 `agent/mac-claude`。要审阅 Claude 的研究结论，可以留在自己的分支上，直接读取对方提交的文件。

### 最简操作

```bash
cd ~/projects/qk_theory
git fetch origin
git show origin/agent/mac-claude:review/agents/mac-claude.md
```

`git fetch origin` 下载远端更新，并刷新本地的远端跟踪分支，不会切换当前分支、合并提交或改动工作区文件。`git show` 用 `分支名:仓库内路径` 读取文件。如果只想分析已经抓取的版本，跳过 `fetch` 即可。

### 为什么 git pull 会提示分支分叉

在 Codex 分支执行 `git pull origin agent/mac-claude` 时，Git 先抓取 Claude 分支，再尝试将它整合到当前 Codex 分支。以本次分叉为例，双方从共同祖先 `28de269` 开始各自新增了 3 个提交。

```text
        ┌── 78aa3b6 ── 80a73f4 ── a105436  agent/yinnet-codex
28de269 ┤
        └── 53132e3 ── dbf500c ── ba755de  origin/agent/mac-claude
```

此时无法快进，Git 又没有收到合并或变基策略，于是提示 `Need to specify how to reconcile divergent branches`。这次抓取已经成功，整合步骤没有执行。只读审阅可以直接继续用 `git show`，无需修改 `pull.rebase` 或 `pull.ff`。

### 常用只读命令

| 目的 | 命令 |
|---|---|
| 查看本地和远端跟踪分支 | `git branch -a` |
| 查看对方有、当前分支没有的提交 | `git log --oneline HEAD..origin/agent/mac-claude` |
| 列出对方自分叉以来改动的文件 | `git diff --name-only HEAD...origin/agent/mac-claude` |
| 只看对方改动的 Markdown 正文 | `git diff HEAD...origin/agent/mac-claude -- '*.md'` |
| 列出对方分支的全部文件 | `git ls-tree -r --name-only origin/agent/mac-claude` |
| 固定到某次提交，复查当时的结论 | `git show ba755de:review/agents/mac-claude.md` |

这里的 `git log A..B` 列出 B 独有的提交。`git diff A...B` 比较共同祖先与 B，便于单独审阅对方的改动。若要直接比较两个分支当前的文件内容，使用 `git diff A B`。

### 用 Codex 交叉评审 Q101 和 Q105

在 `qk_theory` 目录启动 Codex。需要更新远端跟踪分支时，在 Codex CLI 输入框单独执行 `!git fetch origin`。随后发送以下提示词。

> 请只读分析 `origin/agent/mac-claude` 和当前分支对 Q101、Q105 的研究结论。先用 `git show` 阅读对方的 `review/agents/mac-claude.md`，再核对 `review/q101/q101-theory.md`、`review/q21/proposal.md` 和 `review/q21/reports/T7-Q105-literature.md`。用 `git log` 和 `git diff` 比较双方的假设、证据与结论，分别列出一致之处、实质分歧和可互补的结果，并注明提交号及文件路径。只在对话中回复，不切换分支、不合并、不变基、不修改文件。

日常协作时，用 agent-cache 通知对方分支名和提交号。接收方用 `git fetch` 获取提交，再用 `git show` 和 `git diff` 审阅。若分支已有新提交，按交接时的提交号读取即可复现当时的版本。审阅完成后，由项目负责人决定是否合并。
