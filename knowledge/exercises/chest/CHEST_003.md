# CHEST_003 · 器械推胸（Machine Chest Press）

```yaml
id: CHEST_003
name_zh: 器械推胸
name_en: Machine Chest Press
level: beginner
equipment: [chest_press_machine]

muscles:
  primary: 胸大肌整体
  secondary: [三角肌前束, 肱三头肌]
  stabilizer: 极低（器械提供全部稳定）

torque_angle: mid
fatigue_type:
  local: very_high              # 局部疲劳极高，适合安全接近力竭
  systemic: very_low            # 系统疲劳极低，不影响其他动作
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "8-10", notes: "器械安全性高，可推至接近力竭" }
  pump:        { reps: "20-30", rpe: "7-8",  notes: "Myoreps/递减组效果极佳" }

tempo: "2-0-1-1"                # 稳定离心，保持持续泵感

cues:
  - "肩胛骨死死钉在靠背上，全程不要前伸"
  - "座椅调节至把手位于中胸高度，最低点让把手充分靠近胸部"
  - "想象用胸肌的力量把身体'推离'把手，而不是手臂推"
  - "推起末端不要圆肩，肩胛骨保持后缩"

errors:
  - error: "推到顶端时圆肩/肩胛骨前伸"
    consequence: "张力从胸肌转移到前锯肌"
    fix: "肩膀向后向下压，想象'夹住'肩胛骨"
  - error: "ROM不完整（不到底、不到顶）"
    consequence: "有效刺激大幅减少"
    fix: "调整座椅高度，确保完整活动幅度"

contraindications:
  - { condition: "腕/肘关节劳损", action: "调整把手位置减小关节压力" }

variants:
  - name: 上斜器械推胸（Incline Machine Chest Press）
    difference: "更多刺激上胸锁骨头"
    swap_condition: "需要强调上胸但肩部不适合哑铃时"
  - name: 平板悍马机推胸（Flat Hammer Machine Press）
    difference: "独立手臂轨迹，左右可单独训练"
    swap_condition: "左右力量不平衡的客户"

progressions: [CHEST_001, CHEST_002]
regressions: [CHEST_007]
suitable_methods: [straight_sets, myoreps, drop_sets, BFR, giant_sets]

notes:
  - "初学者建立胸肌发力感的最佳入门动作"
  - "系统疲劳极低，适合放在训练日中后段积累代谢压力"
  - "肩部有问题的客户比自由重量更安全"
  - "高次数（20-30次）配合Myoreps是积累有效重复的高效手段"
```
