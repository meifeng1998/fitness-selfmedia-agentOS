# 手臂动作库 (Arms Exercise Library)
> 动作模式：肘关节屈曲（二头肌）/ 肘关节伸展（三头肌）/ 腕关节屈伸（前臂）
> 核心机制：肱二头肌负责肘屈曲和前臂旋后，对长度发力（拉伸位）反应极好；肱三头肌长头跨越肩关节，**必须通过过头伸展让长头在拉伸位工作**，否则三头肌体积无法充分发展；前臂在硬拉/划船中已受大量刺激，孤立训练按需补充。
> 阻力曲线：哑铃弯举在中段力矩最大，底部和顶部张力下降；绳索弯举全程恒定张力；上斜哑铃弯举在底部拉伸位张力极高；过头臂屈伸在底部拉伸位对三头肌长头刺激最充分。
> ⚠️ 三头肌容量特别说明：三头肌在推胸/推肩类复合动作中已受大量刺激，编程前需检查协同疲劳累积，避免总容量超出MRV。

---

### 各子部位训练容量参考（RP）

| 子部位 | MV | MEV | MAV | MRV | 备注 |
|--------|-----|-----|-----|-----|------|
| 肱二头肌（Biceps） | 4-6组 | 8组 | 14-20组 | 26组 | 恢复极快，可高频；拉类动作已有溢出 |
| 肱三头肌（Triceps） | 4组 | 6组 | 10-14组 | 18组 | 推类复合动作已大量消耗，MRV远低于二头肌 |
| 前臂（Forearms） | 0组 | 2-4组 | 6-12组 | 16-20组 | 握力在硬拉/划船中已被大量使用 |

---

## 第一层：索引表（每次必须加载）

> 供 `programming_rules.md` 做选择决策用，无需加载完整卡片。

| ID       | 动作       | 子部位         | 器械       | 类型  | 难度  | SFR    | 可作主升降 | 长度发力  | 系统疲劳 |
| -------- | -------- | ----------- | -------- | --- | --- | ------ | ----- | ----- | ---- |
| ARMS_001 | EZ杆/杠铃弯举 | 肱二头肌        | 杠铃/EZ杆   | 孤立  | 初阶  | High   | ✅ 首选  | 中长    | 极低   |
| ARMS_002 | 上斜哑铃弯举   | 肱二头肌（长头）    | 哑铃       | 孤立  | 中阶  | High   | ✅ 首选  | 长     | 极低   |
| ARMS_003 | 牧师凳弯举    | 肱二头肌（短头）    | 器械/自由    | 孤立  | 初阶  | High   | ✅ 首选  | 中（顶峰） | 极低   |
| ARMS_004 | 过头臂屈伸    | 肱三头肌（长头）    | 绳索/哑铃    | 孤立  | 中阶  | High   | ✅ 首选  | 长     | 极低   |
| ARMS_005 | 绳索三头下压   | 肱三头肌（外/内侧头） | 绳索       | 孤立  | 初阶  | High   | ✅ 首选  | 中（顶峰） | 极低   |
| ARMS_006 | 锤式弯举     | 肱肌/肱桡肌      | 哑铃/绳索    | 孤立  | 初阶  | High   | ✅ 可选  | 中     | 极低   |
| ARMS_007 | 碎颅式      | 肱三头肌整体      | 杠铃/哑铃    | 孤立  | 中阶  | Medium | ✅ 可选  | 中长    | 低    |
| ARMS_008 | 腕弯举      | 前臂屈肌        | 杠铃/哑铃/绳索 | 孤立  | 初阶  | High   | ❌ 辅助  | 中长    | 极低   |

**索引字段说明**
- `SFR`：刺激疲劳比，High = 肌肉刺激多且系统疲劳低
- `长度发力`：长 = 拉伸位张力高（增肌优势），中长 = 兼顾，中 = 收缩/顶峰位为主
- `系统疲劳`：对CNS和全身恢复能力的消耗
- `可作主升降`：⚠️ 表示条件性可用
- ⚠️ 锤式弯举（ARMS_006）主要目标为肱肌/肱桡肌，**不计入肱二头肌组数**

---

## 第二层：详细卡片（按需加载）

---

### ARMS_001 · EZ杆/杠铃弯举（EZ Bar / Barbell Curl）

```yaml
id: ARMS_001
name_zh: EZ杆弯举
name_en: EZ Bar Curl / Barbell Curl
level: beginner
equipment: [ez_bar_or_barbell]

muscles:
  primary: 肱二头肌整体
  secondary: [肱肌, 肱桡肌, 前臂屈肌]
  stabilizer: 核心（轻度）

torque_angle: mid_to_long       # 中段力矩最大，底部完全伸直时拉伸充分
fatigue_type:
  local: high
  systemic: very_low
  axial_load: none

rep_ranges:
  strength:    { reps: "5-8",   rpe: "8-9",  notes: "较少用于纯力量" }
  hypertrophy: { reps: "8-12",  rpe: "7-9",  notes: "主要增肌区间" }
  pump:        { reps: "12-20", rpe: "6-7",  notes: "Myoreps效果好" }

tempo: "2-0-1-1"                # 2秒控制离心，底部完全伸直，爆发向心，顶峰停顿1秒

cues:
  - "大臂紧贴身体两侧，全程不要让肱骨前移"
  - "底部手臂完全伸直，感受肱二头肌充分拉伸"
  - "向心：想象手肘是固定铰链，只用二头肌将前臂向上卷"
  - "顶部不要把手肘抬高（肩膀代偿），停顿1秒感受顶峰收缩"
  - "躯干全程静止，绝对不用腰部/臀部摇摆借力"

errors:
  - error: "躯干前后摇晃（顶胯借力）"
    consequence: "有效刺激大幅下降，腰椎压力增加"
    fix: "降低重量，站姿核心收紧，每次都是干净次数"
  - error: "底部不完全伸直（缩短ROM）"
    consequence: "拉伸刺激不足，丧失中长长度发力优势"
    fix: "每次底部完全伸直，感受二头肌被充分拉长"
  - error: "手肘向前抬高（肩屈曲）"
    consequence: "三角肌前束代偿，二头肌孤立性下降"
    fix: "大臂钉死在体侧，只有前臂在运动"

contraindications:
  - { condition: "直杆导致手腕/肘外侧疼痛", action: "切换至EZ曲杆（减少尺偏压力）或哑铃版本" }
  - { condition: "网球肘急性期", action: "禁用，改用ARMS_006锤式弯举（中立握减少肘部扭矩）" }

variants:
  - name: 交替哑铃弯举（Alternating Dumbbell Curl）
    difference: "单侧交替，允许旋后动作强化二头肌收缩感；重量略低但控制更精准"
    swap_condition: "需要更强旋后感受，或左右不平衡时"
  - name: 双臂哑铃弯举（Bilateral Dumbbell Curl）
    difference: "双手同时，活动幅度自由，腕关节压力低于直杆"
    swap_condition: "无EZ杆/杠铃，或腕关节有不适时"
  - name: 绳索EZ杆弯举（Cable EZ Bar Curl）
    difference: "绳索提供全程恒定张力，底部拉伸位也有张力"
    swap_condition: "需要更均匀的阻力曲线，或训练结尾积累代谢压力时"

progressions: ["负重弯举", "绳索版增加底部张力"]
regressions: [ARMS_003]
suitable_methods: [straight_sets, myoreps, pause_reps]

notes:
  - "肱二头肌增肌的首选负荷动作，可承载最大绝对重量"
  - "背部拉日已消耗肱二头肌，当日安排组数相应减少2-3组"
  - "系统疲劳极低，可安排在任何训练日，不影响其他大肌群"
  - "EZ杆版比直杆版对腕关节更友好，推荐作为默认首选"
```

---

### ARMS_002 · 上斜哑铃弯举（Incline Dumbbell Curl）

```yaml
id: ARMS_002
name_zh: 上斜哑铃弯举
name_en: Incline Dumbbell Curl
level: intermediate
equipment: [dumbbell, incline_bench]
recommended_angle: 45-60度（角度越低拉伸越极端，量力而行）

muscles:
  primary: 肱二头肌（尤其长头）
  secondary: [肱肌, 前臂屈肌]
  stabilizer: 肩袖（轻度）

torque_angle: long              # ✅ 手臂置于身体后侧，底部拉伸位张力极高
fatigue_type:
  local: very_high              # 长头在极度拉伸下产生极强局部疲劳
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-15", rpe: "7-9",  notes: "强调底部停顿1秒，感受撕裂感" }
  pump:        { reps: "15-20", rpe: "6-7",  notes: "递减组效果极佳" }

tempo: "3-1-1-0"                # 3秒缓慢离心，底部拉伸极点停顿1秒消除借力，平稳举起

cues:
  - "长凳调至45-60度上斜，身体靠在凳背上，手臂自然向下垂"
  - "大臂全程不要前移，保持紧贴凳背两侧"
  - "底部允许负重将手臂完全拉直，感受肩前侧和二头肌的深度拉伸"
  - "底部停顿1秒，消除弹性借力后再发力举起"
  - "向心时只弯曲手肘，大臂绝不向前摆动"

errors:
  - error: "向心时大臂向前移动（肩屈曲代偿）"
    consequence: "张力从二头肌转移至三角肌前束，失去孤立意义"
    fix: "大臂钉死在凳背，只有前臂在运动"
  - error: "底部不完全伸直（缩短ROM）"
    consequence: "丧失长长度发力的核心增肌优势"
    fix: "每次底部完全放松，感受充分拉伸"
  - error: "长凳角度过低（<40度）"
    consequence: "肩关节前侧过度牵拉，不适感强"
    fix: "调高凳背角度至45-60度，在有效拉伸的基础上保持舒适"

contraindications:
  - { condition: "肩关节前侧灵活性差/疼痛", action: "调高凳背角度（减少拉伸幅度）或改用ARMS_001" }
  - { condition: "肱二头肌远端肌腱有伤", action: "禁用，改用牧师凳弯举（短长度，肌腱压力小）" }

variants:
  - name: 背对绳索单臂弯举（Cable Facing-Away Single Arm Curl）
    difference: "背对滑轮站立，绳索从低位拉，同样实现长头的长度发力；无需上斜凳"
    swap_condition: "无上斜凳，或肩部不适时的替代"
  - name: 单臂上斜哑铃弯举
    difference: "单侧训练，可进一步控制大臂稳定性，暴露左右不平衡"
    swap_condition: "左右二头肌力量不对称时"

progressions: ["背对绳索单臂弯举（增加长度发力")]
regressions: [ARMS_001]
suitable_methods: [straight_sets, drop_sets, pause_reps]

notes:
  - "当前肌肥大科学最推崇的二头肌动作之一，拉伸位发力是增肌核心机制"
  - "与ARMS_001（中长发力）或ARMS_003（短/顶峰发力）搭配可覆盖完整张力曲线"
  - "不适合Myoreps：底部极限拉伸位力竭后肌腱风险过高"
  - "系统疲劳极低，可放在拉日/臂日任意位置"
```

---

### ARMS_003 · 牧师凳弯举（Preacher Curl）

```yaml
id: ARMS_003
name_zh: 牧师凳弯举
name_en: Preacher Curl
level: beginner
equipment: [preacher_curl_bench_or_machine, ez_bar_or_dumbbell]

muscles:
  primary: 肱二头肌（尤其短头）
  secondary: 肱肌
  stabilizer: 极低（托板完全固定大臂）

torque_angle: short_to_mid      # 中段和顶部收缩位张力最大，底部几乎无力矩
fatigue_type:
  local: very_high              # 托板完全消除借力，孤立压榨效率极高
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-15", rpe: "7-9",  notes: "感受顶峰收缩" }
  pump:        { reps: "15-25", rpe: "6-7",  notes: "Myoreps效果极佳" }

tempo: "2-0-1-1"                # 稳定离心，顶峰停顿1秒，避免底部弹动

cues:
  - "腋窝压紧托板顶端，大臂后侧完全贴紧垫子全程不离开"
  - "想象用二头肌收缩的力量把手腕拉向下巴"
  - "顶峰停顿1秒，感受短头最大收缩"
  - "离心缓慢下放，不要在底部弹动（肌腱风险）"
  - "器械版：调整座椅高度，确保大臂充分贴合垫面"

errors:
  - error: "底部反弹借力"
    consequence: "肌腱承受极端剪切力，有撕裂风险"
    fix: "底部缓慢停顿后再发力，绝不弹动"
  - error: "腋窝离开托板（肩膀借力）"
    consequence: "失去固定点，代偿增加"
    fix: "腋窝死死卡住，只有前臂在运动"
  - error: "重量过大导致站起来用体重压"
    consequence: "动作变形，孤立意义完全丧失"
    fix: "降低重量，保持坐姿稳定"

contraindications:
  - { condition: "肱二头肌远端肌腱损伤史", action: "使用器械版本（阻力更均匀），严格限制底部下放幅度" }

variants:
  - name: 器械牧师凳弯举（Machine Preacher Curl）
    difference: "全程恒定阻力曲线，对肌腱压力更均匀；最适合高次数Myoreps"
    swap_condition: "有肘部/肌腱不适，或训练结尾积累代谢压力时"
  - name: 蜘蛛弯举（Spider Curl）
    difference: "俯卧在上斜凳前侧，手臂垂直悬空；底部重力方向不同，顶峰收缩感极强"
    swap_condition: "无牧师凳设备，有上斜凳时替代"
  - name: 集中弯举（Concentration Curl）
    difference: "坐姿单臂，肘支撑在大腿内侧；孤立性高，适合感受训练"
    swap_condition: "左右不平衡，或需要感受连接时"
  - name: 单臂哑铃牧师凳弯举（Single Arm Dumbbell Preacher Curl）
    difference: "单侧训练，更容易感受目标肌肉"
    swap_condition: "左右力量差异明显时"

progressions: [ARMS_001]
regressions: ["器械牧师凳弯举"]
suitable_methods: [straight_sets, myoreps, drop_sets]

notes:
  - "覆盖收缩/顶峰位张力，与ARMS_002（拉伸位）形成完美互补"
  - "系统疲劳极低，适合放在臂日或拉日末段积累代谢压力"
  - "器械版比自由重量版对肌腱更友好，推荐初学者优先使用器械版"
  - "底部弹动是这个动作最危险的错误，任何情况下都不允许"
```

---

### ARMS_004 · 过头臂屈伸（Overhead Triceps Extension）

```yaml
id: ARMS_004
name_zh: 过头臂屈伸
name_en: Overhead Triceps Extension
level: intermediate
equipment: [cable_machine_or_dumbbell]

muscles:
  primary: 肱三头肌长头（Long Head）
  secondary: [肱三头肌外侧头, 肱三头肌内侧头]
  stabilizer: [核心, 肩袖]

torque_angle: long              # ✅ 手臂举过头顶使长头跨肩关节被完全拉伸，拉伸位张力极高
fatigue_type:
  local: very_high              # 长头在极度拉伸下局部疲劳极高
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-15", rpe: "7-9",  notes: "底部停顿1秒感受长头撕裂感" }
  pump:        { reps: "15-20", rpe: "6-7",  notes: "绳索版Myoreps效果极佳" }

tempo: "3-1-1-0"                # 3秒缓慢离心，底部停顿1秒消除借力，推起

cues:
  - "手肘指向斜前方/正上方，不要过度向两侧打开"
  - "大臂全程固定，只有前臂在运动（肘关节为铰链）"
  - "下放时感受腋下后侧（三头肌长头）被强烈牵拉"
  - "底部停顿1秒，感受长头在极度拉伸下的张力"
  - "推起时用三头肌的力量将前臂推向天花板"

errors:
  - error: "手肘向外撇（打开过大）"
    consequence: "肩关节压力增加，长头拉伸角度改变"
    fix: "手肘保持朝向斜前方，不超过肩宽"
  - error: "底部不下放到最低（缩短ROM）"
    consequence: "丧失长长度发力的核心增肌优势"
    fix: "重量尽可能降至头后最低点获得极限拉伸"
  - error: "大臂随动作前后移动（肩关节借力）"
    consequence: "失去孤立效果，三角肌代偿"
    fix: "大臂固定，只有前臂在运动"

contraindications:
  - { condition: "肩关节灵活性不足（无法将手臂举过头顶）", action: "背对绳索改成斜向上伸展，或改用ARMS_005下压" }
  - { condition: "肘关节肌腱炎急性期", action: "禁用，改用ARMS_005绳索下压（对肘关节更友好）" }

variants:
  - name: 绳索过头臂屈伸（Cable Overhead Triceps Extension）
    difference: "绳索提供全程恒定张力，底部拉伸位也有充分张力；推荐为默认首选"
    swap_condition: "有绳索设备时，优先选择绳索版本"
  - name: 单臂哑铃过头臂屈伸（Single Arm DB Overhead Extension）
    difference: "单侧训练，核心稳定要求更高；可改善左右不平衡"
    swap_condition: "左右三头肌力量不对称时"
  - name: 法式推举（French Press / Lying Triceps Extension）
    difference: "仰卧版本，手臂举过头顶然后向后弯曲；长头拉伸机制相似但角度不同"
    swap_condition: "无绳索/坐姿不舒适时，有平凳时替代"
  - name: 绳索交叉过头伸展（Cable Cross-body Overhead Extension）
    difference: "单臂，绳索从对侧引导，改变拉力角度"
    swap_condition: "需要变换刺激角度，或单侧训练时"

progressions: ["增加重量或减慢离心速度"]
regressions: [ARMS_005]
suitable_methods: [straight_sets, myoreps, pause_reps]

notes:
  - "⭐ 三头肌增肌不可跳过的动作：长头跨肩关节，只有过头位才能完全拉伸"
  - "下压类动作（ARMS_005）主要刺激外/内侧头，无法充分刺激长头"
  - "三头肌体积大部分来自长头，忽略此动作会导致三头肌发展不完整"
  - "推胸/推肩日后安排时需考虑三头肌已有协同疲劳，适当减少组数"
```

---

### ARMS_005 · 绳索三头肌下压（Cable Triceps Pushdown）

```yaml
id: ARMS_005
name_zh: 绳索三头肌下压
name_en: Cable Triceps Pushdown
level: beginner
equipment: [cable_machine, rope_or_bar_attachment]

muscles:
  primary: [肱三头肌外侧头, 肱三头肌内侧头]
  secondary: 肱三头肌长头（轻度）
  stabilizer: [核心, 肩袖（轻度）]

torque_angle: short_to_mid      # 顶部伸肘收缩位张力最大
fatigue_type:
  local: very_high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "感受外侧头顶峰收缩" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps代谢压力极高" }

tempo: "2-0-1-1"                # 控制离心，底部完全锁死手肘停顿1秒

cues:
  - "身体微微前倾，大臂夹紧肋骨两侧全程不动"
  - "绳索版：底部将绳索向两侧外方'撕开'，感受外侧头最大收缩"
  - "底部完全锁死手肘，停顿1秒感受三头肌顶峰收缩"
  - "顶部允许把手举至胸部高度，感受中等拉伸"
  - "靠体重向下压（大臂不固定）"

errors:
  - error: "大臂随绳索上下移动（变成窄距卧推）"
    consequence: "三头肌孤立性大幅下降，胸肌参与增加"
    fix: "大臂钉死在肋骨两侧，只有前臂在运动"
  - error: "靠体重前倾借力"
    consequence: "有效刺激下降"
    fix: "核心收紧，保持稳定站姿"
  - error: "底部不完全伸直（缩短ROM）"
    consequence: "丧失顶峰收缩刺激"
    fix: "每次底部完全锁死手肘"

contraindications:
  - { condition: "几乎无禁忌", action: "是积累三头肌训练容量的最安全动作之一" }

variants:
  - name: 直杆/V把下压（Straight Bar / V-Bar Pushdown）
    difference: "固定握距，可承载更大重量；但腕关节灵活性要求更高"
    swap_condition: "追求更大负荷时，腕关节无不适"
  - name: 反握单臂绳索下压（Reverse Grip Single Arm Pushdown）
    difference: "反握改变肌纤维招募角度，内侧头参与增加"
    swap_condition: "需要变换刺激角度，或左右不平衡时"
  - name: 器械三头肌下压（Machine Triceps Pushdown）
    difference: "固定轨迹，稳定性最高，阻力曲线均匀"
    swap_condition: "初学者建立三头肌发力感，或有肘关节不适时"

progressions: [ARMS_004]
regressions: []
suitable_methods: [straight_sets, myoreps, drop_sets]

notes:
  - "三头肌最安全的孤立动作，对肘关节极其友好"
  - "主要刺激外侧头和内侧头，无法充分刺激长头（需配合ARMS_004）"
  - "系统疲劳极低，适合放在训练日任意位置收尾"
  - "推胸/推肩日后安排时，三头肌协同疲劳已存在，适当减少组数"
```

---

### ARMS_006 · 锤式弯举（Hammer Curl）

```yaml
id: ARMS_006
name_zh: 锤式弯举
name_en: Hammer Curl
level: beginner
equipment: [dumbbell_or_cable_rope]

muscles:
  primary: [肱肌（Brachialis）, 肱桡肌（Brachioradialis）]
  secondary: 肱二头肌（轻度，中立握减少其参与）
  stabilizer: 核心（轻度）

torque_angle: mid               # 中段力矩最大
fatigue_type:
  local: high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-15", rpe: "7-9" }
  pump:        { reps: "15-20", rpe: "6-7",  notes: "Myoreps效果好" }

tempo: "2-0-1-1"                # 控制离心，顶峰停顿1秒

cues:
  - "对握（掌心相对），大臂固定在体侧"
  - "想象用手里的哑铃像锤子一样敲击前三角肌"
  - "底部完全伸直，顶部小臂贴近大臂"
  - "全程不借用躯干晃动"
  - "可交替进行，也可双侧同时"

errors:
  - error: "向心时大臂向前摆（肩屈曲）"
    consequence: "变成前平举，肱肌孤立性下降"
    fix: "大臂钉死体侧，只有前臂运动"
  - error: "使用过大重量摇晃"
    consequence: "借力，有效刺激下降"
    fix: "降低重量，每次干净次数"

contraindications:
  - { condition: "几乎无禁忌", action: "是手肘问题客户最安全的弯举变式" }

variants:
  - name: 绳索锤式弯举（Cable Rope Hammer Curl）
    difference: "绳索提供全程恒定张力，拉伸位也有刺激；推荐为进阶首选"
    swap_condition: "需要更均匀阻力曲线，或训练结尾泵感时"
  - name: 跨胸锤式弯举（Cross-body Hammer Curl）
    difference: "哑铃向对侧胸口方向弯举，改变肱桡肌的拉力角度"
    swap_condition: "需要变换刺激角度时"
  - name: 反握弯举（Reverse Curl）
    difference: "正握（手背朝上），更多刺激肱桡肌和前臂伸肌，减少肱二头肌参与"
    swap_condition: "需要专门训练前臂伸肌侧，或追求手臂外侧宽度时"

progressions: ["绳索锤式弯举"]
regressions: []
suitable_methods: [straight_sets, myoreps]

notes:
  - "⚠️ 主要目标是肱肌和肱桡肌，不计入肱二头肌每周组数"
  - "肱肌位于肱二头肌深层，发展肱肌可将二头肌'托起'，视觉上增加手臂峰值"
  - "中立握对手肘和腕关节最友好，是肘部有不适时的首选弯举"
  - "系统疲劳极低，可在任何训练日任意位置出现"
```

---

### ARMS_007 · 碎颅式（Skullcrusher）

```yaml
id: ARMS_007
name_zh: 碎颅式
name_en: Skullcrusher / Lying Triceps Extension
level: intermediate
equipment: [barbell_or_ez_bar_or_dumbbell, flat_bench]

muscles:
  primary: 肱三头肌整体（外侧头、长头、内侧头）
  secondary: 无
  stabilizer: [核心, 肩袖（轻度）]

torque_angle: mid_to_long       # 大臂后倾时长头有一定拉伸，全程张力较高
fatigue_type:
  local: high
  systemic: low
  axial_load: none
  joint_stress: medium_high     # ⚠️ 随重量增加，肘关节/肌腱压力显著上升

rep_ranges:
  strength:    { reps: "6-10",  rpe: "8-9",  notes: "自由重量版适合力量发展" }
  hypertrophy: { reps: "8-15",  rpe: "7-9",  notes: "控制技术，不追求极限重量" }

tempo: "2-0-1-0"                # 控制离心下放，爆发推起，不在底部停顿

cues:
  - "大臂不完全垂直于地面，略向头顶后方倾斜（保持三头肌持续张力）"
  - "将杠铃/哑铃下放至额头或头顶后方（不是鼻尖）"
  - "全程大臂方向固定，只有前臂在运动"
  - "底部不要完全放松（肌腱压力）"
  - "顶部手肘微屈不完全锁定，维持张力"

errors:
  - error: "大臂向前移动（变成窄距卧推）"
    consequence: "胸肌代偿，三头肌孤立性下降"
    fix: "大臂固定，检查大臂方向"
  - error: "手肘向外翻（外八）"
    consequence: "肘关节外侧压力增加"
    fix: "手肘保持朝向正上方/斜前方"
  - error: "使用过大重量失去控制"
    consequence: "关节受伤风险极高（头部安全风险）"
    fix: "宁可轻一点，每次干净次数"

contraindications:
  - { condition: "肘关节肌腱炎（任何程度）", action: "绝对禁用，改用ARMS_004绳索过头伸展或ARMS_005下压" }
  - { condition: "使用Myoreps", action: "禁止：力竭时重量控制不稳，有砸头风险" }

variants:
  - name: 下斜碎颅式（Decline Skullcrusher）
    difference: "下斜凳执行，大臂向上倾斜，顶部张力更高；许多人肘关节感受更好"
    swap_condition: "平板版肘关节不适，或需要增加顶部张力时"
  - name: 哑铃碎颅式（Dumbbell Skullcrusher）
    difference: "双手独立，腕关节可自由旋转，关节压力更低"
    swap_condition: "直杆导致腕关节或肘关节不适时"
  - name: JM推举（JM Press）
    difference: "结合碎颅式和窄距卧推，手肘向前移动，可承载更大重量；三头肌整体刺激极强"
    swap_condition: "进阶用户追求更大绝对重量的三头肌训练时"
  - name: 双杠臂屈伸（Dips）
    difference: "自重/负重，系统疲劳中等；三头肌和胸大肌下部都有参与"
    swap_condition: "无器械时的三头肌复合动作替代"

progressions: ["JM推举（进阶版本）"]
regressions: [ARMS_004, ARMS_005]
suitable_methods: [straight_sets]

notes:
  - "⚠️ 三头肌最具争议的动作之一：刺激强但肘关节压力随重量显著上升"
  - "绝对禁止Myoreps：力竭后重量失控有头部安全风险"
  - "有任何肘部不适的客户直接替换为ARMS_004或ARMS_005，刺激效果相当"
  - "EZ杆版比直杆版对腕/肘关节更友好，推荐作为默认首选"
```

---

### ARMS_008 · 腕弯举（Wrist Curl）

```yaml
id: ARMS_008
name_zh: 腕弯举
name_en: Wrist Curl
level: beginner
equipment: [barbell_or_dumbbell_or_cable]

muscles:
  primary: 前臂屈肌群（指浅屈肌、桡侧腕屈肌等）
  secondary: 无
  stabilizer: 极低

torque_angle: mid_to_long       # 底部手指充分伸展时拉伸最充分
fatigue_type:
  local: very_high              # 完全孤立前臂屈肌，局部代谢压力极高
  systemic: none
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "15-20", rpe: "7-9",  notes: "前臂耐劳度高，低次数大重量易伤腕" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps/递减组泵感极佳" }

tempo: "2-1-1-1"                # 底部拉伸停顿1秒，顶峰挤压停顿1秒

cues:
  - "前臂完全支撑在平凳或大腿上，只有手腕悬空"
  - "底部：杠铃从手掌滚落至手指末端（手指微开），感受前臂充分拉伸"
  - "向心：先卷起手指，再卷起手腕，完整的屈腕动作"
  - "顶部：手腕尽量向上弯曲，感受前臂屈肌顶峰收缩"
  - "前臂绝不抬离支撑面借力"

errors:
  - error: "前臂抬离凳面借力"
    consequence: "失去支撑点，前臂其他肌群代偿"
    fix: "前臂全程贴紧支撑面"
  - error: "使用过大重量导致ROM只有几毫米"
    consequence: "有效刺激极低"
    fix: "使用能做完整ROM的重量"
  - error: "底部不放到手指伸展（缩短ROM）"
    consequence: "拉伸刺激不足"
    fix: "让杠铃充分滚至指尖，感受充分拉伸"

contraindications:
  - { condition: "腕管综合征", action: "禁用" }
  - { condition: "急性腕关节扭伤", action: "禁用至完全恢复" }

variants:
  - name: 哑铃腕弯举（Dumbbell Wrist Curl）
    difference: "单侧或双侧均可，腕关节角度更自由"
    swap_condition: "无杠铃设备，或需要单侧训练时"
  - name: 绳索腕弯举（Cable Wrist Curl）
    difference: "全程恒定张力，拉伸位也有充分刺激"
    swap_condition: "需要更均匀阻力曲线时"
  - name: 背后杠铃腕弯举（Behind the Back Barbell Wrist Curl）
    difference: "站姿，杠铃在背后；手腕自然中立，部分人感受更好"
    swap_condition: "坐姿版感受不佳时尝试"
  - name: 反向腕弯举（Reverse Wrist Curl）
    difference: "正握训练前臂伸肌群，是腕弯举的拮抗动作"
    swap_condition: "需要均衡发展前臂，或有腕伸肌虚弱问题时"

progressions: []
regressions: []
suitable_methods: [straight_sets, myoreps, drop_sets]

notes:
  - "前臂在硬拉/划船/所有握持动作中已受大量刺激，编程前检查是否需要专项训练"
  - "前臂极耐疲劳，可高频训练；系统疲劳为零，不影响任何其他肌群"
  - "握力不足影响其他动作（硬拉/划船）时，此动作有间接提升全身训练效果的价值"
```

---

## 编程决策参考

> 供 `programming_rules.md` 快速查阅

### 手臂训练的核心原则

```
二头肌编程检查（必须执行）:
  拉日已有 ≥3组 背部复合动作（引体/下拉/划船）
  → 肱二头肌已受协同疲劳，当日安排二头肌专项组数减少2-3组
  → 从净MEV开始计算（MEV 8组 - 协同疲劳溢出）

三头肌编程检查（必须执行）:
  推日已有 ≥3组 胸/肩推类复合动作
  → 肱三头肌已受协同疲劳，当日安排三头肌专项组数减少2-3组
  → 三头肌MRV（18组）远低于二头肌（26组），切勿参照二头肌安排过高容量

三头肌完整发展必须包含两类动作:
  1. 过头伸展类（ARMS_004）→ 刺激长头（拉伸位）
  2. 下压类（ARMS_005）→ 刺激外/内侧头（收缩位）
  → 只做其中一类会导致三头肌发展不完整

锤式弯举（ARMS_006）组数归属:
  → 不计入肱二头肌每周组数
  → 单独计入"肱肌/肱桡肌"训练量
```

### 按训练目标选动作

| 目标 | 首选主升降 | 首选辅助 | 备注 |
|------|------------|----------|------|
| 二头肌整体发展 | ARMS_001, ARMS_002 | ARMS_003 | 中长发力+长发力覆盖完整曲线 |
| 二头肌峰值/高度 | ARMS_002, ARMS_003 | — | 长头+短头协同 |
| 三头肌整体发展 | ARMS_004, ARMS_005 | — | 长头+外侧头必须同时覆盖 |
| 手臂3D宽度 | ARMS_006 | — | 肱肌托起二头肌视觉效果 |
| 前臂/握力提升 | ARMS_008 | — | 确认硬拉/划船已有覆盖 |

### 按客户条件筛选

| 条件 | 推荐 | 禁用/慎用 |
|------|------|-----------|
| 初学者 | ARMS_001, ARMS_003, ARMS_005 | ARMS_007慎用 |
| 肘关节肌腱炎 | ARMS_005, ARMS_006 | ARMS_007绝对禁用，ARMS_001（直杆版）禁用 |
| 肱二头肌远端肌腱损伤 | ARMS_003（器械版限ROM）, ARMS_001 | ARMS_002禁用（极端拉伸） |
| 肩关节活动受限 | ARMS_001, ARMS_003, ARMS_005 | ARMS_004慎用（过头位） |

### 典型训练日组合示例

```
# 手臂专项日（拮抗肌超级组，中阶）
超级组1（负荷主导）:
  A. ARMS_001 EZ杆弯举         4组 × 8-12次   RIR2
  B. ARMS_007 碎颅式           4组 × 8-12次   RIR2

超级组2（拉伸位主导）:
  A. ARMS_002 上斜哑铃弯举     3组 × 10-15次  RIR1
  B. ARMS_004 绳索过头臂屈伸   3组 × 10-15次  RIR1

超级组3（泵感收尾）:
  A. ARMS_006 锤式弯举         3组 × 15-20次  RIR0  Myoreps
  B. ARMS_005 绳索三头下压     3组 × 15-20次  RIR0  Myoreps

# 推日末段三头肌补充（推胸后）
→ 三头肌已有协同疲劳，只需：
  ARMS_004 绳索过头臂屈伸     2组 × 12-15次  （补充长头拉伸刺激）
  ARMS_005 绳索三头下压       2组 Myoreps    （泵感收尾）

# 拉日末段二头肌补充（背部训练后）
→ 二头肌已有协同疲劳，只需：
  ARMS_002 上斜哑铃弯举       2组 × 10-15次  （补充长头拉伸刺激）
  ARMS_003 牧师凳弯举         2组 Myoreps    （泵感收尾）

# 初学者手臂日
  ARMS_001 EZ杆弯举           3组 × 10-12次  RIR3
  ARMS_005 绳索三头下压       3组 × 12-15次  RIR3
  ARMS_006 锤式弯举           2组 × 12-15次  RIR2
```

---

## 更新日志

| 日期 | 变更内容 | 来源 |
|------|----------|------|
| 2025-04 | 初始版本，8个动作（二头肌3、三头肌3、肱肌1、前臂1）| RP Hypertrophy, Israetel, NSCA |
