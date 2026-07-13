---
name: creator-content-radar
description: >-
  博主与帖子内容拆解雷达：从抖音/小红书/微信视频号采集公开或本人账户可见资料，标准化落本地，产出博主雷达与单帖拆解包。
  Use when the user asks to 拆解博主、拆解帖子、内容雷达、采集账号数据、分析对标账号、拉抖音/小红书/视频号作品列表、或沉淀本地拆解档案。
version: 1.0.0
author: sir-yang
tags: [creator-radar, douyin, xiaohongshu, channels, local-first, deconstruct]
---

# Creator Content Radar · 博主内容拆解雷达

## Purpose

**一件事**：把「一个博主 / 一条帖子」变成**完整的本地拆解包**（采集 → 标准化 → 雷达分析）。

```text
链接 / 本地文件 / 官方导出
        │
        ▼
  安全采集（限频 + 缓存 + 熔断）
        │
        ▼
  本地标准包（博主级 + 帖子级）
        │
        ▼
  雷达分析（内容层 + 制作层 + 数据画像）
        │
        ▼
  交付本地目录
```

## 合规访问原则

- 仅访问用户明确拥有权限的数据、公开数据，或通过官方 API / 官方导出功能可获取的数据。
- 不绕过登录、验证码、付费墙、权限校验、风控、封禁或平台访问限制。
- 遇到登录、验证码、二次验证、权限不足、账号异常、访问受限时，暂停自动化流程，并请求用户手动完成验证或提供合法授权方式。
- 不使用盗取、共享、购买、泄露或第三方来源的 Cookie、Token、Session、账号凭证。
- 只使用用户本人当前设备、本地浏览器配置文件、官方 OAuth、API Key 或平台允许的授权机制。
- 不伪装身份、不冒充他人账号、不轮换账号规避限制、不设计封禁逃避策略。
- 不抓取非公开、受权限保护、需登录但未获授权、或平台条款禁止自动化获取的数据。
- 遵守 robots.txt、平台服务条款、API 速率限制和合理请求频率。

## 与相邻 Skill 的边界

| Skill | 负责 | 本 Skill 不负责 |
|---|---|---|
| **creator-content-radar（本）** | 采集、标准化、本地雷达拆解 | — |
| `video-deconstruct` | 深拆、可复刻点移植评估 | 本 Skill 产出可作其输入 |
| `scrapecreators-api` | 第三方公开 API 取数工具 | 本 Skill 可调用，但不绑定唯一来源 |
| `content-pipeline` | 官方通道长期追踪 | 本 Skill 做一次性/指定目标雷达 |
| `剪口播` | 剪自己的原始口播 | 不对标原片做口误剪辑 |

## Triggers

**用**：拆解这个博主 / 拆解这条帖子 / 内容雷达 / 采集我的抖音·小红书·视频号数据 / 对标账号分析 / 沉淀本地拆解档案。

**不用**：写脚本/配音/成片；剪自己口播；批量绕过风控抓全站。

## Modes

启动时必须先确认模式（用户未说则先问一句）：

### A. `owned-account`（本人账户）

适用：用户明确声明目标账号是自己的，用于沉淀个人作品与数据。

允许：
1. 平台官方数据导出（CSV/JSON 等）由用户提供后解析。
2. 用户手动登录后、当前会话可见的本人作品与后台指标（**用户本人完成登录与验证码**）。
3. 用户下载的本人视频、截图、后台页截图。
4. 公开分享链接与公开元数据。
5. 限频、本地缓存、断点续采、失败熔断。

禁止（即使是本人账户）：
- 绕过登录、验证码、访问控制、封禁检测
- 导出或持久化密码、Cookie、Token 到仓库
- 抓取非本人、非公开数据
- 自动点赞/评论/关注等写操作

遇验证码 / 权限墙 / 风控提示：**立即停止自动采集**，改走「用户导出 / 用户提供文件」。

### B. `public-research`（公开研究）

适用：拆解其他公开博主或公开帖子。

允许：公开分享页、公开元数据、官方/合规 API（如 ScrapeCreators）、用户提供的公开素材与截图。

禁止：登录他人账号、使用他人 Cookie、抓非公开内容、绕过任何访问控制。所有行为仍受上方「合规访问原则」约束。

## 安全采集优先级（硬规则）

按顺序尝试，能用高层级就不要用低层级：

1. **用户本地文件 / 官方导出**（零平台请求）
2. **官方 API / RSS / 平台允许的公开接口**
3. **公开分享页与公开元数据**（低频；同 URL 必走本地缓存）
4. **`owned-account` 下：用户已登录浏览器中半自动读取可见页**（不代填验证码、不存 Cookie）
5. **缺失字段标注 `未获取`**，请用户补截图或手工填写——**禁止伪造数字**

每次采集写入 `source.json` 的 provenance：

```json
{
  "source_type": "official_export|public_share|api|user_file|manual",
  "url": "...",
  "fetched_at": "ISO-8601",
  "mode": "owned-account|public-research",
  "completeness": "full|partial",
  "missing_fields": [],
  "notes": ""
}
```

限频建议（可按平台调整，写入会话备注）：
- 同博主列表：间隔 ≥ 3–5s；单会话同类请求上限自控
- 同 URL 24h 内优先读缓存
- 连续失败 ≥ 3 次：熔断，改人工

## 平台能力矩阵（首版）

| 平台 | 优先获取 | 推荐路径 | 注意 |
|---|---|---|---|
| 抖音 | 文案、作者、发布时间、互动四件套、视频/音频 | 分享链接 + 公开页 / ScrapeCreators / 用户下载 | 元数据先行；原片仅在确认深拆后获取 |
| 小红书 | 标题、正文、标签、图/视频、可见互动 | 公开链接 + 用户截图/下载 / API | 字段稳定性弱，缺失标 `未获取` |
| 微信视频号 | 视频本体、文案、互动（常需手工） | **用户提供本地视频/截图为主** | 不要设计成依赖自动爬取 |

详细政策见 [references/acquisition-policy.md](references/acquisition-policy.md)。

## Workflow

### 0. 定模式与落点

1. 确认 `owned-account` 或 `public-research`。
2. 解析工作目录（顺序）：用户指定 → 工作区 `拆解/` → 新建 `拆解/` 并告知。
3. 建包结构见 [references/package-layout.md](references/package-layout.md)。

### 1. 采集

- **博主输入**：拉作品列表（标题、封面、时间、互动）→ 写 `data-index.json` + 草稿雷达表。
- **单帖输入**：写 `posts/<日期-标题>/source.json` + 原文案；有视频则按需下载到本地。
- **本人账户**：优先吃官方导出；否则指导用户导出/截图后解析。

### 2. 标准化

统一字段（能拿尽拿，拿不到写 null + missing）：

- 平台、作者、作者 ID、作品 ID、URL
- 标题、正文、话题标签、发布时间、时长
- 点赞、收藏、评论、转发（及可得的播放量）
- 媒体类型（视频/图文）、本地媒体路径
- provenance（见上）

### 3. 转写（仅视频且进入深拆时）

默认用本机 **whisper.cpp**（`whisper-cli`）。完整探测 / 自动安装 / 模型下载 / API 降级见 [references/transcribe.md](references/transcribe.md)。

1. **探测**：`command -v whisper-cli` 与模型文件（优先 `~/.cache/whisper/ggml-small.bin`）。
2. **缺失则自动装**：
   - CLI：`brew install whisper-cpp ffmpeg`
   - 模型：从 hf-mirror（失败再 Hugging Face）下载 `ggml-small.bin` 到 `~/.cache/whisper/`
3. **转写**：`ffmpeg` 抽音频 → `whisper-cli -m <模型> -l zh` → `逐字稿.txt`
4. **仍失败**：降级到 `transcribe` skill（OpenAI API，需已配置 `OPENAI_API_KEY`）。
5. 深拆时再校对为 `逐字稿-校对版.md`（专名对帧纠错）。

### 4. 雷达分析

按 [references/radar-template.md](references/radar-template.md)：

- **单帖**：基础信息 → 内容四段框架 → 制作层 → 为何有效（假设）→ 可复用结构 → 主攻指标。
- **博主**：内容支柱、钩子模式、时长与更新频率、爆款 vs 普通差异、人设语气、机会点。

博主级深拆清单建议 ≤5 条（相对爆款 + 结构复用优先），避免全量深拆。

### 5. 交付

交付本地目录与摘要路径，确认标准包完整可读。

## 输出质检

- [ ] `source.json` 含 provenance，无伪造互动数
- [ ] 缺失字段列出，非静默省略
- [ ] 目录符合 `博主/帖子/` 两级制
- [ ] 深拆帖有内容层 + 制作层
- [ ] 未保存 Cookie/密码/Token 到仓库

## Boundaries

- 一律遵守上方「合规访问原则」。
- 不持久化密码 / 盗取或第三方来源的 Cookie、Token、Session 到 skill 目录或 git 仓库；仅可使用用户本人设备、本地浏览器配置、官方 OAuth、API Key 或平台允许的授权。
- 不自动发布、不代操作点赞评论关注。
- 对标原片仅供学习，不进用户成片素材。
- 复刻结构不复刻文案与素材。

## Reference Map

| 场景 | 文件 |
|---|---|
| 采集政策与平台细则 | [references/acquisition-policy.md](references/acquisition-policy.md) |
| 本地目录与文件契约 | [references/package-layout.md](references/package-layout.md) |
| 博主/单帖雷达模板 | [references/radar-template.md](references/radar-template.md) |
| 本地 whisper 安装与转写 | [references/transcribe.md](references/transcribe.md) |
