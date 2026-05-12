# BACK_003 · 坐姿绳索划船（Seated Cable Row）

```yaml
id: BACK_003
name_zh: 坐姿绳索划船
name_en: Seated Cable Row
level: beginner
equipment: [cable_machine, v_bar_or_wide_bar]

muscles:
  primary: [菱形肌, 中下斜方肌, 背阔肌]
  secondary: [肱二头肌, 竖脊肌（轻度稳定）]
  stabilizer: 核心

torque_angle: mid_to_long       # 绳索提供全程恒定张力，拉伸位有效刺激
fatigue_type:
  local: very_high
  systemic: low                 # 坐姿支撑，系统疲劳远低于杠铃划船
  axial_load: low

rep_ranges:
  hypertrophy: { reps: "10-15", rpe: "7-9",  notes: "重点感受肩胛骨后缩和中背部收缩" }
  pump:        { reps: "15-25", rpe: "6-7",  notes: "高次数中背部代谢压力极佳" }

tempo: "2-1-1-1"                # 缓慢离心，底部肩胛前伸停顿1秒，向心收缩，顶部挤压停顿1秒

cues:
  - "起始：坐直，膝盖微屈，脊柱保持中立"
  - "拉回时先后缩肩胛骨，再弯曲手肘，感受中背部启动"
  - "放回时允许躯干微微前倾，肩胛骨充分前伸，感受中背部被拉伸"
  - "顶部：手肘向后超过躯干，肩胛骨充分后缩，停顿1秒"
  - "全程不要用腰部前后摇晃借力"

errors:
  - error: "躯干前后大幅摇晃"
    consequence: "借助动量，中背部有效刺激大幅下降，腰椎压力增加"
    fix: "躯干保持稳定，只允许因肩胛运动产生的轻微移动"
  - error: "只用手臂拉，不带动肩胛骨"
    consequence: "肱二头肌主导，中背部刺激不足"
    fix: "提示'先动肩胛，再动手肘'"
  - error: "底部不放到全程（缩短ROM）"
    consequence: "中背部拉伸刺激不足"
    fix: "放回时让肩胛骨充分前伸，感受菱形肌被拉长"

contraindications:
  - { condition: "腰椎间盘急性突出", action: "慎用，改用BACK_004胸部支撑划船完全消除腰椎压力" }

variants:
  - name: V形把手绳索划船（V-Bar Cable Row）
    difference: "对握，手肘贴近身体，背阔肌参与更多，菱形肌参与略少"
    swap_condition: "以背阔肌厚度为重点，或希望减少中斜方肌参与时"
  - name: 宽握绳索划船（Wide Grip Cable Row）
    difference: "手肘外展，更多刺激菱形肌和中斜方肌上部，背阔肌参与减少"
    swap_condition: "以中上背部厚度和宽度为重点时"
  - name: 双臂哑铃划船（Two Arm Dumbbell Row）
    difference: "俯身哑铃版本，无绳索设备时替代；底部拉伸感强，但借力风险较高"
    swap_condition: "无绳索设备，有哑铃时"
  - name: 上斜哑铃划船（Incline Dumbbell Row）
    difference: "俯卧在上斜凳，部分支撑躯干，比站姿俯身划船系统疲劳更低"
    swap_condition: "需要比坐姿绳索划船更大的拉伸幅度，且有上斜凳时"
  - name: 海豹划船（Seal Row）
    difference: "俯卧在高凳，哑铃完全自由悬垂，竖脊肌完全卸载，拉伸幅度最大"
    swap_condition: "追求最大ROM和最高孤立性，有高凳设备时"
  - name: 反向划船（Inverted Row）
    difference: "自重水平拉，无需器械，可通过身体角度调节难度"
    swap_condition: "无绳索/划船设备，有单杠或TRX时"

progressions: [BACK_004, "海豹划船"]
regressions: [BACK_004]
suitable_methods: [straight_sets, drop_sets, pause_reps]

notes:
  - "中背部厚度发展的核心动作，系统疲劳远低于杠铃划船"
  - "绳索的恒定张力让拉伸位也有充分刺激，优于杠铃划船"
  - "与任一垂直拉动作搭配是背部训练的标准组合"
  - "可在背日任意位置安排，不影响同日其他大重量动作"
```
