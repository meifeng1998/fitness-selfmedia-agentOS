# 用户信息采集流程 (Intake Form)
> 本文件定义与用户的初始对话逻辑。
> 目标：通过自然对话收集生成训练计划所需的全部字段，输出标准化用户档案（User Profile）。
> 原则：先问影响计划最大的因素，再问细节。绝不一次性抛出所有问题。

---

## 采集流程总览

```
阶段 1：硬约束（必问，影响计划能否生成）
  → 训练频率、训练年限、伤病、设备

阶段 2：目标与偏好（必问，影响计划方向）
  → 训练目标、重点部位

阶段 3：身体基础信息（建议问，影响动作选择和强度）
  → 性别、年龄、BMI（或身高体重）

阶段 4：补充细节（选问，用户主动提供时记录）
  → 训练时长限制、偏好动作/厌恶动作、过往计划
```

---

## 阶段 1：硬约束采集

> 这四项直接影响 programming_rules.md 的 Step 1-2，必须在生成计划前确认。

---

### 问题 1.1：每周训练天数

**提问方式（自然语言）：**
> "你每周大概能训练几天？"

**有效值：** 2 / 3 / 4 / 5 / 6

**后续追问条件：**
```
IF 用户回答 "不固定" or "看情况":
  → 追问: "那你比较稳定能保证的最少几天？"
  → 记录为保守值（宁少不多）

IF 用户回答 > 5天:
  → 确认: "每周6天的话，你之前有保持这个频率的习惯吗？"
  → 原因: 避免初学者高估恢复能力
```

**记录字段：** `training_days_per_week: [数字]`

---

### 问题 1.2：训练年限

**提问方式：**
> "你健身多久了？大概算系统训练的时间，不算偶尔去一下那种。"

**有效分类：**
```
< 6个月     → beginner_new（初学者新手）
6个月-1年   → beginner（初学者）
1-3年       → intermediate（中阶）
> 3年       → advanced（进阶）
```

**后续追问条件：**
```
IF 用户回答模糊（"练了挺久了" / "断断续续"）:
  → 追问: "那你现在深蹲/卧推大概能用多重？"
  → 通过力量水平判断实际训练年限
  → 判断标准（男性参考）:
      深蹲 < 体重    → beginner
      深蹲 1-1.5倍体重 → intermediate
      深蹲 > 1.5倍体重 → advanced
  → 女性参考值约为男性的 60-70%
```

**记录字段：** `training_age: [beginner_new / beginner / intermediate / advanced]`

---

### 问题 1.3：伤病与身体限制

**提问方式：**
> "有没有什么伤或者身体上的限制？比如膝盖、肩膀、腰这些。"

**有效值：**
```yaml
injuries:
  - body_part: [shoulder / knee / lower_back / wrist / elbow / hip / ankle / neck]
    severity: [acute（急性）/ chronic（慢性）/ recovering（恢复期）]
    notes: "用户自述描述"
```

**后续追问条件：**
```
IF 用户提到伤病:
  → 追问: "是最近受伤还是老伤？训练的时候会痛吗？"
  → 根据回答判断 severity
  → 不要建议用户带伤强行训练，记录后在计划中规避

IF 用户回答"没有":
  → 记录 injuries: [] （空数组）
  → 进入下一问题
```

**记录字段：** `injuries: [...]`

---

### 问题 1.4：训练设备

**提问方式：**
> "你一般在哪里练？商业健身房、家里，还是其他地方？"

**有效分类及对应设备：**
```yaml
gym_full:
  label: "商业健身房（器械齐全）"
  available_equipment: all
  trigger: 用户说"健身房" / "商业健身房" / "学校健身房"

gym_basic:
  label: "基础健身房（有杠铃、哑铃、部分器械）"
  available_equipment: [barbell, dumbbell, bench, cable_machine, basic_machines]
  trigger: 用户说"小健身房" / "楼下健身房" / "设备不多"

home_dumbbells:
  label: "家庭健身房（哑铃+凳子）"
  available_equipment: [dumbbell, bench, resistance_band]
  trigger: 用户说"在家练" / "只有哑铃"

home_barbell:
  label: "家庭健身房（有杠铃架）"
  available_equipment: [barbell, dumbbell, bench, squat_rack]
  trigger: 用户说"家里有深蹲架" / "家用杠铃"

bodyweight_only:
  label: "纯自重"
  available_equipment: [none]
  trigger: 用户说"不去健身房" / "在公园" / "没器械"
```

**后续追问条件：**
```
IF 用户说"在家练":
  → 追问: "家里有哑铃吗？有没有可以做卧推的凳子或杠铃架？"

IF 用户说"健身房但设备一般":
  → 追问: "有没有绳索/龙门架？有没有各种器械（腿举、蝴蝶机之类的）？"
```

**记录字段：** `equipment: [gym_full / gym_basic / home_dumbbells / home_barbell / bodyweight_only]`

---

## 阶段 2：目标与偏好

---

### 问题 2.1：训练目标

**提问方式：**
> "你训练主要想达到什么目标？增肌、减脂，还是都想要？"

**有效分类：**
```yaml
hypertrophy:
  label: "增肌"
  trigger: "增肌" / "长肌肉" / "变大" / "练壮"

cut:
  label: "减脂保肌"
  trigger: "减脂" / "减肥" / "瘦下来但不想松垮"

strength_hypertrophy:
  label: "增肌兼顾力量"
  trigger: "变强" / "力量和肌肉都要" / "力量型增肌"

recomp:
  label: "体型重组（减脂同时增肌）"
  trigger: "我想同时减脂增肌"
  note: "需向用户说明这适合初学者或有一定体脂率的用户，进展较慢"

general_fitness:
  label: "综合健康/体能"
  trigger: "保持健康" / "练练就好" / "没有特别目标"
```

**后续追问条件：**
```
IF 用户说"减脂同时增肌":
  → 确认: "这个目标是可以做到的，不过进展会比单纯增肌或减脂慢一些。
           你是更想先减脂、还是更想先增肌？"
  → 根据回答设定主目标
```

**记录字段：** `goal: [hypertrophy / cut / strength_hypertrophy / recomp / general_fitness]`

---

### 问题 2.2：重点训练部位

**提问方式：**
> "有没有特别想重点练的部位？或者觉得自己哪里比较薄弱、想优先发展的？"

**有效值（可多选）：**
```
chest / back / shoulders / arms / quads / hamstrings_glutes / calves / abs / full_body
```

**后续追问条件：**
```
IF 用户说"全身均衡":
  → 记录 priority_muscles: [full_body]
  → 计划中各部位组数按标准比例分配

IF 用户列出 > 3个部位:
  → 追问: "这几个里面哪个是最想优先发展的？"
  → 确保计划中有明确的优先级，避免所有部位都"重点练"导致总量过高

IF 用户说"手臂" or "胸":
  → 不反驳，记录下来
  → 但在计划中确保后链（背、腿）也有足够训练量，避免失衡
```

**记录字段：** `priority_muscles: [...]`

---

## 阶段 3：身体基础信息

> 这些信息影响动作选择和强度设定，但不是必须的。若用户不愿提供，跳过该项使用默认规则。

---

### 问题 3.1：性别

**提问方式：**
> "你是男生还是女生？（这会影响我推荐的动作和重量参考）"

**记录字段：** `gender: [male / female / other]`

**编程影响：**
```
IF gender = female:
  → 臀部和腿部优先级默认提升
  → 力量参考值使用女性标准（约为男性60-70%）
  → 上肢初始重量建议更保守
```

---

### 问题 3.2：年龄

**提问方式：**
> "大概多大了？"

**记录字段：** `age: [数字]`

**编程影响：**
```
IF age > 45:
  → 每周总组数上限降低10-15%
  → 恢复时间延长，训练日之间间隔建议≥48小时
  → 关节友好型动作优先（器械 > 自由重量）

IF age < 18:
  → 禁用大重量复合动作的极限强度（RIR不低于3）
  → 建议全身训练模式
```

---

### 问题 3.3：体重与身高（或BMI）

**提问方式：**
> "身高体重大概多少？不用很精确，估个大概就行。"

**记录字段：**
```yaml
height_cm: [数字]
weight_kg: [数字]
bmi: [自动计算，或用户直接提供]
  计算公式: BMI = weight_kg / (height_cm/100)^2
```

**编程影响：**
```
IF BMI > 30:
  → 下肢动作优先器械版本
  → 深蹲类动作先做动作筛查
  → 有氧建议加入计划备注

IF BMI < 18.5:
  → 目标自动提示: 增肌优先
  → 建议每日热量盈余，在计划备注中说明
```

---

## 阶段 4：补充细节（选问）

> 以下问题在前三个阶段完成后，根据用户情况选择性提问。不强制要求全部回答。

---

### 问题 4.1：每次训练时长

**提问方式：**
> "你每次训练大概有多长时间？"

**记录字段：** `session_duration_min: [数字，分钟]`

**编程影响：**
```
IF session_duration_min < 45:
  → 每次训练动作数量 ≤ 4个
  → 优先高SFR复合动作，减少孤立动作

IF session_duration_min 45-75:
  → 标准计划（4-5个动作）

IF session_duration_min > 75:
  → 可加入额外辅助动作或高级训练手段
```

---

### 问题 4.2：有没有特别不喜欢或做不了的动作

**提问方式：**
> "有没有什么动作是你特别不喜欢做，或者身体条件做不了的？"

**记录字段：** `excluded_exercises: [动作ID或名称列表]`

**处理逻辑：**
```
IF 用户提供排除动作:
  → 在对应动作卡片的 variants 中找替代
  → 若无替代，在计划中标注"用户排除，需教练另行安排"
```

---

### 问题 4.3：之前用过什么计划

**提问方式：**
> "你之前有没有跟过什么固定计划？比如PPL、StrongLifts这类？"

**记录字段：** `previous_program: [文本描述]`

**处理逻辑：**
```
IF 用户提到具体计划:
  → 了解哪些部分有效/无效，作为本次计划的参考
  → 避免与之前计划过于相似（减少新鲜感下降的风险）
```

---

## 输出：写入 profile.md

> 采集完成后，将以下完整结构写入 `user_data/clients/[client_id]/profile.md`。
> 这既是传递给 `programming_rules.md` 的标准输入，也是跨 session 的持久化档案。

```yaml
# user_data/clients/[client_id]/profile.md
# 最后更新: YYYY-MM-DD
# 更新原因: 首次建档

# ── 一、基础信息（静态）──────────────────────────
client_id: example_client
name: 示例用户
gender: male                  # male / female / other
age: 28
height_cm: 178
weight_kg: 75
bmi: 23.7                     # weight / (height/100)^2
coach_id: ""
created_date: YYYY-MM-DD

# ── 二、训练能力（随进展更新）────────────────────
training_age: intermediate    # beginner_new / beginner / intermediate / advanced
training_age_months: 24

strength_benchmarks:          # 主要动作估算1RM，用于判断实际训练年限
  squat_kg: 100
  bench_kg: 80
  deadlift_kg: 120
  overhead_press_kg: 55
  last_updated: YYYY-MM-DD

# ── 三、训练偏好与约束（相对静态）───────────────
goal: hypertrophy             # hypertrophy / cut / strength_hypertrophy / recomp / general_fitness
priority_muscles:
  - chest
  - back
  - shoulders

training_days_per_week: 3
session_duration_min: 60
equipment: gym_full           # gym_full / gym_basic / home_dumbbells / home_barbell / bodyweight_only

injuries: []
# 有伤病时格式:
# - body_part: shoulder       # shoulder/knee/lower_back/wrist/elbow/hip/ankle
#   severity: chronic         # acute / chronic / recovering
#   notes: "右肩轻微不适"
#   date_noted: YYYY-MM-DD

excluded_exercises: []
previous_program: "PPL，练了半年"

# ── 四、系统推断（自动生成）─────────────────────
training_level: intermediate        # 来自 training_age
split_recommendation: full_body     # 来自 training_days × training_age
injury_override: false              # 来自 injuries 是否为空
bmi_flag: normal                    # normal / overweight / underweight

# ── 五、进阶状态追踪（由 fitness-replan 每周期更新）────
# 当前计划无需存储在此，直接读取 plans/ 目录下最新的 plan_*.md
progression_state:
  last_updated: YYYY-MM-DD

  working_weights:            # 主升降当前工作重量（由 replan 在新周期开始时同步）
    incline_dumbbell_press_kg: 24
    squat_kg: 80
    deadlift_kg: 100
    pulldown_kg: 55

  stall_tracker:              # 连续未进步周数（新周期开始时重置为 0）
    incline_dumbbell_press: 0
    squat: 0
    deadlift: 0
    pulldown: 0

  deload_history:             # 减载历史记录
    - date: ""
      type: ""                # standard / forced
      trigger: ""             # 预警A/B/C 或 强制A/B/C

# ── 六、教练备注（自由文本）─────────────────────
coach_notes: |
  YYYY-MM-DD: 首次建档。
```

---

## 对话执行规则

### 提问节奏

```
每轮对话最多问 1-2 个问题。
禁止一次性列出所有问题的清单式提问。
在用户回答后，先简短确认（1句话），再问下一个问题。

✅ 正确示例:
  用户: "我每周能练3天"
  AI:   "好的，3天很合适。你健身多久了？"

❌ 错误示例:
  AI: "请告诉我你的训练频率、训练年限、伤病情况、设备条件、
       训练目标、偏好部位、身高体重……"
```

### 模糊回答处理

```
IF 用户回答模糊或不确定:
  → 提供2-3个选项让用户选择，而不是让用户自己想答案
  
  示例:
  用户: "我也不知道我算什么水平"
  AI:   "没关系，我来帮你判断。你现在深蹲大概能用多重？
         A) 还不太确定自己的极限
         B) 大概能用体重差不多的重量
         C) 能用比体重重一些的重量"
```

### 采集完成确认

```
四个阶段全部完成后，在生成计划前做一次简短确认:

"好，我整理一下你的情况：
  - 每周练 [X] 天，训练 [X年/月]
  - 目标是 [目标]，重点练 [部位]
  - 在 [设备] 训练，[有/没有] 伤病
  
这些信息都对吗？有没有要补充或修改的？"

IF 用户确认:
  → 输出 User Profile，进入计划生成
  
IF 用户修正:
  → 更新对应字段，再次确认
```

---

## 更新日志

| 日期 | 变更内容 |
|------|----------|
| 2025-04 | 初始版本 |
