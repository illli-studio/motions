# B 站高能弹幕刷屏墙 (`social-danmaku-barrage`)

影院级暗黑磨砂弹幕刷屏墙动效模板（`1920×1080`, `30fps`, `5.5s`）。深邃影院黑 `#0B0C10` 画布搭配 1px 电影画幅边框与 5 条视差弹幕泳道，12 条确定性水平弹幕胶囊（含珊瑚粉 `#FB7299` 与琥珀金 `#FACC15` 高亮弹幕）以不同速度环绕居中高能主标题匀速掠过，适用于 B 站高能名场面转场、好评刷屏展示、直播切片与社媒热评开场。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `center-title` | `string` | `高能名场面 · 全屏好评` | 居中视觉冲击主标题 |
| `center-sub` | `string` | `实时弹幕刷屏 · 零门槛一键套用` | 居中副标题 |
| `danmaku-1` | `string` | `前方高能！` | 前景珊瑚粉高亮弹幕 1 |
| `danmaku-2` | `string` | `太丝滑了` | 中景琥珀金高亮弹幕 2 |
| `danmaku-3` | `string` | `已三连支持` | 中景珊瑚粉高亮弹幕 3 |
| `color-accent` | `color` | `#FB7299` | 主视觉强调色与高亮弹幕边框色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"center-title":"全网刷屏好评","center-sub":"100% 原生 HyperFrames 模板","danmaku-1":"前方高能！","danmaku-2":"太丝滑了","danmaku-3":"已三连支持","color-accent":"#FB7299"}'
```
