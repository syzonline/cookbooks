# Slidev 快速上手

在 Ubuntu 主机上编辑 [slides.md](../slidev/slides.md)，保存后浏览器会自动刷新。按左右方向键翻页，修改 [style.css](../slidev/style.css) 可调整样式。

## 1. 在 Ubuntu 上启动预览

```bash
cd /root/projects/slidev
tmux ls
```

如果已有 `slidev` 会话，直接进入下一步。否则运行以下命令，断开 SSH 后预览仍会保留。主机重启后需重新启动。

```bash
tmux new-session -d -s slidev -c /root/projects/slidev 'exec npm run dev'
```

停止后台预览用 `tmux send-keys -t slidev C-c`。如果只想临时预览，也可以在项目目录直接运行 `npm run dev`，按 `Ctrl+C` 停止。两种方式选一种即可。

## 2. 在 Windows 上查看

在 Windows Terminal 中运行以下命令。本文的 `myserver` 代表你的 SSH 别名，也可换成 `用户名@服务器地址`。

```powershell
ssh -N -L 3030:127.0.0.1:3030 myserver
```

保持终端打开，在浏览器访问 [演示页](http://127.0.0.1:3030/) · [演讲者视图](http://127.0.0.1:3030/presenter/) · [全部页面](http://127.0.0.1:3030/overview/)。

如果 Windows 的 3030 端口已被占用，把命令中**第一个** `3030` 改成 `3031`，浏览器也改用 `http://127.0.0.1:3031/`。按 `Ctrl+C` 可结束转发，主机上的预览会继续运行。

## 3. 编写幻灯片

保留 `slides.md` 开头两行 `---` 之间的配置。在正文中单独写一行 `---` 即可分页。以下示例会生成两页。

```markdown
# 研究进展

- 已完成基线实验
- 下一步比较不同参数的影响

---

# 计算示例

直角边分别为 $a=3$ 和 $b=4$，斜边长度为

$$
c = \sqrt{a^2 + b^2} = 5
$$
```

插图可放在项目的 `public/` 目录。例如，保存为 `public/result.png` 后，在正文中写 `![实验结果](/result.png)`。

## 4. 导出与下载

在 Ubuntu 终端执行 `cd /root/projects/slidev`，再按用途选择命令。

| 用途 | 命令 | 输出 |
| --- | --- | --- |
| 阅读或打印 | `npm run export` | `slides.pdf` |
| 在 PowerPoint 保持原版式，每页为图片 | `npm run pptx` | `slides.pptx` |
| 在 PowerPoint 修改文字 | `npm run pptx:editable` | `slides-editable.pptx` |
| 部署静态网站 | `npm run build` | `dist/` 目录 |

再次导出会覆盖同名文件。可编辑版的部分公式和图形仍为图片，演示前请在目标电脑检查字体与排版。

在 Windows Terminal 另开一个标签页，运行以下命令将 PDF 下载到当前目录。下载 PPTX 时替换文件名即可。

```powershell
scp myserver:/root/projects/slidev/slides.pdf .
```
