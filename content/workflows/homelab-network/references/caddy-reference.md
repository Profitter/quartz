<!-- source: https://caddyserver.com/docs/ -->

# Caddy 参考

## 安装 (二进制)

```bash
# 下载最新 binary
curl -fsSL "https://caddyserver.com/api/download?os=linux&arch=amd64" -o /usr/local/bin/caddy
chmod +x /usr/local/bin/caddy
```

## Caddyfile 核心语法

```
# 站点定义
<domain> {
    # 路由匹配
    @name host <subdomain>
    
    # 反代
    handle @name {
        reverse_proxy <backend>:<port>
    }
}
```

## 常用指令

| 指令 | 说明 |
|------|------|
| `handle @matcher { }` | 条件路由块 |
| `reverse_proxy <addr>` | 反向代理 |
| `header <name> <value>` | 设置响应头 |
| `redir <from> <to>` | 重定向 |
| `respond "<body>"` | 静态响应 |
| `root <path>` | 静态文件根目录 |
| `file_server` | 静态文件服务 |
| `basicauth { }` | 基础认证 |
| `tls <cert> <key>` | 指定证书 |

## 证书 (自签 CA)

```bash
# 生成根证书
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-384 -out root-ca.key
openssl req -new -x509 -key root-ca.key -out root-ca.crt -days 3650

# 生成服务器证书 (显式 SAN)
openssl req -new -key server.key -out server.csr \
  -subj "/CN=*.lan" \
  -addext "subjectAltName=DNS:*.lan,DNS:hermes.lan,..."
openssl x509 -req -in server.csr -CA root-ca.crt -CAkey root-ca.key \
  -CAcreateserial -out server.crt -days 397 -copy_extensions copy
```

## 管理

```bash
caddy validate --config /etc/caddy/Caddyfile   # 验证配置
caddy reload --config /etc/caddy/Caddyfile     # 热重载
systemctl restart caddy                         # 重启
systemctl status caddy                          # 状态
ss -tlnp | grep caddy                          # 监听端口
```

## Caddyfile 编辑铁律

- ❌ 禁止 `sed -i`（破坏多行 handle 块）
- ❌ 禁止单行 handle `handle @x { reverse_proxy ... }`
- ✅ 先备份: `cp Caddyfile Caddyfile.bak`
- ✅ 改后验证: `caddy validate`

## HTTPS → HTTPS 反代陷阱

```caddy
# ❌ 可能 ERR_CONNECTION_ABORTED
reverse_proxy https://backend:9443 {
    transport http { tls_insecure_skip_verify }
}

# ✅ 优先用 HTTP 端口
reverse_proxy backend:9000
```
