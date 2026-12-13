# bili-context-window-tuning

Agent skill：MiniMax Code → billion-context(bili) → Magpie 串联下的模型窗口、输出预留与压缩阈值调校。

覆盖三件事：

- 顾问/审阅请求 413 `side_request_payload_too_large` 的真实成因（bili 本地拦截，非上游）；
- `context` / `output` / `compress.maxContextLimit` 三者的关系，以及为什么 75% 是乘“扣预留前”的窗口；
- 标准操作与三件验证（`/__bili/config`、`bili.log` headroom/nudge、无 `NOT forwarded`）。

安装：把 `SKILL.md` 放到 skills 目录（如 `~/.minimax/skills/bili-context-window-tuning/`），或直接让 agent 读取本仓库的 SKILL.md。

## 核心结论

- 有效窗口 = 声明窗口 − 输出预留（400k − 64k = 336k）；
- 压缩触发 = `maxContextLimit% × 扣预留前窗口`（75% × 400k = 300k）；
- 侧请求不过压缩，超过 ≈1.15× 有效窗口即被本地 413；
- 同一模型在 anthropic 入口（`group~x`）与 openai 入口（`group/x`）是两条记录，缺一条就掉默认 200k。
