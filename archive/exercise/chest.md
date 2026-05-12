# 胸部动作库 (Chest Exercise Library)
> 动作模式：水平推 / 斜向推 / 飞鸟
> 核心机制：胸大肌通过肩关节水平内收产生力量。锁骨头（上胸）在躯干倾斜30-45°时受力最大；胸骨头和肋骨头（中下胸）在平卧或下斜时受力最大。
> 阻力曲线：自由重量在底部拉伸位负荷最大，顶端减小；绳索和器械在全程提供更恒定张力。
> 训练容量参考（RP）：MV 4-6组/周 → MEV 6-8组/周 → MAV 12-20组/周 → MRV 20-25组/周

---

## 第一层：索引表（每次必须加载）

> 供 `programming_rules.md` 做选择决策用，无需加载完整卡片。

| ID | 动作 | 部位重点 | 器械 | 类型 | 难度 | SFR | 可作主升降 | 长度发力 | 系统疲劳 |
|----|------|----------|------|------|------|-----|------------|----------|----------|
| CHEST_001 | 上斜哑铃卧推 | 上胸（锁骨头） | 哑铃 | 复合 | 中阶 | High | ✅ 首选 | 中长 | 中 |
| CHEST_002 | 平板哑铃卧推 | 中下胸（胸骨头）| 哑铃 | 复合 | 中阶 | High | ✅ 首选 | 中长 | 中高 |
| CHEST_003 | 器械推胸 | 整体 | 器械 | 复合 | 初阶 | High | ✅ 可选 | 中 | 极低 |
| CHEST_004 | 绳索飞鸟 | 中下胸（胸骨头）| 绳索 | 孤立 | 初阶 | High | ❌ 辅助 | 长 | 极低 |
| CHEST_005 | 蝴蝶机夹胸 | 中胸 | 器械 | 孤立 | 初阶 | High | ❌ 辅助 | 长 | 极低 |
| CHEST_006 | 上斜杠铃卧推 | 上胸（锁骨头） | 杠铃 | 复合 | 中阶 | Medium | ✅ 可选 | 中 | 高 |
| CHEST_007 | 俯卧撑 | 整体 | 无 | 复合 | 初阶 | Medium | ⚠️ 无器械时 | 中长 | 低 |

**索引字段说明**
- `SFR`：刺激疲劳比，High = 肌肉刺激多且系统疲劳低
- `长度发力`：长 = 拉伸位张力高（增肌优势），中长 = 兼顾，中 = 收缩位为主
- `系统疲劳`：对CNS和全身恢复能力的消耗，影响同日其他动作的编排
- `可作主升降`：⚠️ 表示条件性可用

---

## 第二层：详细卡片（按需加载）

---

### CHEST_001 · 上斜哑铃卧推（Incline Dumbbell Press）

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

---

### CHEST_002 · 平板哑铃卧推（Flat Dumbbell Bench Press）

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

---

### CHEST_003 · 器械推胸（Machine Chest Press）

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

---

### CHEST_004 · 绳索飞鸟（Cable Flye）

```yaml
id: CHEST_004
name_zh: 绳索飞鸟
name_en: Cable Flye
level: beginner
equipment: [cable_machine]

muscles:
  primary: 胸大肌胸骨头和肋骨头（中下胸）
  secondary: 三角肌前束
  stabilizer: [核心, 肩袖]

torque_angle: long              # 拉伸位张力最高，增肌优势动作
fatigue_type:
  local: very_high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "不建议低于10次" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps效果极佳" }

tempo: "3-1-1-0"                # 强调3秒缓慢离心，拉伸极点停顿1秒

cues:
  - "手肘微弯角度全程锁定，不随动作改变"
  - "想象抱一棵大树，感受胸肌纤维从两侧被强力拉开"
  - "打开（离心）：3秒缓慢对抗绳索，在无痛前提下尽可能向后打开"
  - "收拢（向心）：用胸肌内侧主动夹合，不是手臂用力"
  - "顶部手腕轻微交叉，强化胸肌顶峰收缩感"

errors:
  - error: "肘关节弯曲角度随动作变化（飞鸟变成推胸）"
    consequence: "肱三头肌代偿，胸肌孤立刺激大幅下降"
    fix: "提示'把手肘想象成钩子'，只用胸肌移动"
  - error: "完全伸直手臂"
    consequence: "肱二头肌代偿，关节压力增加"
    fix: "保持手肘始终微屈"
  - error: "身体前倾借力"
    consequence: "失去稳定支点"
    fix: "降低重量，保持躯干直立"

contraindications:
  - { condition: "肩关节前侧不稳定/习惯性脱位", action: "限制打开幅度，或改用CHEST_005" }

variants:
  - name: 俯身绳索飞鸟（Cable Bent Flye）
    difference: "滑轮调低，手臂向上收，更多刺激上胸"
    swap_condition: "需要上胸孤立刺激"
  - name: 反握绳索飞鸟（Underhand Cable Flye）
    difference: "改变肌纤维招募角度，下胸刺激增加"
    swap_condition: "需要变换刺激角度，追求下胸分离感"
  - name: 上斜哑铃飞鸟（Incline Dumbbell Flye）
    difference: "无绳索设备替代，但顶部张力丢失"
    swap_condition: "无绳索设备，目标为上胸"
  - name: 平板哑铃飞鸟（Flat Dumbbell Flye）
    difference: "无绳索时的中下胸飞鸟替代"
    swap_condition: "无绳索设备，目标为中下胸"

progressions: []
regressions: [CHEST_005]
suitable_methods: [straight_sets, drop_sets, myoreps, BFR]

notes:
  - "长度发力动作，与推类复合动作搭配覆盖完整张力曲线"
  - "增肌价值核心在离心拉伸阶段，每组必须强调3秒离心"
  - "系统疲劳极低，适合放在训练日后段"
  - "相比哑铃飞鸟，绳索在顶端保持更高张力，这是绳索的核心优势"
```

---

### CHEST_005 · 蝴蝶机夹胸（Pec Deck / Machine Flye）

```yaml
id: CHEST_005
name_zh: 蝴蝶机夹胸
name_en: Pec Deck Flye
level: beginner
equipment: [pec_deck_machine]

muscles:
  primary: 胸大肌胸骨头（中胸）
  secondary: 三角肌前束（极少）
  stabilizer: 极低

torque_angle: long
fatigue_type:
  local: very_high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "8-10", notes: "可安全推至完全力竭" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "BFR训练效果极佳" }

tempo: "2-1-1-1"                # 离心控制，顶峰停顿1秒强化收缩

cues:
  - "肩胛骨紧贴靠背，全程不要前伸"
  - "想象用手肘内侧去触碰彼此，而不是用手掌发力"
  - "打开时缓慢，感受胸肌被拉伸至极点再换向"
  - "收拢至顶峰停顿1秒，主动感受胸肌内侧挤压"
  - "全程保持肩膀向下，不要耸肩"

errors:
  - error: "耸肩/斜方肌代偿"
    consequence: "胸肌张力转移至斜方肌"
    fix: "肩膀主动向下压，提示'把肩膀离开耳朵'"
  - error: "只在中间范围夹合（不打开到底）"
    consequence: "丧失长度发力的增肌优势"
    fix: "调整座椅，确保打开至充分拉伸位"
  - error: "用动量甩动护垫"
    consequence: "有效刺激大幅下降"
    fix: "降低重量，每次主动控制"
  - error: "向心末端含胸驼背"
    consequence: "脊柱受压，胸肌张力丢失"
    fix: "保持挺胸，肩胛骨全程后缩"

contraindications:
  - { condition: "肩关节前侧不稳定", action: "限制打开幅度，不强求极限ROM" }

variants:
  - name: 器械飞鸟（Machine Flye，把手版）
    difference: "部分器械为手持把手版本，活动幅度略有差异"
    swap_condition: "无Pec Deck机器时替代"

progressions: [CHEST_004]
regressions: []
suitable_methods: [straight_sets, drop_sets, myoreps, BFR]

notes:
  - "稳定性最高的胸肌孤立动作，初学者建立发力感首选"
  - "消除绳索飞鸟中对核心稳定的需求，更专注胸肌孤立"
  - "几乎适用于所有人群，包括伤后恢复期"
  - "训练结尾Myoreps积累有效重复的极佳选择"
```

---

### CHEST_006 · 上斜杠铃卧推（Incline Barbell Bench Press）

```yaml
id: CHEST_006
name_zh: 上斜杠铃卧推
name_en: Incline Barbell Bench Press
recommended_angle: 30-45度
level: intermediate
equipment: [barbell, incline_bench, rack]

muscles:
  primary: 胸大肌锁骨头（上胸）
  secondary: [三角肌前束, 肱三头肌]
  stabilizer: [肩袖, 核心]

torque_angle: mid
fatigue_type:
  local: high
  systemic: high                # ⚠️ 系统疲劳高，影响同日其他动作
  axial_load: medium

rep_ranges:
  strength:    { reps: "3-6",  rpe: "8-9",  notes: "最适合力量导向计划" }
  hypertrophy: { reps: "6-10", rpe: "7-9",  notes: "放在训练日最前段" }

tempo: "2-1-1-0"                # 触胸停顿1秒，爆发推起

cues:
  - "握距：食指对准杠铃纹路外缘（略比肩宽）"
  - "下放至锁骨下方，不是胸口中间"
  - "向心：想象试图将杠铃杆向中间'掰弯'，增加胸大肌收缩感"
  - "推起时杠铃轨迹略向后（朝头顶方向），而非垂直上推"
  - "全程手腕中立，不要过度后弯"

errors:
  - error: "角度过高（>45度）变成肩推"
    consequence: "胸肌参与大幅减少"
    fix: "角度控制在30-40度"
  - error: "杠铃弹胸（借助弹力推起）"
    consequence: "离心刺激丢失，有受伤风险"
    fix: "轻触后停顿1秒再推起"
  - error: "臀部离开凳子"
    consequence: "变成平板卧推，上胸刺激下降"
    fix: "降低重量，臀部全程贴凳"

contraindications:
  - { condition: "肩峰撞击综合征", action: "禁用，改用CHEST_001哑铃版本" }
  - { condition: "腕关节问题", action: "改用CHEST_001哑铃或对握" }
  - { condition: "纯增肌导向计划", action: "慎用，系统疲劳高，SFR不如CHEST_001" }

variants:
  - name: 上斜宽握卧推
    difference: "更多刺激胸肌外侧，减少肱三头肌参与"
    swap_condition: "针对上胸外侧"
  - name: 上斜窄握卧推
    difference: "增加肱三头肌参与"
    swap_condition: "三头肌也是训练重点时"
  - name: 史密斯机上斜卧推
    difference: "固定轨迹，降低技术要求"
    swap_condition: "无保护架或训练搭档"

progressions: ["暂停卧推", "亏损卧推（Deficit Bench）"]
regressions: [CHEST_001]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "力量导向计划的主升降首选，纯增肌计划SFR低于CHEST_001"
  - "⚠️ 系统疲劳高，每周不超过2次，当日不建议再安排其他高系统疲劳复合动作"
  - "需要保护架或训练搭档，不建议独自训练时做到接近力竭"
```

---

### CHEST_007 · 俯卧撑（Push-Up）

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

---

## 编程决策参考

> 供 `programming_rules.md` 快速查阅

### 按训练目标选动作

| 目标 | 首选主升降 | 首选辅助 | 备注 |
|------|------------|----------|------|
| 上胸增肌 | CHEST_001 | CHEST_004（俯身版，滑轮低位） | CHEST_006可选，但系统疲劳高 |
| 中下胸增肌 | CHEST_002, CHEST_003 | CHEST_004, CHEST_005 | — |
| 力量导向 | CHEST_006, CHEST_002 | — | 次数区间调至4-8 |
| 极致泵感/代谢压力 | CHEST_003 | CHEST_005 | 配合Myoreps或递减组 |
| 无器械训练 | CHEST_007 | — | 优先垫高式俯卧撑 |

### 按客户条件筛选

| 条件 | 推荐 | 禁用/慎用 |
|------|------|-----------|
| 初学者 | CHEST_003, CHEST_005, CHEST_007 | CHEST_006禁用 |
| 肩部问题 | CHEST_003, CHEST_005 | CHEST_006禁用，CHEST_001慎用 |
| 纯增肌导向 | CHEST_001, CHEST_002, CHEST_004, CHEST_005 | CHEST_006慎用 |
| 无器械 | CHEST_007（优先垫高变式） | 其余所有 |
| 同日系统疲劳预算紧张 | CHEST_003, CHEST_004, CHEST_005 | CHEST_006 |

### 典型训练日组合示例

```
# 上胸增肌日（中阶，有完整器械）
1. CHEST_001 上斜哑铃卧推     4组 × 8-12次   RIR2  （主升降）
2. CHEST_002 平板哑铃卧推     3组 × 10-12次  RIR2  （次主升降，覆盖中胸）
3. CHEST_004 绳索飞鸟         3组 × 12-15次  RIR1  （孤立，长度发力）
4. CHEST_005 蝴蝶机夹胸       2组 Myoreps         （收尾泵感）

# 极致泵感日（适合减载周或轻训练日）
1. CHEST_003 器械推胸         4组 × 15-20次  RIR1  Myoreps
2. CHEST_005 蝴蝶机夹胸       3组 × 20-25次  RIR0  递减组

# 胸部增肌日（初学者，有基础器械）
1. CHEST_003 器械推胸         3组 × 10-15次  RIR3
2. CHEST_005 蝴蝶机夹胸       3组 × 15-20次  RIR2
3. CHEST_007 俯卧撑           2组 × 力竭

# 无器械日
1. CHEST_007 垫高式俯卧撑     4组 × 15-20次  RIR2
2. CHEST_007 窄距俯卧撑       3组 × 力竭
```

---

## 更新日志

| 日期 | 变更内容 | 来源 |
|------|----------|------|
| 2025-04 | 初始版本，7个主动作 + 变式 | RP Hypertrophy, Israetel |
| 2025-04 | v1.1：新增fatigue_type字段（local/systemic/axial_load）；补充完整变式映射；优化所有卡片cues；索引表新增系统疲劳列；编程决策参考新增力量导向和极致泵感路由 | RP动作库融合 |
