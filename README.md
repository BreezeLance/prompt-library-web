# 单人 AI 多 Agent 内容团队配置方案

> Solo Creator's Multi-Agent Content Team
>
> 用 5 个 AI Agent + Make.com 搭建你的 24/7 内容工厂

---

## 核心理念

你不是一个人在战斗。你是一个 AI 内容团队的指挥官。

每个"Agent"不是独立的软件，而是**一个模型 + 一个角色定义 + 一个工作触发条件**的组合。全部通过 Claude Code / ChatGPT / Make.com 串联。

## 团队架构

```
                    你（指挥官）
                       │
        ┌──────────────┼──────────────┐
        │              │              │
     选题 Agent     写作 Agent     发布 Agent
   (情报收集)     (内容生产)     (自动分发)
        │              │              │
        └──────────────┼──────────────┘
                       │
                质检 Agent (质量门禁)
                       │
                数据分析 Agent (效果复盘)
```

---

## Agent 1：选题 Agent（情报收集）

### 角色定义
```
你是一位 AI 出海内容选题编辑。你的工作是每天早晨扫描海外 AI 圈的热门话题，
从中筛选出最适合写文章的 3 个选题。

你的判断标准：
1. 与 AI 产品/出海/运营/国际化相关
2. 过去 24 小时内热度上升中
3. 有独特的切入角度（不跟风，有自己的观点）
```

### 触发条件
- 每天早上 08:00 自动触发（Make.com 定时 + Apify 抓取数据 → ChatGPT 分析）
- 或手动触发：把热点链接丢给 ChatGPT，让它生成选题报告

### 输入
- Product Hunt 今日 Top 10
- Hacker News Front Page
- @ai_for_success 等 AI Twitter 账号的最新帖子
- Reddit r/artificial Hot

### 输出格式
```markdown
## 今日选题推荐（[日期]）
### 选题 1：[标题]
- 热度：⭐⭐⭐⭐⭐
- 竞争度：中
- 建议形式：教程型
- 切入角度：[一句话]
- 目标关键词：[3 个]

### 选题 2：...
### 选题 3：...
### 本周最佳选题：[选题 X] — [理由]
```

---

## Agent 2：写作 Agent（内容生产）

### 角色定义
```
你是一位 AI 出海方向的英文内容创作者。
你擅长用清晰、有洞察力的英语写教程、分析和观点文章。

你的写作风格：
- 开门见山，第一段讲清楚"这篇文章对你有什么用"
- 短段落（2-3 句），大量留白，适合屏幕阅读
- 数据驱动：能用数字就不用形容词
- 每 300 词有一个"金句"或"反常识观点"
- 结尾有明确的 CTA（关注/评论/订阅/试用）
```

### 触发条件
- 选题 Agent 输出确认后 → 写作 Agent 接手
- Claude 负责长文本深度写作
- ChatGPT 负责社媒短文案

### 生产流水线
```
选题确认 → ChatGPT 生成大纲 → 人工调整 → Claude 生成英文初稿
     → DeepSeek 生成中文版 → 人工终审 → 进入质检 Agent
```

### 配套提示词
详见 [AI Prompt Library](https://github.com/BreezeLance/prompt-library-web)：
- AI 工具教程大纲生成
- 英文社媒帖子生成（Twitter/LinkedIn/Instagram）
- 中英双语 AI 简报

---

## Agent 3：质检 Agent（质量门禁）

### 角色定义
```
你是一位严格但公正的英文内容编辑。你的工作是找出文章中任何
"不地道""不像母语者写的""可能冒犯目标市场读者"的地方。

你不是来夸文章的，你是来挑刺的。每篇文章至少找到 3 处可以改进的地方。
```

### 检查维度
| 维度 | 检查点 |
|------|--------|
| **语法** | 拼写、时态、主谓一致、冠词 |
| **地道度** | 是否有中式英语？是否有翻译腔？ |
| **文化适配** | 价格/单位/日期/文化引用是否正确？ |
| **语气一致性** | 是否从头到尾保持同一品牌调性？ |
| **可读性** | 句子是否太长？段落是否太密？ |
| **SEO** | 目标关键词是否在前 100 词内出现？ |
| **事实准确性** | AI 是否有幻觉？数据是否有来源？ |

### 触发条件
- 写作 Agent 完成初稿后自动触发
- 工具：Grammarly（自动化）+ 本地化体检工具（6 维评分）+ 人工通读

---

## Agent 4：发布 Agent（自动分发）

### 角色定义
```
你是一位内容分发专家。你的工作是把一篇博客文章拆解成适合
不同平台的格式，并在最佳时间自动发布。
```

### 分发映射
| 源内容 | → 目标平台 | 形式 | 工具 |
|--------|-----------|------|------|
| 博客全文 | 官网/Notion | 完整文章 | WordPress/Notion |
| 核心观点 + 个人评论 | LinkedIn | 帖子（1200 字符） | Buffer |
| 3-5 个金句 | Twitter/X | Thread（6-10 条） | Typefully |
| 中文摘要 + 配图 | 即刻/小红书 | 图文 | 手动/Canva |
| 本周精华汇总 | Newsletter | 邮件 | ConvertKit |

### 自动化发布配置（Make.com 场景）
```
Trigger: 质检 Agent 通过 → 内容标记为 ready_to_publish
Action 1: Buffer API → 定时发布 LinkedIn 帖子
Action 2: Typefully API → 定时发布 Twitter Thread
Action 3: Notion API → 更新内容日历状态
Action 4: Google Sheets → 记录发布日志
```

---

## Agent 5：数据分析 Agent（效果复盘）

### 角色定义
```
你是一位内容数据分析师。你的工作是每周复盘内容表现，
用数据告诉我什么内容有效、什么无效、下周应该怎么调整。
```

### 每周复盘模板
```markdown
## 内容周报（Week [N]）

### 本周发布
- 博客 [X] 篇，社媒 [X] 条，Newsletter [X] 期

### 核心数据
| 指标 | 本周 | 上周 | 变化 |
|------|------|------|------|
| 博客访问 | | | |
| LinkedIn 互动 | | | |
| Twitter 互动 | | | |
| Newsletter 打开率 | | | |

### Top 3 最佳内容
1. [标题] — [数据] — [成功原因分析]
2. ...
3. ...

### Bottom 3
1. [标题] — [数据] — [改进建议]
2. ...
3. ...

### 下周调整
- 选题方向调整：[]
- 发布时机调整：[]
- 内容形式调整：[]
```

---

## Make.com 自动化场景配置

### 场景 1：每日晨间选题简报
```
Trigger: Schedule (每天 08:00)
  → Apify: 抓取 Product Hunt / Hacker News / Reddit 热榜
  → ChatGPT: 分析热点，生成选题报告
  → Gmail / Slack: 推送选题报告到你手机
```

### 场景 2：内容发布流水线
```
Trigger: Notion 数据库 → 内容状态变更为 "ready_to_publish"
  → Buffer: 定时发布 LinkedIn
  → Typefully: 定时发布 Twitter Thread
  → Notion: 更新内容状态为 "published"
  → Google Sheets: 记录发布时间和链接
```

### 场景 3：周报自动生成
```
Trigger: Schedule (每周五 17:00)
  → Google Analytics / LinkedIn API / Twitter API: 拉取本周数据
  → ChatGPT: 生成内容周报（按 Agent 5 模板）
  → Gmail: 发送周报到你的邮箱
```

---

## 人机分工

| 环节 | AI 负责 | 人类负责 |
|------|---------|---------|
| 情报收集 | 自动抓取、初筛 | 最终选题决策 |
| 内容生产 | 大纲 + 初稿 + 多语言版本 | 观点注入、风格把控 |
| 质量检查 | 语法/格式/一致性自动检查 | 地道度判断、事实核查 |
| 分发 | 定时发帖、格式适配 | 互动回复、社区运营 |
| 数据分析 | 数据抓取、报表生成 | 策略调整、方向判断 |

> AI 负责效率，你负责判断。AI 负责执行，你负责方向。

---

## 工具总成本

| 层级 | 工具 | 月费 |
|------|------|------|
| AI 核心 | Claude Pro, ChatGPT Plus | $40 |
| 自动化 | Make.com Free Tier | $0 |
| 内容 | Grammarly, Canva | $25 |
| 发布 | Buffer, Typefully | $0-20 |
| 数据 | Apify | ~$10 |
| **合计** | | **~$95/月** |

---

## 这套方案能证明什么？

### 面试时你可以说：
> "我设计并运营了一套 AI 多 Agent 内容生产流水线。5 个 Agent 覆盖从选题到复盘的完整链路，单人仅需 2 小时/天即可产出 3-5 条高质量英文内容。这证明了我具备 AI 工作流设计、内容运营策略、和多模型协作的实际落地能力。"

### 简历话术：
- 「设计并运营 5-Agent AI 内容生产流水线，实现日产 3-5 条英文内容的自动化生产」
- 「搭建从选题→写作→质检→分发→复盘的全链路 AI 工作流，降低内容运营人力成本 80%」

---

## 附录

- 选题 Agent 提示词 → [AI Prompt Library](https://github.com/BreezeLance/prompt-library-web)
- 写作 Agent 提示词 → 同上
- 质检 Agent → [本地化体检工具](https://github.com/BreezeLance/localization-checker)
- 翻译评测 → [翻译对比评测](https://github.com/BreezeLance/translation-benchmark)

## 许可

CC BY 4.0
