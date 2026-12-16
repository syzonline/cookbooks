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

如需恢复原 HTTPS 地址，在项目目录运行 `git remote set-url origin https://github.com/syzonline/agent-cache`。
