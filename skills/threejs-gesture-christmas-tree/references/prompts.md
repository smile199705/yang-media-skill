# 2026 圣诞结婚一周年 · 3D 手势交互圣诞树提示词宝典

本文件沉淀了完整的**两阶段提示词（先出图 → 再生成 Three.js 手势交互网站）**，融合了抖音【刘易肥AI】黑金球体手势交互圣诞树与【十万伏特实验室】Aurora Noël 极光礼物盒圣诞树两大标杆，可直接复制到 Codex / Claude / Cursor 或生图工具中复用。

---

## 一、第一阶段：2026 结婚一周年专属圣诞树主视觉 & 纪念照生图提示词

### 1. 16:9 交互网页主视觉概念图提示词（黑金球体 + 婚戒树顶 + 漂浮拍立得 + 手势捏合）

```text
Use case: ui-mockup
Asset type: Three.js 3D gesture-interactive Christmas tree web app screenshot for a 2026 1st Wedding Anniversary
Primary request: A wide 16:9 desktop web application screen in a deep midnight-blue starry night theme (#050A1F), replicating a Three.js instanced-sphere 3D gesture-interactive Christmas tree with special 1st Wedding Anniversary elements:
- On the left side of the screen: clean editorial layout with top overline "CHRISTMAS ❄ 2026 · 1ST WEDDING ANNIVERSARY", large glowing ivory serif italic title "Merry Christmas", warm gold subtitle "结婚一周年 · 纸婚纪念 | 愿此刻的星光，照亮与你有关的每个冬夜", and a glowing pill button "开启手势互动 / 切换同心戒星云".
- On the center-right of the screen: a dazzling 3D Christmas tree composed of hundreds of glossy metallic 3D spheres (champagne gold, ruby red, emerald green, rose gold, and warm glowing lights), with pastel pink, sky blue, and gold wrapped 3D gift boxes around the base. At the top of the tree shines a glowing 3D golden star intertwined with two golden wedding rings.
- Half-scattered in a magical 3D starlight nebula around the tree are white-bordered Polaroid photo frames showing a couple's 1st wedding anniversary moments (wedding vows, rings, cozy winter hug, first home, Christmas night), with one central Polaroid enlarged and glowing in focus as a hand pinch gesture interacts with it.
- At the bottom center: a sleek frosted-glass control dock with pills: "✊ 握拳聚合成树" "🖐 张掌散开星云" "🫶 比心化作婚戒" "👌 捏合放大相框" "上传一周年照片".
Style/medium: authentic Three.js WebGL interactive web app render with Unreal-style bloom, PBR metallic reflections, and depth-of-field bokeh.
Constraints: crisp UI typography, romantic luxury black-gold-emerald palette, no watermarks.
```

### 2. 圣诞树漂浮拍立得专属「2026 结婚一周年六宫格纪念照素材」提示词

```text
Use case: illustration-story
Asset type: 6-panel 3x2 grid of romantic 2026 Christmas & 1st Wedding Anniversary photo illustrations
Primary request: A clean 3-column by 2-row grid of 6 square romantic couple memory photos with thin clean white borders separating each panel, celebrating a couple's 1st Wedding Anniversary (结婚一周年 · Paper Wedding) on Christmas 2026:
- Top-left panel (Panel 1): The young Asian couple standing under a glowing floral arch on their wedding day, smiling foreheads touching, bride in white lace veil, groom in black tuxedo.
- Top-center panel (Panel 2): Macro close-up of two intertwined 18k champagne-gold wedding bands resting on a warm cream paper vow card under golden fairy lights.
- Top-right panel (Panel 3): The couple hugging on a snowy evening balcony of their first home together, warm amber window light and a small Christmas wreath glowing behind them.
- Bottom-left panel (Panel 4): The couple wearing matching aprons cooking their first anniversary dinner together in a warm sunlit wooden kitchen, laughing.
- Bottom-center panel (Panel 5): The couple holding hands watching a golden-rose sunset over a calm ocean on their honeymoon, seen from a warm 3/4 angle.
- Bottom-right panel (Panel 6): The couple wrapped in a red cashmere scarf embracing in front of a sparkling 2026 Christmas tree under falling snow at night.
Style/medium: warm cinematic lifestyle photography with soft golden bokeh and film grain.
Constraints: exact 3x2 uniform grid of 6 equal square panels, no text overlays inside the photos, no watermarks.
```

---

## 二、第二阶段：Three.js 手势交互 3D 圣诞树网站一键生成提示词（Vibe Coding Prompt）

```markdown
请帮我用单文件 HTML + Three.js (ES Module) + EffectComposer/UnrealBloomPass + MediaPipe Tasks Vision (HandLandmarker) 制作一个「2026 圣诞节 · 结婚一周年（纸婚）」专属的 3D 手势交互圣诞树网站，融合抖音爆款「黑金球体手势圣诞树」与「Aurora Noël 极光倒计时礼物树」的设计精髓：

1. **视觉与构图（左文右树黑金极光大屏）**：
   - 背景为深邃星夜极光蓝（#040817 渐变），带飘落星尘粒子与 UnrealBloom 辉光后处理。
   - 左侧为毛玻璃高级感编辑排版区：展示 Aurora Noël · 1st Wedding Anniversary 徽章、CHRISTMAS 2026 · 纸婚一周年纪念眉题、大号斜体衬线发光标题 Merry Christmas、一周年专属副标题与祝福语，以及「相伴天数 + 时/分/秒」实时纪念日计数器。
   - 右侧为 Three.js 3D 圣诞树主舞台：
     - 用 InstancedMesh 渲染 1350 颗高反光金属球体（香槟金、亮金、圣诞红、祖母绿、玫瑰金、珍珠白）。
     - 树顶为 3D 五角伯利恒之星 + 两枚交织的 18K 金婚戒（TorusGeometry）。
     - 树身环绕一条发光的香槟金「誓言丝带（CatmullRomCurve3 + TubeGeometry）」，树底环绕 7 个彩色丝带立体礼物盒。
     - 树间螺旋漂浮多张 3D 拍立得相框（用 Canvas 动态绘制拍立得白边、正方形照片、一周年标题与副标题贴图）。

2. **三形态粒子变形 + 拍立得放大交互（支持摄像头手势 & 鼠标/触屏/键盘双模）**：
   - ✊ 握拳 / 底部按钮 1 / 数字键 1：所有金属球、礼物盒与拍立得相框平滑 lerp 聚合成圣诞树形态。
   - 🖐 张开手掌 / 底部按钮 2 / 数字键 2：圣诞树爆裂散开为 360° 漫天星云，拍立得照片环绕放大悬浮。
   - 🫶 双手或比心 / 底部按钮 3 / 数字键 3：球体粒子重组为「双环交织同心婚戒 + 爱心星环」结婚一周年专属形态。
   - 👌 拇指与食指捏合 / 直接点击 3D 相框 / 空格键：弹出高清拍立得灯箱卡片放大展示我们的结婚一周年纪念照，支持上一张/下一张切换，握拳或点关闭返回圣诞树。
   - 👋 手掌左右移动 / 鼠标拖拽：控制圣诞树旋转角速度与 360° 观察视角。

3. **照片上传与定制面板（纯浏览器本地处理）**：
   - 右侧滑出定制抽屉，支持点击或拖拽上传多张本地照片（JPG/PNG/WebP），通过 FileReader 实时把上传的照片变成圣诞树上漂浮的 3D 拍立得相框，支持单张删除与一键恢复默认一周年纪念照。
   - 支持自定义顶部纪念标签、一周年副标题、结婚纪念日起始日期与祝福语。
   - 右上角提供 WebAudio 合成的「纪念日圣诞八音盒」开关与「纯净观赏模式（一键隐藏 UI 面板）」。
```
