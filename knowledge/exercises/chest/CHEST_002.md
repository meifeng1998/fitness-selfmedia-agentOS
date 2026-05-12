# CHEST_002 · 平板哑铃卧推（Flat Dumbbell Bench Press）

```yaml
id: CHEST_002
name_zh: 平板哑铃卧推
name_en: Flat Dumbbell Bench Press
level: intermediate
equipment: [dumbbell, bench]

muscles:
  primary: 胸大肌胸骨头/肋骨头（中下胸）
  secondary: [三角肌前束, 肱三头肌]
  stabilizer: [肩袖肌群, 核心]

torque_angle: mid_to_long
fatigue_type:
  local: very_high
  systemic: medium_high
  axial_load: low

rep_ranges:
  strength:    { reps: "4-6",   rpe: "8-9" }
  hypertrophy: { reps: "8-12",  rpe: "7-9",  notes: "核心增肌区间" }
  pump:        { reps: "15-20", rpe: "6-7" }

tempo: "2-1-1-0"                # 底部停顿消除牵张反射，最大化离心刺激

cues:
  - "脚踩实地面，下背部自然弓起（不是过度拱背）"
  - "肩胛骨收紧后缩，全程不松开"
  - "哑铃下落至胸部外侧，根据柔韧性允许低于胸部平面"
  - "向心：想象胸肌是弹簧，在底部被拉长后用收缩力量将手臂拉向中线"
  - "顶部手肘微屈不完全锁定，保持胸肌张力"

errors:
  - error: "臀部离开凳子"
    consequence: "胸肌参与减少，变成全身借力"
    fix: "降低重量，保持臀部全程贴凳"
  - error: "肩胛骨前伸（耸肩）"
    consequence: "胸肌张力转移至前锯肌和肩部"
    fix: "提示'把肩膀踩进凳子里'"
  - error: "顶部手肘完全锁定"
    consequence: "关节压力增加且胸肌失去张力"
    fix: "锁定位保持微屈，维持肌肉持续收缩"

contraindications:
  - { condition: "急性肩袖损伤", action: "禁用，替换为CHEST_003" }
  - { condition: "腕关节疼痛", action: "使用中立握哑铃或改用杠铃" }

variants:
  - name: 哑铃推胸飞鸟结合（Press Flye）
    difference: "底部打开成飞鸟角度，顶部回到推举位，增加拉伸刺激"
    swap_condition: "客户需要更强拉伸感，或追求动作变化"
  - name: 弧形杠铃卧推（Cambered Bar Bench Press）
    difference: "特殊杠铃允许更大下放幅度，拉伸感比直杠更强"
    swap_condition: "有弧形杠铃设备且客户追求极限ROM"
  - name: 宽握/中握/窄握杠铃卧推
    difference: "更大重量，稳定性要求低，但ROM略小"
    swap_condition: "追求最大负荷，或无哑铃设备"

progressions: [CHEST_006]
regressions: [CHEST_003, CHEST_007]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "胸部训练中全面性最强的复合动作"
  - "与CHEST_001搭配同时覆盖上胸和中胸"
  - "系统疲劳中高，不建议与CHEST_006同日都作为主升降"
  - "停顿卧推（pause_reps）消除牵张反射，增强肌肉主动控制"
```
