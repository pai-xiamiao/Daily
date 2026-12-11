---
card_id: "daily:2026-12-10:AI_Professor:方向复盘"
type: "daily"
date: "2026-12-10"
iso_week: "2026-W50"
project: "AI_Professor"
topic: "方向复盘"
created_at: "2026-12-10T18:27:00+08:00"
updated_at: "2026-12-11T11:48:00+08:00"
revision: 2
png_path: "2026/12/10/1827-AI_Professor-方向复盘.png"
---

# 2026-12-10 18:27｜AI_Professor · 方向复盘（后台元数据与深挖依据）

> 本文件供 AI 合并更新、跨天去重以及后续应用户要求对卡片某条大白话进行技术深挖时使用。

## 卡片大白话要点（与 PNG 板块 01–04 一一对应）

### 01 为什么废掉旧计划？
- 核心目标明确：**最晚 2027 年 5～6 月涨薪跳槽**，只投入符合 AI 时代趋势的高杠杆能力，放弃低 ROI 的过时前端深挖、传统面试八股和公司私有黑盒组件细节。
- 旧计划（`AI_Professor` 总计划 v2.3，11/23–12/28 Python/FastAPI/LangGraph 重型三期课表）过于繁重、文档摩擦高，半个月仅完成 I01/I02，未能产生真实市场正反馈。
- 新做事底层逻辑（用户确立的「通用做事操作系统」三原则）：
  1. 先找真正的问题（把精力花在最大杠杆上）；
  2. 把复杂问题拆成可验证的小闭环（反馈比计划重要）；
  3. 建立低摩擦系统，而不是依赖意志力。

### 02 怎么边投边学？（半年三波闭环）
- **四步循环**：① 看真实目标岗位 JD → ② 搭够进面试的最小骨架并改出简历 → ③ 先投非 dream company 练手岗拿真实面试反馈 → ④ 面挂哪里就只定向补那 2～3 个短板，升级后再投再面。
- **半年三波节奏**：
  - 第 1 轮（12 月–1 月中）：借公司 12/11 课补后端与 AI 骨架 + 改出 v1 简历 → 首轮探路投递；
  - 第 2 轮（1 月下–3 月）：按首轮面经补洞 + 落地 2 个互补作品 → 春招实战；
  - 第 3 轮（4 月–6 月）：冲刺目标高薪岗 + 模拟深挖追问与谈薪比 Offer → 稳妥跳槽。

### 03 项目怎么省时间？（你拍板，AI 干苦力）
- **人负责（高杠杆 & 防面试穿帮底线）**：参考优秀开源项目做设计与技术选型 → 盯紧最小可跑版本（MVP）→ 刻意留下 2～3 组真实踩坑/调优/排错对比数据当面试弹药 → 模拟面试把架构取舍和故障排查讲顺。
- **编程智能体负责（重体力）**：绝大部分业务编码、外围功能扩展、自动化测试编写与执行、实验数据采集。
- **2 个互补作品组合**：
  - 项目 1（企业业务向，覆盖 80% 主流 AI 全栈 JD）：前后端闭环 + RAG 知识库检索与评测 + 可控审批/工具 Agent；
  - 项目 2（兴趣与区分度向）：多 Agent 协作完成真实有趣的自动化任务。

### 04 顺手搞懂的 3 个大白话
1. **公司 12/11 课程听课降噪**：带着面试官视角听线上课，重点吸收「前端转后端的 12 个常识」与 AI 平台整体架构，不死背 70+ 公司私有 Starter。
2. **Harness 与 AAC 的关系**：Harness（缰绳）是用外部工具和规则约束大模型的底座框架；公司 PPT 里的 `HarnessAgent` 是通用工作台，AAC 是装在上面的后端交付流水线规矩。
3. **查代码 Bug 与 Colab 显卡额度**：普通业务不做重型数学定理证明，用“属性测试”配合静态分析与变异反证性价比最高；属性测试吃 CPU（本机 1 秒跑完），Google AI Pro 的 Colab GPU/TPU 额度留给开源大模型推理、文档 OCR/解析和向量检索最划算。

---

## 专业名词与原理展开（后续深挖依据）

### 1. AAC 开发工艺（来自 12/11 公司预习资料 `aac-guide.md` + 5 个 Skill）
- **定位**：面向 Java 21 + Spring Boot + MyBatis-Plus + Maven 的 Spec 驱动 AI 辅助后端交付流程。
- **五阶段主链与 5 个配套 Skill**：
  - `S0 初始化`：构建基线、统一响应信封、`ArchUnit` 架构分层测试、`constitution.md` 宪法与 `constitution-map.json` 评审档案（条款分 `T` 静态/`A` 结构/`L` 语义/`M` 人工四类）。
  - `S1 设计`（`aac-plan-spec`）：先写可判定验收标准（AC），再写接口、库表、类与流程、不做/未决 → `spec.md`。
  - `S2 测试设计`（`aac-test-plan`）：写代码前把 AC 转成双向追溯集成测试计划 `test.md` + `qa/cases.json`（建唯一索引必配并发用例），经人确认后锁定。
  - `S3 实现与独立验收`（`aac-impl-code` → `aac-it-review`）：写代码 + 单测 `*Test` + 集成测试 `*IT` + 落地清单 + Tier-1 可复算证据（带 SQL/args/result）；由只读独立门禁 `aac-it-review` 执行对账、抽样与**反证**（故意改坏一行代码看断言是否变红）。
  - `S4 审查`（`aac-code-review`）：跑 Checkstyle / PMD / SpotBugs / ArchUnit 四件套 + `L` 类语义审读，输出 `PASS / FAIL / BLOCKED`，区分真缺陷 vs 规则误判。
- **最值得吸收的跨语言通用部分**：`aac-guide.md §2`（前端转后端 12 项常识：Controller/Service/Mapper 分层、信封与 HTTP 状态码 vs 业务 `reasonCode`、逻辑删除配合部分唯一索引 `WHERE is_deleted = false`、事务与 `rollbackFor`、单测 vs 集成测试、覆盖率）。

### 2. 赞同 AI 基座 2.0 & Harness vs AAC
- **赞同 AI 基座 2.0（`02-赞同AI基座介绍-基础和架构.pptx`，31 页）**：定位为企业级 Agent 运行时，兼容旧 Spring AI 层并新增 **AgentScope 2** 执行内核；三类形态为 `Spring AI Agent`（存量）、`ReActAgent`（固定流程，注意非线程安全、每请求新建关闭）、`HarnessAgent`（带 workspace、文件/Shell 沙箱、`AGENTS.md`、`skills/`、写文件默认 `ASK` 人工确认的长任务）。
- **核心能力域**：HITL 人机协同（`ASK` → `PERMISSION_ASKING` → `resumeConfirm`）、四类模型统一 `modelId` 与声明式配置中心、YAML 热更新提示词、三层记忆（短期 + 自动压缩 + L0–L3 长期记忆流水线）、三级 AI 安全护盾（DFA → 向量 → Qwen3Guard/SingGuard）、Token 限额、MCP 按组发现、SKILL 技能包、A2A 多智能体、Docker/OpenSandbox 沙箱、可观测（Langfuse OTLP / Prometheus / AGUI）。
- **广义 Harness 概念**：用确定性工具、状态机、沙箱和验证门禁约束概率性大模型的外部框架。`HarnessAgent` 是通用执行工作台层，AAC 是跑在工作台之上的软件工程交付流程层 Harness。

### 3. 形式化验证 vs 普通测试 vs 属性测试（Property-Based Testing）
- **普通测试（Example-Based）**：挑若干具体输入试跑，只能证明测过的例子没错，难覆盖海量边界和并发交错。
- **形式化验证（Formal Verification）**：将逻辑翻译为数学公式或状态空间，由求解器穷举或证明。
  - 工程轻量档：强类型 + 数据库硬约束（`UNIQUE`/`CHECK`）+ 静态分析（`CodeQL`/`Semgrep`/`SpotBugs`）+ 架构测试（`ArchUnit`）+ **属性测试** + **变异测试**（`mutmut`/`PIT`/`Stryker`，自动改坏代码验证测试有效性）。
  - 模型检测档：**TLA+ / Alloy**——面向抽象设计模型（不直接读业务源码），适合用 AI 写规格后跑 TLC 穷举百万级并发状态找死锁/竞态反例。
  - 全代码定理证明档：**Lean 4 / Coq / Dafny**——维护成本极高，一般仅用于内核、密码学、航天，不适合普通 Web/AI 业务。
- **属性测试机制**：不写死具体输入，而是声明恒成立不变量（Property），由库（TypeScript `fast-check`、Python `Hypothesis`）自动随机生成几百上千组极端输入轰炸代码；一旦失败触发 **自动缩例（Shrinking）**，裁剪出最小复现用例（如 JS `Array.sort()` 暴露 `[10, 2]`）。

### 4. CPU vs GPU/TPU 算力边界（Google AI Pro / Colab 额度）
- 属性测试与 TLA+ 搜索属于高频分支判断、内存状态跳转与代码执行，是 **CPU + 内存密集型**任务；普通属性测试在本地 CPU 仅需 0.1～2 秒，开 Colab GPU/TPU 时 GPU 利用率为 0%，白烧额度且无加速。
- GPU/TPU 擅长大规模并行矩阵运算，Colab Pro 额度高价值用法：跑开源 LLM 推理（`vLLM` + Qwen）、本地 Embedding/Rerank 做 RAG 评测、复杂 PDF/OCR/ASR 多模态解析、轻量 LoRA 微调体验。

---

## 相关链接与出处

- `AI_Professor` 仓库：https://github.com/pai-xiamiao/AI_Professor
- 12/11 预习资料与解析提交：`30714e4` — https://github.com/pai-xiamiao/AI_Professor/commit/30714e4
  - 原始资料目录：`公司资料/AAC-预习资料-1211/`
  - 解析文档：`公司资料/AAC-预习资料-1211_材料解析.md`
- 关联项目下一步：待用户确认正式替换 `学习计划/总计划.md`（v2.3）并提供个人底盘/脱敏简历，拉取首批真实目标 JD 启动第 1 轮求职闭环。

---

## 合并与修订记录

- **rev 1（2026-12-10 18:27）**：首次生成方向复盘卡片与文字记录并推送至 `Daily`。
- **rev 2（2026-12-11 11:48）**：按用户确立的 `daily-card` 规则重组仓库——将 `.md` 迁移至沉底后台 `_meta/cards/` 并补充专业名词展开与完整出处；重绘 PNG 为零心智负担的纵向大白话长图。
