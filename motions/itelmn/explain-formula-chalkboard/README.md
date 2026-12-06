# MIT 黑板粉笔风公式拆解 (`explain-formula-chalkboard`)

MIT 课堂哑光墨绿黑板粉笔风公式拆解动效模板（`1920×1080`, `30fps`, `6.0s`）。采用墨绿板岩黑板 `#14211D` 与微细粉笔工程网格、粉笔白 `#F3F4F0` 概念公式，暖粉笔黄 `#FDE047` 与珊瑚粉 `#FB7185` SVG 花括号依次在每个核心因子下方手绘展开，逐项揭示可执行方法论，最终定格保持 `3.8–6.0s`。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `header` | `string` | `LEC 01 · 爆款视频底层公式` | 黑板左上角课堂主题 |
| `result-term` | `string` | `好视频` | 公式左侧结果项 |
| `factor-1` | `string` | `黄金钩子` | 右侧第 1 个核心因子 |
| `factor-2` | `string` | `节奏密度` | 右侧第 2 个核心因子 |
| `factor-3` | `string` | `视觉质感` | 右侧第 3 个核心因子 |
| `note-1` | `string` | `前 3 秒制造认知反差，锁住停留率` | 因子 1 下方拆解说明 |
| `note-2` | `string` | `每 4 秒切换信息焦点，消除枯燥感` | 因子 2 下方拆解说明 |
| `note-3` | `string` | `克制配色与清晰排版，拉升专业信任` | 因子 3 下方拆解说明 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"header":"LEC 02 · 产品增长公式","result-term":"增长","factor-1":"流量获取","factor-2":"留存转化","factor-3":"口碑裂变","note-1":"精准触达核心痛点人群","note-2":"首日体验直达核心价值","note-3":"让分享成为使用流程一部分"}'
```
