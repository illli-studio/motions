# 瑞士工程图纸风 API 请求流 (`launch-api-circuit-flow`)

瑞士建筑工程图纸风格的 API 请求与响应架构动效模板（`1920×1080`, `30fps`, `6.0s`）。暖白绘图纸底色（`#F7F6F2`）叠印正交网格，4 个 2px 纯黑墨线（`#18181B`）系统节点通过 90° 折角 SVG 电路总线相连。`0.4s–2.4s` 深钴蓝（`#1E3A8A`）请求脉冲自左向右依次点亮节点；`2.45s–3.8s` 翡翠绿（`#059669`）`200 OK · 42ms` 响应脉冲沿底部正交回路疾驰返回，同步展开下方 JSON 响应载荷与性能遥测规格面板，`4.0s–6.0s` 稳态定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `API RENDER PIPELINE` | 顶部工程图纸主标题 |
| `node-1` | `string` | `CLIENT` | 第 1 节点名称 |
| `node-2` | `string` | `EDGE GATEWAY` | 第 2 节点名称 |
| `node-3` | `string` | `MOTION ENGINE` | 第 3 节点名称 |
| `node-4` | `string` | `MP4 OUTPUT` | 第 4 节点名称 |
| `status-code` | `string` | `200 OK · 42ms` | 返回总线与 JSON 面板状态徽章文案 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"API RENDER PIPELINE","node-1":"CLIENT","node-2":"EDGE GATEWAY","node-3":"MOTION ENGINE","node-4":"MP4 OUTPUT","status-code":"200 OK · 42ms"}'
```
