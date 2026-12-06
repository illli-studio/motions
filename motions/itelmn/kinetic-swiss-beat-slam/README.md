# 瑞士海报节拍重击 (`kinetic-swiss-beat-slam`)

Josef Müller-Brockmann 瑞士国际主义海报风格的卡点重击动力学排版模板（`1920×1080`, `30fps`, `4.5s`）。深黑曜石底色配巨幅粗黑无衬线字体、朱红斜向结构线与 `01 / 02 / 03` 节拍计数网格，三句核心文案于 `0.2s`、`1.0s`、`1.8s` 精准砸落并伴随水平剪切回弹，最后 `2.6s–4.5s` 静帧定格。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `kicker` | `string` | `KINETIC // BEAT 01` | 左上角瑞士网格标头 |
| `line-1` | `string` | `别再套模板` | 第一拍（`0.2s`）巨幅主文案 |
| `line-2` | `string` | `用代码写电影` | 第二拍（`1.0s`）巨幅主文案 |
| `line-3` | `string` | `一帧都不将就` | 第三拍（`1.8s`）巨幅主文案 |
| `color-accent` | `color` | `#E63946` | 朱红结构线、节拍点亮与进度扫光色 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义文案与强调色导出 1080p MP4
npx hyperframes render --variables '{"kicker":"KINETIC // BEAT 01","line-1":"别再套模板","line-2":"用代码写电影","line-3":"一帧都不将就","color-accent":"#E63946"}'
```
