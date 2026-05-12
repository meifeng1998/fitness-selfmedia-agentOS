# ARMS_007 · 碎颅式（Skullcrusher）

```yaml
id: ARMS_007
name_zh: 碎颅式
name_en: Skullcrusher / Lying Triceps Extension
level: intermediate
equipment: [barbell_or_ez_bar_or_dumbbell, flat_bench]

muscles:
  primary: 肱三头肌整体（外侧头、长头、内侧头）
  secondary: 无
  stabilizer: [核心, 肩袖（轻度）]

torque_angle: mid_to_long       # 大臂后倾时长头有一定拉伸，全程张力较高
fatigue_type:
  local: high
  systemic: low
  axial_load: none
  joint_stress: medium_high     # ⚠️ 随重量增加，肘关节/肌腱压力显著上升

rep_ranges:
  strength:    { reps: "6-10",  rpe: "8-9",  notes: "自由重量版适合力量发展" }
  hypertrophy: { reps: "8-15",  rpe: "7-9",  notes: "控制技术，不追求极限重量" }

tempo: "2-0-1-0"                # 控制离心下放，爆发推起，不在底部停顿

cues:
  - "大臂不完全垂直于地面，略向头顶后方倾斜（保持三头肌持续张力）"
  - "将杠铃/哑铃下放至额头或头顶后方（不是鼻尖）"
  - "全程大臂方向固定，只有前臂在运动"
  - "底部不要完全放松（肌腱压力）"
  - "顶部手肘微屈不完全锁定，维持张力"

errors:
  - error: "大臂向前移动（变成窄距卧推）"
    consequence: "胸肌代偿，三头肌孤立性下降"
    fix: "大臂固定，检查大臂方向"
  - error: "手肘向外翻（外八）"
    consequence: "肘关节外侧压力增加"
    fix: "手肘保持朝向正上方/斜前方"
  - error: "使用过大重量失去控制"
    consequence: "关节受伤风险极高（头部安全风险）"
    fix: "宁可轻一点，每次干净次数"

contraindications:
  - { condition: "肘关节肌腱炎（任何程度）", action: "绝对禁用，改用ARMS_004绳索过头伸展或ARMS_005下压" }
  - { condition: "使用Myoreps", action: "禁止：力竭时重量控制不稳，有砸头风险" }

variants:
  - name: 下斜碎颅式（Decline Skullcrusher）
    difference: "下斜凳执行，大臂向上倾斜，顶部张力更高；许多人肘关节感受更好"
    swap_condition: "平板版肘关节不适，或需要增加顶部张力时"
  - name: 哑铃碎颅式（Dumbbell Skullcrusher）
    difference: "双手独立，腕关节可自由旋转，关节压力更低"
    swap_condition: "直杆导致腕关节或肘关节不适时"
  - name: JM推举（JM Press）
    difference: "结合碎颅式和窄距卧推，手肘向前移动，可承载更大重量；三头肌整体刺激极强"
    swap_condition: "进阶用户追求更大绝对重量的三头肌训练时"
  - name: 双杠臂屈伸（Dips）
    difference: "自重/负重，系统疲劳中等；三头肌和胸大肌下部都有参与"
    swap_condition: "无器械时的三头肌复合动作替代"

progressions: ["JM推举（进阶版本）"]
regressions: [ARMS_004, ARMS_005]
suitable_methods: [straight_sets]

notes:
  - "⚠️ 三头肌最具争议的动作之一：刺激强但肘关节压力随重量显著上升"
  - "绝对禁止Myoreps：力竭后重量失控有头部安全风险"
  - "有任何肘部不适的客户直接替换为ARMS_004或ARMS_005，刺激效果相当"
  - "EZ杆版比直杆版对腕/肘关节更友好，推荐作为默认首选"
```
