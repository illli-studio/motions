# 重点金句荧光笔划词卡 (`creator-highlight-quote`)

Editorial magazine-style quote highlight card with warm ivory paper ground, crisp blur-clear line reveals, and a smooth marker-yellow highlighter sweep behind the key phrase (1920×1080, 30fps, 5.0s).

## Editable Variables

| Variable | Type | Default | Purpose |
| --- | --- | --- | --- |
| `quote-before` | `string` | `做设计久了才明白，` | Opening line before the highlighted phrase |
| `quote-highlight` | `string` | `真正好的工具，是让人忘了工具本身` | Key phrase highlighted with marker stroke |
| `quote-after` | `string` | `，只留下你想表达的内容。` | Closing line after the highlighted phrase |
| `author` | `string` | `— UI2V 设计笔记` | Author and source attribution |
| `color-highlight` | `color` | `#FDE047` | Marker highlighter stroke color |
| `color-ground` | `color` | `#FAF8F3` | Editorial paper background color |

## Quick Usage

```bash
npx hyperframes preview
npx hyperframes render --variables '{"quote-highlight":"真正好的工具，是让人忘了工具本身","color-highlight":"#FDE047"}'
```
