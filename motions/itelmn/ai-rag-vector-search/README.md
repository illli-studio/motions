# 向量知识库语义检索流 (RAG) (`ai-rag-vector-search`)

黑曜石植物实验室（Obsidian Botanical Lab）视觉风格的 AI 向量知识库语义检索动效模板（`1920×1080`, `30fps`, `6.0s`）。深邃 `#0B1311` 实验室底色搭配精密细线三栏架构：左侧 `QUERY VECTOR` 语义编码、中栏 `5 DOCUMENT CHUNKS` 余弦相似度实时跑条（`0.96 / 0.91 / 0.88 / 0.41 / 0.22`）、右侧 `SYNTHESIZED ANSWER` 溯源合成卡片。

## 动效节奏

- `0.30–1.20s`：查询向量脉冲光束从左栏发射至中栏 5 条文档切片
- `1.20–2.20s`：5 条余弦相似度进度条与等宽实时分值同步拉出
- `2.50–3.80s`：底部 2 条低分切片降暗至 `0.3`，前 3 条高分切片锁定荧光薄荷绿（`#34D399`）并通过 SVG 贝塞尔曲线汇入右侧答案卡
- `4.00–6.00s`：稳定定格展示

## 可编辑参数 (`data-composition-variables`)

| 参数 ID | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `query` | `string` | `如何在低延迟场景下优化向量召回精度？` | 左侧用户检索问题 |
| `doc-1` | `string` | `HNSW 分层导航索引与 PQ 量化压缩` | Top-1 命中文档切片 |
| `doc-2` | `string` | `混合检索 BM25 + Dense Rerank 精排` | Top-2 命中文档切片 |
| `doc-3` | `string` | `语义边界动态 Chunk 切分与重叠窗口` | Top-3 命中文档切片 |
| `answer-title` | `string` | `高召回低延迟 RAG 架构方案` | 右侧综合答案标题 |
| `color-match` | `color` | `#34D399` | Top-K 命中高亮薄荷绿 |

## 使用方式

```bash
# 预览
npx hyperframes preview

# 自定义参数导出 1080p MP4
npx hyperframes render --variables '{"query":"企业私有知识库如何降低大模型幻觉率？","doc-1":"结构化文档切片与元数据过滤","doc-2":"引用溯源约束与置信度阈值拒答","doc-3":"领域词表微调 Embedding 模型","answer-title":"零幻觉企业级 RAG 落地策略","color-match":"#34D399"}'
```
