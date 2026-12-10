# yang-media-skill

yang 自媒体相关 Agent Skills 集合仓库。每个 Skill 独立成目录，可分别安装到 Codex / Claude Code / Cursor。

仓库：https://github.com/smile199705/yang-media-skill

## 目录结构

```text
yang-media-skill/
├── README.md
└── skills/
    ├── creator-content-radar/     # 博主内容拆解雷达
    ├── video-deconstruct/         # 视频拆解与可复刻点沉淀
    ├── last30days/                # 近 30 天多源深度研究
    ├── threejs-gesture-christmas-tree/ # 手势交互 3D 圣诞树与纪念日相册
    └── <下一个-skill>/
```

## 已收录

| Skill | 说明 |
|---|---|
| `creator-content-radar` | 抖音 / 小红书 / 视频号：采集 → 本地标准化 → 博主/单帖雷达拆解 |
| `video-deconstruct` | 视频/博主深拆：逐字稿、双层拆解、移植评估、可复刻点沉淀 |
| `last30days` | 近 30 天跨 Reddit/X/YouTube/TikTok 等源的深度研究与综合报告 |
| `threejs-gesture-christmas-tree` | Three.js 手势交互 3D 圣诞树与纪念日漂浮相册，含网页模板与提示词 |

## 新增 Skill 约定

1. 在 `skills/<skill-name>/` 下放置完整 Skill（至少含 `SKILL.md`）。
2. 更新本 README「已收录」表。
3. `git add` → `commit` → `push`。

命名：小写 + 连字符，与 `SKILL.md` frontmatter 的 `name` 一致。

## 安装到本机 Agent

```bash
cp -R skills/creator-content-radar ~/.codex/skills/creator-content-radar
cp -R skills/creator-content-radar ~/.claude/skills/creator-content-radar
cp -R skills/creator-content-radar ~/.cursor/skills/creator-content-radar
cp -R skills/video-deconstruct ~/.codex/skills/video-deconstruct
cp -R skills/video-deconstruct ~/.claude/skills/video-deconstruct
cp -R skills/video-deconstruct ~/.cursor/skills/video-deconstruct
cp -R skills/last30days ~/.codex/skills/last30days
cp -R skills/last30days ~/.claude/skills/tools/last30days
cp -R skills/last30days ~/.cursor/skills/last30days
cp -R skills/threejs-gesture-christmas-tree ~/.codex/skills/threejs-gesture-christmas-tree
cp -R skills/threejs-gesture-christmas-tree ~/.claude/skills/threejs-gesture-christmas-tree
cp -R skills/threejs-gesture-christmas-tree ~/.cursor/skills/threejs-gesture-christmas-tree
```

## 合规

各 Skill 须遵守「合规访问原则」：仅公开或本人有权数据、官方 API/导出；不绕过登录验证码与风控；不使用盗取/第三方凭证；遵守平台条款与速率限制。详见各 Skill 内文档。
