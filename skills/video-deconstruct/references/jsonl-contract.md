# 可复刻点入库 JSONL 契约

> 目的：把拆解文档「可复刻点」章节转成 `content-intelligence-flow` 能消化的 JSONL，
> 走标准链路进 `内容情报层`，晋升 `选题灵感库` 由飞书自动化/人工审核决定。
> 本 skill 绝不直接写飞书表。

## 每行字段

一条可复刻点 = 一行 JSON。字段对齐 collector 的归一化协议：

```json
{
  "平台": "抖音",
  "关键词": "本地知识库",
  "标题": "可复刻点：把收藏内容变成本地数字大脑（结构骨架：具象钩子+四段教程）",
  "链接": "https://对标视频链接",
  "作者": "对标作者名",
  "发布时间": "2026-07-01",
  "点赞": 12000,
  "收藏": 34000,
  "评论": 800,
  "转发": 1500,
  "摘要": "移植场景：____；差异化增量：____；主攻指标：收藏。拆解档案：<本地拆解文档文件名>",
  "来源": "video-deconstruct"
}
```

要求：

- `标题` 必须含"可复刻点"前缀 + 结构骨架的一句话抽象，这是进情报层后人工审核的判断依据。
- `摘要` 必须回填拆解文档 4、5 两节的结论和本地档案文件名，保证从飞书能回溯到完整拆解。
- 互动数据取对标视频真实数字，供机会评分使用。

## 执行步骤

```bash
# 1. 写 JSONL（一次拆解通常 1–3 行）
#    输出到 /tmp/video_deconstruct_<日期>.jsonl

# 2. 归一化预览（必做，检查 机会评分/数据指纹/推荐选题 等生成字段）
python3 ~/.codex/skills/content-intelligence-flow/scripts/content_intelligence_collector.py \
  --json /tmp/video_deconstruct_<日期>.jsonl \
  --pretty

# 3. 预览无误后写入 内容情报层（进入选题库=false 默认值不动）
python3 ~/.codex/skills/content-intelligence-flow/scripts/content_intelligence_collector.py \
  --json /tmp/video_deconstruct_<日期>.jsonl \
  --apply
```

若 collector 对字段报 `needs_mapping`，先更新 `content-intelligence-flow/references/export_field_profiles.json` 的别名映射，不改本契约的字段名。

## 入库后动作：拆解档案链接回填

情报层表**没有 `备注` 字段**（JSONL 里的备注会被静默丢弃）。拆解档案的飞书文档链接写入 `样本链接补充` 字段（Markdown 链接格式）：

```bash
lark-cli --profile self-media-manager base +record-batch-update \
  --base-token ZHfdb0kY8a1eQ4seM5ucEIiInSf --table-id tblXRPsUQiup1L1L \
  --json '{"record_id_list":["<rec_id>"],"patch":{"样本链接补充":"[拆解档案：xxx](https://my.feishu.cn/wiki/<node_token>)"}}'
```

拆解档案的飞书归属：知识库「拆解档案」节点 `XbcQwBvJeiyN0mkTvlecz9Q7nOg` 下按博主建子节点。

## 边界

- `进入选题库` / `已同步` 两个控制字段永远交给下游，本 skill 不设值。
- 同一条对标重复拆解时，靠 `数据指纹` 去重；确需刷新用 `--upsert-existing`。
