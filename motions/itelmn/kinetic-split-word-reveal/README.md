# 建筑级中缝裂字揭示 (`kinetic-split-word-reveal`)

高对比建筑极简主义裂字揭示动效模板（`1920×1080`, `30fps`, `4.8s`）。深石墨灰画布上 `156px` 巨幅主标题先居中合拢锁定，随后沿精密水平中缝上下裂开，揭示电光陶土色内嵌凹槽与核心金句，四周以技术裁切角标与上下元信息框定。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `outer-word` | `string` | `代码即剪辑` | 中央上下裂开的巨幅表层标题 |
| `hidden-reveal` | `string` | `100% 可编辑 · 零门槛出片` | 裂开后电光陶土凹槽内的核心金句 |
| `kicker` | `string` | `NEXT-GEN MOTION WORKFLOW` | 顶部技术眉标 |
| `footer-tag` | `string` | `EDITABLE STUDIO BLOCK` | 底部架构标注 |
| `color-accent` | `color` | `#EA580C` | 激光中缝与内嵌揭示条强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"outer-word":"一键出片","hidden-reveal":"100% 代码驱动 · 电影级质感","kicker":"HYPERFRAMES STUDIO","footer-tag":"OPEN-SOURCE MOTION BLOCK","color-accent":"#EA580C"}'
```
