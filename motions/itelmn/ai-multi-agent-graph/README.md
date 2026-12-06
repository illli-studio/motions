# 多 Agent 协同节点调度图 (`ai-multi-agent-graph`)

建筑任务控制中心风格的多 Agent 协同调度动效模板（`1920×1080`, `30fps`, `6.0s`）。深午夜岩板底色（`#0E1117`）叠印 1px 正交结构网格，左侧 `ORCHESTRATOR` 中枢于 `0.2s` 点亮激活，于 `0.5s–1.8s` 沿 4 条 90° 折角 SVG 信号总线分发任务至 4 个专业 Agent 节点（`01 调研` 琥珀 `#F59E0B`、`02 设计` 珊瑚 `#FB7185`、`03 编码` 天青 `#38BDF8`、`04 质检` 翡翠 `#34D399`）；`1.5s–3.2s` 各节点依次进入运行并完成进度条推进；`3.3s–4.2s` 4 条回传总线汇入右侧 `SHIPPED · 100%` 交付巨石并锁定翡翠完成态，`4.4s–6.0s` 稳态定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `MULTI-AGENT DISPATCH` | 顶部调度图主标题 |
| `hub-label` | `string` | `ORCHESTRATOR` | 中枢调度节点名称 |
| `agent-1` | `string` | `01 调研` | 第 1 节点名称（琥珀） |
| `agent-2` | `string` | `02 设计` | 第 2 节点名称（珊瑚） |
| `agent-3` | `string` | `03 编码` | 第 3 节点名称（天青） |
| `agent-4` | `string` | `04 质检` | 第 4 节点名称（翡翠） |
| `final-badge` | `string` | `SHIPPED · 100%` | 右侧交付巨石完成徽章文案 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"MULTI-AGENT DISPATCH","hub-label":"ORCHESTRATOR","agent-1":"01 调研","agent-2":"02 设计","agent-3":"03 编码","agent-4":"04 质检","final-badge":"SHIPPED · 100%"}'
```
