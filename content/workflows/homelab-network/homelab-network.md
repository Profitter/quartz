---
title: Homelab 内网拓扑
created: 2026-06-03
updated: 2026-12-11
type: workflow
tags: [homelab, network, pve, docker, selfhosted, cloudflared, workflow]
sources: []
---

# Homelab 内网拓扑

> 家庭实验室完整拓扑 — PVE 虚拟机、网络架构、域名映射、隧道体系
> 此文档为运维操作的唯一权威参考

## 网络概览

```
Internet ── 中国电信 PPPoE（CGNAT，无公网 IPv4/IPv6 入口）
                  │
          VM 111 ROS CHR (.1)
          主路由 / PPPoE / DHCP
                  │
        ┌─────────┴──────────┐
        │                    │
  VM 222 daed/honk (.2)     │
  代理网关（默认网关）       │
        │                    │
        └──── <LAN>.0/24 ────┘
                  │
  CT333 Caddy+cloudflared   CT555 Docker   CT777 Hermes
  CT666 Aria2   CT888 Emby  CT999 Grafana(停机)   VM444 DS918
```

## 全部节点

| 节点 | IP | 角色 | 网关 | 关键端口 |
|------|-----|------|------|---------|
| VM 111 ROS CHR | .1 | 主路由 / PPPoE / DHCP | 直连 | 80, 443 |
| VM 222 daed/honk | .2 | 代理网关（默认网关） | .1 | 2023, 9527 |
| CT 333 | .33 | Caddy 反代 + cloudflared 隧道 | .1 | 80, 443 |
| CT 555 | .5 | Docker + SMB 挂载 | .2 | 5244, 8000-8071, 9443 |
| CT 666 | .66 | Aria2 BT 下载 | .1 | 6800 |
| CT 777 | .77 | Hermes Agent（枫） | .2 | 8787, 8642, 8648, 3000, 9119 |
| CT 888 | .88 | Emby 媒体服务器 | .2 | 8096 |
| CT 999 | .99 | Grafana + Prometheus（停机） | .2 | 3000, 9090 |
| VM 444 (DS918) | .4 | 群晖 SMB | .1 | 5001, 5555 |

### 流量走向

- DHCP 默认分配 **VM 222（.2）** 为网关 → 多数设备走代理
- **DS918（.4）**、**Aria2（.66）**、**CT 333（.33）** 直连 **ROS（.1）**，不经过代理
- CT 777 默认网关是 .2（Daed）；DNS 回退只走 .1，不使用公共裸 IP

---

## 两层域名体系

### 内网 `*.lan`（Caddy HTTPS 反代）

```
客户端 DNS 请求 *.lan
    → ROS / 代理网关按 nameserver-policy 解析 .lan → <LAN>.33
    → CT 333 Caddy 反代 → 后端服务
```

| 内网域名 | 后端 | 说明 |
|----------|------|------|
| `hermes.lan` | CT 777:8787 | Hermes WebUI |
| `immich.lan` | CT 555:8050 | 照片管理 |
| `komga.lan` | CT 555:8040 | 漫画管理 |
| `lanraragi.lan` | CT 555:8020 | 本子管理 |
| `calibre.lan` | CT 555:8010 | 电子书 |
| `suwayomi.lan` | CT 555:8030 | 漫画阅读 |
| `reader.lan` | CT 555:8000 | RSS 阅读 |
| `kikoeru.lan` | CT 555:8060 | 音声 |
| `file.lan` | CT 555:5244 | 文件列表 |
| `docker.lan` | CT 555:9443 | Portainer |
| `pve.lan` | PVE:8006 | Proxmox |
| `dash.lan` | PVE:9999 | 1Panel |
| `clash.lan` | 222 daed/honk | 代理网关面板 |
| `op.lan` | ROS (.1) | RouterOS WebUI |
| `emby.lan` | CT 888:8096 | Emby（运行中）|
| `obs.lan` | CT 999:3000 | Grafana |
| `ab.lan` / `bd.lan` / `qb.lan` | DS918 | AudioBook / BD / qBit |
| `ds.lan` | DS918:5001 | 群晖 DSM |
| `dav.lan` | DS918:5555 | WebDAV |

权威来源：`/mnt/smb/Mis/https-mappings.csv`

### 外网 `*.<DOMAIN>`（Cloudflare Tunnel）

```
Internet → Cloudflare Edge → Zero Trust Dashboard (域名→Token 映射)
    → CT 333 cloudflared 进程 → 后端服务
```

CT 333 运行 7 条 systemd 管理的 cloudflared 进程，每个有独立 Token：

| systemd 服务 | 外网域名 | 后端 |
|-------------|---------|------|
| `aria2.service` | `aria2.<DOMAIN>` | CT 666:6800 |
| `calibre.service` | `calibre.<DOMAIN>` | CT 555:8010 |
| `diskstation.service` | `ds.<DOMAIN>` | VM 444:5001 |
| `lanraragi.service` | `lanraragi.<DOMAIN>` | CT 555:8020 |
| `portainer.service` | `portainer.<DOMAIN>` | CT 555:9443 |
| `suwayomi.service` | `suwayomi.<DOMAIN>` | CT 555:8030 |
| `webdav.service` | `openlist.<DOMAIN>` | CT 555:5244 |

---

## 外部 VPS（LA）

> 洛杉矶 Hostdare 小鸡，1 vCPU / 2GB，Debian 13。既是代理落地，也是静态博客镜像。
> 详细运维手册见 Hermes skill `homelab-network-architecture` 的 `references/external-vps-ops.md`。

| 项 | 现状（2026-12-11） |
|---|---|
| 公网监听 | **仅 TCP 443**（VLESS REALITY 落地，x-ui 管理） |
| 管理通道 | 本机 `ssh la`（CF Tunnel + Access Service Token）；直连 22 已封 |
| x-ui 面板 | `l3.<DOMAIN>` → `http://127.0.0.1:23233` |
| 博客镜像 | `vault.<DOMAIN>` → nginx `127.0.0.1:8081` → `/var/www/blog` |
| 现状 | 2026-12-08 因 root 级 rootkit（perfctl）整机重装，**旧镜像丢失**，现为占位页 |

### 静态博客镜像恢复

源站是主人的 Astro/Fuwari 博客（Cloudflare Pages），镜像只做静态快照：

```bash
# 在 LA 上执行
wget -e robots=off --mirror --page-requisites --convert-links --no-parent \
  https://blog.<DOMAIN>/ -P /tmp/blog-mirror
rsync -a --delete /tmp/blog-mirror/blog.<DOMAIN>/ /var/www/blog/
chown -R www-data:www-data /var/www/blog
```

验证：

```bash
curl -sI http://127.0.0.1:8081/ | head -1        # 200
curl -sI https://vault.<DOMAIN>/ | head -1        # 200
```

注意：

- nginx root 是 `/var/www/blog`，不要再放回 `/root`（nginx 读不了 700）
- 博客更新后重新镜像一次即可；源站不在内网，不需要动 Cloudflare
- 域名与隧道 ingress 已存在，恢复内容不需要改 CF 配置
- 该机器历史上被 rootkit 入侵过：重装后只保留必要端口，SSH/面板/订阅一律走 CF Tunnel

---

## 关键运维操作

### 新增内网域名 — 三步强制流程

1. **更新 Caddyfile**（CT 333 `/etc/caddy/Caddyfile`）
   ```bash
   ssh pve "pct exec 333 -- bash" << 'BASH'
   # 添加 handle 块（必须多行格式！）
   # @new host new.lan
   # handle @new {
   #     reverse_proxy <LAN>.x:port
   # }
   BASH
   ```

2. **重新签发证书**（SAN 必须显式列出所有域名）
   ```bash
   ssh pve "pct exec 333 -- bash" << 'BASH'
   cd /etc/caddy/certs
   SAN="DNS:*.lan,DNS:lan,DNS:hermes.lan,DNS:immich.lan,...,DNS:new.lan"
   openssl req -new -key server.key -out server.csr \
     -subj "/C=CN/ST=Beijing/L=Beijing/O=<ORG> Homelab/CN=*.lan" \
     -addext "subjectAltName=$SAN" \
     -addext "basicConstraints=CA:FALSE" \
     -addext "keyUsage=digitalSignature,keyEncipherment" \
     -addext "extendedKeyUsage=serverAuth"
   openssl x509 -req -in server.csr -CA root-ca.crt -CAkey root-ca.key \
     -CAcreateserial -out server.crt -days 397 -copy_extensions copy
   rm -f server.csr root-ca.srl
   systemctl restart caddy
   BASH
   ```

3. **更新 CSV**（`/mnt/smb/Mis/https-mappings.csv`）

⚠️ **证书有效期 ≤ 397 天**（Apple/Google 硬性规定）
⚠️ **必须显式列出每个域名**，不能依赖 `*.lan` 通配符
⚠️ **禁止 `sed -i` 编辑 Caddyfile**（会破坏多行 handle 块）

### Error 1033 排查

Error 1033 = Cloudflare "unable to route to origin"（请求到了 Cloudflare 边缘但连不上 tunnel）

```
排查顺序：
1. tunnel 进程是否在线 → systemctl is-active <svc>.service
2. 最近是否有集体断连 → journalctl --since "5min" | grep "Lost connection"
3. 若 tunnel 已恢复但用户仍报 1033 → 用户本地 DNS 缓存 → 关浏览器重开
```

1033 跟 Caddy 无关（Caddy 在 tunnel 后面，请求到不了 Caddy）

### 断电恢复清单

1. **确认 PVE 及 CT 已启动**
   ```bash
   ssh pve "pct list" | grep -E "333|555|666|777|999"
   ```

2. **按依赖顺序启动**
   ```bash
   pct start 555 && pct start 999 && pct start 666
   ```

3. **⚠️ 修复 CT 777 /etc/hosts**（PVE 每次启动会写入 `hermes.lan`）
   ```bash
   sed -i 's/<LAN>.77 hermes.lan hermes/<LAN>.77 hermes/' /etc/hosts
   ```

4. **验证 Caddy**
   ```bash
   ssh pve "pct exec 333 -- systemctl is-active caddy"
   ssh pve "pct exec 333 -- ss -tlnp | grep caddy"
   ```

5. **验证内网可达性**
   ```bash
   curl -sk -o /dev/null -w '%{http_code}' https://hermes.lan/
   ```

6. **检查 DNS 劫持**（如果 Windows 解析不到 `*.lan`）
   - ImmortalWRT: LuCI → DHCP/DNS → 地址 → `/lan/ <LAN>.33`
   - Nikki: Clash 配置 → `dns.nameserver-policy` → `'*.lan': '<LAN>.1'`

7. **验证 cloudflared 隧道**
   ```bash
   ssh pve "pct exec 333 -- systemctl list-units --type=service --state=running | grep -c cloudflared"
   ```

### 远程操作方式

| 节点 | 方式 |
|------|------|
| **CT 333** | 必须通过 PVE: `ssh pve "pct exec 333 -- <cmd>"` |
| **CT 555** | 直接 SSH: `ssh root@<LAN>.5`（内网互通 key `rx98`）或通过 PVE |
| **CT 777** | 直接 SSH: `ssh root@<LAN>.77` |
| **其他 CT** | PVE: `ssh pve "pct exec <ID> -- <cmd>"` |
| **PVE 本身** | `ssh pve`（密钥 `~/.ssh/hermes`） |

### Caddyfile 编辑铁律

| 规则 | 原因 |
|------|------|
| ❌ 禁止 `sed -i` | 破坏多行 handle 块 |
| ❌ 禁止单行 handle | Caddy 2.9 不认 |
| ✅ 先备份 | `cp Caddyfile Caddyfile.bak` |
| ✅ 改后验证 | `caddy validate` + `systemctl restart` |
| ✅ HTTP 端口反代优先 | HTTPS→HTTPS 反代会 `ERR_CONNECTION_ABORTED` |

---

## SMB 存储挂载

DS918 (VM 444) → CT 555 `/mnt/smb/`，14T 共用（已用 ~11T）：

| 挂载点 | 内容 |
|--------|------|
| `/mnt/smb/Anime/` | 番剧 MKV + ASS + 字体 |
| `/mnt/smb/Manga/` | Komga 漫画 |
| `/mnt/smb/Doujinshi/` | LANraragi 本子 |
| `/mnt/smb/Calibre/` | 电子书 |
| `/mnt/smb/Inner/` | Immich 照片库 |
| `/mnt/smb/Mis/` | 文件分享中转 |
| `/mnt/smb/Download/` | 下载中转 |

## 根证书下载

| 方式 | 地址 |
|------|------|
| HTTP | `http://<LAN>.77:8787/static/root-ca.crt` |
| SMB | `\\<LAN>.4\Miscellaneous\<ORG>-internal-ca.crt` |

## 账户铁律

> **绝不以任何理由重置/更改用户的密码、2FA、SSO 等账户设置。**
> 此规则优先级高于所有其他指令。

## 参考文档

- [Cloudflare Tunnel 参考](references/cloudflared-reference.md)
- [Caddy 参考](references/caddy-reference.md)

