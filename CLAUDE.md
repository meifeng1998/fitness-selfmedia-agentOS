# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个**健身教练自媒体科普**工作台，包含三条主线：

1. **情报搜集系统**：自动从 PubMed、Tavily、RSS 抓取运动科学最新内容，经 LLM 过滤评分后生成每日日报并存入 SQLite
2. **文章创作**：基于参考文章（`.claude/skills/article-writer/reference/`）和统一风格指南，生成科普内容
3. **健身指导系统**：基于 RP 肌肥大理论的训练计划制定与实时指导，包含三 skill 架构（制定/更新/指导）

---

## 关键文件速查

| 文件 | 用途 |
|------|------|
| `intel-goals/focus-topics.md` | 关注的 5 个垂直切片、英文关键词、1–5 分评分标准 |
| `intel-goals/exclude-topics.md` | 需过滤掉的内容类型（6 条，每条两行） |
| `.claude/skills/fitness-intel/SKILL.md` | 情报搜集系统的 Claude Skill，描述完整执行流程 |
| `.claude/skills/fitness-plan/SKILL.md` | **计划制定 Skill** (v2.0)：新用户 onboarding，从零采集信息生成首个计划 |
| `.claude/skills/fitness-replan/SKILL.md` | **计划更新 Skill** (v1.0)：有训练数据的用户开启新中周期，数据驱动决策 |
| `.claude/skills/fitness-coach/SKILL.md` | **训练指导 Skill** (v2.0)：动作指导、当日规划、反馈分析、动态调整 |
| `.claude/scripts/fitness/` | 共享数据层：user_manager, plan_manager, log_manager, progression_analyzer, plan_adjuster, coach_api, coach_cli |
| `user_data/clients/[id]/` | 用户数据存储：profile.md + plans/ + logs/ |
| `.claude/skills/article-writer/reference/writing-style-guide.md` | 写作风格指南（结构、语气、术语、格式） |
| `.claude/skills/article-writer/reference/` | 6 篇已发布参考文章 + writing-style-guide.md |
| `.env` | API Keys（`PUBMED_API_KEY`、`TAVILY_API_KEY`），不提交 |

---

## 输出文件规范

所有生成内容统一写入 `output/` 目录：

| 类型 | 路径 | 命名示例 |
|------|------|----------|
| 情报日报 | `output/reports/YYYY-MM-DD.md` | `output/reports/2026-04-22.md` |
| 科普文章 | `output/articles/YYYY-MM-DD-{slug}.md` | `output/articles/2026-04-22-sarcopenia-prevention.md` |

不要将日报写入项目根目录下的 `reports/`，也不要将文章散落到其他路径。

---

## 情报系统架构

```
[RSS / PubMed ESearch+EFetch / Tavily]
        ↓ 标准化为 {title, abstract, source, url, date}
[LLM 两步处理]
  1. 过滤：对照 exclude-topics.md，返回 YES/NO
  2. 评分：对照 focus-topics.md，返回 {score, slice, summary_cn, reason, keep}
        ↓ score >= 3 的内容
[output/reports/YYYY-MM-DD.md]  ←  按 5/4/3 分分组的 Markdown 日报
[data/intel.db]                 ←  articles + entities + article_entities 三表
```

PubMed 搜索词从 `focus-topics.md` 关键词动态生成，时间过滤统一用 `("2024"[dp]:"2026"[dp])`。

---

## 健身指导系统架构（v2.1 三 Skill 架构）

### Skill 分离设计

```
┌─────────────────────────────────────────────────────────────┐
│                     用户数据层 (user_data/)                    │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ clients/[client_id]/                                  │  │
│  │   ├── profile.md       # 用户档案（共享读写）            │  │
│  │   ├── plans/           # 训练计划历史（plan/replan 写）  │  │
│  │   └── logs/            # 训练日志（fitness-coach 写）    │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
       ┌──────────────────────┼──────────────────────┐
       ▼                      ▼                      ▼
┌─────────────┐      ┌─────────────────┐    ┌─────────────────┐
│fitness-plan │      │ fitness-replan  │    │ fitness-coach   │
│ (新用户)    │      │ (有数据老用户)   │    │ (日常训练指导)   │
├─────────────┤      ├─────────────────┤    ├─────────────────┤
│• 信息采集   │      │• 读取历史日志    │    │• 动作指导       │
│• 首次计划   │      │• 进阶趋势分析    │    │• 当日规划       │
│• 档案建立   │      │• 新周期计划生成  │    │• 反馈分析       │
│             │      │• 教练点评输出    │    │• 动态微调       │
└─────────────┘      └─────────────────┘    └─────────────────┘
       │                      │                      │
       └──────────────────────┴──────────────────────┘
                              ▼
                  ┌───────────────────────┐
                  │  共享数据层           │
                  │  .claude/scripts/fitness/
                  │  • user_manager       │
                  │  • plan_manager       │
                  │  • log_manager        │
                  │  • progression_analyzer
                  │  • plan_adjuster      │
                  │  • coach_api          │
                  │  • coach_cli          │
                  └───────────────────────┘
```

### 数据流向

**计划制定流程 (fitness-plan)**:
```
用户输入 → intake_form → programming_rules → exercise_index → exercises
   ↓
生成计划 → save_plan() → user_data/clients/[id]/plans/plan_YYYYMMDD_WofN.md
   ↓
更新 profile.md 中的 current_plan
```

**训练指导流程 (fitness-coach)**:
```
用户输入 → load_profile() + load_current_plan() + get_recent_logs()
   ↓
服务路由:
  动作指导 → 加载动作卡片 → 输出 cues/errors
  当日规划 → get_today_session_plan() → 含自动计算建议重量
  反馈分析 → analyze_progression() → 判断是否进阶/停滞
  动态调整 → adjust_next_week_plan() → 生成调整后计划
   ↓
训练后 → create_log() → user_data/clients/[id]/logs/YYYY-MM-DD.md
```

### 自动化分析功能

```python
# 进阶分析 (遵循 programming_rules.md Step 5-6)
from progression_analyzer import analyze_exercise_progression

result = analyze_exercise_progression(
    client_id="zhangsan_001",
    exercise_name="上斜哑铃卧推",
    target_reps_min=8,
    target_reps_max=10
)
# 返回: trend, recommendation, weight_change, reason

# DOMS 门控 (Step 5.2)
from progression_analyzer import analyze_doms_impact

doms_result = analyze_doms_impact(client_id, "chest")
# 返回: avg_doms, adjustment (+2/0/-2), reason

# 减载检查 (Step 6.1)
from progression_analyzer import check_deload_triggers

deload = check_deload_triggers(client_id)
# 返回: triggered, trigger_type, deload_type, reason

# 动态计划调整
from plan_adjuster import adjust_next_week_plan

adjustment = adjust_next_week_plan(client_id)
# 返回: adjustments(各部位组数变化), deload_recommended, notes
```

### CLI 工具

```bash
cd .claude/scripts/fitness

# 基础管理
python3 coach_cli.py list-clients
python3 coach_cli.py show-profile zhangsan_001
python3 coach_cli.py list-logs zhangsan_001 -n 10

# 训练指导
python3 coach_cli.py today zhangsan_001                    # 今日训练安排
python3 coach_cli.py analyze-progression zhangsan_001 "深蹲" # 进阶分析
python3 coach_cli.py check-deload zhangsan_001             # 减载检查
python3 coach_cli.py next-week zhangsan_001                # 下周调整建议
```

---

## 写作风格（创作内容时遵循）

风格依据 `.claude/skills/article-writer/reference/writing-style-guide.md`，核心原则：

- **受众**：普通健身爱好者，非专业运动科学学生；科学术语首次出现须立即通俗解释
- **语气**：权威严谨但接地气，可用类比，禁止绝对化表述（需限定词如 "appears to"）
- **证据要求**：所有主张须有研究依据，优先引用 Meta 分析/系统综述（评分 5 分）
- **术语偏好**：`resistance training` 优于 "weight training"；`hypertrophy` 优于 "muscle growth"（学术场景）
- **结构**：提出概念 → 引用研究 → 说明机制 → 指出局限 → 实践建议

参考 `.claude/skills/article-writer/reference/` 中的文章了解已发布内容的实际风格。

---

## 5 个内容垂直切片

详见 `intel-goals/focus-topics.md`，简要如下：

1. **肌肥大与增肌机制**：muscle hypertrophy, mechanical tension, metabolic stress, EIMD, MPS
2. **力量训练方法论**：resistance training, periodization, free weights vs machines, BFR, progressive overload
3. **运动与大众健康**：daily steps, all-cause mortality, sarcopenia, dose-response, HIIT
4. **生活方式对训练的影响**：sleep and recovery, smoking and muscle, alcohol and hypertrophy, creatine
5. **训练认知纠偏**：fitness myths, DOMS, spot reduction, mind-muscle connection
