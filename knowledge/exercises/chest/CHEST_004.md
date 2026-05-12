# CHEST_004 · 绳索飞鸟（Cable Flye）

```yaml
id: CHEST_004
name_zh: 绳索飞鸟
name_en: Cable Flye
level: beginner
equipment: [cable_machine]

muscles:
  primary: 胸大肌胸骨头和肋骨头（中下胸）
  secondary: 三角肌前束
  stabilizer: [核心, 肩袖]

torque_angle: long              # 拉伸位张力最高，增肌优势动作
fatigue_type:
  local: very_high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "不建议低于10次" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps效果极佳" }

tempo: "3-1-1-0"                # 强调3秒缓慢离心，拉伸极点停顿1秒

cues:
  - "手肘微弯角度全程锁定，不随动作改变"
  - "想象抱一棵大树，感受胸肌纤维从两侧被强力拉开"
  - "打开（离心）：3秒缓慢对抗绳索，在无痛前提下尽可能向后打开"
  - "收拢（向心）：用胸肌内侧主动夹合，不是手臂用力"
  - "顶部手腕轻微交叉，强化胸肌顶峰收缩感"

errors:
  - error: "肘关节弯曲角度随动作变化（飞鸟变成推胸）"
    consequence: "肱三头肌代偿，胸肌孤立刺激大幅下降"
    fix: "提示'把手肘想象成钩子'，只用胸肌移动"
  - error: "完全伸直手臂"
    consequence: "肱二头肌代偿，关节压力增加"
    fix: "保持手肘始终微屈"
  - error: "身体前倾借力"
    consequence: "失去稳定支点"
    fix: "降低重量，保持躯干直立"

contraindications:
  - { condition: "肩关节前侧不稳定/习惯性脱位", action: "限制打开幅度，或改用CHEST_005" }

variants:
  - name: 俯身绳索飞鸟（Cable Bent Flye）
    difference: "滑轮调低，手臂向上收，更多刺激上胸"
    swap_condition: "需要上胸孤立刺激"
  - name: 反握绳索飞鸟（Underhand Cable Flye）
    difference: "改变肌纤维招募角度，下胸刺激增加"
    swap_condition: "需要变换刺激角度，追求下胸分离感"
  - name: 上斜哑铃飞鸟（Incline Dumbbell Flye）
    difference: "无绳索设备替代，但顶部张力丢失"
    swap_condition: "无绳索设备，目标为上胸"
  - name: 平板哑铃飞鸟（Flat Dumbbell Flye）
    difference: "无绳索时的中下胸飞鸟替代"
    swap_condition: "无绳索设备，目标为中下胸"

progressions: []
regressions: [CHEST_005]
suitable_methods: [straight_sets, drop_sets, myoreps, BFR]

notes:
  - "长度发力动作，与推类复合动作搭配覆盖完整张力曲线"
  - "增肌价值核心在离心拉伸阶段，每组必须强调3秒离心"
  - "系统疲劳极低，适合放在训练日后段"
  - "相比哑铃飞鸟，绳索在顶端保持更高张力，这是绳索的核心优势"
```
