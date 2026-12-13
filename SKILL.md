---
name: bili-context-window-tuning
description: >-
  排查并修正 MiniMax Code → billion-context(bili) → Magpie 串联下的模型窗口、输出预留与压缩阈值。
  当出现顾问/审阅请求 413 side_request_payload_too_large、侧请求被本地拦截、上下文过早或过晚压缩、
  换了模型后行为突变、需要给新模型登记 400k/64k 之类配置时使用。
  Keywords: bili, billion-context, magpie, 413, side request, contextWindow, 压缩阈值, 顾问失败, ACP 窗口。
---

# bili 窗口 / 输出 / 压缩阈值调校

## 先认链路

MiniMax Code 的供应商 baseURL 形如：

```text
http://127.0.0.1:8787/bili/anthropic/http://127.0.0.1:3425
```

请求先到 bili(8787)，bili 再转发到 Magpie(3425)。**boundary 上看到的“模型名 = magpie”不代表绕过 bili**；
bili 的本地窗口判定、侧请求拦截、压缩都在这一段发生。

## 配置文件与两套字段

文件：`~/.config/billion-context/billion-context.json`

| provider 形态 | 模型键写法 | 窗口字段 | 输出字段 |
| --- | --- | --- | --- |
| `providers["http://127.0.0.1:3425"]`（anthropic 前缀入口，MiniMax Code 走这条） | `group~xxx`、`codex~xxx`（**波浪号**） | `context` | `output` |
| `providers.magpie`（openai 协议，`/v1`） | `group/xxx`（斜杠） | `contextWindow` | `outputTokens` |

同一模型在两种入口下是**两条独立记录**，只登记一套，另一套仍会掉默认值（默认 200000 → 常引发 413 或过早压缩）。

可选压缩块（写在模型条目内）：

```json
"compress": {
  "modelContextLimit": 400000,
  "maxContextLimit": "75%",
  "emergencyThresholdPercent": "90%",
  "nudgeGrowthTokens": 50000
}
```

## 关键机制（不要凭直觉推）

1. **有效窗口 = 声明窗口 − 输出预留**。预留 = `min(output, cap × 窗口)`，默认 cap 25%。400k 声明 + 64k 输出 ⇒ 有效 336,000。日志：`[headroom] model=...: effective window 400000 -> 336000`。
2. **压缩百分比基数是“扣预留前”的窗口**。bili 在扣预留时把 `modelContextLimit` 改成有效窗口，同时用 `bandBaseLimit` 保存原值；`decideNudge` 用 `usage = tokenCount / bandBase`。所以 `75%` × 400,000 = **300,000** 触发，而不是 75% × 336,000。（实现：`dist/chunks/bili-KKNVCWT4.js` 约 2,038,300 处、`bili-GMQIBOHH.js` 约 974,700 处；打包文件是长行，用 `[IO.File]::ReadAllText` + `IndexOf` 取片段。）
3. **侧请求（顾问/审阅/aux sidecar）不过压缩**，并按 `SIDE_REQUEST_GUARD_TOLERANCE`（≈1.15）在超过有效窗口时本地直接 `413 side_request_payload_too_large`，**请求根本不到上游**。报错文案虽写 “upstream error”，实为 bili 产生。
4. 主模型请求会压缩，所以典型症状是「主回答正常、顾问报错、token 记账全 0」（宿主日志 `[advisor] ... outcome:"provider_error"`）。

## 标准操作

1. **备份**：`billion-context.json.before-<变更>-<日期>.bak`。
2. **取上游真值**：`GET http://127.0.0.1:3425/v1/models`，读 `context_length` / `max_output_tokens`。不要只信本机 `config.yaml` 的声明。
3. **取值规则**：`context = min(上游窗口, 目标窗口)`，`output = min(上游输出上限, 目标输出)`。
   - 上游窗口 < 目标（如 131072、200000）的模型**不要硬拉到 400k**，否则直接撞上游上限。
   - 预留后必须仍留余量：`窗口 − 预留 > 0.75 × 窗口`，否则永远压缩不到、只会在窗口处失败。
4. **写入后热重载（无需重启服务）**：

```powershell
$ErrorActionPreference='Stop'
$root='http://127.0.0.1:8787'
$h=@{Origin=$root;Referer="$root/__bili/"}
Invoke-WebRequest -Method Post -Uri "$root/__bili/config/reload" -Headers $h -ContentType 'application/json' -Body '{}' -NoProxy -SkipHttpErrorCheck -TimeoutSec 15
```

5. **验证三件事**（缺一不可）：
   - `GET http://127.0.0.1:8787/__bili/config`：条目齐全、`context/output` 正确、无缺项；
   - `bili.log` 出现新的 `[headroom] ... effective window`，且 `nudge idle: usage=..% (x/<有效窗口>)` 分母已换；
   - 日志中**不再**出现 `NOT forwarded` / `side request ... ≥ effective window`。

## 排错对照

| 症状 | 判据 | 处置 |
| --- | --- | --- |
| 顾问报 413 | `bili.log` 有 `side request (~N tokens) ≥ effective window M` | 补登记该模型窗口；或换已登记窗口的顾问模型 |
| 压缩太早 | `nudge` 分母远小于期望 | 检查 `output` 预留是否过大；核对 `bandBaseLimit` 是否为声明值 |
| 压缩不发生、直接失败 | 触发点 > 有效窗口 | 降 `output` 或把 `maxContextLimit` 设为更小百分比 |
| 换模型后又复发 | 该模型在两个 provider 里都没有条目 | 两套命名分别登记 |
| 只改了配置文件却没生效 | `/__bili/config` 已是新值但日志仍旧 | 说明未 reload；直接读日志里的 effective window 判定 |

## 安全边界

- 该文件可能含私有 provider/凭据信息，**不要整份外发或贴进对话**，只给结论与路径。
- 变更前备份、变更后核验；无用户明确要求不要重启 bili 或 Magpie。
