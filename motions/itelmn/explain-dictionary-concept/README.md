# 牛津词典风概念词条卡 (`explain-dictionary-concept`)

经典牛津词典印刷风（Classic Oxford Lexicon Print）概念解释词条卡（`1920×1080`, `30fps`, `5.5s`）。典藏纸白 `#FAF7F0` 全幅排版，顶部 3px/1px 双线报头（`LEXICON // ENTRY 042`）与绯红丝带书签，`110px` 纪念碑式主词条标题搭配等宽音标词性标签，两条编号编辑释义（`01` / `02`）逐级呈现，并在 `2.2–2.9s` 划出绯红 `#BE123C` 手绘钢笔下划线锁定核心要义，最后稳态停留 `3.3–5.5s`。

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `term` | `string` | `确定性渲染` | 词条主标题（`110px`） |
| `phonetic` | `string` | `[Deterministic Render] · n.` | 等宽音标与词性标注 |
| `def-1` | `string` | `给定任意时间点 t，同一输入状态在任意设备上均生成像素级完全一致的画面输出。` | 编号 `01` 核心释义 |
| `def-2` | `string` | `消除随机帧率抖动与实时时钟依赖，使动效可被逐帧精确寻址、复现与离线渲染。` | 编号 `02` 补充释义 |
| `color-accent` | `color` | `#BE123C` | 牛津绯红强调色与手绘下划线颜色 |

## 使用方式

```bash
# 本地预览
npx hyperframes preview

# 自定义词条导出 1080p MP4
npx hyperframes render --variables '{"term":"矢量量化","phonetic":"[Vector Quantization] · n.","color-accent":"#BE123C"}'
```
