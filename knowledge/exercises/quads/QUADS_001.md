# QUADS_001 · 哈克深蹲（Hack Squat）

```yaml
id: QUADS_001
name_zh: 哈克深蹲
name_en: Hack Squat
level: beginner
equipment: [hack_squat_machine]

muscles:
  primary: 股四头肌整体（股外侧肌、股直肌、股内侧肌）
  secondary: [臀大肌]
  stabilizer: 极低（靠板提供全部支撑）

torque_angle: mid_to_long       # 底部深蹲位股四头肌拉伸充分
fatigue_type:
  local: very_high              # 靠板消除下背部限制，可将股四头肌推至极度疲劳
  systemic: medium              # 双腿大重量动作，系统疲劳中等
  axial_load: low               # ✅ 背部有靠板支撑，脊柱压力远低于自由深蹲

rep_ranges:
  strength:    { reps: "5-8",   rpe: "8-9",  notes: "大重量力量发展" }
  hypertrophy: { reps: "8-15",  rpe: "7-9",  notes: "主要增肌区间，底部停顿1秒" }
  pump:        { reps: "15-25", rpe: "6-7",  notes: "递减组效果极佳" }

tempo: "2-1-1-0"                # 2秒离心，底部停顿1秒感受股四头肌拉伸，爆发推起

cues:
  - "将下背部和臀部死死压在靠垫上，全程不要让骨盆翻转离开背板"
  - "脚位偏低（靠近踏板底部），增加膝盖前移幅度，最大化股四头肌参与"
  - "下蹲时膝盖追随脚尖方向，不要内扣"
  - "底部感受大腿前侧被拉伸至极限后，用力蹬地推起"
  - "顶部不要完全锁死膝关节，保持股四头肌张力"

errors:
  - error: "骨盆翻转（屁股眨眼/Butt Wink）"
    consequence: "腰椎屈曲，脊柱受压风险增加"
    fix: "降低重量，缩短ROM至骨盆保持中立的幅度"
  - error: "脚位过高（臀部主导）"
    consequence: "臀大肌代偿，股四头肌刺激不足"
    fix: "将双脚移低至踏板中下部，感受膝盖前移"
  - error: "膝盖内扣（外翻）"
    consequence: "膝关节内侧压力增加"
    fix: "提示'膝盖向外推'，或降低重量"

contraindications:
  - { condition: "髌骨肌腱炎急性期", action: "限制下蹲幅度，或改用QUADS_002腿举" }
  - { condition: "膝关节置换术后", action: "需物理治疗师评估后决定是否使用" }

variants:
  - name: 窄距哈克深蹲
    difference: "双脚靠拢，更多刺激股外侧肌，膝盖前移角度更大"
    swap_condition: "以股外侧肌宽度为重点时"
  - name: 宽距哈克深蹲
    difference: "双脚分开，臀部参与增加，股内侧肌刺激略有不同"
    swap_condition: "需要变换刺激角度，或膝盖感受不适时"
  - name: 单腿哈克深蹲（Single Leg Hack Squat）
    difference: "单腿训练，暴露左右不平衡，拉伸感更强"
    swap_condition: "左右腿力量差异明显时"

progressions: [QUADS_005]
regressions: [QUADS_002]
suitable_methods: [straight_sets, drop_sets, pause_reps]

notes:
  - "股四头肌增肌的首选主升降，背部支撑消除了自由深蹲的下背部限制"
  - "放在腿日最前段，CNS最完整时完成"
  - "脚位是关键变量：低脚位=更多股四头肌，高脚位=更多臀部"
  - "协同肌疲劳：臀大肌会被消耗，同日臀部专项训练组数相应减少"
```
