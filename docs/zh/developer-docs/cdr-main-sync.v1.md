# CDR 分支同步主仓 main v1

2026-12-01。将主仓 `openJiuwen-ai/sciencediscovery` 的 main
`56ffaa9db72676208660965b82273a1b85e7f6a4` 合入个人分支
`codex/cdr-sequence-search`。开始同步时分支为
`1a86ebb658903c0fbf19255531df5fc1f82045e5`；按用户后续通知，纳入新增提交，
最终以 `f88c3c6f5c0a466192a5479d55354169786617e2` 为分支父提交。
使用合并提交保留双方历史；不改变主仓 main。

## 保留的契约

- SYNC-001：保留 [CDR v4](evolve-cdr.v4.md) 的结构化模型回合和阶段工具、
  [v6](evolve-cdr.v6.md) 的多 worker 隔离和产物汇集、
  [v7](evolve-cdr.v7.md) 的探针解释器、
  [v8](evolve-cdr.v8.md) 的 bootstrap 和 Quality 准入及
  [v9](evolve-cdr.v9.md) 的失败轮恢复及 [v10](evolve-cdr.v10.md) 的正式路线提交。
  保留 `compare_preview_dispatch.py` 对比脚本。CDR 重启后仍不能续跑。
- SYNC-002：接入 main 的共享预算常量，同时在共享表中保留 CDR 的
  quiet=8000、thinking=32000 最低 token 数；默认 quiet 上限仍为 16000。
  CDR 不受 PUCT 的每 worker 最低四次扩展规则约束。
  NPU 仍保留 3600 秒候选时限及原有总预算；其他模式使用 main 的默认值。
- SYNC-003：保留 main 的取消分类和停止侧车逻辑。结构化回合与文本回合
  共用取消传输，取消不能误报为模型空回复，结构化消息和工具字段不能丢失。
  Runner 的容量、日志和结构发布端点保留，同时采用 main 的路径参数校验。
  参数草稿与测量产物发布通过 SessionStore 读取实时 Runner 选择，兼容 main 的注册清单。
- SYNC-004：保留测量和搜索摘要发布，即使起点最优也能查看测量产物；
  起点不作为新改进程序发布，未发布原因继续写入 main 的诊断日志。
- SYNC-005：同时保留分支的 MCP 就绪状态和内容过滤诊断，以及 main 的
  自动继续、网络授权、研究思路树等事件状态。内容过滤按
  [CF-001/002/003](../../designs/model-content-filter.v1.md) 处理。
- SYNC-006：回归夹具适配分支已有能力：配置搜索同时返回 PubMed 连接器和
  `pubmed-lookup` 技能；侧车探针用真实本地 HTTP 验证长调用传输和动态认证，
  不仅替换全局 fetch；发布诊断断言等待实际日志落盘，而非只等待运行状态。

## 验证要求

- WSL 完整构建和项目测试；既有失败与合并回归分别记录。
- Python CDR/RPC、completion 及 evolve 全量测试。
- API 预算、提案、编排、Runner 代理及 worker 回归；模型客户端、
  Runner/NPU 和桌面 CDR、事件状态、失败诊断回归。
- 检查合并提交同时包含原分支和 main 的历史，推送前复核远程分支没有变化。
- 使用独立验证目录；不重启用户服务，不修改用户运行数据或远程 NPU 作业。
