<!-- source: https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/ -->

# Cloudflare Tunnel (cloudflared) 参考

## 架构

```
Internet → Cloudflare Edge → cloudflared → 后端服务
                                  ↑
                          systemd 管理，每个服务独立 Token
```

## 安装

```bash
# Debian/Ubuntu
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | tee /usr/share/keyrings/cloudflare-main.gpg > /dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | tee /etc/apt/sources.list.d/cloudflared.list
apt update && apt install cloudflared
```

## 登录与创建 Tunnel

```bash
cloudflared tunnel login          # 浏览器授权
cloudflared tunnel create <NAME>  # 创建 tunnel，输出 credentials.json
```

## systemd 服务

```ini
[Unit]
Description=cloudflared-<name>
After=network-online.target

[Service]
ExecStart=/usr/bin/cloudflared tunnel --no-autoupdate run --token <TOKEN>
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## Token 模式 vs Config 模式

- **Token 模式**（本项目使用）: 每个服务独立 Token，Dashboard 配 hostname 映射
- **Config 模式**: 本地 YAML 配置文件，`ingress` 规则本地定义

## 常用命令

```bash
cloudflared tunnel list                    # 列出所有 tunnel
cloudflared tunnel info <NAME>             # 查看 tunnel 详情
cloudflared tunnel route dns <NAME> <host> # 添加 DNS 路由
systemctl status cloudflared-<name>        # 查看服务状态
journalctl -u cloudflared-<name> -f        # 实时日志
```

## 监控关键日志

```bash
# 断连检测
journalctl -u <svc> --since "5 min ago" | grep -cE "Lost connection|connection with edge closed"

# 重连确认
journalctl -u <svc> --since "2 min ago" | grep "Registered tunnel connection"
```
