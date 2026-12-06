# 谣言粉碎 vs 真相揭示卡 (`explain-myth-vs-fact`)

调查新闻印刷报版风格（Investigative Journalism Print）的左右对开事实验证动效模板（`1920×1080`, `30fps`, `5.5s`）。暖纸白底色（`#F6F3EC`）搭配双线报头与左右分栏档案卡：左栏「常见误区」先完整呈现，在 `1.2s` 被斜角猩红（`#DC2626`）「× 误区」橡胶印章重锤盖下并划出红线，随后整体压暗至 `opacity: 0.42`；右栏「真实原理」随之以深森林绿（`#14532D`）点亮，展示核查实证文案及平滑物理弹簧曲线 SVG 对比图，`3.2s–5.5s` 静帧定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `myth-text` | `string` | `代码做动画一定很丑很死板` | 左栏常见误区核心陈述 |
| `fact-text` | `string` | `物理弹簧曲线 + SVG 矢量，丝滑度超越传统关键帧` | 右栏真实原理主标题 |
| `fact-sub` | `string` | `逐帧确定性渲染 · 无限缩放无锯齿 · 精密时间轴编排` | 右栏补充佐证说明 |
| `color-fact` | `color` | `#14532D` | 右栏真相主强调色与曲线色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"myth-text":"代码做动画一定很丑很死板","fact-text":"物理弹簧曲线 + SVG 矢量，丝滑度超越传统关键帧","fact-sub":"逐帧确定性渲染 · 无限缩放无锯齿 · 精密时间轴编排","color-fact":"#14532D"}'
```
