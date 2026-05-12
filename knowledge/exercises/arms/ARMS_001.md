# ARMS_001 · EZ杆弯举（EZ Bar Curl）

```yaml
id: ARMS_001
name_zh: EZ杆弯举
name_en: EZ Bar Curl / Barbell Curl
level: beginner
equipment: [ez_bar_or_barbell]

muscles:
  primary: 肱二头肌整体
  secondary: [肱肌, 肱桡肌, 前臂屈肌]
  stabilizer: 核心（轻度）

torque_angle: mid_to_long       # 中段力矩最大，底部完全伸直时拉伸充分
fatigue_type:
  local: high
  systemic: very_low
  axial_load: none

rep_ranges:
  strength:    { reps: "5-8",   rpe: "8-9",  notes: "较少用于纯力量" }
  hypertrophy: { reps: "8-12",  rpe: "7-9",  notes: "主要增肌区间" }
  pump:        { reps: "12-20", rpe: "6-7",  notes: "Myoreps效果好" }

tempo: "2-0-1-1"                # 2秒控制离心，底部完全伸直，爆发向心，顶峰停顿1秒

cues:
  - "大臂紧贴身体两侧，全程不要让肱骨前移"
  - "底部手臂完全伸直，感受肱二头肌充分拉伸"
  - "向心：想象手肘是固定铰链，只用二头肌将前臂向上卷"
  - "顶部不要把手肘抬高（肩膀代偿），停顿1秒感受顶峰收缩"
  - "躯干全程静止，绝对不用腰部/臀部摇摆借力"

errors:
  - error: "躯干前后摇晃（顶胯借力）"
    consequence: "有效刺激大幅下降，腰椎压力增加"
    fix: "降低重量，站姿核心收紧，每次都是干净次数"
  - error: "底部不完全伸直（缩短ROM）"
    consequence: "拉伸刺激不足，丧失中长长度发力优势"
    fix: "每次底部完全伸直，感受二头肌被充分拉长"
  - error: "手肘向前抬高（肩屈曲）"
    consequence: "三角肌前束代偿，二头肌孤立性下降"
    fix: "大臂钉死在体侧，只有前臂在运动"

contraindications:
  - { condition: "直杆导致手腕/肘外侧疼痛", action: "切换至EZ曲杆（减少尺偏压力）或哑铃版本" }
  - { condition: "网球肘急性期", action: "禁用，改用ARMS_006锤式弯举（中立握减少肘部扭矩）" }

variants:
  - name: 交替哑铃弯举（Alternating Dumbbell Curl）
    difference: "单侧交替，允许旋后动作强化二头肌收缩感；重量略低但控制更精准"
    swap_condition: "需要更强旋后感受，或左右不平衡时"
  - name: 双臂哑铃弯举（Bilateral Dumbbell Curl）
    difference: "双手同时，活动幅度自由，腕关节压力低于直杆"
    swap_condition: "无EZ杆/杠铃，或腕关节有不适时"
  - name: 绳索EZ杆弯举（Cable EZ Bar Curl）
    difference: "绳索提供全程恒定张力，底部拉伸位也有张力"
    swap_condition: "需要更均匀的阻力曲线，或训练结尾积累代谢压力时"

progressions: ["负重弯举", "绳索版增加底部张力"]
regressions: [ARMS_003]
suitable_methods: [straight_sets, myoreps, pause_reps]

notes:
  - "肱二头肌增肌的首选负荷动作，可承载最大绝对重量"
  - "背部拉日已消耗肱二头肌，当日安排组数相应减少2-3组"
  - "系统疲劳极低，可安排在任何训练日，不影响其他大肌群"
  - "EZ杆版比直杆版对腕关节更友好，推荐作为默认首选"
```
