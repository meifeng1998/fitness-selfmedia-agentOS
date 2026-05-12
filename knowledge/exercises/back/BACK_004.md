# BACK_004 · 胸部支撑划船（Chest Supported Row）

```yaml
id: BACK_004
name_zh: 胸部支撑划船
name_en: Chest Supported Row
level: beginner
equipment: [incline_bench_or_machine, dumbbell_or_machine]

muscles:
  primary: [菱形肌, 中下斜方肌]
  secondary: [背阔肌, 肱二头肌, 后束三角肌]
  stabilizer: 极低（胸部支撑消除所有代偿）

torque_angle: mid_to_long
fatigue_type:
  local: very_high              # 完全孤立中背部，局部疲劳极高
  systemic: very_low            # 胸部支撑消除竖脊肌/核心参与，系统疲劳极低
  axial_load: none              # ✅ 完全无脊柱轴向压力

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "8-10", notes: "可安全接近力竭，系统疲劳极低" }
  pump:        { reps: "20-30", rpe: "7-8",  notes: "Myoreps效果极佳" }

tempo: "2-1-1-1"                # 缓慢离心，底部充分拉伸，顶部肩胛后缩停顿1秒

cues:
  - "将胸口死死顶在垫子/靠背上，全程不离开"
  - "拉起时想象用两个肩胛骨夹住一支铅笔"
  - "顶峰停顿1秒，主动感受菱形肌和中斜方肌的收缩"
  - "放回时允许肩胛骨充分前伸，感受中背部完全拉伸"
  - "手肘走向：对握时手肘贴近身体，宽握时手肘向外"

errors:
  - error: "胸部离开垫子（躯干抬起借力）"
    consequence: "引入竖脊肌代偿，失去孤立优势"
    fix: "降低重量，全程保持胸部贴紧支撑面"
  - error: "只用手臂拉，肩胛骨不动"
    consequence: "肱二头肌主导，中背部刺激不足"
    fix: "提示'先动肩胛，后动手肘'"

contraindications:
  - { condition: "胸骨/肋骨骨折或手术恢复期", action: "禁用，替换为BACK_003坐姿绳索划船" }

variants:
  - name: 器械胸部支撑划船（Machine Chest Supported Row）
    difference: "固定轨迹，稳定性最高，适合初学者建立动作模式"
    swap_condition: "初学者，或追求最高孤立性时"
  - name: 上斜哑铃划船（Incline Dumbbell Row）
    difference: "俯卧在上斜凳，哑铃版本，活动幅度更自由，拉伸感更强"
    swap_condition: "无专用器械，有上斜凳和哑铃时"
  - name: 悍马机高位划船（Hammer High Row）
    difference: "手柄高位，手肘更外展，更多刺激上背部菱形肌和中斜方肌上部"
    swap_condition: "以上背部厚度和宽度为重点时"
  - name: 悍马机低位划船（Hammer Low Row）
    difference: "手柄低位，手肘更贴近身体，背阔肌参与更多"
    swap_condition: "以背阔肌厚度为重点时"
  - name: 史密斯机划船（Smith Machine Row）
    difference: "固定轨迹，可调节身体角度，适合无自由重量时"
    swap_condition: "无哑铃/杠铃但有史密斯机时"
  - name: 海豹划船（Seal Row）
    difference: "俯卧在高凳，哑铃完全自由悬垂，拉伸幅度最大，是本动作的进阶版"
    swap_condition: "追求最大ROM，有高凳设备时"

progressions: [BACK_003]
regressions: []
suitable_methods: [straight_sets, drop_sets, myoreps]

notes:
  - "下背部有伤病客户的首选背部训练，完全消除脊柱轴向压力"
  - "系统疲劳极低，适合在背日末段用于积累高组数代谢压力"
  - "适合在杠铃划船等高疲劳动作之后，继续积累有效组数"
  - "初学者建立中背部发力感的极佳入门动作"
```
