# creator-chat-dialogue — 双人观点对话气泡流

Clean 1920×1080 (30fps, 5.5s) messenger-style Q&A dialogue template for creator explainers and opinion videos.

## Timeline

- `0.00s – 0.28s`: Messenger container settles in
- `0.20s – 0.65s`: Left question bubble pops in (`back.out(1.4)`)
- `1.10s – 1.85s`: Right typing indicator (`• • •`) bounces deterministically and morphs out
- `1.90s – 2.35s`: Right reply 1 pops in
- `2.90s – 3.35s`: Right reply 2 pops in
- `3.50s – 3.84s`: Thumbs-up reaction badge pops onto the bottom-left corner of reply 2
- `3.84s – 5.50s`: Steady hold

## Variables

| Variable | Type | Default |
| --- | --- | --- |
| `msg-left` | `string` | `做个高级视频片头，一定要学 AE 吗？` |
| `msg-right-1` | `string` | `不用！现在用代码模板改字就行` |
| `msg-right-2` | `string` | `10 秒直接导出 1080p MP4 ✨` |
| `color-reply` | `color` | `#2563EB` |
