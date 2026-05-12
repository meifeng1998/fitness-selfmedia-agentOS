# 肩部与斜方肌动作库 (Shoulders & Traps Exercise Library)
> 动作模式：肩部屈曲（前束）/ 肩部外展（中束）/ 水平外展（后束）/ 肩胛骨上提（斜方肌）
> 核心机制：三角肌由三个独立肌束组成，必须通过多平面动作分别刺激。前束在推类复合动作中已获大量刺激；中束是打造肩部宽度的关键，恢复极快可承受高频高容量；后束在拉类动作中有部分参与，但孤立刺激收益极高。
> 阻力曲线：哑铃侧平举在顶部收缩位张力最大，底部几乎无张力；绳索侧平举在全程提供恒定张力，拉伸位优势显著；推举类在底部拉伸位负荷最大。
> ⚠️ 前束容量特别说明：前束在推胸/推肩类复合动作中已受大量刺激，独立前束训练通常不必要，编程时优先检查是否已被覆盖。

---

### 各子部位训练容量参考（RP）

| 子部位 | MV | MEV | MAV | MRV | 备注 |
|--------|-----|-----|-----|-----|------|
| 前束（Front Delts） | 0组 | 0-2组 | 6-8组 | 12组 | 推类复合动作已大量覆盖 |
| 中束（Side Delts） | 6组 | 8组 | 16-22组 | 26组 | 极耐疲劳，可高频高容量 |
| 后束（Rear Delts） | 0-6组 | 8组 | 14-20组 | 24组 | 拉类动作有部分覆盖 |
| 斜方肌（Traps） | 0组 | 0-4组 | 12-20组 | 26组 | 硬拉/划船已有大量刺激 |

---

## 第一层：索引表（每次必须加载）

> 供 `programming_rules.md` 做选择决策用，无需加载完整卡片。

| ID | 动作 | 子部位 | 器械 | 类型 | 难度 | SFR | 可作主升降 | 长度发力 | 系统疲劳 |
|----|------|--------|------|------|------|-----|------------|----------|----------|
| SHO_001 | 坐姿哑铃肩推 | 前束/整体 | 哑铃 | 复合 | 中阶 | High | ✅ 首选 | 中长 | 中 |
| SHO_002 | 绳索交叉侧平举 | 中束 | 绳索 | 孤立 | 初阶 | High | ✅ 首选 | 长 | 极低 |
| SHO_003 | 哑铃侧平举 | 中束 | 哑铃 | 孤立 | 初阶 | High | ✅ 首选 | 中（顶峰）| 极低 |
| SHO_004 | 绳索面拉 | 后束/肩袖 | 绳索 | 孤立 | 初阶 | High | ✅ 首选 | 中 | 极低 |
| SHO_005 | 器械反向飞鸟 | 后束 | 器械 | 孤立 | 初阶 | High | ✅ 首选 | 中 | 极低 |
| SHO_006 | 哑铃耸肩 | 斜方肌上部 | 哑铃 | 孤立 | 初阶 | High | ✅ 首选 | 中长 | 中 |
| SHO_007 | 杠铃直立划船 | 中束/斜方肌 | 杠铃 | 复合 | 中阶 | Medium | ⚠️ 肩部健康时 | 中 | 中高 |

**索引字段说明**
- `SFR`：刺激疲劳比，High = 肌肉刺激多且系统疲劳低
- `长度发力`：长 = 拉伸位张力高（增肌优势），中 = 收缩/顶峰位为主
- `系统疲劳`：对CNS和全身恢复能力的消耗
- `可作主升降`：⚠️ 表示条件性可用

---

## 第二层：详细卡片（按需加载）

---

### SHO_001 · 坐姿哑铃肩推（Seated Dumbbell Shoulder Press）

```yaml
id: SHO_001
name_zh: 坐姿哑铃肩推
name_en: Seated Dumbbell Shoulder Press
level: intermediate
equipment: [dumbbell, adjustable_bench]

muscles:
  primary: 三角肌前束
  secondary: [三角肌中束, 肱三头肌, 上胸肌]
  stabilizer: [肩袖肌群, 核心]

torque_angle: mid_to_long       # 底部推起阶段肩部肌群受力最大
fatigue_type:
  local: high
  systemic: medium              # 坐姿靠背支撑，下背部疲劳远低于站姿版本
  axial_load: low               # 靠背支撑分担轴向负荷

rep_ranges:
  strength:    { reps: "5-8",   rpe: "8-9",  notes: "力量导向" }
  hypertrophy: { reps: "8-15",  rpe: "7-9",  notes: "主要增肌区间，底部停顿1秒" }
  pump:        { reps: "15-20", rpe: "6-7",  notes: "收尾泵感" }

tempo: "2-1-1-0"                # 2秒离心，底部停顿1秒消除惯性，爆发推起

cues:
  - "手肘方向：略向斜前方（肩胛骨平面），不要完全向两侧打开成T字"
  - "哑铃下放至耳垂高度或略低，充分感受肩部拉伸"
  - "推起时想象将肱骨向内聚拢推向天花板，而非单纯伸直手臂"
  - "全程背部贴紧靠背，不要反弓变成上斜卧推"
  - "顶部手肘微屈不完全锁定，保持三角肌持续张力"

errors:
  - error: "背部过度反弓"
    consequence: "变成上斜卧推，胸肌代偿，前束刺激下降"
    fix: "降低重量，背部全程贴紧靠背"
  - error: "手肘完全向两侧打开（T字型）"
    consequence: "肩峰空间压缩，撞击风险增加"
    fix: "手肘保持在肩胛骨平面（略向前）"
  - error: "底部不放到全程（缩短ROM）"
    consequence: "肩部拉伸不充分，刺激减少"
    fix: "哑铃下放至耳垂高度，感受肩部充分拉伸"

contraindications:
  - { condition: "肩峰撞击综合征", action: "改用对握（Neutral Grip）或限制下放深度" }
  - { condition: "肩袖急性损伤", action: "禁用，替换为绳索侧平举类孤立动作" }

variants:
  - name: 坐姿杠铃肩推（Seated Barbell Shoulder Press）
    difference: "更大重量，稳定性要求低；但哑铃版轨迹更自由，对肩关节更友好"
    swap_condition: "追求最大负荷，或无哑铃设备时"
  - name: 站姿肩推（Standing Overhead Press）
    difference: "核心和竖脊肌高度参与，全身整合性强；系统疲劳更高"
    swap_condition: "力量运动员或需要训练整体推力时"
  - name: 器械肩推（Machine Shoulder Press）
    difference: "固定轨迹，稳定性最高，适合初学者建立推肩模式"
    swap_condition: "初学者，或肩部有轻微不适时"
  - name: 史密斯机肩推（Smith Machine Shoulder Press）
    difference: "固定轨迹，可单独调整重量，适合无保护架时"
    swap_condition: "无训练搭档，需要更安全地训练时"
  - name: 前平举类（Front Raise）
    difference: "孤立前束，排除中束参与；通常不必要（推类动作已充分覆盖前束）"
    swap_condition: "极少推类训练且前束明显落后时"

progressions: ["站姿杠铃推举（增加整体挑战）"]
regressions: ["器械肩推"]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "推类日/肩日的首选主升降，前束刺激最充分的复合动作"
  - "前束在推胸日已有大量刺激，编程前检查是否需要单独安排"
  - "系统疲劳中等，同日安排侧平举/面拉类孤立动作无压力"
  - "协同肌疲劳：肱三头肌会被消耗，同日三头专项组数相应减少"
```

---

### SHO_002 · 绳索交叉侧平举（Cable Cross Body Lateral Raise）

```yaml
id: SHO_002
name_zh: 绳索交叉侧平举
name_en: Cable Cross Body Lateral Raise
alias: 交叉绳索侧平举
level: beginner
equipment: [cable_machine]

muscles:
  primary: 三角肌中束
  secondary: 三角肌后束（轻度）
  stabilizer: [核心, 肩袖]

torque_angle: long              # ✅ 绳索在底部肌肉被拉长时仍提供极大张力，弥补哑铃版的核心缺陷
fatigue_type:
  local: very_high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "12-20", rpe: "7-9",  notes: "感受中束全程张力" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps效果极佳" }

tempo: "3-1-1-0"                # 3秒缓慢离心，底端跨越身体前方停顿1秒感受极致拉伸

cues:
  - "滑轮调至大腿高度，手从身体前方交叉拉起"
  - "想象正在'拔出一把剑'，对抗绳索拉力保持全程控制"
  - "底部允许手臂充分跨越身体中线，感受中束从底部被最大拉伸"
  - "离心阶段缓慢3秒，在底部拉伸极点停顿1秒再换向"
  - "全程手肘微屈锁定，不随动作改变肘关节角度"

errors:
  - error: "站位离滑轮太近（阻力曲线不均匀）"
    consequence: "底部无拉伸张力，失去绳索版本的核心优势"
    fix: "站在滑轮侧方，确保底部绳索对手臂有明显拉力"
  - error: "身体过度扭转借力"
    consequence: "借助躯干旋转，中束孤立性下降"
    fix: "核心收紧，躯干保持稳定，只有手臂在运动"
  - error: "肘关节角度变化（飞鸟化）"
    consequence: "肱三头肌介入"
    fix: "手肘微屈并全程固定"

contraindications:
  - { condition: "无绳索设备", action: "改用SHO_003哑铃侧平举" }

variants:
  - name: 倾斜绳索侧平举（Leaning Cable Lateral Raise）
    difference: "身体向滑轮方向倾斜，进一步增加底部拉伸幅度"
    swap_condition: "追求更大拉伸感，或需要变换刺激角度时"
  - name: 单臂绳索侧平举（Single Arm Cable Lateral Raise）
    difference: "绳索从同侧或对侧引导，可精确控制每侧训练量"
    swap_condition: "左右中束发展不平衡时"

progressions: ["倾斜绳索侧平举"]
regressions: [SHO_003]
suitable_methods: [straight_sets, drop_sets, myoreps]

notes:
  - "近年RP和当代增肌科学最推崇的中束动作，拉伸位优势弥补了哑铃侧平举的底部缺陷"
  - "与哑铃侧平举覆盖不同张力区间，两者搭配可获得完整刺激曲线"
  - "系统疲劳极低，可放在任意训练日的任意位置"
  - "中束恢复极快，此动作可每周高频出现（3-4次）"
```

---

### SHO_003 · 哑铃侧平举（Dumbbell Lateral Raise）

```yaml
id: SHO_003
name_zh: 哑铃侧平举
name_en: Dumbbell Lateral Raise
level: beginner
equipment: [dumbbell]

muscles:
  primary: 三角肌中束
  secondary: [三角肌前束, 斜方肌上部]
  stabilizer: 核心（轻度）

torque_angle: short_to_mid      # 顶部手臂平举时张力最大，底部几乎无张力
fatigue_type:
  local: very_high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "12-20", rpe: "7-9",  notes: "避免使用低于10次的大重量借力" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps中束代谢产物响应极佳" }

tempo: "2-0-1-1"                # 控制下放，顶峰可停顿1秒消除斜方肌借力冲动

cues:
  - "小指微向上（拇指略低），让中束更充分参与"
  - "想象把手里的水桶向两侧倒空，而不是单纯向上举"
  - "手臂微屈锁定，举至与肩同高即可，不要超过耳朵高度"
  - "底部不需要完全垂直贴紧身体，保持轻微外展维持中束张力"
  - "全程不要耸肩，斜方肌代偿会显著降低中束刺激"

errors:
  - error: "使用过大重量导致躯干摇晃借力"
    consequence: "有效刺激大幅下降，腰椎压力增加"
    fix: "降低重量，每次都是主动控制的干净次数"
  - error: "耸肩过早（斜方肌主导）"
    consequence: "中束刺激被斜方肌抢走"
    fix: "肩膀主动下沉，提示'肩膀离开耳朵'"
  - error: "手肘超过手腕高度（变成直立划船）"
    consequence: "动作模式改变，增加肩峰撞击风险"
    fix: "保持手腕高于或等于手肘"

contraindications:
  - { condition: "肩部有弹响", action: "向斜前方（肩胛骨平面）举起，减少肩峰压力" }

variants:
  - name: 器械侧平举（Machine Lateral Raise）
    difference: "固定轨迹，全程恒定张力，适合初学者建立中束神经连接"
    swap_condition: "初学者或哑铃控制不稳时"
  - name: 顶峰停顿侧平举（Top Hold Lateral Raise）
    difference: "顶部停顿2-3秒，增加顶峰等长收缩刺激"
    swap_condition: "需要强化顶峰收缩，或训练结尾泵感变式"
  - name: 拇指朝下侧平举（Thumbs Down Lateral Raise）
    difference: "内旋手臂使拇指向下，理论上增加中束激活；但需确认肩峰有足够空间"
    swap_condition: "中束感受不佳时尝试，但有肩峰问题者禁用"

progressions: [SHO_002]
regressions: ["器械侧平举"]
suitable_methods: [straight_sets, drop_sets, myoreps]

notes:
  - "打造肩部宽度的必做动作，几乎所有训练计划都应包含"
  - "与SHO_002搭配可覆盖收缩位（哑铃）和拉伸位（绳索）完整张力曲线"
  - "中束极耐疲劳，可每周3-4次高频出现"
  - "系统疲劳极低，可放在推日/拉日/肩日任意时段"
```

---

### SHO_004 · 绳索面拉（Cable Rope Facepull）

```yaml
id: SHO_004
name_zh: 绳索面拉
name_en: Cable Rope Facepull
level: beginner
equipment: [cable_machine, rope_attachment]

muscles:
  primary: 三角肌后束
  secondary: [肩袖肌群（外旋）, 中下斜方肌, 菱形肌]
  stabilizer: [核心, 肩胛骨稳定肌]

torque_angle: short_to_mid      # 顶部肩外旋收缩位张力最大
fatigue_type:
  local: high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "12-20", rpe: "7-9",  notes: "强调顶部外旋停顿" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps效果好，也适合热身" }

tempo: "2-1-2-1"                # 2秒向心，顶部停顿1秒感受外旋，2秒缓慢离心

cues:
  - "绳索高度：与面部平行或略高于头部"
  - "将绳索向脸部（鼻梁/额头位置）拉，同时双手向两侧强力撕开"
  - "顶点：双手分开，手肘后撤，展示'双头肌'姿势（充分肩外旋）"
  - "顶部停顿1秒，感受后束和肩袖的最大收缩"
  - "离心阶段允许肩胛骨被重量稍微前拉，获得轻微拉伸"

errors:
  - error: "只做划船，没有肩外旋（双手没有分开）"
    consequence: "变成后束划船，错过肩袖外旋的核心价值"
    fix: "确保顶点双手分开，手肘高于手腕"
  - error: "身体前后摇晃借力"
    consequence: "有效刺激下降"
    fix: "核心收紧，站姿稳定，或改用跪姿版本"
  - error: "绳索高度过低"
    consequence: "动作轨迹改变，后束参与不充分"
    fix: "将绳索调至与脸平行位置"

contraindications:
  - { condition: "无绳索设备", action: "改用SHO_005器械反向飞鸟或俯身哑铃侧平举" }

variants:
  - name: 跪姿绳索面拉（Kneeling Cable Facepull）
    difference: "跪地消除腿部和躯干借力，孤立性更高"
    swap_condition: "站姿容易摇晃借力时"
  - name: 哑铃面拉（Dumbbell Facepull）
    difference: "无绳索时替代；重力方向不同，顶部收缩感略有差异"
    swap_condition: "无绳索设备"
  - name: 上斜哑铃面拉（Incline Dumbbell Facepull）
    difference: "俯卧在上斜凳，完全消除借力，孤立后束"
    swap_condition: "需要更高孤立性，有上斜凳时"
  - name: 杠铃面拉（Barbell Facepull）
    difference: "可用更大重量；但固定握距限制了外旋幅度"
    swap_condition: "无绳索，有杠铃时"

progressions: []
regressions: [SHO_005]
suitable_methods: [straight_sets, myoreps, pause_reps]

notes:
  - "兼具增肌（后束）和肩部健康（肩袖外旋）双重价值，几乎所有人都应包含"
  - "现代人圆肩体态的对抗动作：加强后束和外旋可改善体态"
  - "系统疲劳极低，适合在推日末段作为拮抗动作，或作为热身"
  - "可在推日与拉日都出现：推日补充后束，拉日强化外旋"
```

---

### SHO_005 · 器械反向飞鸟（Machine Reverse Flye）

```yaml
id: SHO_005
name_zh: 器械反向飞鸟
name_en: Machine Reverse Flye
alias: Pec Deck 反向使用
level: beginner
equipment: [reverse_flye_machine_or_pec_deck]

muscles:
  primary: 三角肌后束
  secondary: [菱形肌, 中斜方肌]
  stabilizer: 极低（器械支撑）

torque_angle: short_to_mid      # 顶部水平外展收缩位张力最大
fatigue_type:
  local: very_high              # 固定轨迹消除代偿，后束局部疲劳极高
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "12-20", rpe: "8-10", notes: "可安全推至完全力竭" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps后束代谢压力极高" }

tempo: "2-0-1-1"                # 控制离心，顶峰停顿1秒强化后束收缩

cues:
  - "将胸口死死贴住靠垫，全程不要离开"
  - "手臂微屈锁定，想象用手背（或手肘外侧）将把手向后扫开"
  - "双手向后打开至与躯干平齐，感受后束最大收缩"
  - "顶部停顿1秒，主动挤压后束"
  - "全程保持肩膀下沉，不要耸肩让斜方肌代偿"

errors:
  - error: "胸部离开靠垫（躯干抬起借力）"
    consequence: "失去固定支撑，代偿增加，孤立性下降"
    fix: "降低重量，全程胸部贴紧垫子"
  - error: "耸肩（斜方肌代偿）"
    consequence: "后束刺激被斜方肌抢走"
    fix: "肩膀主动向下，提示'肩膀离开耳朵'"
  - error: "打开幅度过大（超过躯干平面）"
    consequence: "张力从后束转移至背部"
    fix: "双手打开至与躯干平齐即停"

contraindications:
  - { condition: "无专用器械", action: "改用SHO_004绳索面拉或俯身哑铃侧平举" }

variants:
  - name: 俯身哑铃侧平举（Bent Over Lateral Raise）
    difference: "俯身站姿，哑铃版本；活动幅度更自由，但借力风险较高"
    swap_condition: "无器械时，或需要更大ROM时"
  - name: 上斜哑铃侧平举（Incline Dumbbell Lateral Raise）
    difference: "俯卧在上斜凳，消除躯干摇晃代偿，孤立性更高"
    swap_condition: "俯身站姿借力过多，有上斜凳时"
  - name: 单臂绳索后束平举（Single Arm Cable Rear Delt Raise）
    difference: "绳索提供全程恒定张力，底部拉伸感优于器械版"
    swap_condition: "需要更强拉伸位刺激，或左右不平衡时"

progressions: [SHO_004]
regressions: []
suitable_methods: [straight_sets, drop_sets, myoreps]

notes:
  - "后束最纯粹的孤立动作，固定轨迹排除所有代偿"
  - "系统疲劳极低，适合放在拉日/肩日任意位置"
  - "与SHO_004绳索面拉搭配可全面覆盖后束：面拉强调外旋，反向飞鸟强调水平外展"
  - "后束极耐疲劳，可每周高频训练"
```

---

### SHO_006 · 哑铃耸肩（Dumbbell Shrug）

```yaml
id: SHO_006
name_zh: 哑铃耸肩
name_en: Dumbbell Shrug
level: beginner
equipment: [dumbbell]

muscles:
  primary: 斜方肌上部
  secondary: [肩胛提肌, 菱形肌]
  stabilizer: [核心, 握力]

torque_angle: mid_to_long       # 底部肩胛下压位拉伸充分，顶部挤压收缩
fatigue_type:
  local: high
  systemic: medium              # 大重量哑铃，系统疲劳中等
  axial_load: medium            # 哑铃版轴向负荷远低于杠铃版

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "顶部停顿1秒强化斜方肌收缩" }
  pump:        { reps: "15-25", rpe: "6-7",  notes: "高次数代谢压力效果好" }

tempo: "2-1-1-1"                # 底部肩膀完全下沉停顿1秒，顶部挤压停顿1秒

cues:
  - "底部：让肩膀完全向下沉，感受斜方肌被充分拉伸"
  - "向心：想象试图用肩膀去触碰耳朵，纯粹的上提动作"
  - "顶部：停顿1秒，感受斜方肌最大收缩"
  - "手臂全程伸直，只是重量的挂钩，不参与发力"
  - "绝对不要旋转肩膀：只是纯粹的上下运动"

errors:
  - error: "在顶部旋转/画圈肩膀"
    consequence: "不增加肌肉刺激，反而增加颈椎和肩关节磨损风险"
    fix: "耸肩只有上下运动，没有旋转"
  - error: "头部前伸（颈部压力）"
    consequence: "颈椎压力增加"
    fix: "保持头部中立，下巴微收"
  - error: "底部不完全下沉（缩短ROM）"
    consequence: "斜方肌拉伸不充分"
    fix: "每次底部让肩膀完全下沉至最低"

contraindications:
  - { condition: "颈椎病急性期", action: "禁用，待恢复后以轻重量谨慎重新开始" }
  - { condition: "下背部伤病", action: "改用坐姿哑铃耸肩，消除站姿轴向负荷" }

variants:
  - name: 杠铃耸肩（Barbell Shrug）
    difference: "可承载更大绝对重量；但轴向负荷更高，握力更易成为瓶颈"
    swap_condition: "追求最大负荷，腰椎无问题时"
  - name: 坐姿哑铃耸肩（Seated Dumbbell Shrug）
    difference: "坐姿消除下背部轴向负荷，更专注斜方肌孤立"
    swap_condition: "下背部有不适，或需要更高孤立性时"
  - name: 六角杠铃耸肩（Trap Bar Shrug）
    difference: "重心居中，下背部压力最低，握力分布更自然"
    swap_condition: "有六角杠铃设备，是大重量耸肩的最佳选择"
  - name: 俯身哑铃耸肩（Bent Over Dumbbell Shrug）
    difference: "更多刺激中斜方肌和菱形肌，改变发力角度"
    swap_condition: "需要针对中斜方肌时"
  - name: 绳索侧向耸肩（Cable Side Shrug）
    difference: "单侧绳索从侧面提供阻力，改变斜方肌的拉力角度"
    swap_condition: "左右斜方肌发展不平衡时"

progressions: ["杠铃耸肩", "六角杠铃耸肩"]
regressions: ["坐姿哑铃耸肩"]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "斜方肌在硬拉和划船中已受大量刺激，编程前检查是否需要额外专项训练"
  - "哑铃版比杠铃版对腰椎更友好，推荐作为默认版本"
  - "顶部停顿是关键：不停顿的耸肩大幅降低肌肉时间张力"
  - "握力常成为瓶颈，可使用助力带延长有效组数"
```

---

### SHO_007 · 杠铃直立划船（Barbell Upright Row）

```yaml
id: SHO_007
name_zh: 杠铃直立划船
name_en: Barbell Upright Row
level: intermediate
equipment: [barbell]

muscles:
  primary: [三角肌中束, 斜方肌上部]
  secondary: [三角肌前束, 肱二头肌]
  stabilizer: [核心, 竖脊肌]

torque_angle: mid               # 顶部提至胸部时张力最大
fatigue_type:
  local: high
  systemic: medium_high         # 大重量复合动作，系统疲劳中高
  axial_load: medium            # 站姿持重，轴向负荷中等

rep_ranges:
  hypertrophy: { reps: "8-15",  rpe: "7-9",  notes: "不要超过胸部中线高度" }
  pump:        { reps: "15-20", rpe: "6-7" }

tempo: "2-1-1-0"                # 控制离心下放，顶点微停顿

cues:
  - "握距与肩同宽或略宽（窄握会加剧肩峰撞击）"
  - "手肘始终高于手腕，用手肘带动动作向上"
  - "提至胸部下沿或中部即停，不要提到下巴高度"
  - "全程杠铃贴近身体运动"
  - "靠腿部和腰部借力摇摆"

errors:
  - error: "握距过窄且提至下巴高度"
    consequence: "肩关节极度内旋+上举，肩峰撞击风险极高"
    fix: "扩宽握距至肩宽，只提至胸部中线高度"
  - error: "腿部/腰部借力摇摆"
    consequence: "有效刺激下降，腰椎压力增加"
    fix: "核心收紧，站姿稳定，重量完全靠上肢控制"

contraindications:
  - { condition: "肩峰撞击综合征", action: "禁用，替换为SHO_002/SHO_003侧平举类" }
  - { condition: "肩袖损伤", action: "禁用" }
  - { condition: "腕关节不适", action: "改用哑铃直立划船（腕关节可自由旋转）" }

variants:
  - name: 哑铃直立划船（Dumbbell Upright Row）
    difference: "腕关节可自由旋转，肩峰压力略小于杠铃版"
    swap_condition: "腕关节有不适，或肩部感受不佳时"
  - name: 绳索直立划船（Cable Upright Row）
    difference: "全程恒定张力，底部拉伸刺激更强"
    swap_condition: "需要更均匀的阻力曲线时"
  - name: 史密斯机直立划船（Smith Machine Upright Row）
    difference: "固定轨迹，稳定性更高"
    swap_condition: "无自由重量设备时"

progressions: []
regressions: [SHO_002, SHO_003]
suitable_methods: [straight_sets]

notes:
  - "⚠️ 肩部最具争议的动作之一，肩峰撞击风险较高"
  - "有肩部历史问题的客户建议直接用侧平举替代，刺激效果相当但风险极低"
  - "若使用，握距和提举高度是控制风险的两个关键变量"
  - "系统疲劳中高，不建议与其他高疲劳肩部动作同日大量叠加"
```

---

## 编程决策参考

> 供 `programming_rules.md` 快速查阅

### 肩部训练的核心原则

```
前束编程检查（必须执行）:
  推胸日已有 ≥3组 复合推类动作
  → 前束 weekly_volume 已达 MEV（0-2组），通常无需专项训练
  → 只有当前束明显落后时才单独安排 SHO_001

中束编程原则:
  → 极耐疲劳，可每周 3-4 次出现
  → SHO_002（绳索，拉伸位）+ SHO_003（哑铃，收缩位）搭配覆盖完整张力曲线
  → 从 MEV（8组/周）开始，可逐步推至 MAV（16-22组/周）

后束编程原则:
  → 拉日已有覆盖（划船类动作），但孤立刺激收益极高
  → SHO_004（面拉，外旋）+ SHO_005（反向飞鸟，水平外展）双动作组合
  → 推日末段加入面拉是绝佳的拮抗动作安排

斜方肌编程检查:
  → 硬拉/划船日已有大量刺激
  → 只有斜方肌明显落后或有专项需求时才安排 SHO_006
```

### 按训练目标选动作

| 目标 | 首选主升降 | 首选辅助 | 备注 |
|------|------------|----------|------|
| 肩部整体宽度（3D感）| SHO_002, SHO_003 | SHO_004 | 中束优先 |
| 肩部整体质量/厚度 | SHO_001 | SHO_002, SHO_004 | 推举+中束+后束 |
| 体态改善/肩部健康 | SHO_004 | SHO_005 | 后束和外旋优先 |
| 斜方肌发展 | SHO_006 | — | 确认硬拉/划船已有覆盖 |

### 按客户条件筛选

| 条件 | 推荐 | 禁用/慎用 |
|------|------|-----------|
| 初学者 | SHO_003, SHO_004, SHO_005 | SHO_007慎用 |
| 肩峰撞击综合征 | SHO_002, SHO_003, SHO_004, SHO_005 | SHO_007绝对禁用，SHO_001慎用 |
| 颈椎病 | SHO_002, SHO_003, SHO_004, SHO_005 | SHO_006慎用 |
| 腰椎伤病 | 所有（肩部动作轴向负荷普遍较低）| SHO_007（站姿）慎用 |
| 圆肩/体态问题 | SHO_004（优先）, SHO_005 | — |

### 典型训练日组合示例

```
# 肩日（独立肩部训练，中阶）
1. SHO_001 坐姿哑铃肩推       4组 × 8-12次   RIR2  （前束/整体复合）
2. SHO_002 绳索交叉侧平举     4组 × 15-20次  RIR1  （中束，拉伸位）
3. SHO_003 哑铃侧平举         3组 × 15-20次  RIR1  （中束，收缩位）
4. SHO_004 绳索面拉           3组 × 15-20次  RIR1  （后束+外旋）

# 推日末段补充（胸推后的肩部补充）
1. SHO_002 绳索交叉侧平举     3组 × 15-20次  RIR1  （中束）
2. SHO_004 绳索面拉           3组 × 15-20次  RIR1  （后束，拮抗推类）

# 肩部3D感专项日（中束高容量）
1. SHO_002 绳索交叉侧平举     4组 × 15-20次  RIR1
2. SHO_003 哑铃侧平举         4组 Myoreps
3. SHO_005 器械反向飞鸟       3组 × 15-20次  RIR1
4. SHO_004 绳索面拉           2组 Myoreps

# 体态改善导向（圆肩/前倾体态客户）
→ 每次推胸日末段加入：
  SHO_004 绳索面拉             3组 × 15-20次
→ 拉日额外加入：
  SHO_005 器械反向飞鸟         3组 × 15-20次
```

---

## 更新日志

| 日期 | 变更内容 | 来源 |
|------|----------|------|
| 2025-04 | 初始版本，7个主动作（前束1、中束2、后束2、斜方肌1、复合1）| RP Hypertrophy, Israetel, NSCA |
