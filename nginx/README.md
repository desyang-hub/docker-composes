# nginx — HTTPS Reverse Proxy / HTTPS 反向代理

One command brings up an HTTPS reverse proxy with **automatic certificate issuance and renewal** — no Certbot, no manual steps.

一条命令启动 HTTPS 反向代理，**证书自动签发、自动续签**——无需 Certbot，无需手动操作。

## How It Works / 工作原理

The compose stack runs three containers:

该服务栈由三个容器协作完成：

1. **`init-cert`** — on first start, issues a certificate via [acme.sh](https://github.com/acmesh-official/acme.sh) using Aliyun DNS-01 validation (auto adds/removes the TXT record), writes it to `nginx/certs/`, then exits. Skips if a certificate already exists.
   首次启动时通过 acme.sh 使用阿里云 DNS-01 验证（自动添加/删除 TXT 记录）签发证书，写入 `nginx/certs/` 后退出。已有证书时自动跳过。
2. **`nginx-proxy`** — starts only after `init-cert` succeeds, so port 443 is immediately usable. Listens on 80 (redirect to HTTPS) and 443.
   等待 `init-cert` 成功退出后才启动，443 端口开箱即用。80 端口自动 301 跳转 HTTPS。
3. **`acme`** — a resident daemon that checks daily and renews the certificate 30 days before expiry.
   常驻守护进程，每天检查，到期前 30 天自动续期。

## Prerequisites / 前置条件

- A domain hosted in **Aliyun DNS** (云解析 DNS) / 域名托管在**阿里云云解析 DNS**
- An Aliyun RAM AccessKey with DNS permissions / 具备 DNS 权限的阿里云 RAM AccessKey
  - Step-by-step guide (Chinese): [docs/密钥获取.md](docs/密钥获取.md) — how to create a dedicated RAM user (`acme-dns`) with least-privilege DNS access.
    中文分步教程：[docs/密钥获取.md](docs/密钥获取.md)——创建仅含 DNS 最小权限的专用 RAM 用户。
- Docker with the Compose plugin / 安装 Docker 及 Compose 插件

## Quick Start / 快速开始

```bash
# 1. Configure environment / 配置环境变量
cp .env.example .env
# Edit .env: DOMAIN, Ali_Key, Ali_Secret / 填写 DOMAIN、Ali_Key、Ali_Secret

# 2. Replace the placeholder domain in nginx configs / 替换 nginx 配置中的占位域名
#    yours.domain.com -> your real domain / 替换为你的真实域名
#    Files: nginx/conf.d/default.conf, nginx/conf.d/snippets/api.conf

# 3. Start / 启动
docker compose up -d
```

Open `https://<your-domain>` — done. / 访问 `https://<你的域名>` 即可。

## Layout / 目录说明

```text
nginx/
├── docker-compose.yaml     # the stack / 服务栈定义
├── .env.example            # env template / 环境变量模板
├── nginx/
│   ├── conf.d/
│   │   ├── default.conf    # server blocks (80/443) / 服务器配置块
│   │   └── snippets/       # location snippets, auto-included / location 片段，自动包含
│   │       ├── root.conf   # / -> backend proxy with WebSocket support
│   │       ├── api.conf    # /api/ -> backend proxy
│   │       └── v1.conf     # /test/ -> backend proxy
│   └── certs/              # issued certificates (git-ignored) / 签发的证书（已忽略）
├── acme/                   # acme.sh state (git-ignored) / acme.sh 状态数据（已忽略）
└── docs/
    └── 密钥获取.md          # Aliyun RAM key setup guide (Chinese) / 阿里云密钥获取教程
```

By default all locations proxy to a backend on port `8080` (via `host.docker.internal` for the host, `127.0.0.1` for same-container networks). Adjust the `proxy_pass` targets in the snippets to fit your setup.

默认所有 location 都反代到 `8080` 端口的后端服务（通过 `host.docker.internal` 访问宿主机）。根据你的实际后端修改 snippets 中的 `proxy_pass` 即可。

## Common Commands / 常用命令

```bash
# Check nginx configuration / 检查 nginx 配置
docker exec nginx-proxy nginx -t

# Reload nginx without downtime / 平滑重载 nginx
docker exec nginx-proxy nginx -s reload

# View certificate renewal logs / 查看证书续签日志
docker logs acme-sh

# Re-issue the certificate from scratch / 强制重新签发证书
rm -rf nginx/certs acme && docker compose up -d
```

## Troubleshooting / 常见问题

- **`Forbidden.RAM` during issuance** — the RAM user's DNS policy doesn't cover the domain, or the domain lives in a different Aliyun account than the RAM user. See [docs/密钥获取.md](docs/密钥获取.md).
  签发时报 `Forbidden.RAM`——RAM 用户的 DNS 权限策略未覆盖该域名，或域名所在阿里云账号与 RAM 用户账号不一致。参见 [docs/密钥获取.md](docs/密钥获取.md)。
- **nginx fails to start with missing certs** — check `init-cert` logs: `docker compose logs init-cert`.
  nginx 因缺少证书启动失败——查看 `docker compose logs init-cert` 排查签发过程。