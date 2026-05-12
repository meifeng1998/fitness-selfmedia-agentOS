# user_data/ · 持久化存储说明

本目录存储 fitness-coach skill 的用户数据，包括档案、训练计划和训练日志。

---

## 文件夹结构

```
user_data/
├── README.md                        ← 本文件
│
└── clients/
    └── [client_id]/                 ← 每个用户独立文件夹
        ├── profile.md               ← 用户档案（静态+动态信息）
        │
        ├── plans/                   ← 训练计划历史
        │   ├── plan_20250422_1of4.md
        │   ├── plan_20250422_2of4.md
        │   └── ...
        │
        └── logs/                    ← 每次训练日志
            ├── 2025-04-20.md
            ├── 2025-04-22.md
            └── ...
```

---

## 文件夹命名规范

```
client_id 格式: [姓名拼音]_[三位编号]
示例:
  zhangsan_001/
  lisi_002/
  wangwu_003/
```

> 编号由系统自动分配，确保唯一性。

---

## 数据管理脚本

所有数据操作通过以下 Python 模块完成：

```bash
cd .claude/skills/fitness-coach/scripts

# 用户管理
python -c "from user_manager import *; get_or_create_client('张三')"

# 计划管理
python -c "from plan_manager import *; save_plan('zhangsan_001', plan_content)"

# 日志管理
python -c "from log_manager import *; create_log('zhangsan_001', '2025-04-22')"

# CLI 工具
python coach_cli.py list-clients
python coach_cli.py show-profile zhangsan_001
python coach_cli.py list-plans zhangsan_001
python coach_cli.py list-logs zhangsan_001 -n 10
```

详见: `.claude/skills/fitness-coach/SKILL.md` > 数据持久化章节

---

## 读取规则（供 SKILL.md 引用）

### MODE A（制定计划）

```
1. 询问用户姓名，检查 clients/[client_id]/profile.md 是否存在
   → 存在: 读取已有档案，询问是否有变化
   → 不存在: 执行完整 intake_form 流程，完成后自动写入 profile.md

2. 生成计划后，自动保存到 clients/[client_id]/plans/plan_YYYYMMDD_WofN.md
```

### MODE B（训练指导）

```
1. 询问用户ID，加载 profile.md（必须）
2. 加载当前生效的计划（plans/ 目录下最新的 active 计划）
3. 读取最近 3 次 logs/（用于进阶判断）
4. 当日训练结束后，自动写入新的 logs/YYYY-MM-DD.md
```

---

## 写入规则

### profile.md 何时更新

| 触发条件 | 更新内容 |
|---------|---------|
| intake 信息变化 | 基础信息、训练能力 |
| 新中周期开始 | current_plan 区块 |
| 训练年限升级 | training_age, training_level |
| 力量水平变化 | strength_benchmarks |
| 进阶状态变化 | progression_state, stall_tracker |

### plans/ 何时写入

| 触发条件 | 文件名示例 |
|---------|-----------|
| 生成新计划 | `plan_20250422_1of4.md` |
| 新周期开始 | `plan_20250422_1of4.md` |
| 计划调整（如减载后） | `plan_20250520_1of4.md` |

### logs/ 何时写入

| 触发条件 | 文件名示例 |
|---------|-----------|
| 每次训练结束后 | `2025-04-22.md` |
| 由教练或用户填写当日日志 | `2025-04-22.md` |

> 文件名固定为训练日期：`YYYY-MM-DD.md`，同一天多次训练在同一文件中追加。

---

## 数据格式

### profile.md

YAML 格式，包含以下区块：
- 基础信息（静态）
- 训练能力（随进展更新）
- 训练偏好与约束（相对静态）
- 系统推断（自动生成）
- 当前训练计划（每新周期更新）
- 进阶状态追踪（每周更新）
- 教练备注（自由文本）

详见: `knowledge/intake_form.md` 末尾的输出示例

### plans/*.md

Markdown 格式，包含 frontmatter 元信息：

```yaml
---
plan_id: plan_20250422_1of4
client_id: zhangsan_001
plan_name: 张三 增肌计划 · 第1中周期
created_date: 2025-04-22
split_type: full_body
cycle_week: 1
cycle_total: 4
status: active  # active / archived
---
```

### logs/*.md

YAML 格式，包含以下区块：
- pre_session: 训练前状态
- exercises: 动作记录
- post_session: 训练后评估
- progression_check: 进阶判断
- next_session_notes: 下次训练建议

详见: `knowledge/plan_output.md` 末尾的日志模板

---

## 备份建议

```bash
# 手动备份
cp -r user_data/clients user_data/clients_backup_$(date +%Y%m%d)

# 或使用 git
git add user_data/clients/
git commit -m "更新用户数据"
```

---

## 注意事项

1. **不要手动修改** `client_id` 文件夹名称，会导致数据关联丢失
2. **profile.md** 是核心文件，删除后需要重新执行 intake 流程
3. **plans/** 中的计划可以归档（status: archived），但不建议删除
4. **logs/** 是训练历史的重要记录，建议永久保留
