# AINewbe new-api 独立 Docker 部署与运维指南

本目录提供面向 `AINewbe/new-api`（基于 `QuantumNous/new-api`）的**独立 Docker Compose 部署基线**与运维文档。所有文件均独立位于 `deploy/` 下，不修改任何上游已有文件，以确保后续同步上游更新零冲突。

---

## 1. 架构与安全基线

部署栈由 [`deploy/docker-compose.yml`](./docker-compose.yml) 定义，包含三个容器服务与独立 bridge 网络（`new-api-net`）：

| 服务 | 镜像 | 宿主机端口 | 数据持久化 | 健康检查 |
| --- | --- | --- | --- | --- |
| `new-api` | `${NEW_API_IMAGE:-ghcr.io/ainewbe/new-api}:${NEW_API_TAG:-latest}` | `${GATEWAY_BIND_HOST:-127.0.0.1}:${GATEWAY_PORT:-3000}:3000` | `new_api_data`（`/data`）、`new_api_logs`（`/app/logs`） | `GET http://127.0.0.1:3000/api/status` |
| `postgres` | `postgres:15` | 不映射宿主机端口 | `postgres_data`（`/var/lib/postgresql/data`） | `pg_isready` |
| `redis` | `redis:7-alpine`（AOF 持久化 + 密码认证） | 不映射宿主机端口 | `redis_data`（`/data`） | `redis-cli ping` |

核心安全默认值：

- **禁止裸露公网端口**：`new-api` 默认仅绑定宿主机回环地址 `127.0.0.1:3000`，必须前置 HTTPS 反向代理（见 [`deploy/nginx.conf.example`](./nginx.conf.example) 或 [`deploy/Caddyfile.example`](./Caddyfile.example)）。
- **必填凭据 Fail-Fast**：`POSTGRES_PASSWORD`、`REDIS_PASSWORD`、`SESSION_SECRET`、`CRYPTO_SECRET`、`SESSION_COOKIE_TRUSTED_URL` 在 Compose 中使用 `${VAR:?...}` 强制校验，未配置时拒绝启动。
- **HTTPS Cookie 与反代防护**：默认启用 `SESSION_COOKIE_SECURE=true` 并校验 `SESSION_COOKIE_TRUSTED_URL` 精确 HTTPS Origin，同时显式配置 `TRUSTED_PROXIES`。

---

## 2. 独立部署步骤

### 2.1 准备环境变量文件

```bash
cp deploy/.env.example deploy/.env
chmod 600 deploy/.env
```

> 请确保 `deploy/.env` 不会被提交到 Git，也不要在公开仓库或日志中记录真实凭据。

### 2.2 生成强随机密钥并填写配置

执行以下命令生成独立的随机密钥：

```bash
echo "POSTGRES_PASSWORD=$(openssl rand -hex 24)"
echo "REDIS_PASSWORD=$(openssl rand -hex 24)"
echo "SESSION_SECRET=$(openssl rand -hex 32)"
echo "CRYPTO_SECRET=$(openssl rand -hex 32)"
```

将输出填入 `deploy/.env`，并按实际环境修改以下项：

- `NEW_API_TAG`：生产环境强烈建议锁定为具体版本标签（例如 `v0.11.0-ainewbe.1`），而非可变标签 `latest`。
- `GATEWAY_BASE_URL`、`SESSION_COOKIE_TRUSTED_URL`：填写网关完整 HTTPS Origin（例如 `https://<gateway-domain>`，不要带末尾斜杠或路径）。
- `DOCS_URL`：记录对外文档站地址（用于与 `AINewbe/token-homepage` 对齐，并在初始化完成后同步填入管理后台 `docs_link`）。
- `TRUSTED_REDIRECT_DOMAINS`：若启用支付跳转回调，填写可信回调域名（逗号分隔，例如 `<gateway-domain>`）。

> **重要提示**：`POSTGRES_PASSWORD` 与 `REDIS_PASSWORD` 会拼入 `SQL_DSN` 与 `REDIS_CONN_STRING`，请务必使用 URL 安全字符（例如 `openssl rand -hex 24` 生成的十六进制串），避免包含 `@`、`:`、`/`、`?`、`#`、`%`。

### 2.3 配置 HTTPS 反向代理

在宿主机部署 Nginx 或 Caddy，将 `https://<gateway-domain>` 代理到 `http://127.0.0.1:3000`：

- Nginx 样例：[`deploy/nginx.conf.example`](./nginx.conf.example)（已关闭缓冲并配置长超时、WebSocket Upgrade 与转发头）
- Caddy 样例：[`deploy/Caddyfile.example`](./Caddyfile.example)（已配置 `flush_interval -1` 与长超时）

### 2.4 拉取 GHCR 多架构镜像并启动

如果 `ghcr.io/ainewbe/new-api` 包当前为私有访问，请先使用具备 `read:packages` 权限的 PAT 登录 GHCR（公开包可直接跳过登录）：

```bash
echo "<GHCR_READ_PAT>" | docker login ghcr.io -u <github-username> --password-stdin
```

校验配置、拉取镜像并启动服务：

```bash
docker compose -f deploy/docker-compose.yml --env-file deploy/.env config >/dev/null
docker compose -f deploy/docker-compose.yml --env-file deploy/.env pull
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d
```

检查容器状态与健康检查：

```bash
docker compose -f deploy/docker-compose.yml --env-file deploy/.env ps
curl -fsS http://127.0.0.1:3000/api/status
```

确认 `postgres`、`redis`、`new-api` 均处于 `healthy` 状态，且 `/api/status` 返回 `"success":true`。

建议在首次启动后收窄 `TRUSTED_PROXIES`：查询当前 Compose 网络网关 IP（宿主机反代访问容器 `127.0.0.1:3000` 时在容器内看到的源地址），再将 `deploy/.env` 中的 `TRUSTED_PROXIES` 精确设置为 `127.0.0.1,::1,<bridge-gateway-ip>` 并重启 `new-api`：

```bash
docker network inspect "$(docker compose -f deploy/docker-compose.yml --env-file deploy/.env ps -q new-api | xargs docker inspect -f '{{range $k, $v := .NetworkSettings.Networks}}{{$k}}{{end}}')" -f '{{(index .IPAM.Config 0).Gateway}}'
```

### 2.5 初始化管理员账号

1. 首次使用空数据库启动后，访问 `https://<gateway-domain>/setup`（对应后端 `GET/POST /api/setup` 初始化向导）。
2. 在向导中创建初始 `root` 管理员账号（用户名长度不超过 12 字符，设置高强度密码）并完成系统初始化。
3. 初始化完成后，`/setup` 将自动重定向回首页；登录后台建议为管理员启用 MFA / Passkey 等二次认证。

### 2.6 配置后台 `docs_link`、导航模块与法律页面

使用管理员账号登录 `https://<gateway-domain>/sign-in`，进入**系统设置 → 站点设置**（`/system-settings/site`）完成以下配置：

1. **文档链接（`general_setting.docs_link`）**：填写与 `DOCS_URL` 一致的 HTTPS 文档地址（会在 `GET /api/status` 中以 `docs_link` 字段返回，供前端顶部导航与首页按钮使用）。
2. **顶部导航模块（`HeaderNavModules`）**：按运营策略配置 `home`、`console`、`pricing`、`rankings`、`docs`、`about` 的显示开关；其中 `pricing` 与 `rankings` 支持独立配置 `enabled`（是否启用）与 `requireAuth`（是否需要登录后访问）。
3. **关于与法律条款**：
   - 填写「关于我们」（`About`），对应 `/about` 页面及 `GET /api/about`。
   - 填写用户协议（`user_agreement`）与隐私政策（`privacy_policy`），保存后 `GET /api/status` 中的 `user_agreement_enabled` 与 `privacy_policy_enabled` 将变为 `true`，对应 `/user-agreement` 与 `/privacy-policy` 页面。

---

## 3. 与 `AINewbe/token-homepage` 对齐的 v1.0 契约对照表

### 3.1 配置语义对齐

| 配置项 | 语义说明 | 示例占位符 |
| --- | --- | --- |
| `GATEWAY_BASE_URL` | `new-api` 对外 HTTPS 根地址（无尾斜杠），与 `SESSION_COOKIE_TRUSTED_URL` 保持一致 | `https://<gateway-domain>` |
| `API_BASE_URL` | OpenAI 兼容 API 基础地址，固定为 `${GATEWAY_BASE_URL}/v1` | `https://<gateway-domain>/v1` |
| `DOCS_URL` | 独立文档站地址，需同步写入管理后台 `docs_link` | `https://<docs-domain>` |

### 3.2 路由与接口契约对照

| 路径 | 类型 | 访问权限 / 控制项 | 用途说明 |
| --- | --- | --- | --- |
| `/sign-in` | 前端页面 | 公开 | 用户登录入口 |
| `/sign-up` | 前端页面 | 公开（受后台注册开关控制） | 用户注册入口 |
| `/dashboard` | 前端页面 | 需登录（未登录跳转 `/sign-in`） | 用户控制台总览 |
| `/keys` | 前端页面 | 需登录（未登录跳转 `/sign-in`） | API 令牌管理 |
| `/pricing` | 前端页面 | 受 `HeaderNavModules.pricing` 控制 | 模型列表与价格展示（对应 `GET /api/pricing`） |
| `/rankings` | 前端页面 | 受 `HeaderNavModules.rankings` 控制 | 模型排行榜（对应 `GET /api/rankings`） |
| `/about` | 前端页面 | 受 `HeaderNavModules.about` 控制 | 关于页面（对应 `GET /api/about`） |
| `/user-agreement` | 前端页面 | 公开（配置内容后启用） | 用户协议（对应 `GET /api/user-agreement`） |
| `/privacy-policy` | 前端页面 | 公开（配置内容后启用） | 隐私政策（对应 `GET /api/privacy-policy`） |
| `/api/status` | 后端接口 | 公开 | 健康检查与站点公开元数据（版本、`docs_link`、`HeaderNavModules` 等） |
| `https://<gateway-domain>/v1` | API 入口 | Bearer API Key | OpenAI 兼容统一网关入口（`/v1/chat/completions`、`/v1/responses`、`/v1/models`、`/v1/realtime` 等） |
| `https://<gateway-domain>/v1beta` | API 入口 | API Key / Header | Gemini 原生协议网关入口（`/v1beta/models/{model}:{action}` 等） |

---

## 4. GHCR 镜像发布与 GitHub Actions 运维说明

仓库新增独立发布流 [`.github/workflows/ainewbe-ghcr-release.yml`](../.github/workflows/ainewbe-ghcr-release.yml)，仅依赖 GitHub 内置 `GITHUB_TOKEN`（`contents: read`、`packages: write`），原生构建 `linux/amd64` + `linux/arm64` 并发布至 `ghcr.io/ainewbe/new-api`。

- **推送版本 tag 自动发布**：匹配 `v*` 且排除 `nightly*`。正式版本 tag（如 `v0.11.0-ainewbe.1`）会自动同步更新 `:latest`；预发布 tag（含 `-alpha`、`-beta`、`-rc`、`-dev`、`-preview`）仅发布对应版本 tag，不覆盖 `:latest`。
- **手动触发（`workflow_dispatch`）**：可指定 `ref`、自定义 `image_tag` 与 `update_latest`（默认 `false`，防止误覆盖 `:latest`）。
- **与上游 workflow 隔离（不改动上游文件）**：上游 `.github/workflows/docker-build.yml` 监听所有非 `nightly*` tag 并依赖 Docker Hub 密钥，建议在 `AINewbe/new-api` 仓库的 **Actions** 界面或通过 `gh workflow disable` 禁用不需要的上游发布 workflow（至少禁用 `docker-build.yml`，按需禁用 `release.yml`、`electron-build.yml`、`docker-image-branch.yml`、`sync-release-to-gitcode.yml`）。

---

## 5. 数据库备份、升级与回滚

### 5.1 PostgreSQL 与应用数据备份

升级前必须先备份数据库（示例将备份写入宿主机受保护目录 `/var/backups/new-api`）：

```bash
mkdir -p /var/backups/new-api
chmod 700 /var/backups/new-api
BACKUP_TS="$(date -u +'%Y%m%dT%H%M%SZ')"

docker compose -f deploy/docker-compose.yml --env-file deploy/.env exec -T postgres \
  sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' \
  > "/var/backups/new-api/new_api_${BACKUP_TS}.dump"
```

### 5.2 版本升级

1. 按 5.1 完成数据库备份，并记录当前 `deploy/.env` 中的 `NEW_API_TAG`。
2. 更新 `deploy/.env` 中的 `NEW_API_TAG` 为目标版本（例如 `v0.11.1-ainewbe.1`）。
3. 拉取新镜像并平滑重建 `new-api` 容器：

```bash
docker compose -f deploy/docker-compose.yml --env-file deploy/.env pull new-api
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d --no-deps new-api
docker compose -f deploy/docker-compose.yml --env-file deploy/.env logs --tail=100 new-api
```

4. 验证 `GET /api/status` 返回的新版本号与服务健康状态。

### 5.3 回滚操作

- **仅应用层回滚（无破坏性数据库变更时）**：将 `deploy/.env` 中的 `NEW_API_TAG` 改回升级前版本，重新执行 `docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d --no-deps new-api`。
- **含数据库恢复的完整回滚**：先停止 `new-api`（`docker compose ... stop new-api`），使用升级前的 `.dump` 文件执行 `pg_restore --clean --if-exists`，再将 `NEW_API_TAG` 切回旧版本并启动 `new-api`：

```bash
docker compose -f deploy/docker-compose.yml --env-file deploy/.env stop new-api
docker compose -f deploy/docker-compose.yml --env-file deploy/.env exec -T postgres \
  sh -c 'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --clean --if-exists' \
  < "/var/backups/new-api/new_api_<BACKUP_TS>.dump"
# 确认 deploy/.env 中 NEW_API_TAG 已改回目标旧版本
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d new-api
```

---

## 6. 上线验收检查清单

- [ ] **端口暴露核查**：在宿主机执行 `ss -tlnp`，确认 `3000` 仅监听 `127.0.0.1`，且 PostgreSQL（`5432`）与 Redis（`6379`）未绑定到任何宿主机网卡。
- [ ] **健康状态与版本核查**：执行 `curl -fsS https://<gateway-domain>/api/status`，确认 `success: true`、`version` 与已发布镜像版本一致、`docs_link` 指向预期 `DOCS_URL`。
- [ ] **前端路由可达性**：逐项核验 `/sign-in`、`/sign-up`、`/dashboard`、`/keys`、`/pricing`、`/rankings`、`/about`、`/user-agreement`、`/privacy-policy` 均能正常渲染且鉴权跳转行为符合预期。
- [ ] **API 网关连通性与流式响应**：使用测试 API Key 验证 `https://<gateway-domain>/v1/models`、流式对话（SSE 逐块即时返回无代理缓冲）及 `https://<gateway-domain>/v1beta`（如启用 Gemini 渠道）。
- [ ] **Cookie 与反代安全**：登录后检查浏览器响应头中刷新 Cookie 携带 `Secure` 与 `HttpOnly` 属性；确认跨站非法 Origin 无法通过 refresh/logout OriginGuard；确认后台日志记录到真实客户端 IP 而非代理内网地址。
- [ ] **配置与品牌合规核查**：确认 `deploy/.env` 及后台站点设置中无 `CHANGE_ME_*` / `<gateway-domain>` 占位符残留，且无任何非本项目的第三方遗留域名、镜像地址或历史配置引用。
