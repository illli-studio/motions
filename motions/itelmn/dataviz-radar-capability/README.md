# 日系建筑风六维能力雷达图 (`dataviz-radar-capability`)

借鉴日系建筑杂志（Casa BRUTUS）编辑美学的全出血六维能力雷达图动效模板（`1920×1080`, `30fps`, `5.5s`）。冷混凝土石质感底色 `#ECEEEB`、深墨色 `#1A1C1A` 字体与极细构图基准线，搭配群青蓝 `#3730A3` 半透明雷达多边形与右侧同步横条评分面板。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `六维能力评估模型` | 左上角主标题 |
| `overall-score` | `number` | `92.5` | 右侧综合评分大数字 |
| `dim-1` | `string` | `速度` | 维度 1 标签（支持 `标签:分数` 自定义数值） |
| `dim-2` | `string` | `质感` | 维度 2 标签 |
| `dim-3` | `string` | `复用` | 维度 3 标签 |
| `dim-4` | `string` | `开源` | 维度 4 标签 |
| `dim-5` | `string` | `生态` | 维度 5 标签 |
| `dim-6` | `string` | `易用` | 维度 6 标签 |
| `color-accent` | `color` | `#3730A3` | 雷达多边形与进度条群青强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"产品核心竞争力","overall-score":94.2,"color-accent":"#3730A3"}'
```
