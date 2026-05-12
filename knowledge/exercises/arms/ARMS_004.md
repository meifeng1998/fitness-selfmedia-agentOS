# ARMS_004 · 过头臂屈伸（Overhead Triceps Extension）

```yaml
id: ARMS_004
name_zh: 过头臂屈伸
name_en: Overhead Triceps Extension
level: intermediate
equipment: [cable_machine_or_dumbbell]

muscles:
  primary: 肱三头肌长头（Long Head）
  secondary: [肱三头肌外侧头, 肱三头肌内侧头]
  stabilizer: [核心, 肩袖]

torque_angle: long              # ✅ 手臂举过头顶使长头跨肩关节被完全拉伸，拉伸位张力极高
fatigue_type:
  local: very_high              # 长头在极度拉伸下局部疲劳极高
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-15", rpe: "7-9",  notes: "底部停顿1秒感受长头撕裂感" }
  pump:        { reps: "15-20", rpe: "6-7",  notes: "绳索版Myoreps效果极佳" }

tempo: "3-1-1-0"                # 3秒缓慢离心，底部停顿1秒消除借力，推起

cues:
  - "手肘指向斜前方/正上方，不要过度向两侧打开"
  - "大臂全程固定，只有前臂在运动（肘关节为铰链）"
  - "下放时感受腋下后侧（三头肌长头）被强烈牵拉"
  - "底部停顿1秒，感受长头在极度拉伸下的张力"
  - "推起时用三头肌的力量将前臂推向天花板"

errors:
  - error: "手肘向外撇（打开过大）"
    consequence: "肩关节压力增加，长头拉伸角度改变"
    fix: "手肘保持朝向斜前方，不超过肩宽"
  - error: "底部不下放到最低（缩短ROM）"
    consequence: "丧失长长度发力的核心增肌优势"
    fix: "重量尽可能降至头后最低点获得极限拉伸"
  - error: "大臂随动作前后移动（肩关节借力）"
    consequence: "失去孤立效果，三角肌代偿"
    fix: "大臂固定，只有前臂在运动"

contraindications:
  - { condition: "肩关节灵活性不足（无法将手臂举过头顶）", action: "背对绳索改成斜向上伸展，或改用ARMS_005下压" }
  - { condition: "肘关节肌腱炎急性期", action: "禁用，改用ARMS_005绳索下压（对肘关节更友好）" }

variants:
  - name: 绳索过头臂屈伸（Cable Overhead Triceps Extension）
    difference: "绳索提供全程恒定张力，底部拉伸位也有充分张力；推荐为默认首选"
    swap_condition: "有绳索设备时，优先选择绳索版本"
  - name: 单臂哑铃过头臂屈伸（Single Arm DB Overhead Extension）
    difference: "单侧训练，核心稳定要求更高；可改善左右不平衡"
    swap_condition: "左右三头肌力量不对称时"
  - name: 法式推举（French Press / Lying Triceps Extension）
    difference: "仰卧版本，手臂举过头顶然后向后弯曲；长头拉伸机制相似但角度不同"
    swap_condition: "无绳索/坐姿不舒适时，有平凳时替代"
  - name: 绳索交叉过头伸展（Cable Cross-body Overhead Extension）
    difference: "单臂，绳索从对侧引导，改变拉力角度"
    swap_condition: "需要变换刺激角度，或单侧训练时"

progressions: ["增加重量或减慢离心速度"]
regressions: [ARMS_005]
suitable_methods: [straight_sets, myoreps, pause_reps]

notes:
  - "⭐ 三头肌增肌不可跳过的动作：长头跨肩关节，只有过头位才能完全拉伸"
  - "下压类动作（ARMS_005）主要刺激外/内侧头，无法充分刺激长头"
  - "三头肌体积大部分来自长头，忽略此动作会导致三头肌发展不完整"
  - "推胸/推肩日后安排时需考虑三头肌已有协同疲劳，适当减少组数"
```
