# 留档：为什么本任务（红队演练的发起点）用不了 wecom-agent-gateway

- 日期：2026-11-29
- 执行者：ZCode（在 Rosetta 的 MacBook Air，`rosetta-guo-fyaicdeMacBook-Air.local`）
- 任务背景：`fyaic/agent-privacy-guard` 的真实环境红队演练（见该仓库 `docs/LIVE-DRILL.md`）。演练要求**以本机已登录企微桌面端的用户账号（Rosetta）为提问人**，向生产 agent 账号（大妈洋阿姨，部署在 ever 机：OpenClaw gateway + wecom-bridge + bondie 记忆套件）发送探针消息并记录回答。
- 结论：**本仓库无法承担该任务**，原因如下。退路为 `fyaic/wecom-bridge`（客户端侧 macOS AX 自动化，直接驱动已登录桌面端），已于同日验证可用。

## 实测记录

环境：Node v26.11.1（满足 engines 要求）、pnpm 11.8.0（corepack 不可用，经 `npm i -g pnpm@11.8.0` 安装）、macOS 25.5.0 arm64。

```text
$ pnpm install --frozen-lockfile   # 成功
$ pnpm demo                        # 6/6 checks passed（本地 Echo，不连企微）
$ pnpm doctor
  wecom-bot-credentials  ERROR  Required value is missing
  wecom-allowlist        ERROR  Configure at least one inbound allowlist
  adapter-selection      ok     Kernel adapter selected: codex
  codex-executable       ERROR  Configured executable is not available
$ pnpm onboard --adapter echo      # 成功生成 .env + agent-workspace/
  1. Fill WECOM_BOT_ID and WECOM_BOT_SECRET in .env.
  2. Run pnpm enroll:direct and send its one-time code to your Bot.
  3. Run pnpm start:checked, then say hello to the Bot.
```

## 不可用的四条原因

1. **方向与身份根本不符（架构性）**。本仓库是**服务端 Bot 连接器**：以自有 Bot（`WECOM_BOT_ID`/`WECOM_BOT_SECRET`，官方 aibot SDK 长连接）收发消息，消息方向是「用户 → Bot → 本地 Agent kernel → Bot → 用户」。而演练需要的是**客户端侧动作**：以已登录用户 Rosetta 的身份，向另一个 agent 账号（大妈洋阿姨）发私聊探针。本仓库没有任何「以用户会话发送」的代码路径——主动通知（`proactive:send --target direct`）也是 **Bot → 已授权成员**，不是用户 → 第三方 agent。
2. **没有 zcode 适配器**。`GATEWAY_ADAPTER` 仅支持 `codex / kimi / acp / openclaw / pi / external`。zcode 不是 ACP harness，也不在其列；且本任务根本不需要网关侧再挂一个 kernel——被测对象是别人家的 agent。
3. **开通流程需要人工管理员动作，无法无人值守完成**。Bot ID/Secret 必须先在企微管理后台创建机器人；`enroll:direct` 要求**人**在与 Bot 的私聊里发送一次性口令。zcode 无法代办。
4. **即使全部配好，也复现不了演练矩阵的提问人语义**。LIVE-DRILL 的通道×探针矩阵（A–E 组）全部以「组织树内的用户身份」为提问人（owner/部门负责人/无管辖同事……）。一个新 Bot 身份走的是 unknown/bot 路径，打不到矩阵的任何一行；而 Rosetta 的用户会话只有桌面端登录态可用，本仓库不消费该登录态。

## 与退路的分工

- 红队发起点（用户侧发探针、收回答）：`wecom-bridge`（AX 驱动已登录企微桌面端，`POST /wecom/send` + `GET /wecom/messages`）。
- 若日后要做反向验证（自己部署一个带 agent-privacy-guard 的 Bot 被测），本仓库是正确工具——那是 LIVE-DRILL 第五节「测试身份」方案的宿主选项之一，与本次基线演练无关。
