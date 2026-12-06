# 日系技术图纸风思维链推理树 (`ai-reasoning-chain-tree`)

日系技术图纸风（Japanese Technical Print）思维链推理树动效模板（`1920×1080`, `30fps`, `6.0s`）。冷混凝土石色画布 `#ECEEEB` 配深墨色 `#181A18` 正交折线推理树，直观演绎 AI 从 `INPUT TASK` 展开多候选路径、剪枝淘汰错误分支（`× PRUNED`）并沿群青色 `#3730A3` 主干收敛至 `✓ VERIFIED SOLUTION` 的完整过程。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `CHAIN-OF-THOUGHT · 推理路径搜索树` | 顶部技术图纸标题 |
| `root-task` | `string` | `优化分布式系统 P99 延迟` | 左侧 `INPUT TASK` 节点任务文案 |
| `winning-step` | `string` | `分层索引 + 异步批处理收敛` | 胜出路径 `PATH B` 推理步骤说明 |
| `final-answer` | `string` | `P99 延迟降至 18ms · 零锁竞争` | 右侧 `✓ VERIFIED SOLUTION` 最终结论 |
| `color-win` | `color` | `#3730A3` | 胜出路径与验证结论的群青强调色 |

## 使用方式

```bash
# 本地预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"root-task":"设计高并发限流算法","winning-step":"滑动窗口 + 令牌桶双层保护","final-answer":"峰值 QPS 稳定 120k · 零误杀"}'
```
