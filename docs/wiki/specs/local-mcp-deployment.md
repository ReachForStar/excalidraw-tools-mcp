---
title: 本地部署 MCP 服务并切换 Pi 接入
type: spec
tags: [部署, mcp, systemd, pi, 本地服务]
created: 2026-12-14
updated: 2026-12-14
sources: []
status: active
---

# 本地部署 MCP 服务并切换 Pi 接入

## 问题陈述

Pi 当前通过 stdio 连接一份手工安装的本地副本，进程随每个客户端各自启动，没有常驻实例，也没有可复用的部署记录。目标是把 MCP 服务以常驻方式部署到本机，端口与鉴权策略沿用已有设计，并把 Pi 的 MCP 配置替换为该本地实例，不再依赖公网服务或临时安装目录的手工路径。

需要解决的问题：

- 本机有一个可管理、开机自启的服务实例。
- Pi 的连接方式指向该实例，配置来源明确。
- 服务的工作区边界仍然限制在指定目录内，不因常驻而扩大。

## 验收标准

成功：

- `GET http://127.0.0.1:7801/mcp` 返回 405 且 `Allow: POST`。
- `POST /mcp` 的 `initialize` 返回 `serverInfo.name=excalidraw-mcp`；`tools/list` 返回 18 个工具。
- `excalidraw_draw` 写入的元素能被 `excalidraw_read` 读回；`excalidraw_screenshot` 返回 `image/png` 内容块并在服务日志中确认落盘路径在工作区内。
- `pi mcp list --json` 中 `excalidraw` 的 `state` 为 `connected`，`transport` 为 `http://127.0.0.1:7801/mcp`，工具数 18。
- 服务单元已 enable，重启用户会话后仍在监听（用 `systemctl --user restart` 复现监听恢复）。

失败边界（必须成立）：

- 请求 `/` 或其他路径不转发到 MCP（返回 404）。
- `workspace` 指向工作区根之外（如 `/etc`）时返回 `outside the allowed roots` 错误，不写入任何文件。
- 停止服务后 `pi mcp list` 报连接失败，恢复服务后重新连接。
- 非回环地址启动且未配置 token 时服务拒绝启动（沿用既有约束，本次不启用非回环监听）。

## 设计决策

- 传输用 Streamable HTTP（无状态），理由见 [MCP 传输选择](../decisions/mcp-transports.md)：常驻服务需要跨进程共享一个实例；stdio 保留给其他客户端的现有配置，不在本次改动。
- 监听 `127.0.0.1:7801`，不设置 token：既有约束是仅非回环 `--host` 必须配 token，回环不需要，且本机单用户。
- 工作区根设为 `/data/f/项目`，覆盖全部项目目录，各项目的画布仍落在 `<项目>/.agents/excalidraw/`，由工具调用时的 `workspace` 参数选择；省略 `workspace` 时使用首个根目录。
- 服务复用已安装的 0.1.1 副本 `~/.reachforstar/excalidraw-tools/app/lib/mcp.js`，先核对其 `lib/` 与 `src/` 与当前 master 构建产物一致，避免重复安装 142 MB 依赖。
- 进程管理用 systemd user 服务（`Linger=yes` 已开启），不使用 sudo 与系统级单元。

## 验证方式

- 仓库基线：`npx vitest run`（72 项）。
- 服务握手：`curl` 对 `/mcp` 与 `/` 的请求。
- 端到端：一次性脚本 `tmp/smoke-http.mjs` 用 `@modelcontextprotocol/sdk` 的 `StreamableHTTPClientTransport` 连接真实端口，调用 `draw` → `read` → `screenshot`，并调用越界 `workspace` 断言失败。
- 客户端接入：`pi mcp list --json` 读取实际连接状态与工具列表。

## 关联

- 部署记录：[部署 MCP 到 mcp.togithub.icu](../queries/deploy-mcp-togithub.md)、[本地部署 MCP 服务](../queries/deploy-mcp-local.md)
- 客户端注册：[在四个客户端注册 Excalidraw MCP](../queries/mcp-clients-install.md)
- 服务实现：[Excalidraw MCP 服务](../entities/excalidraw-mcp-server.md)
