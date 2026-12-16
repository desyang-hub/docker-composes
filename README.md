# docker-composes

A collection of ready-to-use Docker Compose configurations. Each top-level directory is an independent service stack — copy the one you need, fill in its `.env`, and run.

一个即拿即用的 Docker Compose 配置集合。每个顶层目录都是一个独立的服务栈——复制你需要的那个，填入 `.env`，直接运行。

## Services / 服务

| Service | Description | Docs |
|---|---|---|
| `nginx/` | HTTPS reverse proxy with automatic certificate issuance & renewal (acme.sh + Aliyun DNS-01) | [nginx/README.md](nginx/README.md) |
| | HTTPS 反向代理，证书自动签发与续签（acme.sh + 阿里云 DNS-01 验证） | |

## Repository Layout / 目录结构

```text
.
├── LICENSE
├── README.md
└── nginx/                  # HTTPS reverse proxy stack / HTTPS 反代服务栈
    ├── docker-compose.yaml
    ├── .env.example        # copy to .env and fill in / 复制为 .env 并填写
    ├── nginx/
    │   ├── conf.d/         # nginx server configs / nginx 服务器配置
    │   └── certs/          # issued certificates (git-ignored) / 签发的证书（已忽略）
    └── docs/               # guides / 教程文档
```

> More service stacks will be added as new top-level directories.
> 后续新增的服务栈将以新的顶层目录形式加入。

## Quick Start / 快速开始

Example using the `nginx` stack:

以 `nginx` 服务为例：

```bash
cd nginx
cp .env.example .env        # fill in DOMAIN, Ali_Key, Ali_Secret / 填写域名与阿里云密钥
docker compose up -d
```

Then open `https://<your-domain>` — the certificate is issued automatically on first start.

首次启动会自动签发证书，随后访问 `https://<你的域名>` 即可。

See [nginx/README.md](nginx/README.md) for details, common commands, and the RAM key setup guide.

详细说明、常用命令与阿里云 RAM 密钥获取教程见 [nginx/README.md](nginx/README.md)。

## License / 许可证

[MIT](LICENSE)