# 瑞士几何飞轮闭环图 (`explain-cycle-flywheel`)

瑞士国际主义几何图解风格的飞轮闭环动效模板（`1920×1080`, `30fps`, `6.0s`）。采用米白画布 `#F7F6F2`、深墨 `#141413` 与朱红 `#D9381E` 激活弧线，4 段粗壮弯曲 SVG 飞轮箭头绕 `FLYWHEEL` 核心依次绘制，4 个象限阶段随节奏依次点亮，中心转子环平滑旋转 `0° → 90°`，最终定格保持 `3.8–6.0s`。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | `飞轮增长闭环` | 左上角瑞士排版主标题 |
| `stage-1` | `string` | `01 创作模板` | 左上象限阶段标签 |
| `stage-2` | `string` | `02 开源分享` | 右上象限阶段标签 |
| `stage-3` | `string` | `03 社区反馈` | 右下象限阶段标签 |
| `stage-4` | `string` | `04 持续进化` | 左下象限阶段标签 |
| `color-accent` | `color` | `#D9381E` | 朱红激活弧线与强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"title":"产品增长飞轮","stage-1":"01 优质内容","stage-2":"02 口碑传播","stage-3":"03 用户留存","stage-4":"04 数据迭代","color-accent":"#D9381E"}'
```
