# 语音条波形转文字动效 (`social-voice-note-transcript`)

Botanical Minimal Messenger 风格的语音条波形转文字动效模板（`1920×1080`, `30fps`, `5.5s`）。柔和鼠尾草粉笔底 `#F1F4F0`、深森林墨绿 `#13221C` 与祖母绿 `#059669` 激活波形进度。顶部触感语音条胶囊（`▶ 0:12`）内置 32 根垂直 SVG 声波柱，于 `0.4–3.2s` 自左向右平滑点亮，下方同步逐词展开醒目的 48px 粗体编辑排版本地转写文本，并于 `3.6–5.5s` 保持静帧便于阅读。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `sender-name` | `string` | `Maya Lin` | 语音发送者姓名 |
| `duration-tag` | `string` | `0:12` | 语音条时长标签 |
| `transcript-line-1` | `string` | `Just wrapped the prototype — the motion feels` | 语音转写第一行文本 |
| `transcript-line-2` | `string` | `calm, tactile, and effortlessly human.` | 语音转写第二行文本 |
| `color-accent` | `color` | `#059669` | 祖母绿激活进度强调色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"sender-name":"Elena Vance","duration-tag":"0:18","transcript-line-1":"Shipping the new audio engine today —","transcript-line-2":"every frame locks to the beat.","color-accent":"#059669"}'
```
