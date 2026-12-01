<div align="center">

# OpenLog

**自托管的日志 + AI Infra 运维平台**

一个 Web 面板，把「看」和「动手」放进同一个地方：日志采集与实时告警、GPU / MFU 监控、
Docker over SSH、远程服务器运维，以及 AI Infra —— 让模型真的跑起来，并且退得回去。

[主仓库](https://github.com/openlog-ops/OpenLog) · [官网](https://xiaobingan.github.io/OpenLog/) · [部署手册](https://github.com/openlog-ops/OpenLog/blob/node/deploy/MANUAL.md) · [更新日志](https://github.com/openlog-ops/OpenLog/blob/node/CHANGELOG.md)

</div>

---

## 它解决什么

运维日常在三件事之间来回切：看一眼（谁挂了）、动手（重启/改配置）、回溯（上次是怎么修的）。
OpenLog 把这三件事收进同一套鉴权、同一份数据、同一套告警通道 —— 13 个页面，一个令牌。

## 核心能力

| 模块 | 做什么 |
|---|---|
| **日志** | chokidar 采集 · 实时推送 · 等级/来源筛选 · AI 归因 · 容器巡检入流（按指纹去重） |
| **算力** | GPU 利用率 / 显存 / 温度 · MFU 后台采样 · HAMi vGPU 分配 vs 实测 |
| **容器** | Docker over SSH · 启停/日志/终端 · 按宿主机聚合 · 写操作二次确认 |
| **K8s** | 节点 / Pod / 事件 · 只读接入 · HAMi 注解解析 |
| **远程** | 多机纳管 · SSH 连接池 · 网络速率（bytes/s）· 断开自动重连 |
| **AI Infra** | 模型服务定义 → 容量/足迹预检 → 七步执行（护栏 → 干跑 → 快照 → 应用 → 滚动 → 配额实证 → 端点）→ 按版本回滚 |
| **AI 助手** | 排障 Agent（定位 + 改代码/配置）· AI Shell（自然语言转命令，带只读白名单） |

## AI Infra 为什么单独说

大多数「部署模型」的工具只回答「提交成功了吗」。OpenLog 回答的是三个更能决定后果的问题：

1. **放得下吗** —— 读模型元数据（GGUF 头 / `config.json`）算权重与 KV，而不是查经验表。
   混合架构 + GQA + int8 KV 的模型，经验值与实测差 **149 倍**（32 GiB vs 219 MiB）。
2. **真的跑起来了吗** —— 配额实证读回 `hami.io/vgpu-devices-allocated`，不是「Pod 是 Running」。
3. **退得回去吗** —— 快照按版本留存，「回到 v3」是 v3 那版的对象原样，回滚本身也写历史。

真机数据：32B-AWQ 在 28672 MiB 判「放得下」→ 实测 25076（误差 <4%）；在 23284 MiB 判「放不下」→ 真机 KV 为负、CUDA OOM。

## 技术栈

Node 22 · Express · React 18 · Vite · Tailwind · better-sqlite3 / PostgreSQL · WebSocket
部署：单端口 + Docker（`--network host`）· 双架构离线包（amd64 / arm64）· 部署前磁盘预检 · 失败自动回滚

## 开始使用

```bash
git clone https://github.com/openlog-ops/OpenLog && cd OpenLog
npm install && npm run build && npm start     # http://127.0.0.1:3001/
```

离线机器、一键部署、升级与**卸载**：见 [部署手册](https://github.com/openlog-ops/OpenLog/blob/node/deploy/MANUAL.md)。

## 许可

MIT。功能全开源，没有企业版。
