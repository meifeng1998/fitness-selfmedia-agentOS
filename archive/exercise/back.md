# 背部动作库 (Back Exercise Library)
> 动作模式：垂直拉（下拉/引体）/ 水平拉（划船）/ 直臂孤立
> 核心机制：背阔肌通过肩关节伸展和内收产生力量；菱形肌和中下斜方肌通过肩胛骨后缩与下压产生力量。垂直拉侧重背阔肌宽度，水平拉侧重中背部厚度，两者必须同时出现才能全面发展背部。
> 阻力曲线：引体/下拉类在底部拉伸位负荷最大；绳索划船在全程保持恒定张力；哑铃划船在底部悬垂位拉伸张力最高。
> 训练容量参考（RP）：MV 6-8组/周 → MEV 8-10组/周 → MAV 14-22组/周 → MRV 25组/周

---

## 第一层：索引表（每次必须加载）

> 供 `programming_rules.md` 做选择决策用，无需加载完整卡片。

| ID | 动作 | 部位重点 | 器械 | 类型 | 难度 | SFR | 可作主升降 | 长度发力 | 系统疲劳 |
|----|------|----------|------|------|------|-----|------------|----------|----------|
| BACK_001 | 引体向上 | 背阔肌宽度 | 自重 | 复合 | 中阶 | High | ✅ 首选 | 中长 | 中高 |
| BACK_002 | 高位下拉 | 背阔肌宽度 | 绳索 | 复合 | 初阶 | High | ✅ 首选 | 中长 | 低 |
| BACK_003 | 坐姿绳索划船 | 中背部厚度 | 绳索 | 复合 | 初阶 | High | ✅ 首选 | 中长 | 低 |
| BACK_004 | 胸部支撑划船 | 菱形/斜方肌 | 器械 | 复合 | 初阶 | High | ✅ 可选 | 中长 | 极低 |
| BACK_005 | 单臂哑铃划船 | 背阔肌 | 哑铃 | 复合 | 初阶 | High | ✅ 可选 | 长 | 低 |
| BACK_006 | 杠铃俯身划船 | 整体厚度 | 杠铃 | 复合 | 中阶 | Medium | ✅ 可选 | 中 | 极高 |
| BACK_007 | 直臂下拉 | 背阔肌下部 | 绳索 | 孤立 | 初阶 | High | ❌ 辅助 | 长 | 极低 |

**索引字段说明**
- `SFR`：刺激疲劳比，High = 肌肉刺激多且系统疲劳低
- `长度发力`：长 = 拉伸位张力高（增肌优势），中长 = 兼顾，中 = 收缩位为主
- `系统疲劳`：对CNS和全身恢复能力的消耗，影响同日其他动作的编排
- `可作主升降`：⚠️ 表示条件性可用

---

## 第二层：详细卡片（按需加载）

---

### BACK_001 · 引体向上（Pull-Up）

```yaml
id: BACK_001
name_zh: 引体向上
name_en: Pull-Up
level: intermediate
equipment: [pull_up_bar]

muscles:
  primary: 背阔肌
  secondary: [肱二头肌, 菱形肌, 下斜方肌, 大圆肌]
  stabilizer: [核心, 肩袖]

torque_angle: mid_to_long       # 底部悬垂位背阔肌拉伸最充分
fatigue_type:
  local: high
  systemic: medium_high         # 无轴向负荷，但全身悬垂对握力和核心有一定消耗
  axial_load: none              # ✅ 脊柱零压迫，对腰椎友好

rep_ranges:
  strength:    { reps: "3-6",   rpe: "8-9",  notes: "可负重，力量导向" }
  hypertrophy: { reps: "6-12",  rpe: "7-9",  notes: "主要增肌区间" }
  pump:        { reps: "12-20", rpe: "6-7",  notes: "辅助引体向上或弹力带辅助" }

tempo: "2-1-1-0"                # 2秒离心控制下放，底部完全伸直停顿1秒，爆发拉起

cues:
  - "起始：肩膀主动下沉后缩，不要耸肩悬挂"
  - "拉起：挺胸，想象将手肘向下砸向裤兜，而不是单纯弯曲手臂"
  - "顶部：下巴过杆，感受背阔肌最大收缩"
  - "下放：控制2秒，底部完全伸直，感受背阔肌充分拉伸"
  - "全程核心收紧，避免身体摆荡借力"

errors:
  - error: "只做半程（底部不完全伸直）"
    consequence: "背阔肌拉伸不充分，丧失长度发力优势"
    fix: "每次下放至手臂完全伸直再拉起"
  - error: "耸肩借力（斜方肌代偿）"
    consequence: "斜方肌主导，背阔肌刺激不足"
    fix: "起始时肩胛骨主动下沉，提示'肩膀离开耳朵'"
  - error: "身体前后摆荡（Kipping）"
    consequence: "借助动量，目标肌群有效刺激大幅下降"
    fix: "核心收紧，控制每一次动作，从静止开始拉"
  - error: "头颈前伸代替躯干上移"
    consequence: "颈椎压力增加，实际幅度不足"
    fix: "眼睛看前方，用背部发力而非头颈前伸"

contraindications:
  - { condition: "急性肩袖损伤", action: "禁用，替换为BACK_002高位下拉" }
  - { condition: "肘关节炎/网球肘", action: "慎用，考虑改用对握引体向上减少肘关节压力" }
  - { condition: "完全做不到1个", action: "使用辅助引体向上器械或弹力带辅助，见variants" }

variants:
  - name: 宽握引体向上（Wide Grip Pull-Up）
    difference: "肘部更外展，更多刺激背阔肌外侧宽度；ROM略小，肩关节外展压力略大"
    swap_condition: "以背阔肌宽度为优先目标，肩关节无问题时"
  - name: 对握/平行握引体向上（Parallel Grip Pull-Up）
    difference: "肘关节压力最小，肱二头肌参与增加，许多人背阔肌感受反而更好"
    swap_condition: "肘关节有不适，或标准正握感受不佳时"
  - name: 反握引体向上（Chin-Up）
    difference: "反握使肱二头肌参与显著增加，同时刺激背阔肌；对部分人更易感受背阔肌收缩"
    swap_condition: "同时需要刺激肱二头肌，或动作感受明显优于正握时"
  - name: 辅助引体向上（Assisted Pull-Up）
    difference: "器械或弹力带减少实际负重，保持完整动作模式"
    swap_condition: "暂时无法完成1个标准引体向上，用于积累动作经验"
  - name: 负重引体向上（Weighted Pull-Up）
    difference: "腰带悬挂杠片增加外部阻力，进阶力量发展"
    swap_condition: "标准引体向上已能连续完成12+次，需要增加强度"

progressions: ["负重引体向上"]
regressions: [BACK_002]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "打造背阔肌宽度的首选动作，无脊柱轴向压迫，对腰椎极其友好"
  - "放在拉日/背日最前段，CNS最完整时完成"
  - "与任一水平拉动作搭配是背部训练的黄金组合"
  - "握力常成为瓶颈，可使用助力带延长有效组数"
  - "协同肌疲劳：肱二头肌会被消耗，同日二头专项训练组数相应减少2组"
```

---

### BACK_002 · 高位下拉（Lat Pulldown）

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

---

### BACK_003 · 坐姿绳索划船（Seated Cable Row）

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

---

### BACK_004 · 胸部支撑划船（Chest Supported Row）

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

---

### BACK_005 · 单臂哑铃划船（Single Arm Dumbbell Row）

```yaml
id: BACK_005
name_zh: 单臂哑铃划船
name_en: Single Arm Dumbbell Row
level: beginner
equipment: [dumbbell, bench]

muscles:
  primary: [背阔肌, 菱形肌]
  secondary: [肱二头肌, 后束三角肌, 大圆肌]
  stabilizer: [核心, 竖脊肌（轻度）]

torque_angle: long              # 底部哑铃自然悬垂，背阔肌拉伸张力极高
fatigue_type:
  local: high
  systemic: low                 # 一手支撑凳子分担重量，系统疲劳低
  axial_load: low

rep_ranges:
  hypertrophy: { reps: "10-15", rpe: "7-9",  notes: "每侧计数，注意左右重量一致" }
  pump:        { reps: "15-20", rpe: "6-7",  notes: "高次数泵感效果好" }

tempo: "2-1-1-0"                # 缓慢离心，底部肩膀自然下沉停顿1秒，向心爆发

cues:
  - "拉向臀部/腰部方向，而非直直向上拉向胸口（以最大化背阔肌参与）"
  - "底部让肩膀充分下沉，感受背阔肌从腋下向腰部被完全拉伸"
  - "顶部手肘超过躯干即可，不要过度后拉导致后束三角肌代偿"
  - "支撑侧手臂伸直，不要用支撑手借力推"
  - "核心收紧，避免腰部旋转过多"

errors:
  - error: "拉向胸口而非腰部（轨迹太垂直）"
    consequence: "菱形肌/斜方肌主导，背阔肌参与不足"
    fix: "意识到手肘轨迹是斜向后拉，终点在髋部附近"
  - error: "底部肩膀不下沉（缩短ROM）"
    consequence: "背阔肌拉伸不充分"
    fix: "每次底部让肩膀自然向下垂，感受腋下拉伸"
  - error: "躯干过度旋转借力"
    consequence: "借助惯性，有效刺激下降"
    fix: "控制躯干旋转幅度，或改用膝盖支撑凳子版本"

contraindications:
  - { condition: "腰椎间盘急性突出", action: "改用膝盖和手同时支撑凳子的版本，减少腰椎弯曲压力" }

variants:
  - name: 膝盖+手支撑单臂划船（Knee-on-Bench Row）
    difference: "一侧膝盖和手同时支撑凳子，脊柱更中立，腰椎压力更低"
    swap_condition: "腰椎有轻微不适，需要更多支撑时"
  - name: 站姿单臂绳索划船（Single Arm Cable Row）
    difference: "绳索提供全程恒定张力，拉伸位张力优于哑铃；可调节拉绳高度改变刺激角度"
    swap_condition: "需要更高拉伸位张力，或需要调整刺激角度时"

# 注：RP动作库中单臂支撑哑铃划船作为特定孤立动作，官方变式极少
# 主要价值在于单侧训练本身，不建议频繁替换为其他动作

progressions: [BACK_006]
regressions: [BACK_004]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "左右不平衡问题的重要纠正工具，单侧训练暴露力量差异"
  - "长度发力优势显著，底部悬垂拉伸是增肌价值所在"
  - "系统疲劳低，可放在背日中后段作为辅助动作"
  - "重量选择：通常比双臂划船同侧重量高约20-30%"
```

---

### BACK_006 · 杠铃俯身划船（Barbell Bent Over Row）

```yaml
id: BACK_006
name_zh: 杠铃俯身划船
name_en: Barbell Bent Over Row
level: intermediate
equipment: [barbell, rack]

muscles:
  primary: [背阔肌, 菱形肌, 中下斜方肌]
  secondary: [肱二头肌, 大圆肌, 后束三角肌]
  stabilizer: [竖脊肌（等长高强度）, 核心, 腘绳肌]

torque_angle: mid               # 顶部收缩位张力最高
fatigue_type:
  local: high
  systemic: very_high           # ⚠️ 竖脊肌强力等长收缩，系统疲劳极高
  axial_load: very_high         # ⚠️ 脊柱轴向压力极大，腰椎负担重

rep_ranges:
  strength:    { reps: "3-6",  rpe: "8-9",  notes: "力量导向，作为辅助硬拉的动作" }
  hypertrophy: { reps: "6-10", rpe: "7-9",  notes: "中等重量，控制技术不退化" }

tempo: "2-1-1-1"                # 控制离心，底部肩胛前伸，向心爆发，顶部挤压停顿1秒

cues:
  - "起始：躯干前倾45-60度，膝盖微屈，背部全程中立"
  - "双手想象成钩子：用手肘向后上方发力，而非手腕上拉"
  - "底部：让肩胛骨充分前伸，感受中背部拉伸"
  - "顶部：手肘超过躯干，肩胛骨充分后缩，在顶峰停顿1秒"
  - "全程保持腹压：深吸气撑满腹腔，锁住核心"

errors:
  - error: "躯干直立（变成直立划船）"
    consequence: "动作模式改变，背阔肌参与角度错误"
    fix: "躯干保持前倾45-60度，不超过30度"
  - error: "圆背（腰椎屈曲）"
    consequence: "腰椎间盘压力极大，有受伤风险"
    fix: "降低重量，专注脊柱中立，核心全程收紧"
  - error: "用腰部反弹借力"
    consequence: "腰椎剪切力大幅增加，有受伤风险"
    fix: "严禁弹震，全程控制动作"
  - error: "握距过宽"
    consequence: "肩关节外旋过大，增加肩部压力"
    fix: "握距略比肩宽，手腕在肘部正下方"

contraindications:
  - { condition: "腰椎间盘突出（任何程度）", action: "禁用，替换为BACK_003/BACK_004" }
  - { condition: "训练年限<1年", action: "慎用，先建立足够的核心稳定性再引入" }
  - { condition: "纯增肌导向计划", action: "慎用，系统疲劳极高，SFR不如绳索/器械划船" }

variants:
  - name: 反握杠铃划船（Underhand/Supinated Barbell Row）
    difference: "反握改变肘部轨迹使其更贴近身体，背阔肌参与增加，肱二头肌参与显著增加"
    swap_condition: "希望更多激活背阔肌而非菱形肌，或正握腕关节不适时"
  - name: 杠铃拉至胸部划船（Barbell Row to Chest）
    difference: "手肘更外展，杠铃拉至胸部而非腹部，更多激活菱形肌和中斜方肌上部"
    swap_condition: "以中上背部宽度/厚度为重点，需要改变刺激角度时"
  - name: 躯干屈伸划船（Barbell Flexion Row）
    difference: "利用躯干轻微前后屈伸增加动作幅度，拉伸感更强；借力风险高，需要经验"
    swap_condition: "进阶用户需要增加ROM刺激，且有足够的核心控制能力时"
  - name: 弧形杆划船（Cambered Bar Row）
    difference: "弧形杆允许哑铃向下延伸更深，拉伸幅度比直杆大，底部刺激更强"
    swap_condition: "有弧形杆设备，追求更大拉伸幅度时"
  - name: T杆划船（T-Bar Row）
    difference: "一端固定，负荷更稳定，脊柱压力略低于自由杠铃；机械优势类似俯身划船"
    swap_condition: "有T杆设备，需要在自由重量和器械之间折中时"
  - name: 反握EZ杆划船（Underhand EZ Bar Row）
    difference: "EZ杆弯曲角度减少腕关节尺偏压力，同时保留反握的背阔肌激活优势"
    swap_condition: "腕关节有不适，需要反握但无法承受直杆时"

progressions: ["暂停划船（Pause Row）"]
regressions: [BACK_003, BACK_005]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "⚠️ 系统疲劳极高，每周不超过2次，且当日不建议再安排其他高轴向负荷动作（如深蹲、硬拉）"
  - "力量导向计划的主升降选择，纯增肌计划SFR远低于绳索/器械替代方案"
  - "需要扎实的核心稳定能力，不适合初学者"
  - "若选用本动作，当日后续背部训练全部改为低系统疲劳动作（BACK_004/BACK_007）"
```

---

### BACK_007 · 直臂下拉（Straight Arm Pulldown）

```yaml
id: BACK_007
name_zh: 直臂下拉
name_en: Straight Arm Pulldown
level: beginner
equipment: [cable_machine, straight_bar_or_rope]

muscles:
  primary: 背阔肌（尤其是下部）
  secondary: [大圆肌, 肱三头肌长头]
  stabilizer: [核心, 肩袖]

torque_angle: long              # 手臂抬高时背阔肌拉伸张力极高
fatigue_type:
  local: high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "12-20", rpe: "7-9",  notes: "中等次数，感受背阔肌全程发力" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps压榨背阔肌代谢压力极佳" }

tempo: "2-0-1-1"                # 缓慢离心保持张力，向心爆发，底部停顿1秒

cues:
  - "手臂保持微屈并全程固定（不是真正'直臂'，微屈保护肘关节）"
  - "用背阔肌的力量将绳索/杆向下压成弧线，终点在大腿前侧"
  - "顶部手臂抬高感受背阔肌从腋下向腰部的完全拉伸"
  - "全程肩膀保持下沉，不要随动作耸肩"
  - "想象腋下夹着两个橙子，用背阔肌发力挤压它们"

errors:
  - error: "手臂弯曲过多（变成下拉）"
    consequence: "肱二头肌介入，失去孤立背阔肌的意义"
    fix: "手臂保持轻微弯曲并固定，全程角度不变"
  - error: "顶部不抬高手臂（ROM不完整）"
    consequence: "背阔肌拉伸不充分，丧失长度发力优势"
    fix: "允许手臂抬至与地面平行甚至略高"
  - error: "用动量甩动"
    consequence: "有效刺激大幅下降"
    fix: "降低重量，全程主动控制"

contraindications:
  - { condition: "肩关节活动受限", action: "缩小顶部ROM，不强求手臂完全抬高" }

variants:
  - name: 绳索直臂下拉（Rope Straight Arm Pulldown）
    difference: "绳索末端分叉，终点可旋转向大腿两侧，ROM更大，拉伸感更强"
    swap_condition: "需要更大动作幅度，或单手版本时"
  - name: 哑铃仰卧上拉（Dumbbell Pullover）
    difference: "仰卧在凳子上，重力方向不同但背阔肌拉伸机制相似；胸大肌也有参与"
    swap_condition: "无绳索设备，需要背阔肌孤立训练时"
  - name: 器械仰卧上拉（Machine Pullover）
    difference: "固定轨迹，全程恒定阻力，系统疲劳极低，孤立性最高"
    swap_condition: "有专用Pullover器械，追求最高孤立性时"

progressions: []
regressions: []
suitable_methods: [straight_sets, drop_sets, myoreps]

notes:
  - "背阔肌最纯粹的孤立动作，完全排除肱二头肌的限制"
  - "系统疲劳极低，适合放在背日末段收尾，积累最后的代谢压力"
  - "作为引体向上/下拉的补充，强化背阔肌下部的拉伸刺激"
  - "感受不到背阔肌的初学者，用此动作建立背阔肌神经连接效果极佳"
```

---

## 编程决策参考

> 供 `programming_rules.md` 快速查阅

### 背部训练的核心原则

```
每次背部训练必须同时包含：
  1个垂直拉（BACK_001 or BACK_002）
  1个水平拉（BACK_003 / BACK_004 / BACK_005 / BACK_006）

原因：
  垂直拉 → 背阔肌宽度（V字形线条）
  水平拉 → 中背部厚度（背部立体感）
  只做其中一类会导致背部发展失衡
```

### 按训练目标选动作

| 目标 | 首选主升降 | 首选辅助 | 备注 |
|------|------------|----------|------|
| 背阔肌宽度 | BACK_001, BACK_002 | BACK_007 | 垂直拉优先 |
| 中背部厚度 | BACK_003, BACK_004 | BACK_005 | 水平拉优先 |
| 力量导向 | BACK_006, BACK_001 | — | 重量优先，注意疲劳 |
| 极致泵感/代谢压力 | BACK_003, BACK_004 | BACK_007 | 配合Myoreps |
| 左右平衡纠正 | BACK_005 | — | 单侧训练优先 |

### 按客户条件筛选

| 条件 | 推荐 | 禁用/慎用 |
|------|------|-----------|
| 初学者 | BACK_002, BACK_003, BACK_004 | BACK_006禁用（轴向负荷极高） |
| 腰椎伤病 | BACK_002, BACK_004, BACK_007 | BACK_006绝对禁用，BACK_005慎用 |
| 纯增肌导向 | BACK_001, BACK_002, BACK_003, BACK_004 | BACK_006慎用（SFR低） |
| 无器械 | BACK_001（引体向上） | 其余所有 |
| 同日系统疲劳预算紧张 | BACK_002, BACK_004, BACK_007 | BACK_006绝对禁用，BACK_001慎用 |
| 握力不足 | BACK_002, BACK_003, BACK_004 | BACK_001（引体向上）慎用 |

### 典型训练日组合示例

```
# 背部增肌日（中阶，有完整器械）
1. BACK_001 引体向上           4组 × 6-10次   RIR2  （主升降，垂直拉）
2. BACK_003 坐姿绳索划船       4组 × 10-12次  RIR2  （主升降，水平拉）
3. BACK_005 单臂哑铃划船       3组 × 12-15次  RIR1  （辅助，长度发力）
4. BACK_007 直臂下拉           2组 Myoreps         （收尾泵感）

# 背部增肌日（低疲劳版，适合与其他高疲劳动作搭配）
1. BACK_002 高位下拉           4组 × 10-15次  RIR2  （主升降，垂直拉）
2. BACK_004 胸部支撑划船       4组 × 12-15次  RIR2  （主升降，水平拉）
3. BACK_007 直臂下拉           3组 × 15-20次  RIR1  （辅助）

# 背部增肌日（初学者，有基础器械）
1. BACK_002 高位下拉           3组 × 10-15次  RIR3
2. BACK_003 坐姿绳索划船       3组 × 12-15次  RIR3
3. BACK_004 胸部支撑划船       2组 × 15-20次  RIR2

# 力量导向日（进阶）
1. BACK_001 引体向上（负重）   4组 × 4-6次    RIR2
2. BACK_006 杠铃俯身划船       4组 × 5-8次    RIR3
3. BACK_003 坐姿绳索划船       3组 × 12次     RIR1  （泵感收尾）
```

---

## 更新日志

| 日期 | 变更内容 | 来源 |
|------|----------|------|
| 2025-04 | 初始版本，7个主动作（垂直拉2、水平拉4、直臂孤立1）| RP Hypertrophy, Israetel, NSCA |
| 2025-04 | v1.1：全部variants字段按RP完整变式映射库更新；BACK_005补充官方备注（变式极少）；BACK_006新增躯干屈伸划船、弧形杆、反握EZ杆三个变式 | RP动作库融合 |
