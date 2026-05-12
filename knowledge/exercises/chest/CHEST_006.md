# CHEST_006 · 上斜杠铃卧推（Incline Barbell Bench Press）

```yaml
id: CHEST_006
name_zh: 上斜杠铃卧推
name_en: Incline Barbell Bench Press
recommended_angle: 30-45度
level: intermediate
equipment: [barbell, incline_bench, rack]

muscles:
  primary: 胸大肌锁骨头（上胸）
  secondary: [三角肌前束, 肱三头肌]
  stabilizer: [肩袖, 核心]

torque_angle: mid
fatigue_type:
  local: high
  systemic: high                # ⚠️ 系统疲劳高，影响同日其他动作
  axial_load: medium

rep_ranges:
  strength:    { reps: "3-6",  rpe: "8-9",  notes: "最适合力量导向计划" }
  hypertrophy: { reps: "6-10", rpe: "7-9",  notes: "放在训练日最前段" }

tempo: "2-1-1-0"                # 触胸停顿1秒，爆发推起

cues:
  - "握距：食指对准杠铃纹路外缘（略比肩宽）"
  - "下放至锁骨下方，不是胸口中间"
  - "向心：想象试图将杠铃杆向中间'掰弯'，增加胸大肌收缩感"
  - "推起时杠铃轨迹略向后（朝头顶方向），而非垂直上推"
  - "全程手腕中立，不要过度后弯"

errors:
  - error: "角度过高（>45度）变成肩推"
    consequence: "胸肌参与大幅减少"
    fix: "角度控制在30-40度"
  - error: "杠铃弹胸（借助弹力推起）"
    consequence: "离心刺激丢失，有受伤风险"
    fix: "轻触后停顿1秒再推起"
  - error: "臀部离开凳子"
    consequence: "变成平板卧推，上胸刺激下降"
    fix: "降低重量，臀部全程贴凳"

contraindications:
  - { condition: "肩峰撞击综合征", action: "禁用，改用CHEST_001哑铃版本" }
  - { condition: "腕关节问题", action: "改用CHEST_001哑铃或对握" }
  - { condition: "纯增肌导向计划", action: "慎用，系统疲劳高，SFR不如CHEST_001" }

variants:
  - name: 上斜宽握卧推
    difference: "更多刺激胸肌外侧，减少肱三头肌参与"
    swap_condition: "针对上胸外侧"
  - name: 上斜窄握卧推
    difference: "增加肱三头肌参与"
    swap_condition: "三头肌也是训练重点时"
  - name: 史密斯机上斜卧推
    difference: "固定轨迹，降低技术要求"
    swap_condition: "无保护架或训练搭档"

progressions: ["暂停卧推", "亏损卧推（Deficit Bench）"]
regressions: [CHEST_001]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "力量导向计划的主升降首选，纯增肌计划SFR低于CHEST_001"
  - "⚠️ 系统疲劳高，每周不超过2次，当日不建议再安排其他高系统疲劳复合动作"
  - "需要保护架或训练搭档，不建议独自训练时做到接近力竭"
```
