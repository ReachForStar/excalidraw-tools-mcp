---
title: 本地部署 MCP 服务（127.0.0.1:7801）
type: query
tags: [部署, mcp, systemd, pi, 本地服务]
created: 2026-12-14
updated: 2026-12-14
sources: []
status: active
---

# 本地部署 MCP 服务（127.0.0.1:7801）

## 问题

把 MCP 服务以常驻方式部署到本机，四个客户端（Pi、Codex、Claude Code、OpenCode）均连接该实例，不再依赖公网服务与每个客户端各自拉起的 stdio 子进程。规格见 [本地部署 MCP 服务并切换客户端接入](../specs/local-mcp-deployment.md)。

## 架构

| 组件 | 位置 | 说明 |
| --- | --- | --- |
| MCP 服务 | `~/.config/systemd/user/excalidraw-mcp.service` | systemd user 服务，`enabled`，只监听 `127.0.0.1:7801` |
| 启动脚本 | `~/.local/bin/excalidraw-mcp-local` | 解析当前 nvm 里版本最新的 node，再执行包入口；单元里不写死 node 路径 |
| 包安装目录 | `~/.reachforstar/excalidraw-tools/app` | 0.1.1，已核对 `lib/` 与 `src/` 与 `master`（`f6a7915`）构建产物一致，不重复安装 |
| 工作区根 | `/data/f/项目` | 唯一根目录，覆盖全部项目；各项目画布仍在 `<项目>/.agents/excalidraw/` |
| 凭据 | 无 | 回环监听按 [MCP 传输选择](../decisions/mcp-transports.md) 不要求 token |
| 客户端 | Pi、Codex、Claude Code、OpenCode | 均连 `http://127.0.0.1:7801/mcp`，不再各自起 stdio 子进程 |

`Linger=yes` 已开启，用户会话未登录时服务仍随 user manager 启动。

## 关键配置

服务单元：

```ini
[Unit]
Description=Excalidraw MCP 服务（Streamable HTTP，仅回环监听）

[Service]
Type=simple
WorkingDirectory=%h/.reachforstar/excalidraw-tools/app
ExecStart=%h/.local/bin/excalidraw-mcp-local --http --host 127.0.0.1 --port 7801 --workspace /data/f/项目
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
```

启动脚本 `~/.local/bin/excalidraw-mcp-local`：

```sh
#!/bin/sh
# systemd 的 PATH 里没有 nvm 的 node，这里按版本取最新的 node，避免单元文件写死 node 路径
NODE_BIN=$(ls -1d "$HOME"/.nvm/versions/node/*/bin/node 2>/dev/null | sort -V | tail -1)
if [ -z "$NODE_BIN" ]; then
    echo "找不到 node（~/.nvm/versions/node/*/bin/node）" >&2
    exit 1
fi
exec "$NODE_BIN" "$HOME/.reachforstar/excalidraw-tools/app/lib/mcp.js" "$@"
```

改端口或工作区根：编辑单元的 `ExecStart`，执行 `systemctl --user daemon-reload && systemctl --user restart excalidraw-mcp`。需要对外监听时必须同时加 `--token`，否则服务拒绝启动。

## 验证结果

| 检查 | 结果 |
| --- | --- |
| `npx vitest run`（仓库基线） | 6 个文件 72 项通过 |
| `GET /mcp` | 405，`allow: POST` |
| `POST /` | 404 |
| `POST /mcp` `initialize` | `serverInfo.name=excalidraw-mcp`、`version=0.1.1` |
| `tools/list` | 18 个工具 |
| `excalidraw_draw`（`action: replace`，矩形 + 椭圆） | `added=3`（矩形标签生成绑定文本元素） |
| `excalidraw_read` | 3 个元素，`path=<workspace>/.agents/excalidraw/scene.json` |
| `excalidraw_screenshot` | 返回 1 个 `image/png` 内容块；落盘 400×120、11874 字节（本机 Chrome 渲染） |
| `workspace: "/etc"` | `isError`，`workspace "/etc" is outside the allowed roots: /data/f/项目` |
| `systemctl --user restart` 后握手 | 200，服务 `active` 且 `enabled` |
| `pi mcp list --json` | `state=connected`、`transport=http://127.0.0.1:7801/mcp`、18 个工具 |
| 停服务后 `pi mcp list --json` | `state=failed`、`errors=fetch failed`、退出码 1；起服务后回到 `connected` |
| 停服务后 `claude mcp list` | `✘ Failed to connect — ECONNREFUSED`；起服务后 `✔ Connected` |
| `node lib/mcp.js --http --host 0.0.0.0 --port 0` | 拒绝启动：`refusing to listen on 0.0.0.0 without --token` |
| `claude mcp list` | `excalidraw: http://127.0.0.1:7801/mcp (HTTP) - ✔ Connected` |
| `codex exec --sandbox read-only` 调用 `excalidraw_list_drawings` | 日志 `mcp: excalidraw/excalidraw_list_drawings (completed)`，返回 `{"ok":true,"cwd":"/data/f/项目/excalidraw-tools/tmp","count":0}` |
| `opencode run --format json` 调用同一工具 | `tool 事件: execute status="completed"`，返回同样 JSON；模型在回答里贴出结果 |
| `codex mcp list` / `codex mcp get` | 只读配置：`url = http://127.0.0.1:7801/mcp`、`enabled`、`transport: streamable_http`（`Auth` 列 `Unsupported` 与其他非 OAuth 服务一致） |
| `opencode mcp list`（含 `--standalone`） | 对全部 12 个已配置服务都返回 `No MCP servers configured`，不能用于验证（opencode v2.5.0） |

端到端脚本用 `@modelcontextprotocol/sdk` 的 `StreamableHTTPClientTransport` 连真实端口，非进程内内存传输。

## 四个客户端的配置形态

均先备份配置文件，再用客户端官方命令写入（只改 `excalidraw` 条目，其余内容保留）：

| 客户端 | 配置文件 | 写入命令 | 结果形态 |
| --- | --- | --- | --- |
| Pi | `~/.pi/agent/mcp.json` | `pi mcp add excalidraw --url http://127.0.0.1:7801/mcp` | `mcpServers.excalidraw = {"url":"http://127.0.0.1:7801/mcp"}` |
| Codex | `~/.codex/config.toml` | `codex mcp remove excalidraw` 后 `codex mcp add excalidraw --url ...` | `[mcp_servers.excalidraw]` 只剩 `url`，无 `command`/`args` |
| Claude Code | `~/.claude.json` | `claude mcp remove excalidraw -s user` 后 `claude mcp add -s user -t http excalidraw ...` | `mcpServers.excalidraw = {"type":"http","url":...}`（仍为用户级） |
| OpenCode | `~/.config/opencode/opencode.json` | `opencode mcp add --global --url ... excalidraw` | `mcp.servers.excalidraw` 由 `type=local`+`command` 改为 `type=remote`+`url` |

备份文件：`~/.pi/agent/mcp.json.bak-20261214-local-deploy`、`~/.codex/config.toml.bak-20261214-local-deploy`、`~/.claude.json.bak-20261214-local-deploy`、`~/.config/opencode/opencode.json.bak-20261214-local-deploy`。回滚时逐个恢复对应备份并重载客户端。

改配置后已运行的客户端需要重启或重连才会读新值（Pi 用 `/mcp reconnect excalidraw`）。`127.0.0.1` 与 `localhost` 已在 `NO_PROXY`/`no_proxy` 里，本机代理不会拦截该地址。

## 与 stdio 接入的行为差异

四个客户端都不再自带工作区默认值：

- stdio 下工作区默认是客户端启动目录，每个项目自动得到自己的画布；常驻 HTTP 下工作区固定在 `--workspace` 列表内，省略 `workspace` 参数时落在首个根目录（本机为 `/data/f/项目`）。要在某个项目里作画，调用时传 `workspace`（绝对路径或相对首个根目录，如 `excalidraw-tools`）。已跑过的两次真实调用都显式传了 `workspace`。
- 需要新增根目录时改单元 `ExecStart` 追加 `--workspace`；`--scene` 在多根目录配置下会被拒绝。
- 一个服务实例可服务多个客户端；元素级读改写仍按场景文件在进程内串行。

## 运维命令

```bash
systemctl --user status excalidraw-mcp
journalctl --user -u excalidraw-mcp -f
systemctl --user restart excalidraw-mcp
```

## 遗留问题

- 四个客户端的配置都已指向常驻服务；配置变更前启动的会话仍持有 `app/lib/mcp.js` 的 stdio 子进程（切换后实测到 4 个），客户端重启后才会全部走 HTTP。
- 包副本停留在 0.1.1（与 `master` 构建产物一致）；升级时需先确认新副本内容一致，再 `systemctl --user restart`。
- `opencode mcp list` 与 `codex mcp list/get` 均不建立连接；要确认 OpenCode 与 Codex 只能用 `opencode run` / `codex exec` 跑一次真实工具调用（会消耗模型额度）。
- `/data/f/项目` 作为工作区根，覆盖该目录下全部项目；若需要更细的边界，改为按项目逐个 `--workspace`。
- 仓库内的项目画布目录 `.agents/` 未加入 `.gitignore`，画布文件会出现在 `git status` 中（本次未处理）。

相关：[Excalidraw MCP 服务](../entities/excalidraw-mcp-server.md)、[MCP 传输选择](../decisions/mcp-transports.md)、[部署 MCP 到 mcp.togithub.icu](deploy-mcp-togithub.md)、[在四个客户端注册 Excalidraw MCP](mcp-clients-install.md)。
