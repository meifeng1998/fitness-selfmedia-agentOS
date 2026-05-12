# CHEST_007 · 俯卧撑（Push-Up）

```yaml
id: CHEST_007
name_zh: 俯卧撑
name_en: Push-Up
level: beginner
equipment: [none]

muscles:
  primary: 胸大肌整体
  secondary: [三角肌前束, 肱三头肌]
  stabilizer: [核心, 前锯肌]

torque_angle: mid_to_long
fatigue_type:
  local: medium                 # 对中阶以上训练者局部刺激有限（负荷不足）
  systemic: low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "15-30", rpe: "8-9", notes: "标准次数过高时需负重或变式" }
  pump:        { reps: "30+",   rpe: "6-7" }

tempo: "2-0-1-0"

cues:
  - "身体全程保持一条直线，臀部不要下塌或翘起"
  - "手掌位于肩关节正下方略宽，手肘向外约45度"
  - "胸部尽量贴近地面，追求最大拉伸幅度"
  - "推荐使用俯卧撑架（Parallettes）获得比平地更深的拉伸幅度"

errors:
  - error: "臀部先起（虫式俯卧撑）"
    consequence: "核心参与不足，胸肌刺激减少"
    fix: "核心绷紧，身体保持板状"
  - error: "活动幅度不足（只做四分之一）"
    consequence: "刺激大幅减少"
    fix: "胸部触地或接近触地"
  - error: "手肘外展呈T字型"
    consequence: "肩关节压力过大"
    fix: "手肘保持约45度，不完全贴紧也不完全外展"

contraindications: []

variants:
  - name: 垫高式俯卧撑（Deficit Push-Up）
    difference: "手放在哑铃/俯卧撑架上，增加底部拉伸幅度，是最佳进阶变式"
    swap_condition: "追求更大拉伸刺激，或标准俯卧撑已过于容易"
  - name: 窄距俯卧撑
    difference: "增加肱三头肌参与"
    swap_condition: "针对三头训练"
  - name: 负重俯卧撑
    difference: "背部放杠片提高强度"
    swap_condition: "标准俯卧撑已能轻松完成30+次"
  - name: 跪姿俯卧撑
    difference: "降低负荷，减少核心稳定需求"
    swap_condition: "无法完成标准俯卧撑的初学者"

progressions: [CHEST_003, CHEST_002]
regressions: ["跪姿俯卧撑", "墙壁俯卧撑"]

notes:
  - "无器械环境的唯一推类选择"
  - "对初学者SFR=High，对中阶以上训练者因负荷不足SFR下降为Medium"
  - "适合热身激活、训练结尾泵感收尾，或无器械日的主力动作"
  - "强烈建议使用俯卧撑架增加ROM，是从'可以做'到'有效刺激'的关键"
```
