# ARMS_005 · 绳索三头肌下压（Cable Triceps Pushdown）

```yaml
id: ARMS_005
name_zh: 绳索三头肌下压
name_en: Cable Triceps Pushdown
level: beginner
equipment: [cable_machine, rope_or_bar_attachment]

muscles:
  primary: [肱三头肌外侧头, 肱三头肌内侧头]
  secondary: 肱三头肌长头（轻度）
  stabilizer: [核心, 肩袖（轻度）]

torque_angle: short_to_mid      # 顶部伸肘收缩位张力最大
fatigue_type:
  local: very_high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "感受外侧头顶峰收缩" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps代谢压力极高" }

tempo: "2-0-1-1"                # 控制离心，底部完全锁死手肘停顿1秒

cues:
  - "身体微微前倾，大臂夹紧肋骨两侧全程不动"
  - "绳索版：底部将绳索向两侧外方'撕开'，感受外侧头最大收缩"
  - "底部完全锁死手肘，停顿1秒感受三头肌顶峰收缩"
  - "顶部允许把手举至胸部高度，感受中等拉伸"
  - "靠体重向下压（大臂不固定）"

errors:
  - error: "大臂随绳索上下移动（变成窄距卧推）"
    consequence: "三头肌孤立性大幅下降，胸肌参与增加"
    fix: "大臂钉死在肋骨两侧，只有前臂在运动"
  - error: "靠体重前倾借力"
    consequence: "有效刺激下降"
    fix: "核心收紧，保持稳定站姿"
  - error: "底部不完全伸直（缩短ROM）"
    consequence: "丧失顶峰收缩刺激"
    fix: "每次底部完全锁死手肘"

contraindications:
  - { condition: "几乎无禁忌", action: "是积累三头肌训练容量的最安全动作之一" }

variants:
  - name: 直杆/V把下压（Straight Bar / V-Bar Pushdown）
    difference: "固定握距，可承载更大重量；但腕关节灵活性要求更高"
    swap_condition: "追求更大负荷时，腕关节无不适"
  - name: 反握单臂绳索下压（Reverse Grip Single Arm Pushdown）
    difference: "反握改变肌纤维招募角度，内侧头参与增加"
    swap_condition: "需要变换刺激角度，或左右不平衡时"
  - name: 器械三头肌下压（Machine Triceps Pushdown）
    difference: "固定轨迹，稳定性最高，阻力曲线均匀"
    swap_condition: "初学者建立三头肌发力感，或有肘关节不适时"

progressions: [ARMS_004]
regressions: []
suitable_methods: [straight_sets, myoreps, drop_sets]

notes:
  - "三头肌最安全的孤立动作，对肘关节极其友好"
  - "主要刺激外侧头和内侧头，无法充分刺激长头（需配合ARMS_004）"
  - "系统疲劳极低，适合放在训练日任意位置收尾"
  - "推胸/推肩日后安排时，三头肌协同疲劳已存在，适当减少组数"
```
