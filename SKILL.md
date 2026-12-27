---
name: voidbridge-mcp
description: "通过 MCP 管理虚桥穿透 VoidBridge（Cloudflare Tunnel 可视化管理）：账号、隧道、公网路由、私有内网、边缘安全策略、同步、备份与日志。用户提到虚桥穿透、VoidBridge、cloudflared 隧道、Cloudflare Tunnel、内网穿透或要求管理隧道/路由/边缘安全策略时使用。"
---

# VoidBridge 虚桥穿透 MCP 管理

VoidBridge 统一管理 Cloudflare Tunnel（cloudflared）的账号、隧道、公网路由、私有内网、边缘安全策略、同步、备份与日志。本指南说明如何通过内置 MCP 完成这些操作。

## 何时使用

- 查看、新建、启停、删除隧道；管理隧道对应的公网路由（hostname → 本地服务）
- 管理私有内网路由（CIDR 网段）与 Cloudflare WARP 私有网络
- 配置 Cloudflare 边缘安全策略（Access / WAF / 请求头 / 响应头）并推送或拉取
- 管理域名（Zone）级规则：WAF 防扫、请求头/响应头改写、重定向、URL 重写、Configuration、Origin、Cache、缓存响应、Compression、Trace，本地增删改会强制同步云端
- 管理账号级 Zero Trust（Access）规则与 Service Token，并从远端强制拉取该账号全部云端资源到本地
- 同步路由到 Cloudflare、迁移本地隧道到云端、查看同步/进程日志
- 配置与执行备份恢复、查询运行时与更新状态
- 用户提到 VoidBridge / 虚桥穿透 / cloudflared / Cloudflare Tunnel / 内网穿透

## 连接方式

### HTTP MCP（局域网 / 远程，推荐）

- 入口：`http://<NAS 或 127.0.0.1>:<端口>/mcp`（Streamable HTTP，无状态 JSON-RPC 2.0，POST；端口默认 `20129`，可在管理界面「API / MCP」页面修改「运行端口」，保存后实时生效、无需重启应用）
- 请求头：
  - `Content-Type: application/json`
  - `Accept: application/json`
  - `Token: <访问密钥>`（请求头固定为 `Token`）
- 前提：先在管理界面「API / MCP」页面设置访问密钥并启用服务
- 访问范围：默认「本机 + 局域网」（仅回环与私有网段）；需要公网 / 跨网段访问时，在「API / MCP」页面开启「允许广域网访问」，保存后实时生效
- **不要使用飞牛统一网关路径 `/app/cn-todev-voidbridge/mcp`**：飞牛网关只代理管理界面且强制校验飞牛登录，未登录会返回 `invalid token`
- 返回 401 / 403 的常见原因：服务未启用、缺少或错误的 `Token` 请求头、调用方 IP 不在允许的访问范围内、连接端口与当前配置的运行端口不一致

### stdio（本机）

`VoidBridge mcp --data-dir <数据目录>`：stdin / stdout 换行分隔 JSON-RPC，直接读写本机数据，不需要访问密钥与网络端口。

### curl 快速验证

```bash
curl -s -X POST 'http://<主机>:20129/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -H 'Token: <你的访问密钥>' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"0.1"}}}'
```

## 调用约定

- **先读后写**：用 `health` / `get_config` / `list_*` 确认现状；写操作（`save_*`、`delete_*`、`start_tunnel`、`stop_tunnel`、`restart_tunnel`、`push_*`、`sync_*`、`set_*`、`backup_run`、`backup_restore`、`regenerate_edge_secret` 等）会立即生效，执行前确认目标 id / 域名 / 隧道。
- **危险操作先征得用户确认**：`delete_account` 会级联删除所属隧道与路由；`delete_tunnel` 可选同时删除云端隧道与 DNS；`stop_tunnel` 会中断该隧道全部公网连接；`backup_restore` 会覆盖当前配置。
- **不要输出或记录凭据**：访问密钥、Cloudflare API Token、`client_secret` 等不可回显；`regenerate_edge_secret` 与 `create_service_token` 的明文只返回一次，需提醒用户立即保存。
- **通用兜底**：没有具名工具覆盖的接口用 `api_request`（`method` + 以 `/api/` 开头的 `path`；GET 参数放 `query`，POST 体放 `body`）。
- **返回约定**：管理 API 统一返回 `{ "code": 0, "message": "...", "data": ... }`，`code != 0` 为失败；MCP 工具结果中 `isError: true` 表示调用失败，先读错误信息再调整参数。
- 指南内自带任务模板：MCP `prompts/list` 可获取 `voidbridge-onboarding`、`voidbridge-tunnel-setup`、`voidbridge-troubleshoot`；`resources/read` 读取 `voidbridge://skill` 获取本指南。

## 工具参考（全部 76 个：75 个具名工具 + `api_request`）

> 参数列中标 `*` 为必填，其余可选；`—` 表示无参数。工具参数与 MCP `tools/list` 的 `inputSchema` 一致。

### 服务与配置（5）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `health` | `GET /api/health` | 健康检查：服务状态、版本与平台 | — |
| `get_config` | `GET /api/config` | 读取全局配置（敏感项仅返回是否已配置） | — |
| `set_config` | `POST /api/config` | 更新全局配置；`api_mcp_disabled=true` 立即停止且后续启动不自动启用；`backend_port` / `api_access_scope` 修改后实时生效 | `download_proxy`(string)、`edge_secret`(string，非空，设置即轮换)、`api_mcp_enabled`(boolean)、`api_mcp_disabled`(boolean)、`backend_port`(string，1024–65535)、`api_access_scope`(string，`lan`/`wan`)、`x_api_key`(string)、`hmac_secret`(string)、`edge_auth_mode`(string)；其余同步/备份字段见 `get_config` 回显或对应具名工具 |
| `binary_status` | `GET /api/binary/status` | 查询 cloudflared 二进制状态 | — |
| `binary_download` | `POST /api/binary/download` | 下载/更新 cloudflared 二进制（内置版无需调用） | — |

### 账号（4）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `list_accounts` | `GET /api/accounts` | 列出 Cloudflare 账号（不返回 token 明文） | — |
| `save_account` | `POST /api/accounts` | 新建或更新 Cloudflare 账号 | `id`(integer，更新时传)、`name`(string，必填)、`cf_api_token`(string，空串清空 / 省略不修改)、`cf_account_id`(string)、`note`(string) |
| `delete_account` | `POST /api/accounts/delete` | 删除账号并级联删除其隧道与路由（危险操作，先确认） | `id`(integer，必填) |
| `pull_account_remote` | `POST /api/accounts/pull` | 从 Cloudflare 强制拉取该账号全部云端资源到本地：隧道、路由、私有路由、各域名 WAF / 请求头改写 / 响应头改写 / 全部 Zone 级规则、账号级 Zero Trust 规则与 Service Token；不修改云端 | `id`(integer，必填，账号 id) |

- 拉取以云端为准：会导入/更新本地规则并清理云端已不存在的本地已同步规则；未同步过的本地草稿与已停用规则保留；隧道与路由只补本地缺失数据，不覆盖已有配置。

### 隧道（7）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `list_tunnels` | `GET /api/tunnels` | 列出隧道及运行状态 | — |
| `save_tunnel` | `POST /api/tunnels` | 新建隧道；不传 `tunnel_token` 时自动在 Cloudflare 创建云端隧道 | `account_id`(integer，必填)、`name`(string，必填)、`tunnel_token`(string，导入已有隧道用) |
| `delete_tunnel` | `POST /api/tunnels/delete` | 删除隧道（可同时删除云端隧道与 DNS） | `id`(integer，必填)、`delete_cloud`(boolean) |
| `start_tunnel` | `POST /api/tunnels/start` | 启动隧道进程 | `id`(integer，必填) |
| `stop_tunnel` | `POST /api/tunnels/stop` | 停止隧道进程（会中断该隧道全部公网连接） | `id`(integer，必填) |
| `restart_tunnel` | `POST /api/tunnels/restart` | 重启隧道进程 | `id`(integer，必填) |
| `migrate_tunnel_cloud` | `POST /api/tunnels/migrate-cloud` | 把本地管理隧道迁移为 Cloudflare 云端托管 | `id`(integer，必填) |

### 公网路由与同步（7）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `list_routes` | `GET /api/routes?tunnel_id=` | 列出指定隧道的公网路由 | `tunnel_id`(integer，必填) |
| `save_route` | `POST /api/routes` | 新建或更新公网路由，并同步 ingress 与 DNS | `id`(integer，更新时传)、`tunnel_id`(integer，必填)、`hostname`(string，必填)、`path`(string，默认 `/`)、`service`(string，必填，如 `http://127.0.0.1:8080`)、`no_tls_verify`(boolean)、`enabled`(boolean)、`priority`(integer) |
| `delete_route` | `POST /api/routes/delete` | 删除公网路由并清理对应 CNAME / 云端配置 | `id`(integer，必填)、`tunnel_id`(integer，必填) |
| `reorder_routes` | `POST /api/routes/reorder` | 调整路由顺序并同步 ingress | `tunnel_id`(integer，必填)、`ids`(array，必填，按新顺序排列的路由 id 数组) |
| `sync_routes` | `POST /api/routes/sync` | 同步指定隧道路由到 Cloudflare | `tunnel_id`(integer，必填) |
| `sync_log` | `GET /api/sync/log` | 查看路由同步日志 | `tunnel_id`(integer，0 表示全部) |
| `sync_all` | `POST /api/sync/all` | 触发全部隧道全量同步 | — |

### 日志（2）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `logs` | `GET /api/logs` | 查询进程日志 | `after`(integer，只取该 id 之后)、`limit`(integer，默认 200)、`tunnel_id`(integer，0 表示全部) |
| `clear_logs` | `POST /api/logs/clear` | 清空日志（真正删除数据库记录） | `tunnel_id`(integer，0 表示全部) |

### 私有内网（7）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `list_private_routes` | `GET /api/private-routes?tunnel_id=` | 列出私有内网路由 | `tunnel_id`(integer，必填) |
| `save_private_route` | `POST /api/private-routes/save` | 新建或更新私有内网路由，`network` 为 CIDR 网段 | `id`(integer，更新时传)、`tunnel_id`(integer，必填)、`network`(string，必填，如 `10.99.0.0/24`)、`comment`(string)、`enabled`(boolean) |
| `delete_private_route` | `POST /api/private-routes/delete` | 删除私有内网路由并停用云端对应路由 | `id`(integer，必填) |
| `sync_private_routes` | `POST /api/private-routes/sync` | 同步私有内网路由 | `tunnel_id`(integer，必填) |
| `push_private_routes` | `POST /api/private-routes/push` | 推送私有内网路由到 Cloudflare | `tunnel_id`(integer，必填) |
| `suggest_private_routes` | `GET /api/private-routes/suggest` | 推荐可用的私有内网网段 | `tunnel_id`(integer) |
| `list_private_networks` | `GET /api/private-routes/networks` | 列出 Cloudflare WARP 私有网络 | `tunnel_id`(integer) |

### 边缘安全（14）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `get_security_policy` | `GET /api/security/policy?route_id=` | 读取某条路由的边缘安全策略 | `route_id`(integer，必填) |
| `save_security_policy` | `POST /api/security/policy/save` | 保存本地安全策略补丁（不推送云端） | `route_id`(integer，必填)、`access`(object)、`waf`(object)、`headers`(object)、`response_headers`(object) |
| `reset_security_defaults` | `POST /api/security/defaults` | 对某条路由套用默认安全模板 | `route_id`(integer，必填) |
| `push_security` | `POST /api/security/push` | 把安全策略推送到 Cloudflare 边缘 | `route_id`(integer，必填)、`targets`(array，可选：`waf`/`headers`/`response_headers`/`access` 子集) |
| `pull_security` | `POST /api/security/pull` | 从 Cloudflare 边缘拉取安全策略 | `route_id`(integer，必填) |
| `regenerate_edge_secret` | `POST /api/security/regenerate-secret` | 重新生成防绕过密钥（明文仅返回一次） | `route_id`(integer，必填) |
| `list_edge_zones` | `GET /api/security/zones` | 查询 Cloudflare Zone 信息与套餐配额 | `account_id`(integer，必填)、`domain`(string，必填)、`refresh`(boolean) |
| `get_security_permissions` | `GET /api/security/permissions?account_id=` | 读取账号 Token 权限校验缓存 | `account_id`(integer，必填) |
| `set_security_permissions` | `POST /api/security/permissions` | 探测并保存账号 Token 权限校验结果 | `account_id`(integer，必填)、`name`(string) |
| `list_service_tokens` | `GET /api/security/service-tokens?account_id=` | 列出 Access Service Token（不泄露密钥） | `account_id`(integer，必填) |
| `create_service_token` | `POST /api/security/service-tokens` | 创建 Access Service Token（`client_secret` 仅返回一次） | `account_id`(integer，必填)、`name`(string，必填) |
| `delete_service_token` | `POST /api/security/service-tokens/delete` | 删除 Access Service Token | `account_id`(integer，必填)、`token_id`(string，必填)、`cloud`(boolean) |
| `edge_sync_log` | `GET /api/security/sync/log` | 查看边缘安全同步日志 | `route_id`(integer，0 表示全部)、`limit`(integer，默认 50) |
| `get_public_ip` | `GET /api/security/public-ip` | 查询当前公网 IP | — |

### 域名 / Zone 级规则（15）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `list_security_zones` | `GET /api/security/zone/list` | 列出账号下全部域名（Zone）概览：状态、套餐配额、WAF 规则摘要 | `account_id`(integer，必填)、`refresh`(boolean) |
| `get_zone_overview` | `GET /api/security/zone/overview` | 读取指定域名详情：套餐配额、Token 权限、WAF / 请求头改写 / 响应头改写及全部 Zone 级规则列表 | `account_id`(integer，必填)、`domain`(string，必填，主域名)、`refresh`(boolean) |
| `save_zone_waf_rule` | `POST /api/security/zone/waf/save` | 新增或更新域名级 WAF 防扫规则；保存后立即强制推送到 Cloudflare，返回 `sync_success` / `sync_error` | `account_id`(integer，必填)、`domain`(string，必填)、`original_rule_name`(string，编辑时传原规则名)、`rule_name`(string，必填)、`conditions`(array，可视化条件 `{ logic, field, operator, values, value_kind }`)、`advanced_mode`(boolean)、`custom_expression`(string)、`blocked_paths`(array)、`blocked_uas`(array)、`country_mode`(string，`off`/`allow`/`block`)、`country_codes`(array)、`action`(string，`block`/`managed_challenge`/`skip`)、`enabled`(boolean)、`ip_allowlist_enabled`(boolean)、`ip_allowlist`(array) |
| `delete_zone_waf_rule` | `POST /api/security/zone/waf/delete` | 删除域名级 WAF 防扫规则并同步删除云端对应规则 | `account_id`(integer，必填)、`domain`(string，必填)、`rule_name`(string，必填) |
| `save_zone_header_rule` | `POST /api/security/zone/headers/save` | 新增或更新域名级请求头改写规则；保存后立即强制推送云端，未配置密钥时自动生成并返回一次性 `secret_once` | `account_id`(integer，必填)、`domain`(string，必填)、`original_hostname`(string)、`original_route_path`(string)、`hostname`(string，必填，`*` 表示所有传入请求)、`route_path`(string，默认 `/`)、`rule_name`(string)、`secret_header_name`(string)、`secret_value`(string)、`pass_user_email`(boolean)、`extra_headers`(array，`{ name, value }`)、`enabled`(boolean) |
| `delete_zone_header_rule` | `POST /api/security/zone/headers/delete` | 删除域名级请求头改写规则并同步删除云端对应规则 | `account_id`(integer，必填)、`domain`(string，必填)、`hostname`(string，必填)、`route_path`(string，默认 `/`) |
| `regenerate_zone_header_secret` | `POST /api/security/zone/headers/secret` | 重新生成请求头改写回源密钥并立即推送云端，明文仅返回一次 | `account_id`(integer，必填)、`domain`(string，必填)、`hostname`(string，必填)、`route_path`(string，默认 `/`) |
| `save_zone_response_header_rule` | `POST /api/security/zone/response-headers/save` | 新增或更新域名级响应头改写规则；保存后立即强制推送到云端 | `account_id`(integer，必填)、`domain`(string，必填)、`original_hostname`(string)、`original_route_path`(string)、`hostname`(string，必填，`*` 表示所有传入请求)、`route_path`(string，默认 `/`)、`rule_name`(string)、`operations`(array，`{ operation, header_name, value_type, value, disabled }`)、`enabled`(boolean) |
| `delete_zone_response_header_rule` | `POST /api/security/zone/response-headers/delete` | 删除域名级响应头改写规则并同步删除云端对应规则 | `account_id`(integer，必填)、`domain`(string，必填)、`hostname`(string，必填)、`route_path`(string，默认 `/`) |
| `save_zone_rule` | `POST /api/security/zone/rules/save` | 新增或更新域名级通用规则（重定向、URL 重写、Configuration、Origin、Cache、缓存响应、Compression、Trace）；保存后立即强制同步云端 | `account_id`(integer，必填)、`domain`(string，必填)、`original_rule_name`(string，编辑时传原规则名)、`rule_type`(string，必填，`redirect`/`url_rewrite`/`configuration`/`origin`/`cache`/`cache_response`/`compression`/`trace`)、`rule_name`(string，必填)、`hostname`(string)、`route_path`(string，默认 `/`)、`enabled`(boolean)、`action`(string)、`expression`(string)、`params`(object，Cloudflare `action_parameters`；Trace 规则为 `{ sampling_ratio: 0~1 }`) |
| `delete_zone_rule` | `POST /api/security/zone/rules/delete` | 删除域名级通用规则并同步删除云端对应规则 | `account_id`(integer，必填)、`domain`(string，必填)、`rule_type`(string，必填)、`rule_name`(string，必填) |
| `sync_zone_waf_rules` | `POST /api/security/zone/waf/sync` | 按域名批量双向同步 WAF 防扫规则：`push` 推送本地全部到云端；`pull` 以云端为准导入并清理本地已同步旧规则 | `account_id`(integer，必填)、`domain`(string，必填)、`direction`(string，必填，`push`/`pull`) |
| `sync_zone_header_rules` | `POST /api/security/zone/headers/sync` | 按域名批量双向同步请求头改写规则 | `account_id`(integer，必填)、`domain`(string，必填)、`direction`(string，必填，`push`/`pull`) |
| `sync_zone_response_header_rules` | `POST /api/security/zone/response-headers/sync` | 按域名批量双向同步响应头改写规则 | `account_id`(integer，必填)、`domain`(string，必填)、`direction`(string，必填，`push`/`pull`) |
| `sync_zone_generic_rules` | `POST /api/security/zone/rules/sync` | 按域名与规则类型批量双向同步 Zone 级通用规则 | `account_id`(integer，必填)、`domain`(string，必填)、`rule_type`(string，必填)、`direction`(string，必填，`push`/`pull`) |

### 账号 Zero Trust（Access）（3）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `list_account_access_rules` | `GET /api/security/account/access?account_id=` | 列出账号级 Zero Trust（Access）规则 | `account_id`(integer，必填) |
| `save_account_access_rule` | `POST /api/security/account/access/save` | 新增或更新账号级 Zero Trust 规则；保存后立即强制推送到 Cloudflare（应用 + allow 策略），返回 `sync_success` / `sync_error` | `account_id`(integer，必填)、`original_hostname`(string)、`original_route_path`(string)、`original_rule_name`(string)、`rule_name`(string，必填)、`hostname`(string，必填)、`route_path`(string，默认 `/`)、`app_name`(string)、`session_duration`(string)、`allowed_emails`(array)、`service_token_ids`(array)、`bypass_enabled`(boolean)、`bypass_paths`(array)、`bypass_domains`(array)、`enabled`(boolean) |
| `delete_account_access_rule` | `POST /api/security/account/access/delete` | 删除账号级 Zero Trust 规则并同步删除云端策略（应用下无其它策略时一并删除应用） | `account_id`(integer，必填)、`hostname`(string，必填)、`route_path`(string，默认 `/`)、`rule_name`(string，必填) |

### 备份（7）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `backup_get_config` | `GET /api/backup/config` | 读取备份配置（敏感项仅返回是否已配置） | — |
| `backup_set_config` | `POST /api/backup/config` | 更新备份配置（驱动、WebDAV / S3 / Forge、定时与保留份数） | `target`(string，`webdav`/`s3`/`github`/`gitee`)、`webdav_url`(string)、`webdav_user`(string)、`webdav_password`(string)、`webdav_dir`(string)、`s3_endpoint`(string)、`s3_region`(string)、`s3_bucket`(string)、`s3_access_key`(string)、`s3_secret_key`(string)、`s3_prefix`(string)、`forge_owner`(string)、`forge_repo`(string)、`forge_tag`(string)、`forge_branch`(string)、`forge_api`(string)、`forge_token`(string)、`keep`(integer，保留份数)、`auto_enabled`(boolean)、`auto_interval_hours`(integer)、`remember_password`(boolean) |
| `backup_test` | `POST /api/backup/test` | 测试备份目标连通性 | — |
| `backup_run` | `POST /api/backup/run` | 立即执行一次配置备份 | `password`(string，备份口令；开启记住口令时会一并保存) |
| `backup_list` | `GET /api/backup/list` | 列出远端备份 | — |
| `backup_restore` | `POST /api/backup/restore` | 从备份恢复（暂存后在下次启动时生效，不自动重启） | `key`(string，必填，备份对象名)、`password`(string，备份口令) |
| `backup_delete` | `POST /api/backup/delete` | 删除远端备份 | `key`(string，必填，备份对象名) |

### 应用（4）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `app_runtime` | `GET /api/app/runtime` | 查询运行时能力：开机自启 / 在线更新支持情况 | — |
| `app_autostart` | `POST /api/app/autostart` | 设置开机自启（仅桌面端支持，fnOS 隐藏） | `enabled`(boolean) |
| `app_update_check` | `POST /api/app/update/check` | 检查新版本 | `force`(boolean，是否强制刷新缓存) |
| `app_update_apply` | `POST /api/app/update/apply` | 执行在线更新并重启（会中断当前进程与隧道） | — |

### 通用兜底：`api_request`（1）

| 工具 | 接口 | 说明 | 参数 |
|---|---|---|---|
| `api_request` | `GET` / `POST /api/*` | 直接调用任意管理接口，复用同一套鉴权、校验与业务逻辑 | `method`(string，必填，`GET`/`POST`)、`path`(string，必填，以 `/api/` 开头且不带查询串)、`query`(object，GET 查询参数)、`body`(object，POST 请求体) |

- 未具名工具覆盖的常用接口：`GET /api/mcp/tools`（完整工具清单）；`GET /api/mcp/skill`（本指南原文）。
- 域名级规则与账号级 Zero Trust 均已提供具名工具并强制双向同步；批量拉取/推送可用 `sync_zone_*`，整账号强制拉取用 `pull_account_remote`。
- `path` 不能包含 `..`、`//`、`?`、`#`；查询参数必须放在 `query` 对象里。

## 典型流程

### 1. 巡检现状

1. `health` 确认服务在线与版本
2. `list_accounts` 确认账号与 `cf_account_id`
3. `list_tunnels` 查看隧道及其运行状态
4. 排障时：`logs`（可传 `tunnel_id`、`limit`）与 `sync_log`

### 2. 接入账号并新建隧道 + 公网路由

1. `save_account`：`name` + `cf_api_token`（可选 `cf_account_id`、`note`）
2. 账号云端已有资源时：`pull_account_remote`（`id`）强制拉取到本地（隧道/路由只补本地缺失；各域名 Zone 规则与账号 Zero Trust / Service Token 以云端为准导入，不修改云端）
3. `save_tunnel`：`account_id` + `name`（不传 `tunnel_token` 时自动在 Cloudflare 创建云端隧道）
4. `start_tunnel`：`id` 启动隧道进程
5. `save_route`：`tunnel_id`、`hostname`（如 `app.example.com`）、`service`（如 `http://127.0.0.1:8080`），保存时会同步 ingress 与 DNS
6. `sync_log` 确认同步结果

### 3. 边缘安全加固

1. `get_security_policy`（`route_id`）查看当前策略
2. `reset_security_defaults`（`route_id`）套用默认模板，或用 `save_security_policy` 局部修改（`access` / `waf` / `headers` / `response_headers`）
3. `push_security`（`route_id`）推送到 Edge → `edge_sync_log` 查看结果
4. 需要防绕过密钥时用 `regenerate_edge_secret`（明文仅返回一次，提醒用户保存）
5. 域名级规则：`list_security_zones` / `get_zone_overview` 查看域名；用 `save_zone_waf_rule`、`save_zone_header_rule`、`save_zone_response_header_rule`、`save_zone_rule` 新增/更新（保存即强制推送云端），`delete_zone_*` 删除并同步删云端；账号级 access 用 `list_account_access_rules` / `save_account_access_rule` / `delete_account_access_rule`；整账号云端强制拉取用 `pull_account_remote`

### 4. 备份

`backup_get_config` / `backup_set_config` → `backup_test` → `backup_run` → `backup_list`

## 参数提示

- 公网路由、私有内网路由、安全策略多按 `tunnel_id` / `route_id` 定位，先用 `list_tunnels`、`list_routes` 取 id
- `list_routes`、`list_private_routes` 通过 `query` 传 `tunnel_id`
- 私有内网路由的 `network` 使用 CIDR 网段（如 `192.168.10.0/24`）
- `logs` 支持 `tunnel_id` 与 `limit`（`tunnel_id=0` 表示全部）

## 故障排查

| 现象 | 可能原因与处理 |
|---|---|
| HTTP 401 / 403 | 服务未启用，或 `Token` 请求头缺失/错误；到管理界面「API / MCP」页面启用并设置密钥；确认访问范围允许当前来源 IP（公网访问需开启「允许广域网访问」），且已按配置的当前运行端口连接 |
| 返回 `invalid token` | 误用了飞牛统一网关路径 `/app/cn-todev-voidbridge/mcp`，改用直连端口 `http://<主机>:<端口>/mcp`（默认 20129） |
| 工具返回 `isError: true` | 读取 `message`：常见为参数缺失、id 不存在、账号未配置 API Token、Cloudflare Token 权限不足 |
| 隧道启动失败 | `binary_status` 检查 cloudflared；`logs` 查看进程输出；必要时 `binary_download` |
| 路由同步失败 | `sync_log` 查看错误；确认账号 Token 具备所需权限（见仓库 `docs/API-Token权限清单.md`） |
