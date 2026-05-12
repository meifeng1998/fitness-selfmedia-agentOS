# 股四头肌动作库 (Quadriceps Exercise Library)
> 动作模式：蹲类（Squatting）/ 膝关节伸展（Knee Extension）/ 单侧蹲（Unilateral）
> 核心机制：股四头肌（股直肌、股外侧肌、股内侧肌、股中间肌）通过膝关节伸展产生力量。最大化股四头肌肥大需要膝关节大幅度屈伸，躯干越直立、膝关节前移越多，股四头肌参与越充分，臀部代偿越少。
> 阻力曲线：蹲类复合动作在底部拉伸位负荷最大；腿伸展在顶部收缩位张力最高；腿举和哈克深蹲通过器械支撑允许更极限的拉伸幅度。
> 训练容量参考（RP）：MV 6组/周 → MEV 8组/周 → MAV 12-18组/周 → MRV 20组/周
> ⚠️ 特别提示：股四头肌训练（尤其是杠铃深蹲类）产生极高系统疲劳，同日其他部位训练的编排需格外谨慎。

---

## 第一层：索引表（每次必须加载）

> 供 `programming_rules.md` 做选择决策用，无需加载完整卡片。

| ID | 动作 | 部位重点 | 器械 | 类型 | 难度 | SFR | 可作主升降 | 长度发力 | 系统疲劳 |
|----|------|----------|------|------|------|-----|------------|----------|----------|
| QUADS_001 | 哈克深蹲 | 股四头肌整体 | 器械 | 复合 | 初阶 | High | ✅ 首选 | 中长 | 中 |
| QUADS_002 | 腿举 | 股四头肌整体 | 器械 | 复合 | 初阶 | High | ✅ 首选 | 中 | 中高 |
| QUADS_003 | 保加利亚分腿蹲 | 股四头肌/臀 | 杠铃/哑铃 | 单侧复合 | 中阶 | High | ✅ 首选 | 长 | 中高 |
| QUADS_004 | 史密斯机前蹲 | 股四头肌整体 | 史密斯 | 复合 | 中阶 | High | ✅ 可选 | 中长 | 低 |
| QUADS_005 | 高杠位深蹲 | 股四头肌整体 | 杠铃 | 复合 | 中阶 | Medium | ✅ 可选 | 中长 | 极高 |
| QUADS_006 | 前蹲 | 股直肌/整体 | 杠铃 | 复合 | 进阶 | Medium | ✅ 可选 | 中长 | 高 |
| QUADS_007 | 腿伸展 | 股四头肌孤立 | 器械 | 孤立 | 初阶 | High | ❌ 辅助 | 中（顶峰）| 极低 |
| QUADS_008 | 腰带深蹲 | 股四头肌整体 | 腰带深蹲机 | 复合 | 中阶 | High | ✅ 可选 | 中长 | 低 |

**索引字段说明**
- `SFR`：刺激疲劳比，High = 肌肉刺激多且系统疲劳低
- `长度发力`：长 = 拉伸位张力高（增肌优势），中长 = 兼顾，中 = 收缩位为主
- `系统疲劳`：对CNS和全身恢复能力的消耗，影响同日其他动作的编排
- `可作主升降`：⚠️ 表示条件性可用

---

## 第二层：详细卡片（按需加载）

---

### QUADS_001 · 哈克深蹲（Hack Squat）

```yaml
id: QUADS_001
name_zh: 哈克深蹲
name_en: Hack Squat
level: beginner
equipment: [hack_squat_machine]

muscles:
  primary: 股四头肌整体（股外侧肌、股直肌、股内侧肌）
  secondary: [臀大肌]
  stabilizer: 极低（靠板提供全部支撑）

torque_angle: mid_to_long       # 底部深蹲位股四头肌拉伸充分
fatigue_type:
  local: very_high              # 靠板消除下背部限制，可将股四头肌推至极度疲劳
  systemic: medium              # 双腿大重量动作，系统疲劳中等
  axial_load: low               # ✅ 背部有靠板支撑，脊柱压力远低于自由深蹲

rep_ranges:
  strength:    { reps: "5-8",   rpe: "8-9",  notes: "大重量力量发展" }
  hypertrophy: { reps: "8-15",  rpe: "7-9",  notes: "主要增肌区间，底部停顿1秒" }
  pump:        { reps: "15-25", rpe: "6-7",  notes: "递减组效果极佳" }

tempo: "2-1-1-0"                # 2秒离心，底部停顿1秒感受股四头肌拉伸，爆发推起

cues:
  - "将下背部和臀部死死压在靠垫上，全程不要让骨盆翻转离开背板"
  - "脚位偏低（靠近踏板底部），增加膝盖前移幅度，最大化股四头肌参与"
  - "下蹲时膝盖追随脚尖方向，不要内扣"
  - "底部感受大腿前侧被拉伸至极限后，用力蹬地推起"
  - "顶部不要完全锁死膝关节，保持股四头肌张力"

errors:
  - error: "骨盆翻转（屁股眨眼/Butt Wink）"
    consequence: "腰椎屈曲，脊柱受压风险增加"
    fix: "降低重量，缩短ROM至骨盆保持中立的幅度"
  - error: "脚位过高（臀部主导）"
    consequence: "臀大肌代偿，股四头肌刺激不足"
    fix: "将双脚移低至踏板中下部，感受膝盖前移"
  - error: "膝盖内扣（外翻）"
    consequence: "膝关节内侧压力增加"
    fix: "提示'膝盖向外推'，或降低重量"

contraindications:
  - { condition: "髌骨肌腱炎急性期", action: "限制下蹲幅度，或改用QUADS_002腿举" }
  - { condition: "膝关节置换术后", action: "需物理治疗师评估后决定是否使用" }

variants:
  - name: 窄距哈克深蹲
    difference: "双脚靠拢，更多刺激股外侧肌，膝盖前移角度更大"
    swap_condition: "以股外侧肌宽度为重点时"
  - name: 宽距哈克深蹲
    difference: "双脚分开，臀部参与增加，股内侧肌刺激略有不同"
    swap_condition: "需要变换刺激角度，或膝盖感受不适时"
  - name: 单腿哈克深蹲（Single Leg Hack Squat）
    difference: "单腿训练，暴露左右不平衡，拉伸感更强"
    swap_condition: "左右腿力量差异明显时"

progressions: [QUADS_005]
regressions: [QUADS_002]
suitable_methods: [straight_sets, drop_sets, pause_reps]

notes:
  - "股四头肌增肌的首选主升降，背部支撑消除了自由深蹲的下背部限制"
  - "放在腿日最前段，CNS最完整时完成"
  - "脚位是关键变量：低脚位=更多股四头肌，高脚位=更多臀部"
  - "协同肌疲劳：臀大肌会被消耗，同日臀部专项训练组数相应减少"
```

---

### QUADS_002 · 腿举（Leg Press）

```yaml
id: QUADS_002
name_zh: 腿举
name_en: Leg Press
level: beginner
equipment: [leg_press_machine]

muscles:
  primary: 股四头肌整体
  secondary: [臀大肌, 内收肌]
  stabilizer: 极低（器械提供全部稳定）

torque_angle: mid               # 中等长度发力，全程张力较均匀
fatigue_type:
  local: high
  systemic: medium_high         # 无轴向负荷，但双腿大重量，系统疲劳中高
  axial_load: none              # ✅ 完全无脊柱轴向压力

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "可用极大重量安全训练" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps/递减组效果极佳" }

tempo: "2-0-1-0"                # 控制离心，不在底部过度停顿避免腰椎失去支撑

cues:
  - "双脚踩在踏板偏低偏中位置（股四头肌主导），不要踩太高"
  - "下降时膝盖追随脚尖方向，不要内扣"
  - "全程保持下背部贴紧座椅靠背，绝对不能让尾骨离开坐垫"
  - "顶部不要完全锁死膝关节，保持股四头肌持续张力"
  - "推起时感受脚掌全面踩地，而非只用脚跟发力"

errors:
  - error: "底部过度下降导致腰椎屈曲（尾骨抬起）"
    consequence: "腰椎椎间盘压力极大，有急性受伤风险"
    fix: "立即缩短ROM，下降至大腿与身体约90度即停"
  - error: "顶部膝关节完全锁死"
    consequence: "关节承受过大剪切力"
    fix: "顶部保持轻微屈曲（5-10度），维持肌肉张力"
  - error: "脚位太高（臀部主导）"
    consequence: "股四头肌刺激不足"
    fix: "将双脚移低至踏板中部，感受膝盖向前移动"

contraindications:
  - { condition: "孕期或严重高血压", action: "慎用大重量（动作产生极高腹内压）" }
  - { condition: "髌骨肌腱炎急性期", action: "限制ROM或改用QUADS_007腿伸展（BFR）" }

variants:
  - name: 单腿腿举（Single Leg Press）
    difference: "独立训练每侧，暴露左右不平衡，股四头肌孤立感更强"
    swap_condition: "左右腿力量不对称，或需要增加拉伸幅度时"
  - name: 窄距腿举
    difference: "双脚靠拢，更多刺激股外侧肌"
    swap_condition: "以股外侧肌为重点时"
  - name: 高脚位腿举（High Foot Leg Press）
    difference: "脚踩踏板上部，更多臀大肌和腘绳肌参与，可覆盖后链"
    swap_condition: "同日需要股四头肌与臀腿兼顾训练时"

progressions: [QUADS_001]
regressions: [QUADS_007]
suitable_methods: [straight_sets, myoreps, drop_sets, BFR]

notes:
  - "腰椎伤病客户的首选下肢复合动作，完全无轴向负荷"
  - "可用远大于自由深蹲的重量，有助于建立腿部力量信心"
  - "高次数（20-30次）配合Myoreps是积累股四头肌代谢压力的高效手段"
  - "系统疲劳中高，腿日编排时注意与其他高疲劳动作的顺序"
```

---

### QUADS_003 · 保加利亚分腿蹲（Bulgarian Split Squat）

```yaml
id: QUADS_003
name_zh: 保加利亚分腿蹲
name_en: Bulgarian Split Squat
alias: BSS / 后脚抬高分腿蹲
level: intermediate
equipment: [barbell_or_dumbbell, bench]

muscles:
  primary: [股四头肌, 臀大肌]
  secondary: [内收大肌, 核心稳定肌群]
  stabilizer: [踝关节稳定肌, 臀中肌]

torque_angle: long              # 底部前腿股四头肌和臀部拉伸张力极高
fatigue_type:
  local: very_high              # 单侧训练，每侧肌肉局部疲劳极高
  systemic: medium_high         # 单侧轮换对心肺和整体疲劳有一定积累
  axial_load: medium            # 杠铃版轴向负荷中等，哑铃版更低

rep_ranges:
  hypertrophy: { reps: "8-15（每侧）",  rpe: "7-9",  notes: "每侧独立计数" }
  pump:        { reps: "15-20（每侧）", rpe: "6-7",  notes: "哑铃版本高次数效果好" }

tempo: "2-1-1-0"                # 缓慢离心，底部拉伸位停顿1秒，控制推起

cues:
  - "前脚完全踩实，重心放在前腿，后腿只作平衡支撑"
  - "下蹲时让前侧膝盖向前推过脚尖，增加股四头肌参与"
  - "躯干保持相对直立（前倾增加臀部参与，直立增加股四头肌参与）"
  - "底部后膝盖接近地面，感受前腿股四头肌和臀部的极致拉伸"
  - "推起时用前脚掌全力蹬地，感受股四头肌和臀部同时发力"

errors:
  - error: "后腿发力代替前腿"
    consequence: "目标肌群刺激不足，失去单侧训练意义"
    fix: "将重心明显前移至前腿，后腿只轻触支撑物"
  - error: "前腿膝盖内扣"
    consequence: "膝关节内侧压力增加"
    fix: "提示'前腿膝盖向外推'，降低重量"
  - error: "躯干过度前倾"
    consequence: "股四头肌参与减少，变成臀部主导"
    fix: "保持躯干接近直立，眼睛看前方"

contraindications:
  - { condition: "踝关节/膝关节急性不稳定", action: "禁用，改用QUADS_001哈克深蹲" }
  - { condition: "平衡能力差的初学者", action: "先用史密斯机或手扶固定物版本" }

variants:
  - name: 哑铃保加利亚分腿蹲（Dumbbell BSS）
    difference: "双手持哑铃，轴向负荷更低，更适合初学者建立动作模式"
    swap_condition: "初学者，或追求更低轴向负荷时"
  - name: 前脚垫高保加利亚分腿蹲（Deficit BSS）
    difference: "前脚站在垫高平台，增加底部ROM，拉伸感更强"
    swap_condition: "进阶用户追求更大拉伸刺激时"
  - name: 史密斯机分腿蹲（Smith Machine Split Squat）
    difference: "固定轨迹，平衡要求大幅降低，适合初学者"
    swap_condition: "平衡能力不足，或无法控制自由重量版本时"

progressions: ["负重杠铃版", "前脚垫高版本（Deficit BSS）"]
regressions: [QUADS_001, QUADS_004]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "左右腿力量不平衡问题的核心纠正工具"
  - "长度发力优势显著，底部拉伸是增肌核心价值"
  - "不建议使用Myoreps：单侧轮换导致休息时间难以控制"
  - "杠铃版放在腿日前段，哑铃版可放在中后段"
  - "协同肌疲劳：臀大肌参与较多，同日臀部专项组数相应减少"
```

---

### QUADS_004 · 史密斯机前蹲（Feet Forward Smith Squat）

```yaml
id: QUADS_004
name_zh: 史密斯机前蹲
name_en: Feet Forward Smith Squat
alias: 脚靠前史密斯深蹲
level: intermediate
equipment: [smith_machine]

muscles:
  primary: 股四头肌整体
  secondary: [臀大肌（轻度）]
  stabilizer: 极低（史密斯机固定轨迹）

torque_angle: mid_to_long       # 双脚前置使躯干后倾，膝盖前移幅度极大
fatigue_type:
  local: very_high              # 股四头肌极度孤立
  systemic: low                 # 史密斯机固定轨迹，核心/竖脊肌几乎不参与
  axial_load: low               # 躯干后倾分散脊柱压力

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "强调深蹲幅度和股四头肌拉伸感" }
  pump:        { reps: "15-25", rpe: "6-7",  notes: "Myoreps效果极佳" }

tempo: "3-1-1-0"                # 3秒缓慢离心，底部停顿1秒，推起

cues:
  - "双脚向前站（离杆约半步到一步），身体向后靠向杠铃"
  - "下蹲时想象背部沿着一堵墙滑下，让膝盖获得最大屈曲"
  - "底部大腿后侧紧贴小腿，感受股四头肌极致拉伸"
  - "推起时全脚掌踩地，而非只用脚跟"
  - "全程保持躯干贴近杠铃，不要让身体离开"

errors:
  - error: "脚站得不够前（变成常规深蹲）"
    consequence: "躯干无法后倾，失去孤立股四头肌的优势"
    fix: "双脚明显向前站，直到感受到躯干自然后倾"
  - error: "底部膝盖压力过大"
    consequence: "髌骨压力增加"
    fix: "确保躯干充分后倾与膝盖前移配合，而非单纯膝盖前移"

contraindications:
  - { condition: "髌骨肌腱炎急性期", action: "慎用，改用QUADS_002腿举" }

variants:
  - name: 哈克深蹲（QUADS_001）
    difference: "器械版本，稳定性更高，可调整角度"
    swap_condition: "无史密斯机时替代"
  - name: 窄距史密斯机深蹲
    difference: "双脚靠拢，更多刺激股外侧肌"
    swap_condition: "需要变换刺激重点时"

progressions: [QUADS_001]
regressions: [QUADS_002]
suitable_methods: [straight_sets, myoreps, pause_reps]

notes:
  - "下背部伤病客户（无法承受传统深蹲）的最佳股四头肌复合动作"
  - "系统疲劳极低，可放在腿日中后段不影响整体安排"
  - "股四头肌孤立感通常优于自由深蹲，适合建立腿部神经连接"
```

---

### QUADS_005 · 高杠位深蹲（High Bar Back Squat）

```yaml
id: QUADS_005
name_zh: 高杠位深蹲
name_en: High Bar Back Squat
level: intermediate
equipment: [barbell, squat_rack]

muscles:
  primary: 股四头肌整体
  secondary: [臀大肌, 内收大肌, 竖脊肌]
  stabilizer: [核心, 腘绳肌, 小腿]

torque_angle: mid_to_long       # 底部拉伸位负荷最大
fatigue_type:
  local: high
  systemic: very_high           # ⚠️ 系统疲劳最高的单一动作之一
  axial_load: very_high         # ⚠️ 杠铃直接压脊柱，轴向负荷极大

rep_ranges:
  strength:    { reps: "3-6",   rpe: "8-9",  notes: "力量导向，腿日最前段" }
  hypertrophy: { reps: "6-12",  rpe: "7-9",  notes: "放在腿日绝对最前段" }

tempo: "3-1-1-0"                # 3秒控制离心，底部停顿1秒消除牵张反射，推起

cues:
  - "起始：深吸气撑满腹腔（Valsalva），核心全力收紧"
  - "下蹲：膝盖追随脚尖方向向外推，躯干尽量直立"
  - "底部：大腿低于水平面，感受股四头肌和臀部拉伸"
  - "站起：保持腹压，臀和肩同步上升，避免早安式"
  - "全程：杠铃、中足、脚跟保持在同一垂直线上"

errors:
  - error: "起立时臀部先抬（早安式 Good Morning）"
    consequence: "受力大幅转移至下背部，腰椎受伤风险极高"
    fix: "降低重量，意识到'臀和肩同步上升'"
  - error: "膝盖内扣（外翻）"
    consequence: "膝关节内侧压力过大"
    fix: "提示'膝盖向外推'，检查臀中肌和踝关节活动度"
  - error: "脚跟离地"
    consequence: "踝关节活动度不足，重心前移"
    fix: "垫高脚跟（使用杠铃片）或改善踝关节活动度"
  - error: "腰椎圆背"
    consequence: "椎间盘压力极大，有急性受伤风险"
    fix: "降低重量，优先改善髋关节和踝关节活动度"

contraindications:
  - { condition: "腰椎间盘突出（任何程度）", action: "禁用，替换为QUADS_001或QUADS_002" }
  - { condition: "膝关节急性损伤", action: "禁用，替换为QUADS_002腿举" }
  - { condition: "训练年限<6个月", action: "慎用，先建立核心稳定性和动作模式" }
  - { condition: "纯增肌导向计划", action: "慎用，系统疲劳极高，SFR不如器械替代" }

variants:
  - name: 窄距高杠深蹲（Narrow Stance Squat）
    difference: "双脚靠拢，躯干更直立，股四头肌参与增加，臀部参与减少"
    swap_condition: "以股四头肌为重点，或追求更直立躯干角度时"
  - name: 腰带深蹲（QUADS_008）
    difference: "负重悬于腰带，完全消除脊柱轴向压力，SFR优于杠铃深蹲"
    swap_condition: "腰椎有轻微不适但仍想做双腿深蹲模式时"
  - name: 暂停深蹲（Pause Squat）
    difference: "底部停顿2-3秒，消除牵张反射，增强底部力量和动作控制"
    swap_condition: "进阶用户强化底部力量时"
  - name: 局部幅度深蹲（半蹲/四分之一蹲/三分之一蹲）
    difference: "缩短ROM，更多刺激股四头肌顶部区间；常用于运动专项训练"
    swap_condition: "特定运动训练目的，或膝关节无法完成全深蹲时"

progressions: ["负重深蹲进阶", "暂停深蹲"]
regressions: [QUADS_001, QUADS_002]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "⚠️ 系统疲劳极高，当日训练其他大肌群效果会显著下降"
  - "力量导向计划的核心动作，纯增肌计划SFR低于器械替代方案"
  - "需要保护架，不建议独自训练时接近力竭"
  - "每周不超过2次，当日不建议安排其他高轴向负荷动作（硬拉等）"
```

---

### QUADS_006 · 前蹲（Front Squat）

```yaml
id: QUADS_006
name_zh: 前蹲
name_en: Front Squat
level: advanced
equipment: [barbell, squat_rack]

muscles:
  primary: 股四头肌（尤其是股直肌）
  secondary: [臀大肌, 竖脊肌, 核心稳定肌群]
  stabilizer: [上背部, 肩袖, 踝关节]

torque_angle: mid_to_long       # 躯干极度直立，膝盖前移极大，股四头肌拉伸充分
fatigue_type:
  local: high
  systemic: high                # 上背部和核心高度参与，系统疲劳高
  axial_load: high              # 轴向负荷高（低于后蹲，但仍显著）

rep_ranges:
  strength:    { reps: "3-6",   rpe: "8-9" }
  hypertrophy: { reps: "6-10",  rpe: "7-9",  notes: "放在腿日最前段" }

tempo: "3-1-1-0"

cues:
  - "手肘高抬，上臂与地面平行，不要让手肘下落"
  - "躯干保持极度直立，核心全程收紧"
  - "下蹲时膝盖充分向前推，感受股四头肌极度拉伸"
  - "脚踩全脚掌，重心不要过度前移至脚尖"
  - "站起时髋和肩同步上升，手肘始终保持高位"

errors:
  - error: "手肘下落（杠铃滑落风险）"
    consequence: "杠铃前滑，有脱落受伤风险"
    fix: "主动用三角肌托住杠铃，手肘保持高于杠铃位置"
  - error: "上背部圆起"
    consequence: "杠铃前滑，脊柱屈曲受压"
    fix: "降低重量，加强上背部稳定性训练"
  - error: "脚跟离地（踝关节活动度不足）"
    consequence: "重心前移，动作崩溃"
    fix: "垫高脚跟，或长期改善踝关节活动度"

contraindications:
  - { condition: "腕关节/肩关节活动度受限", action: "改用交叉握（Cross Grip），或改用QUADS_005高杠深蹲" }
  - { condition: "腰椎间盘突出", action: "禁用，替换为QUADS_001哈克深蹲" }
  - { condition: "训练年限<2年", action: "技术要求极高，通常不推荐" }

variants:
  - name: 交叉握前蹲（Cross Grip Front Squat）
    difference: "手臂交叉抱住杠铃而非标准前握，解决腕关节活动度不足问题"
    swap_condition: "腕关节灵活性不足，无法完成标准前握时"
  - name: 颈前深蹲（Zombie Squat，双手前伸）
    difference: "极高技术难度变式，用于改善前蹲动作模式"
    swap_condition: "进阶训练者专门改善前蹲技术时"

progressions: ["暂停前蹲", "前蹲负重进阶"]
regressions: [QUADS_005, QUADS_001]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "比高杠深蹲更孤立股四头肌（尤其股直肌），但技术要求极高"
  - "⚠️ 系统疲劳高，不适合纯增肌导向的普通健身客户"
  - "更适合有举重背景或追求极限股四头肌刺激的进阶用户"
  - "活动度前提：踝关节背屈、腕关节背伸、胸椎伸展缺一不可"
```

---

### QUADS_007 · 腿伸展（Leg Extension）

```yaml
id: QUADS_007
name_zh: 腿伸展
name_en: Leg Extension
level: beginner
equipment: [leg_extension_machine]

muscles:
  primary: 股四头肌（股直肌、股外侧肌、股内侧肌、股中间肌）
  secondary: 无
  stabilizer: 极低

torque_angle: short_to_mid      # 顶部伸膝收缩位张力最高
fatigue_type:
  local: very_high              # 完全孤立股四头肌，局部代谢压力极高
  systemic: very_low            # 坐姿器械，系统疲劳极低
  axial_load: none              # ✅ 完全无脊柱压力

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "8-10", notes: "可安全推至完全力竭" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "BFR/Myoreps效果极佳" }

tempo: "2-0-1-1"                # 控制离心，顶部停顿1秒强化顶峰收缩

cues:
  - "将臀部死死压在座椅上，全程不要让臀部抬起"
  - "顶部完全伸直膝盖，停顿1秒，感受股四头肌顶峰收缩"
  - "底部允许负重将小腿拉回至最大屈膝状态，感受拉伸"
  - "控制离心阶段，不要让重量砸下去"
  - "脚尖可略向内勾，感受股内侧肌（VMO）收缩"

errors:
  - error: "用惯性甩起重量"
    consequence: "有效刺激大幅下降，膝关节受力失控"
    fix: "降低重量，全程主动控制"
  - error: "臀部离开座椅借力"
    consequence: "髋屈肌参与，失去孤立意义"
    fix: "降低重量，臀部全程贴椅"
  - error: "只做半程（不到顶部完全伸直）"
    consequence: "丧失顶峰收缩刺激"
    fix: "每次推至完全伸展，停顿1秒"

contraindications:
  - { condition: "髌骨肌腱炎急性期", action: "禁用，或仅在无痛ROM范围内使用BFR训练" }
  - { condition: "ACL重建术后早期", action: "禁用或严格限制ROM，需物理治疗师评估" }

variants:
  - name: 单腿腿伸展（Single Leg Extension）
    difference: "独立训练每侧，暴露左右不平衡"
    swap_condition: "左右股四头肌力量不对称时"
  - name: 局部幅度腿伸展（Partial ROM）
    difference: "仅在无痛ROM范围内进行"
    swap_condition: "膝关节有轻微不适，无法完成全程时"

progressions: [QUADS_001, QUADS_002]
regressions: []
suitable_methods: [straight_sets, myoreps, drop_sets, BFR]

notes:
  - "股四头肌最纯粹的孤立动作，完全排除臀部和竖脊肌参与"
  - "系统疲劳极低，适合放在腿日末段收尾"
  - "与蹲类复合动作搭配，覆盖收缩位（腿伸展）和拉伸位（深蹲类）的完整张力曲线"
  - "对ACL重建后早期康复有争议，需谨慎"
```

---

### QUADS_008 · 腰带深蹲（Belt Squat）

```yaml
id: QUADS_008
name_zh: 腰带深蹲
name_en: Belt Squat
level: intermediate
equipment: [belt_squat_machine_or_dip_belt]

muscles:
  primary: 股四头肌整体
  secondary: [臀大肌, 内收肌]
  stabilizer: 核心（轻度）

torque_angle: mid_to_long
fatigue_type:
  local: high
  systemic: low                 # ✅ 负重挂于腰带，脊柱和上肢完全卸载
  axial_load: none              # ✅ 完全无脊柱轴向压力

rep_ranges:
  strength:    { reps: "4-8",   rpe: "8-9" }
  hypertrophy: { reps: "8-15",  rpe: "7-9",  notes: "深蹲模式下无需担心上肢或脊柱疲劳" }
  pump:        { reps: "15-25", rpe: "6-7" }

tempo: "2-1-1-0"

cues:
  - "腰带系在髋骨以下，确保悬挂舒适，不压腰椎"
  - "重量挂于髋部，感受重力向下牵拉，下蹲动作与高杠深蹲相同"
  - "躯干可保持更直立，增加股四头肌参与"
  - "底部深蹲至大腿低于水平面，感受下肢充分拉伸"
  - "膝盖追随脚尖方向，不要内扣"

errors:
  - error: "腰带位置过高（压在腰椎上）"
    consequence: "腰椎不适，失去无轴向负荷的优势"
    fix: "腰带系在髋骨（髂嵴）以下"
  - error: "膝盖内扣"
    consequence: "膝关节内侧压力过大"
    fix: "与普通深蹲相同，提示膝盖向外推"

contraindications:
  - { condition: "无专用器械", action: "可用杠铃片和腰带临时替代，但稳定性较差" }

variants:
  - name: 临时版腰带深蹲（Makeshift Belt Squat）
    difference: "站在两个高台上，腰带挂杠铃片，模拟腰带深蹲效果"
    swap_condition: "无专用腰带深蹲机时"

progressions: [QUADS_005]
regressions: [QUADS_001]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "⭐ 被严重低估的动作：深蹲动作模式 + 零轴向负荷，是SFR最高的深蹲变式"
  - "腰椎伤病但仍想做双腿深蹲模式的客户首选"
  - "同日安排背部或上肢训练时，比杠铃深蹲更好的下肢选择（不消耗脊柱资源）"
  - "主要限制是设备可用性，商业健身房普及程度不足"
```

---

## 编程决策参考

> 供 `programming_rules.md` 快速查阅

### 股四头肌训练的核心原则

```
⚠️ 系统疲劳预算警告：
  股四头肌训练（尤其杠铃深蹲类）会消耗极大系统资源。
  腿日通常需要作为独立训练日，不适合与其他大肌群高强度训练同日安排。

  极高系统疲劳（QUADS_005/006）：放在腿日绝对最前段，每周≤2次
  中等系统疲劳（QUADS_001/002/003）：腿日前中段
  低系统疲劳（QUADS_004/007/008）：可放在任意位置
```

### 按训练目标选动作

| 目标 | 首选主升降 | 首选辅助 | 备注 |
|------|------------|----------|------|
| 股四头肌增肌（最优SFR）| QUADS_001, QUADS_003 | QUADS_007 | 系统疲劳可控 |
| 腿部整体力量发展 | QUADS_005, QUADS_006 | QUADS_002 | 注意系统疲劳 |
| 极致代谢/泵感 | QUADS_002, QUADS_004 | QUADS_007 | 配合Myoreps |
| 左右平衡纠正 | QUADS_003 | — | 单侧优先 |
| 无轴向负荷下肢训练 | QUADS_008, QUADS_002 | QUADS_007 | 腰椎友好 |

### 按客户条件筛选

| 条件 | 推荐 | 禁用/慎用 |
|------|------|-----------|
| 初学者 | QUADS_002, QUADS_007, QUADS_001 | QUADS_006禁用 |
| 腰椎伤病 | QUADS_002, QUADS_004, QUADS_007, QUADS_008 | QUADS_005/006绝对禁用 |
| 髌骨肌腱炎 | QUADS_002（限ROM）, QUADS_007（BFR）| QUADS_001慎用 |
| 纯增肌导向 | QUADS_001, QUADS_002, QUADS_003, QUADS_004 | QUADS_005/006慎用 |
| 同日系统疲劳预算紧张 | QUADS_004, QUADS_007, QUADS_008 | QUADS_005/006绝对禁用 |

### 典型训练日组合示例

```
# 股四头肌增肌日（中阶，有完整器械，最优SFR方案）
1. QUADS_001 哈克深蹲           4组 × 8-12次   RIR2  （主升降）
2. QUADS_003 保加利亚分腿蹲     3组 × 10-12次  RIR2  （单侧补充）
3. QUADS_007 腿伸展             3组 × 15-20次  RIR1  （孤立收尾）

# 腿部力量日（进阶）
1. QUADS_005 高杠位深蹲         4组 × 5-8次    RIR2  （主升降，最前段）
2. QUADS_002 腿举               3组 × 12-15次  RIR2  （降疲劳补充）
3. QUADS_007 腿伸展             2组 Myoreps         （泵感收尾）

# 腰椎友好腿日
1. QUADS_008 腰带深蹲           4组 × 8-12次   RIR2
2. QUADS_002 腿举               3组 × 12-15次  RIR2
3. QUADS_007 腿伸展             3组 × 15-20次  RIR1

# 初学者腿日
1. QUADS_002 腿举               3组 × 12-15次  RIR3
2. QUADS_001 哈克深蹲           3组 × 10-15次  RIR3
3. QUADS_007 腿伸展             2组 × 15-20次  RIR2
```

---

## 更新日志

| 日期 | 变更内容 | 来源 |
|------|----------|------|
| 2025-04 | 初始版本，8个动作（含腰带深蹲升级为独立卡片）| RP Hypertrophy, Israetel, NSCA |
