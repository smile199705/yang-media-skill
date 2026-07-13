# 本地包结构 · Package Layout

## 根目录

工作目录解析顺序：用户指定 → 工作区 `拆解/` → 新建 `拆解/`。

```text
拆解/
├── _cache/                          ← 请求缓存（建议 gitignore）
└── <平台>-<博主名>/                 ← 或仅 <博主名>
    ├── creator-profile.md           ← 公开人设摘要（可选）
    ├── creator-radar.md             ← 博主级雷达（必有，博主任务时）
    ├── data-index.json              ← 作品列表索引
    └── posts/
        └── <YYYY-MM-DD>-<短标题>/
            ├── source.json          ← 元数据 + provenance
            ├── 原始文案.md
            ├── 数据快照.json        ← 互动数字当次快照
            ├── 原片.mp4             ← 可选
            ├── 音频.mp3             ← 可选
            ├── 逐字稿.txt
            ├── 逐字稿-校对版.md     ← 深拆时
            ├── 内容拆解.md          ← 单帖雷达正文
            ├── 视觉拆解.md          ← 可选（强视觉向）
            ├── 关键帧/                ← 可选
            └── assets/              ← 图文图、封面等
```

兼容已有案例目录（如 `张咋啦/为什么我做内容特别快-功夫在诗外/`）：**同一博主复用既有文件夹名**，不要重复建平行目录。

## source.json 最小字段

```json
{
  "platform": "douyin|xiaohongshu|channels|other",
  "mode": "owned-account|public-research",
  "author_name": "",
  "author_id": "",
  "content_id": "",
  "url": "",
  "title": "",
  "published_at": "",
  "duration_sec": null,
  "media_type": "video|image_text|unknown",
  "metrics": {
    "likes": null,
    "favorites": null,
    "comments": null,
    "shares": null,
    "views": null
  },
  "local_media": {
    "video": null,
    "audio": null,
    "images": []
  },
  "provenance": {
    "source_type": "official_export|public_share|api|user_file|manual",
    "fetched_at": "",
    "completeness": "full|partial",
    "missing_fields": [],
    "notes": ""
  }
}
```

## data-index.json

```json
{
  "platform": "",
  "author_name": "",
  "mode": "",
  "fetched_at": "",
  "items": [
    {
      "content_id": "",
      "title": "",
      "url": "",
      "published_at": "",
      "metrics": {},
      "selected_for_deep": false,
      "select_reason": ""
    }
  ]
}
```

## 命名规则

- 短标题：去掉 emoji 与特殊符号，≤40 字；冲突则后缀 `content_id` 后 6 位。
- 日期优先用发布时间；未知则用采集日。
- 文件名中文可保留（与现有 `拆解/` 习惯一致）。
