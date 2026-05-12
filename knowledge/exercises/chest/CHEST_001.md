# CHEST_001 · 上斜哑铃卧推（Incline Dumbbell Press）

```yaml
id: CHEST_001
name_zh: 上斜哑铃卧推
name_en: Incline Dumbbell Press
recommended_angle: 30-45度（超过45度三角肌前束代偿显著增加）
level: intermediate
equipment: [dumbbell, bench]

muscles:
  primary: 胸大肌锁骨头（上胸）
  secondary: [三角肌前束, 肱三头肌]
  stabilizer: [肩袖肌群, 核心]

torque_angle: mid_to_long       # 底部拉伸位受力最大
fatigue_type:
  local: high
  systemic: medium
  axial_load: low

rep_ranges:
  strength:    { reps: "5-8",   rpe: "8-9",  notes: "较少用于纯力量" }
  hypertrophy: { reps: "8-15",  rpe: "7-9",  notes: "主要增肌区间，底部停顿1秒" }
  pump:        { reps: "15-20", rpe: "6-7",  notes: "训练结尾泵感收尾" }

tempo: "2-1-1-0"                # 2秒离心，底部停顿1秒，爆发式向心

cues:
  - "肩胛骨下沉后缩，全程钉在凳子上"
  - "哑铃轨迹略呈弧线，底部大臂与躯干约75度"
  - "向心：想象将上臂（肱骨）向面部/下巴方向聚拢，而非单纯推起重量"
  - "顶部不要让哑铃碰撞，保持上胸持续张力"

errors:
  - error: "长凳角度过高（>45度）"
    consequence: "三角肌前束代偿过多，上胸刺激下降"
    fix: "降低角度至30-40度"
  - error: "底部肘关节过度外展（大臂与躯干>90度）"
    consequence: "肩关节前侧压力过大"
    fix: "大臂与躯干保持约75度"
  - error: "手腕发力代替胸肌收缩"
    consequence: "目标肌群刺激不足"
    fix: "内部聚焦，主动想象胸肌收缩"

contraindications:
  - { condition: "肩峰撞击综合征", action: "降低角度或改用对握哑铃" }
  - { condition: "肩袖损伤急性期", action: "禁用，替换为CHEST_003" }

variants:
  - name: 低角度上斜哑铃卧推（15-20度）
    difference: "更多刺激中上胸，减少三角肌前束参与"
    swap_condition: "客户三角肌前束过度代偿时"
  - name: 高角度上斜哑铃卧推（45度以上）
    difference: "更多刺激锁骨头最上部，但前束代偿增加"
    swap_condition: "需要变换角度刺激，需确认肩部无问题"
  - name: 上斜杠铃卧推（CHEST_006）
    difference: "稳定性要求低，可承载更大重量，但ROM略小"
    swap_condition: "无哑铃设备，或追求绝对重量"
  - name: 史密斯机上斜卧推
    difference: "固定轨迹，适合初学者建立动作模式或单侧力量差异大时"
    swap_condition: "客户动作控制差，或无自由重量设备"

progressions: [CHEST_006]
regressions: [CHEST_003]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "上胸日/推日的首选主升降，放在训练最前段"
  - "每周出现频率建议不超过2次，避免肩关节累积疲劳"
  - "与CHEST_004或CHEST_005搭配可覆盖完整张力曲线"
  - "系统疲劳中等，同日安排其他复合动作时注意总量"
```
