# BACK_002 · 高位下拉（Lat Pulldown）

```yaml
id: BACK_002
name_zh: 高位下拉
name_en: Lat Pulldown
level: beginner
equipment: [cable_machine, pulldown_bar]

muscles:
  primary: 背阔肌
  secondary: [肱二头肌, 大圆肌, 下斜方肌]
  stabilizer: [核心, 肩袖]

torque_angle: mid_to_long
fatigue_type:
  local: high
  systemic: low                 # 大腿挡板提供稳定支撑，系统疲劳极低
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "8-15",  rpe: "7-9",  notes: "绳索恒定张力，全程有效刺激" }
  pump:        { reps: "15-25", rpe: "6-7",  notes: "高次数泵感效果好，适合Myoreps" }

tempo: "2-1-1-0"                # 顶部完全伸直停顿1秒，控制下拉，底部收缩停顿1秒

cues:
  - "坐姿挺胸，躯干略向后倾约10-15度（不是大幅后仰借力）"
  - "把手只是钩子：用手肘向下、向两侧口袋方向发力"
  - "下拉时想象将横杆拉向锁骨/上胸位置"
  - "顶部手臂完全伸直，让肩胛骨自然上回旋，感受背阔肌充分拉伸"
  - "全程肩膀保持下沉，不要耸肩"

errors:
  - error: "躯干大幅后仰借力"
    consequence: "变成划船动作，背阔肌孤立性降低，腰椎压力增加"
    fix: "躯干保持轻微后倾（约10度），不要超过30度"
  - error: "只做半程（顶部不完全伸直）"
    consequence: "背阔肌拉伸不充分"
    fix: "每次完全伸直手臂，感受背阔肌拉长"
  - error: "手臂发力代替背部"
    consequence: "肱二头肌主导，背阔肌刺激不足"
    fix: "聚焦手肘发力，想象手肘是主要发力点"

contraindications:
  - { condition: "肩关节活动受限", action: "缩小ROM，或改用对握下拉减少肩关节外展角度" }

variants:
  - name: 宽握下拉（Wide Grip Pulldown）
    difference: "肘部更外展，更强调背阔肌外侧宽度；ROM略小，关节压力略大"
    swap_condition: "以宽度为首要目标，肩关节无问题时"
  - name: 对握/平行下拉（Neutral Grip Pulldown）
    difference: "肘关节压力最小，肱二头肌参与增加；许多人比正握感受更好"
    swap_condition: "肘关节有不适，或正握感受不佳时"
  - name: 反握下拉（Underhand Pulldown）
    difference: "肱二头肌参与显著增加，部分人背阔肌收缩感更强；系统与正握相似"
    swap_condition: "正握背阔肌感受差，需要借助反握建立神经连接时"
  - name: 单臂下拉（Single Arm Pulldown）
    difference: "独立训练每侧，可改善左右不平衡；躯干可轻微侧倾增加ROM"
    swap_condition: "左右背阔肌力量或感受不对称时"

progressions: [BACK_001]
regressions: []
suitable_methods: [straight_sets, drop_sets, myoreps]

notes:
  - "引体向上的绝佳入门替代，可精确控制负荷"
  - "系统疲劳极低，适合放在背日任意位置"
  - "与水平拉动作搭配必须覆盖垂直拉，是背部编程的基本原则"
  - "协同肌疲劳：肱二头肌会被消耗，同日二头专项训练组数相应减少2组"
```
