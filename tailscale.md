# Tailscale 快速上手

本机为 Ubuntu 22.04，已安装 Tailscale，后台服务 `tailscaled` 随系统启动。以下示例通过 Tailscale 网络连接本机已有的 OpenSSH 服务，沿用 PEM 密钥和端口 **46178**。

## 1. 首次登录

在 Ubuntu 上运行以下命令。用浏览器打开终端给出的链接，确认设备和目标网络后授权。

```bash
sudo tailscale up
```

登录后运行 `tailscale ip -4` 查看本机的 Tailscale IPv4 地址。Windows 端安装 [Tailscale 客户端](https://tailscale.com/docs/install/windows)，登录同一个网络。若设备需要审批，在 [设备管理页](https://login.tailscale.com/admin/machines) 检查状态。

## 2. 从 Windows 连接本机

在 PowerShell 中将示例 IP 换成上一步的实际地址，`myserver` 换成已有的 SSH 别名。下面的写法只对本次连接替换地址和端口，保留原有用户名和密钥设置。

```powershell
tailscale ping 100.101.102.103
ssh -p 46178 -o HostName=100.101.102.103 myserver
```

常用时，可在 Windows 的 `%USERPROFILE%\.ssh\config` 中新增独立别名，按实际情况替换地址、用户名和密钥路径。

```sshconfig
Host myserver-ts
    HostName 100.101.102.103
    User root
    Port 46178
    IdentityFile ~/.ssh/server.pem
```

以后在 Windows Terminal 中直接使用以下命令。

```powershell
ssh myserver-ts                                  # 登录
scp .\report.pdf myserver-ts:~/                  # 上传文件
scp myserver-ts:/root/projects/slidev/slides.pdf . # 下载文件
ssh -N -L 3030:127.0.0.1:3030 myserver-ts        # 转发 Slidev 预览端口
```

预览时保持转发窗口打开，访问 [本地 3030 端口](http://127.0.0.1:3030/)。启动和导出步骤见 [Slidev 快速上手](./slidev.md)。

## 3. Ubuntu 常用命令

| 操作 | 命令 |
| --- | --- |
| 查看设备与连接状态 | `tailscale status` |
| 查看本机 IPv4 | `tailscale ip -4` |
| 测试到另一台设备的链路 | `tailscale ping 对端名称或IP` |
| 检查 UDP 和中继网络 | `tailscale netcheck` |
| 临时断开，保留登录 | `sudo tailscale down` |
| 恢复连接 | `sudo tailscale up` |
| 注销设备，下次需重新授权 | `sudo tailscale logout` |
| 查看版本、更新客户端 | `tailscale version`、`sudo tailscale update` |

**通过 Tailscale 远程操作时，执行 `down` 或 `logout` 会中断当前连接。** 如需断开，先确认有其他登录方式。

## 4. 可选配置与排查

- 设置设备名为 `lab-server`，执行 `sudo tailscale set --hostname=lab-server`。启用 MagicDNS 后，其他设备可用此名称代替 IP。
- 保留本机原有 DNS，执行 `sudo tailscale set --accept-dns=false`。恢复接收网络下发的 DNS 配置，用 `sudo tailscale set --accept-dns=true`。
- 服务异常时，先运行 `systemctl status tailscaled`，再用 `sudo journalctl -u tailscaled -n 30 --no-pager` 查看日志。
- 如果 `tailscale ping` 成功但 SSH 失败，在 Windows 运行 `Test-NetConnection 100.101.102.103 -Port 46178`。端口不通时检查网络访问规则、防火墙和 SSH 服务。端口可达但认证失败时检查用户名和密钥路径。

本机的连接方式无需额外启用 [Tailscale SSH](https://tailscale.com/docs/features/tailscale-ssh)。更多选项见 [官方命令参考](https://tailscale.com/docs/reference/tailscale-cli)。
