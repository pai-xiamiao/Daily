# Daily 卡片系统内部协议（AI 读写专用）

> 本文件位于沉底目录 `_meta/`，专供 AI 在任意新对话中稳定定位、读取、合并、去重与深挖卡片内容。用户日常无需查阅本目录。

## 1. 视觉与存储分离布局

```text
Daily/
├── README.md                                        # 面向用户：极简说明 + 图片索引（仅链 PNG）
├── YYYY/
│   ├── MM/
│   │   └── DD/
│   │       └── HHMM-<project>-<topic>.png           # 用户主视野：日卡图片（仅 PNG，零杂项）
│   └── weekly/
│       └── YYYY-Www-周总结.png                       # 用户主视野：周总结长图（仅 PNG）
└── _meta/                                           # AI 后台（ASCII '_' 排在数字之后，GitHub 沉底）
    ├── spec.md                                      # 本协议
    ├── state.json                                   # 单一真相源：全量卡片映射 + 周结提醒状态机
    └── cards/
        ├── YYYY/MM/DD/HHMM-<project>-<topic>.md     # 与日卡 PNG 1:1 镜像路径的配套 MD
        └── YYYY/weekly/YYYY-Www-周总结.md            # 与周卡 PNG 1:1 镜像路径的配套 MD
```

## 2. 确定性双向映射与合并规则（防孤儿、防重复）

1. **唯一稳定 `card_id`**：
   - 日卡：`daily:<YYYY-MM-DD>:<project>:<topic>`（例：`daily:2026-12-10:AI_Professor:方向复盘`）
   - 周卡：`weekly:<YYYY>-W<ww>`（例：`weekly:2026-W50`）
2. **1:1 镜像路径规则**：
   - 任意图片 `P` 对应的元数据文档必然位于 `_meta/cards/<P 去掉 .png 后缀>.md`。
   - 同时在 `_meta/state.json` 的 `cards[]` 中记录 `card_id`、`png_path`、`md_path`，并在 `.md` 的 YAML frontmatter 中互指 `png_path`。**三重锚点确保绝不迷路**。
3. **同日同主题合并（原地更新）**：
   - 写卡前先查 `_meta/state.json` 是否存在同 `card_id`（即同一北京时间日期、同项目、同主题）。
   - 若存在：**读取既有 `md_path` 做增量合并**，保留首次生成的 `HHMM` 文件路径原地覆盖 PNG 与 MD，`revision + 1` 并更新 `updated_at`，**绝不产生同主题重复旧图**。
   - 若同一天出现**完全不同的独立主题**，用当前北京时间 `HHMM` 生成新 `card_id` 与新镜像文件。
4. **跨天去重（Delta 增量规则）**：
   - 生成新日卡前，强制读取 `_meta/state.json` 中同项目最近 2～3 条卡片的 `md_path`。
   - 已记录的旧背景、旧目标、旧概念不重复搬运；新卡只写本次新增进展、推翻/修正的旧判断，以及下一步。

## 3. 配套 MD 固定结构（支持合并对比 + 后续深挖）

每份 `_meta/cards/...md` 必须包含以下四节：

1. **YAML Frontmatter**：`card_id`, `type`, `date`, `iso_week`, `project`, `topic`, `created_at`, `updated_at`, `revision`, `png_path`
2. **`## 卡片大白话要点`**：与 PNG 图各模块编号一一对应，供下次合并 diff 及用户指着图里某点深挖时精准定位。
3. **`## 专业名词与原理展开`**：PNG 图里只写大白话与半句通俗解释；完整专业定义、原理对比、代码/工具细节全部存在本节，作为后续深挖依据。
4. **`## 相关链接与出处`** 与 **`## 合并与修订记录`**：收纳 PNG 无法点击的 URL、GitHub commit、仓库文件路径及每次合并修订摘要。

## 4. 触发与周度顺延提醒状态机

1. **半自动触发铁律**：
   - 严禁未经用户同意私自出卡。
   - 仅在① 用户明确指令，或② AI 识别到重大决策/阶段里程碑/周总结时机并**先征得用户同意**后，才生成与推送卡片。
2. **周总结「按活跃度顺延提醒」（北京时间 UTC+8）**：
   - 窗口起点：每周五 `14:00`（北京时间）。
   - 检查 `_meta/state.json`：
     - 若当前时间 ≥ 本周五 `14:00`，且 `cards` 中存在本周日卡，且 `weekly_reviews[本周]` 不为 `done` / `skipped` → 本轮轻声提醒一次是否出本周总结卡。
     - 若更早某活跃周（如上周）在 `cards` 中有日卡，但 `weekly_reviews[该周]` 不为 `done` / `skipped`（说明周五至周日用户未上线，顺延到了下周活跃时）→ 本轮轻声提醒一次是否补做该周总结卡。
   - 用户同意 → 汇总该周所有日卡的 `_meta/cards/...md` → 出纵向周总结 PNG + MD → `weekly_reviews[该周].status = "done"`。
   - 用户跳过 → `weekly_reviews[该周].status = "skipped"`，不再重复提醒。
