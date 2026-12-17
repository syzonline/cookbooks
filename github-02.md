# qk_theory 分支操作速查

协作约定（分支、编号段、进度文件、合并标准、agent-cache）见 `AGENTS.md`。这份文件只讲 git 怎么操作。

## 分支布局

| 分支 | 用途 | 起点 |
|---|---|---|
| `main` | 只放已经完善的共性成果 | `28de269`（审阅工作区基线） |
| `agent/mac-claude` | 本机 Mac 上的 Claude Code 会话 | 从 main 的 `28de269` 创建 |
| `agent/yinnet-codex` | yinnet 上的 Codex 会话 | 从 main 的 `28de269` 创建 |

- 新建的 agent 分支和创建那一刻的 main 完全一样。之后 main 有了新的合并，agent 分支**不会自动跟上**，需要用下文的 rebase 自己同步。
- 两台机器都以 syzonline 身份通过 SSH 访问 `git@github.com:syzonline/qk_theory.git`。

## 原理

- **`git fetch origin`：只下载，不改你的工作。** 它把远端的新提交下载到本地，再把远端跟踪分支（`origin/main`、`origin/agent/...`）更新到远端的位置。你的本地分支、工作区和暂存区都不动。fetch 之后就能看到远端多了什么，但还没把这些内容并进你的分支。
- **`git rebase origin/main`：把你的提交改接到 main 的最新位置上。** 它先找出你的分支和 `origin/main` 的分叉点，把你在分叉点之后的提交暂时取下，让分支指向 `origin/main` 的最新提交，再按原来的顺序把你的提交一个个重新应用上去。
  - 结果是一条直线历史，看起来就像你是从最新的 main 开始工作的。
  - 重新应用后，这些提交的哈希会变。如果分支已经推送过，之后要用 `git push --force-with-lease` 推送。
  - 遇到冲突时会停下：解决冲突后执行 `git add <文件>` 和 `git rebase --continue`；想放弃就执行 `git rebase --abort`，分支会回到 rebase 之前的样子。
- **`git pull` = fetch + 合并。** 默认的合并方式是 merge。加 `--rebase` 改成 rebase，加 `--ff-only` 则只允许快进，不会生成合并提交。

## 常用操作

| 场景 | 命令 | 说明 |
|---|---|---|
| 看远端有什么新内容 | `git fetch origin` → `git log --oneline HEAD..origin/main` | 列出 main 上有、你分支上还没有的提交 |
| 把 main 的新成果同步到自己的分支 | `git fetch origin && git rebase origin/main` | agent 分支的标准做法 |
| 更新本地 main | `git switch main && git pull --ff-only` | main 上不会有本地提交，只做快进 |
| 第一次推送自己的分支 | `git push -u origin agent/mac-claude` | `-u` 建立跟踪关系，之后直接 `git push` 就行 |
| rebase 之后推送 | `git push --force-with-lease` | 远端被别人改过时会拒绝推送，比 `--force` 安全 |
| 拿到别的 agent 的分支 | `git fetch origin && git switch agent/yinnet-codex` | 本地没有这个分支时，会自动建一个跟踪远端的同名分支 |
| 查看别人的成果但不合并 | `git diff main...origin/agent/yinnet-codex` | 只显示对方从分叉点之后改了什么 |
| 只取别人的某一个提交 | `git cherry-pick <commit>` | 把这个提交复制到当前分支 |
| 把完善的成果合并进 main | `git switch main && git pull --ff-only && git merge --no-ff agent/mac-claude && git push` | `--no-ff` 会留下一个合并提交，以后能看出这批成果来自哪个 agent。也可以在 GitHub 上开 PR 合并 |
| 查看当前分支和它跟踪的远端分支 | `git status -sb`、`git branch -vv` | 推送前先看一眼 |

## 约定要点

- agent 分支上用 rebase 同步 main，不要把 main merge 进来，这样历史保持一条直线。
- 合并进 main 时用 merge 或 PR，不要改写 main 已有的历史。
- agent 分支只跟踪自己的同名远端分支（`origin/agent/<名字>`），**不要跟踪 `origin/main`**。否则在 VS Code 里点"同步"或执行 `git push`，会直接推到 main。这种情况出过一次。修复命令：
  ```
  git branch --unset-upstream agent/mac-claude
  git push -u origin agent/mac-claude
  ```
- 不要在 VS Code 里通过改分支名的方式推送到 main。要更新 main，就切到 main 上合并再推送。

## 常见问题

### "untracked working tree files would be overwritten"

**原因：** 你本地有一些没被 git 跟踪的文件，而要拉取的提交里正好有同名文件。git 不会自动覆盖未跟踪文件，即使两边内容一样也会中止。

**处理：** 先确认内容是否相同，再把这些文件挪开，然后重新拉取：
```
# 逐个比较本地文件和 origin/main 中的版本，输出 DIFF 的才是内容不同的
for f in $(git ls-tree -r --name-only origin/main -- <路径>); do
  [ -e "$f" ] && [ "$(git hash-object "$f")" != "$(git rev-parse origin/main:"$f")" ] && echo "DIFF $f"
done
# 挪到备份目录，而不是直接删除
B=/tmp/pre_pull_$(date +%Y%m%d%H%M%S); mkdir -p $B && mv <冲突文件或目录> $B/
git pull --ff-only origin main
```
2026-12-16 yinnet 就是这样处理的：18 个源文件和远端完全相同，`.gitignore` 只多一个空行。备份放在 yinnet 的 `/tmp/qk_pre_pull_20261216084358`。

### 本地 main 分支不见了

**原因：** 分支被改名了。用 `git reflog` 可以看到 `renamed refs/heads/main to ...` 这样的记录。

**恢复：**
```
git branch --track main origin/main
```

### yinnet 切到自己的分支并提交笔记

```
cd ~/projects/qk_theory
git switch -c agent/yinnet-codex
git add QK_CONTEXT.md QK_REVIEW.md
git commit -m "yinnet-codex notes"
git push -u origin agent/yinnet-codex
```

让 yinnet 看到 agent/mac-claude
1. 在本机推送：git push -u origin agent/mac-claude。推送前可以先把 operations.md 提交进去。
2. 在 yinnet 上执行 git fetch origin && git branch -r，就能看到 origin/agent/mac-claude。只想看内容不用切过去，可以用 git log origin/agent/mac-claude 或 git diff main...origin/agent/mac-claude。

yinnet 的 agent/yinnet-codex 也一样，要在 yinnet 上执行 git push -u origin agent/yinnet-codex，本机才看得到。本机这份同名分支是我当初多建的，以 yinnet 推上来的为准，本机这份可以删掉：git branch -d agent/yinnet-codex
