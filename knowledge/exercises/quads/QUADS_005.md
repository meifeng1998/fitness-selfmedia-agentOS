# QUADS_005 · 高杠位深蹲（High Bar Back Squat）

```yaml
id: QUADS_005
name_zh: 高杠位深蹲
name_en: High Bar Back Squat
level: intermediate
equipment: [barbell, squat_rack]

muscles:
  primary: 股四头肌整体
  secondary: [臀大肌, 内收大肌, 竖脊肌]
  stabilizer: [核心, 腘绳肌, 小腿]

torque_angle: mid_to_long       # 底部拉伸位负荷最大
fatigue_type:
  local: high
  systemic: very_high           # ⚠️ 系统疲劳最高的单一动作之一
  axial_load: very_high         # ⚠️ 杠铃直接压脊柱，轴向负荷极大

rep_ranges:
  strength:    { reps: "3-6",   rpe: "8-9",  notes: "力量导向，腿日最前段" }
  hypertrophy: { reps: "6-12",  rpe: "7-9",  notes: "放在腿日绝对最前段" }

tempo: "3-1-1-0"                # 3秒控制离心，底部停顿1秒消除牵张反射，推起

cues:
  - "起始：深吸气撑满腹腔（Valsalva），核心全力收紧"
  - "下蹲：膝盖追随脚尖方向向外推，躯干尽量直立"
  - "底部：大腿低于水平面，感受股四头肌和臀部拉伸"
  - "站起：保持腹压，臀和肩同步上升，避免早安式"
  - "全程：杠铃、中足、脚跟保持在同一垂直线上"

errors:
  - error: "起立时臀部先抬（早安式 Good Morning）"
    consequence: "受力大幅转移至下背部，腰椎受伤风险极高"
    fix: "降低重量，意识到'臀和肩同步上升'"
  - error: "膝盖内扣（外翻）"
    consequence: "膝关节内侧压力过大"
    fix: "提示'膝盖向外推'，检查臀中肌和踝关节活动度"
  - error: "脚跟离地"
    consequence: "踝关节活动度不足，重心前移"
    fix: "垫高脚跟（使用杠铃片）或改善踝关节活动度"
  - error: "腰椎圆背"
    consequence: "椎间盘压力极大，有急性受伤风险"
    fix: "降低重量，优先改善髋关节和踝关节活动度"

contraindications:
  - { condition: "腰椎间盘突出（任何程度）", action: "禁用，替换为QUADS_001或QUADS_002" }
  - { condition: "膝关节急性损伤", action: "禁用，替换为QUADS_002腿举" }
  - { condition: "训练年限<6个月", action: "慎用，先建立核心稳定性和动作模式" }
  - { condition: "纯增肌导向计划", action: "慎用，系统疲劳极高，SFR不如器械替代" }

variants:
  - name: 窄距高杠深蹲（Narrow Stance Squat）
    difference: "双脚靠拢，躯干更直立，股四头肌参与增加，臀部参与减少"
    swap_condition: "以股四头肌为重点，或追求更直立躯干角度时"
  - name: 腰带深蹲（QUADS_008）
    difference: "负重悬于腰带，完全消除脊柱轴向压力，SFR优于杠铃深蹲"
    swap_condition: "腰椎有轻微不适但仍想做双腿深蹲模式时"
  - name: 暂停深蹲（Pause Squat）
    difference: "底部停顿2-3秒，消除牵张反射，增强底部力量和动作控制"
    swap_condition: "进阶用户强化底部力量时"
  - name: 局部幅度深蹲（半蹲/四分之一蹲/三分之一蹲）
    difference: "缩短ROM，更多刺激股四头肌顶部区间；常用于运动专项训练"
    swap_condition: "特定运动训练目的，或膝关节无法完成全深蹲时"

progressions: ["负重深蹲进阶", "暂停深蹲"]
regressions: [QUADS_001, QUADS_002]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "⚠️ 系统疲劳极高，当日训练其他大肌群效果会显著下降"
  - "力量导向计划的核心动作，纯增肌计划SFR低于器械替代方案"
  - "需要保护架，不建议独自训练时接近力竭"
  - "每周不超过2次，当日不建议安排其他高轴向负荷动作（硬拉等）"
```
