# 腘绳肌与臀部动作库 (Hamstrings & Glutes Exercise Library)
> 动作模式：髋铰链/髋伸展（Hip Hinge / Hip Extension）/ 膝关节屈曲（Knee Flexion）/ 单侧蹲（Unilateral）
> 核心机制：腘绳肌（除股二头肌短头外）跨越髋、膝两个关节——既参与髋伸展，也是唯一的膝屈肌。臀大肌是人体最大的肌肉，主要负责髋伸展。两者的发展需要**两类不同机制**：伸髋类动作（RDL/臀推）覆盖长/短长度发力，屈膝类动作（腿弯举）孤立腘绳肌的膝屈曲功能。
> 阻力曲线：RDL类在底部腘绳肌拉伸位张力最大；臀推在顶部髋伸展收缩位张力最大；腿弯举在屈膝收缩位张力最大。三种机制必须同时覆盖才能实现完整发展。
> ⚠️ 腘绳肌特别说明：腘绳肌主要由快收缩肌纤维组成，拉伸位极易产生肌肉微损伤（EIMD），恢复比臀大肌慢得多，MRV远低于臀部。

---

### 各子部位训练容量参考（RP）

| 子部位 | MV | MEV | MAV | MRV | 备注 |
|--------|-----|-----|-----|-----|------|
| 腘绳肌（Hamstrings） | 4组 | 6组 | 10-16组 | 20组 | 快肌为主，拉伸位损伤大，恢复慢 |
| 臀大肌（Glutes） | 0组 | 0-4组 | 4-12组 | 16-20+组 | 人体最大肌肉，恢复极快，可高频 |

---

## 第一层：索引表（每次必须加载）

> 供 `programming_rules.md` 做选择决策用，无需加载完整卡片。

| ID | 动作 | 部位重点 | 器械 | 类型 | 难度 | SFR | 可作主升降 | 长度发力 | 系统疲劳 |
|----|------|----------|------|------|------|-----|------------|----------|----------|
| HG_001 | 坐姿腿弯举 | 腘绳肌整体 | 器械 | 孤立 | 初阶 | High | ✅ 首选 | 中长 | 极低 |
| HG_002 | 臀推 | 臀大肌（顶峰）| 杠铃/器械 | 复合 | 初阶 | High | ✅ 首选 | 短 | 中 |
| HG_003 | 罗马尼亚硬拉（RDL）| 腘绳肌/臀 | 杠铃/哑铃 | 复合 | 初阶 | High | ✅ 首选 | 长 | 中高 |
| HG_004 | 45度山羊挺身 | 腘绳肌/臀 | 器械/自重 | 复合 | 初阶 | High | ✅ 可选 | 中长 | 低 |
| HG_005 | 俯卧腿弯举 | 腘绳肌整体 | 器械 | 孤立 | 初阶 | High | ✅ 可选 | 中（顶峰）| 极低 |
| HG_006 | 反向弓步蹲 | 臀大肌（拉伸）| 哑铃/杠铃 | 单侧复合 | 中阶 | High | ✅ 可选 | 长 | 中 |
| HG_007 | 传统硬拉 | 后链整体 | 杠铃 | 复合 | 中阶 | Medium | ✅ 力量导向 | 中 | 极高 |

**索引字段说明**
- `SFR`：刺激疲劳比，High = 肌肉刺激多且系统疲劳低
- `长度发力`：长 = 拉伸位张力高（增肌优势），短 = 收缩/顶峰位为主
- `系统疲劳`：对CNS和全身恢复能力的消耗
- ⚠️ 腿弯举（HG_001/HG_005）：不计入髋伸展类动作组数，单独计入腘绳肌膝屈曲容量

---

## 第二层：详细卡片（按需加载）

---

### HG_001 · 坐姿腿弯举（Seated Leg Curl）

```yaml
id: HG_001
name_zh: 坐姿腿弯举
name_en: Seated Leg Curl
level: beginner
equipment: [seated_leg_curl_machine]

muscles:
  primary: 腘绳肌整体（股二头肌、半腱肌、半膜肌、股二头肌短头）
  secondary: 腓肠肌（轻度）
  stabilizer: 极低（器械完全支撑）

torque_angle: mid_to_long       # ✅ 坐姿屈髋使腘绳肌预拉伸，全程张力比俯卧版更均匀
fatigue_type:
  local: very_high              # 完全孤立腘绳肌，无系统性干扰
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "坐姿屈髋使腘绳肌处于更优的发力位置" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps/递减组代谢压力极高" }

tempo: "2-0-1-1"                # 控制离心，顶峰停顿1秒感受腘绳肌最大收缩

cues:
  - "将大腿后侧护垫和小腿前侧护垫调节舒适，背部贴紧靠背"
  - "底部：允许膝关节充分伸直，感受腘绳肌被拉长"
  - "想象用脚后跟将重物向后下方拉向臀部下方"
  - "顶部：停顿1秒，感受腘绳肌最大收缩"
  - "全程臀部不要滑离座椅"

errors:
  - error: "臀部从座椅上滑出借力"
    consequence: "失去固定支点，下背部代偿，孤立性下降"
    fix: "降低重量，臀部全程贴紧座椅"
  - error: "向心幅度不足（膝盖不完全弯曲）"
    consequence: "顶峰收缩刺激不足"
    fix: "每次屈膝至最大角度，感受腘绳肌完全收缩"
  - error: "底部不完全伸直（缩短ROM）"
    consequence: "拉伸刺激不足，丧失中长长度发力优势"
    fix: "每次底部完全伸直膝关节"

contraindications:
  - { condition: "腘窝囊肿或急性腘绳肌拉伤", action: "限制伸直幅度，或禁用至恢复" }
  - { condition: "膝关节置换术后", action: "需物理治疗师评估后决定ROM范围" }

variants:
  - name: 俯卧腿弯举（HG_005）
    difference: "俯卧使腘绳肌在不同长度下工作，顶峰收缩位张力更高；两者互补"
    swap_condition: "坐姿器械不可用时，或需要变换刺激角度时"
  - name: 站姿单腿弯举（Standing Single Leg Curl）
    difference: "站立单腿，暴露左右不平衡；核心稳定要求更高"
    swap_condition: "左右腘绳肌力量不对称时"

progressions: ["负重增加"]
regressions: [HG_005]
suitable_methods: [straight_sets, myoreps, drop_sets, BFR]

notes:
  - "⭐ 腘绳肌增肌的首选孤立动作：坐姿屈髋使腘绳肌在更长的肌肉长度下工作"
  - "比俯卧版对腘绳肌整体（尤其近端/上部）的刺激更充分"
  - "系统疲劳极低，可在腿日任意位置安排，不影响其他大肌群"
  - "腘绳肌恢复较慢，不要因为系统疲劳低就过度安排组数"
  - "伸髋类动作（HG_003 RDL）+ 膝屈类动作（HG_001）= 腘绳肌完整发展必须组合"
```

---

### HG_002 · 臀推（Hip Thrust）

```yaml
id: HG_002
name_zh: 臀推
name_en: Barbell Hip Thrust
level: beginner
equipment: [barbell, bench, barbell_pad]

muscles:
  primary: 臀大肌
  secondary: [腘绳肌, 股四头肌, 核心]
  stabilizer: [腹横肌, 内收肌]

torque_angle: short             # ⭐ 顶峰髋完全伸展时张力最大，与RDL长发力互补
fatigue_type:
  local: high
  systemic: medium
  axial_load: very_low          # ✅ 相比深蹲/硬拉，脊柱压力极低

rep_ranges:
  strength:    { reps: "5-8",   rpe: "8-9" }
  hypertrophy: { reps: "8-15",  rpe: "7-9",  notes: "顶部停顿2秒是关键" }
  pump:        { reps: "15-20", rpe: "6-7" }

tempo: "2-0-1-2"                # 控制下放，爆发推起，顶部强制停顿2秒感受臀大肌最大收缩

cues:
  - "肩胛骨下缘靠在凳子边缘，不是整个背部"
  - "下巴微收，眼睛看向前方，不要仰头"
  - "顶部：骨盆后倾（想象'把肚脐藏起来'），用夹核桃的力度挤压臀大肌"
  - "停顿2秒：感受臀大肌在顶峰完全收缩，身体呈一条直线"
  - "脚位：胫骨在顶部接近垂直地面（脚不要太近也不要太远）"

errors:
  - error: "顶部过度拱腰（腰椎超伸而非髋伸展）"
    consequence: "腰部代偿受力，臀大肌刺激不足"
    fix: "骨盆后倾，感受臀部发力而非下背部"
  - error: "脚位太近（股四头肌主导）"
    consequence: "臀大肌参与减少"
    fix: "调整脚位，确保胫骨在顶部接近垂直"
  - error: "脚位太远（腘绳肌主导）"
    consequence: "臀大肌参与减少，腘绳肌代偿"
    fix: "脚向前移，直到胫骨在顶部垂直"
  - error: "顶部不停顿直接下放"
    consequence: "丧失顶峰收缩的核心增肌价值"
    fix: "每次顶部强制停顿2秒，感受臀大肌挤压"

contraindications:
  - { condition: "无杠铃垫", action: "使用杠铃垫保护髂前上棘，否则疼痛无法完成动作" }
  - { condition: "严重腰椎问题", action: "先掌握骨盆后倾技术再引入负重" }

variants:
  - name: 器械臀推（Machine Hip Thrust）
    difference: "固定轨迹，稳定性更高，无需杠铃垫；适合初学者建立臀部发力感"
    swap_condition: "初学者，或无杠铃/杠铃垫时"
  - name: 单腿臀推（Single Leg Hip Thrust）
    difference: "单侧训练，暴露左右不平衡，臀大肌孤立感更强"
    swap_condition: "左右臀部力量不对称时"
  - name: 臀桥（Glute Bridge）
    difference: "背部不离地，ROM较小；适合作为热身激活"
    swap_condition: "无凳子设备，或作为训练前臀部激活"
  - name: 器械臀部后踢（Machine Glute Kickback）
    difference: "单腿后踢孤立臀大肌，系统疲劳极低"
    swap_condition: "训练末段泵感补充，或需要极低疲劳的臀部训练时"

progressions: ["单腿臀推", "暂停臀推（延长顶部停顿至3秒）"]
regressions: ["臀桥（Glute Bridge）"]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "臀大肌增肌首选：顶峰收缩位张力最大，相比深蹲/硬拉更纯粹的臀部刺激"
  - "⭐ 必须与HG_003（RDL，长发力）配对才能覆盖臀大肌完整张力曲线"
  - "顶部停顿2秒是区分有效臀推和借力臀推的关键，不可省略"
  - "系统疲劳中等，放在腿日前段优先完成"
```

---

### HG_003 · 罗马尼亚硬拉（Romanian Deadlift / RDL）

```yaml
id: HG_003
name_zh: 罗马尼亚硬拉
name_en: Romanian Deadlift
alias: RDL
level: beginner
equipment: [barbell, dumbbell]

muscles:
  primary: [腘绳肌, 臀大肌]
  secondary: [竖脊肌, 内收大肌]
  stabilizer: [核心, 上背部]

torque_angle: long              # ⭐ 底部腘绳肌/臀大肌拉伸位张力最大，与臀推短发力互补
fatigue_type:
  local: high
  systemic: medium_high         # 轴向负荷中高，比传统硬拉低，比臀推高
  axial_load: medium

rep_ranges:
  strength:    { reps: "3-6",   rpe: "8-9",  notes: "较少用于纯力量，更多作为辅助" }
  hypertrophy: { reps: "8-12",  rpe: "7-9",  notes: "3秒离心控制是增肌核心价值" }
  pump:        { reps: "12-15", rpe: "6-7" }

tempo: "3-1-1-0"                # 3秒缓慢离心，底部拉伸极点停顿1秒消除牵张反射，推起

cues:
  - "髋关节向后推，不是向下蹲（膝盖微屈锁定，不随动作改变）"
  - "杠铃/哑铃全程贴腿下滑，感受小腿前侧轻微摩擦"
  - "下到腘绳肌拉伸感强烈时停止，不追求触地（否则腰椎屈曲）"
  - "底部停顿1秒，消除牵张反射后再用臀部和腘绳肌推起"
  - "全程背部中立，腹压收紧"

errors:
  - error: "膝盖弯曲过多（变成深蹲模式）"
    consequence: "张力从腘绳肌转移至股四头肌，失去髋铰链意义"
    fix: "提示'膝盖微屈锁定'，重点在髋后推"
  - error: "腰部圆背（脊柱屈曲）"
    consequence: "腰椎间盘压力极大，有受伤风险"
    fix: "降低重量或缩短ROM，背部全程中立"
  - error: "杠铃离腿过远"
    consequence: "力矩增大，下背部压力增加"
    fix: "杠铃全程贴腿，感受腿前侧轻微摩擦"

contraindications:
  - { condition: "腰椎间盘突出急性期", action: "禁用，改用HG_001坐姿腿弯举+HG_002臀推" }
  - { condition: "腘绳肌急性拉伤", action: "禁用至完全恢复" }

variants:
  - name: 哑铃RDL（Dumbbell RDL）
    difference: "哑铃可贴腿下滑，轨迹更自由；无需杠铃设备"
    swap_condition: "无杠铃设备，或初学者建立动作模式时"
  - name: 单腿RDL（Single Leg RDL）
    difference: "单侧训练，暴露左右不平衡；稳定性和核心要求更高"
    swap_condition: "左右腘绳肌力量不对称，进阶用户"
  - name: 早安式（Good Morning）
    difference: "杠铃置于背部，屈髋机制相似；下背部参与更多，系统疲劳更高"
    swap_condition: "进阶用户变换刺激角度，腰椎无问题时"
  - name: 垫高直腿硬拉（Deficit RDL）
    difference: "站在垫高平台，增加下放幅度，腘绳肌拉伸更极端"
    swap_condition: "进阶用户追求更大拉伸刺激"

progressions: ["传统硬拉（HG_007）", "单腿RDL"]
regressions: [HG_004]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "腘绳肌和臀大肌长发力的核心动作，3秒离心是增肌价值所在"
  - "⭐ 必须与HG_002（臀推，短发力）配对覆盖后链完整张力曲线"
  - "与HG_001（坐姿腿弯举）配对：RDL覆盖腘绳肌髋伸展功能，腿弯举覆盖膝屈曲功能"
  - "系统疲劳中高，放在腿日前段，但排在臀推之后"
```

---

### HG_004 · 45度山羊挺身（45 Degree Back Raise）

```yaml
id: HG_004
name_zh: 45度山羊挺身
name_en: 45 Degree Back Raise
level: beginner
equipment: [back_raise_machine]

muscles:
  primary: [腘绳肌, 臀大肌]
  secondary: 竖脊肌（参与程度取决于技术）
  stabilizer: 核心

torque_angle: mid_to_long       # 躯干下垂时腘绳肌/臀大肌拉伸充分
fatigue_type:
  local: high
  systemic: low                 # 器械固定，竖脊肌轴向负荷极低
  axial_load: low               # ✅ 相比硬拉类，脊柱压力极低

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "可手持杠铃片负重" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "自重高次数泵感效果好" }

tempo: "2-1-1-0"                # 缓慢离心下放，底部停顿1秒感受拉伸，用髋伸展收缩推起

cues:
  - "为了侧重腘绳肌和臀部：微微弓起上背部，使竖脊肌相对失活"
  - "向心：想象用臀部向前顶靠垫发力，而不是用下背部伸展"
  - "底部：躯干下放至腘绳肌有强烈拉伸感"
  - "顶部：身体与腿部成一条直线，不要过度后仰（腰椎超伸）"
  - "全程髋关节是铰链，不是腰椎"

errors:
  - error: "用腰椎伸展代替髋伸展"
    consequence: "下背部主导，腘绳肌/臀大肌刺激不足，腰椎压力增加"
    fix: "提示'用臀部顶垫子'，而不是'抬起上身'"
  - error: "顶部过度后仰"
    consequence: "腰椎超伸，压力集中"
    fix: "身体到一条直线即停，不超过中立位"
  - error: "下放幅度不足（不到底部拉伸）"
    consequence: "拉伸刺激不足"
    fix: "躯干下放至感受腘绳肌充分拉伸"

contraindications:
  - { condition: "腰椎急性疼痛", action: "禁用，改用HG_001坐姿腿弯举" }

variants:
  - name: GHR/GHD（Glute Ham Raise）
    difference: "更高难度：腘绳肌同时进行髋伸展和膝屈曲，双重刺激极强"
    swap_condition: "进阶用户追求更高腘绳肌刺激时，需专用设备"
  - name: 绳索后拉（Cable Pull Through）
    difference: "绳索从双腿间向后拉，髋铰链模式；系统疲劳极低，可高频使用"
    swap_condition: "需要更低系统疲劳的髋铰链训练，或热身激活时"
  - name: 负重山羊挺身（Weighted Back Raise）
    difference: "胸前抱杠铃片增加阻力，实现渐进超负荷"
    swap_condition: "自重版本已过于轻松时"

progressions: ["GHR/GHD", "负重版本"]
regressions: [HG_001]
suitable_methods: [straight_sets, myoreps, pause_reps]

notes:
  - "⭐ 被低估的动作：兼顾髋伸展（臀/腘绳肌）+ 低轴向负荷，SFR优于硬拉类"
  - "是腰椎伤病客户替代RDL的首选后链训练"
  - "系统疲劳低，可在腿日任意位置安排"
  - "与坐姿腿弯举配对：山羊挺身覆盖髋伸展，腿弯举覆盖膝屈曲"
```

---

### HG_005 · 俯卧腿弯举（Lying Leg Curl）

```yaml
id: HG_005
name_zh: 俯卧腿弯举
name_en: Lying Leg Curl
level: beginner
equipment: [lying_leg_curl_machine]

muscles:
  primary: 腘绳肌整体
  secondary: 腓肠肌（轻度）
  stabilizer: 极低

torque_angle: short_to_mid      # 顶峰屈膝收缩位张力最大
fatigue_type:
  local: high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps效果好" }

tempo: "2-0-1-1"                # 控制离心，顶峰停顿1秒

cues:
  - "将骨盆死死压在器械垫子上，全程不要抬起"
  - "想象用脚后跟踢向自己的臀部"
  - "顶部：尽力屈膝，停顿1秒感受腘绳肌最大收缩"
  - "底部：完全伸直膝关节，感受腘绳肌拉伸"
  - "全程脚踝保持中立，不要过度内外旋"

errors:
  - error: "向心阶段骨盆抬起（借用下背部力量）"
    consequence: "失去孤立效果，下背部代偿"
    fix: "降低重量，骨盆全程贴紧垫子"
  - error: "动作行程过短"
    consequence: "顶峰收缩和拉伸刺激均不足"
    fix: "完整ROM：底部完全伸直，顶部完全屈膝"

contraindications:
  - { condition: "腘窝有不适", action: "限制完全伸直的幅度，或改用HG_001坐姿版" }

variants:
  - name: 单腿俯卧弯举（Single Leg Lying Curl）
    difference: "单侧训练，暴露左右不平衡"
    swap_condition: "左右腘绳肌力量不对称时"
  - name: 站姿单腿弯举（Standing Single Leg Curl）
    difference: "站姿单腿，腘绳肌在不同体位下工作，感受略有差异"
    swap_condition: "需要变换动作感受，或左右不平衡时"

progressions: [HG_001]
regressions: []
suitable_methods: [straight_sets, myoreps, drop_sets]

notes:
  - "与HG_001坐姿腿弯举互补：俯卧版顶峰收缩更强，坐姿版拉伸刺激更均匀"
  - "两种腿弯举都在同一周使用，可覆盖腘绳肌的不同张力区间"
  - "系统疲劳极低，适合放在腿日末段收尾"
  - "腘绳肌恢复较慢，即使系统疲劳低也不要过度堆积组数"
```

---

### HG_006 · 反向弓步蹲（Reverse Lunge）

```yaml
id: HG_006
name_zh: 反向弓步蹲
name_en: Reverse Lunge
alias: 后撤步弓步蹲
level: intermediate
equipment: [dumbbell_or_barbell]

muscles:
  primary: [臀大肌, 股四头肌]
  secondary: [内收大肌, 腘绳肌, 核心]
  stabilizer: [臀中肌, 踝关节稳定肌]

torque_angle: long              # 底部前腿臀大肌和股四头肌拉伸充分
fatigue_type:
  local: very_high
  systemic: medium              # 单侧训练，系统疲劳中等
  axial_load: medium            # 哑铃版较低，杠铃版中等

rep_ranges:
  hypertrophy: { reps: "10-15（每侧）", rpe: "7-9" }
  pump:        { reps: "15-20（每侧）", rpe: "6-7" }

tempo: "2-1-1-0"                # 缓慢下放，底部停顿1秒，控制推起

cues:
  - "后脚向后迈一步（反向弓步），前脚全程不移动"
  - "下蹲时前脚膝盖向前推，感受前腿股四头肌和臀部拉伸"
  - "躯干可微微前倾以增加臀大肌参与，或保持直立增加股四头肌参与"
  - "底部：后膝盖接近地面，感受前腿的极致拉伸"
  - "推起时用前脚掌蹬地，感受臀部和股四头肌同时发力"

errors:
  - error: "前腿膝盖内扣"
    consequence: "膝关节内侧压力增加"
    fix: "提示'前腿膝盖向外推'"
  - error: "步幅过小（膝盖过度前伸）"
    consequence: "股四头肌主导，臀部拉伸不足"
    fix: "步幅稍大，使下蹲时胫骨接近垂直"
  - error: "用后腿蹬地借力"
    consequence: "前腿目标肌群刺激不足"
    fix: "后腿只作平衡，全力集中在前腿"

contraindications:
  - { condition: "平衡能力差/踝关节不稳定", action: "改用保加利亚分腿蹲（后脚固定更稳定）或QUADS_001哈克深蹲" }
  - { condition: "膝关节急性损伤", action: "禁用，改用HG_001坐姿腿弯举+HG_002臀推" }

variants:
  - name: 弓步走（Walking Lunge）
    difference: "连续向前移动，节奏感强；心肺消耗更高"
    swap_condition: "需要更高代谢压力，或作为有氧训练的强化版"
  - name: 保加利亚分腿蹲（QUADS_003）
    difference: "后脚抬高固定，稳定性更高，拉伸感更强；已在quads.md中有完整卡片"
    swap_condition: "需要更高拉伸刺激，或平衡能力更强的客户"
  - name: 哑铃反向弓步蹲
    difference: "与标准版相同，但哑铃版轴向负荷更低"
    swap_condition: "初学者，或腰椎有轻微不适时"

progressions: ["保加利亚分腿蹲（QUADS_003）", "前脚垫高反向弓步蹲"]
regressions: [HG_002]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "臀大肌长度发力的核心单侧动作，与臀推（短长度）形成完整组合"
  - "比弓步走稳定性更好，更适合负重训练"
  - "协同肌疲劳：股四头肌参与较多，当日股四头肌专项组数相应减少"
  - "不建议Myoreps：单侧轮换导致休息时间难以控制"
```

---

### HG_007 · 传统硬拉（Conventional Deadlift）

```yaml
id: HG_007
name_zh: 传统硬拉
name_en: Conventional Deadlift
level: intermediate
equipment: [barbell, squat_rack_or_floor]

muscles:
  primary: [臀大肌, 腘绳肌, 竖脊肌]
  secondary: [股四头肌, 背阔肌, 斜方肌, 前臂]
  stabilizer: [核心, 肩袖]

torque_angle: mid               # 顶部锁定收缩位张力最大
fatigue_type:
  local: high
  systemic: very_high           # ⚠️ CNS疲劳极大，影响同日所有其他训练
  axial_load: very_high         # ⚠️ 杠铃直接压脊柱，轴向负荷极大

rep_ranges:
  strength:    { reps: "1-5",   rpe: "8-10", notes: "力量举核心动作" }
  hypertrophy: { reps: "4-8",   rpe: "7-9",  notes: "放在训练日绝对最前段" }

tempo: "2-0-1-0"                # 控制下放（或有控制放下），每次重新建立背部紧张度再拉

cues:
  - "起始：杠铃在脚背正上方（约距小腿1-2cm），俯视时杆在脚背中间"
  - "抓杠后：沉肩收紧背阔肌（'把腋窝夹橙子'），深吸气撑满腹腔（Valsalva）"
  - "启动：脚踩地板推地，臀和肩同步上升（不要臀部先抬）"
  - "杆过膝后：髋关节前顶完成锁定，在顶部臀部夹紧"
  - "全程：杠铃贴腿运动，脊柱中立不圆背"

errors:
  - error: "臀部先起（早拉），背部大量前倾"
    consequence: "受力集中在下背部，腰椎受伤风险极高"
    fix: "降低重量，意识到'臀和肩同步上升'"
  - error: "圆背（腰椎屈曲）"
    consequence: "椎间盘压力极大，有急性受伤风险"
    fix: "降低重量，优先建立脊柱中立意识"
  - error: "杠铃起始位置离脚太远"
    consequence: "力矩增大，下背部压力急剧上升"
    fix: "杆贴小腿，俯视时杆在脚背中间"
  - error: "锁定时过度后仰腰部"
    consequence: "腰椎超伸"
    fix: "锁定=站直+夹臀，不是把腰往前顶"

contraindications:
  - { condition: "腰椎间盘突出（任何程度）", action: "绝对禁用，替换为HG_003 RDL或HG_002臀推" }
  - { condition: "纯增肌导向计划", action: "慎用：若已有RDL+臀推，通常不需要额外安排" }
  - { condition: "高血压（未控制）", action: "禁用Valsalva呼吸法，考虑其他动作" }

variants:
  - name: 相扑硬拉（Sumo Deadlift）
    difference: "宽站距，脊柱更直立；更多内收肌和臀大肌参与，对髋关节灵活性要求高"
    swap_condition: "髋关节灵活性好，或希望更多臀部参与时"
  - name: 六角杠铃硬拉（Trap Bar Deadlift）
    difference: "重心居中，躯干更直立；脊柱压力低于传统版，是硬拉腰椎最友好的变式"
    swap_condition: "腰椎有轻微不适但仍需要硬拉模式时"
  - name: 垫高硬拉（Deficit Deadlift）
    difference: "站在垫高平台，增加下放幅度，腘绳肌拉伸更极端"
    swap_condition: "进阶用户追求更大拉伸刺激"
  - name: 相扑深蹲（Sumo Squat）
    difference: "宽站距蹲类，内收肌和臀大肌参与极多；轴向负荷比传统硬拉低"
    swap_condition: "需要内收肌专项训练，或作为臀部补充动作"

progressions: ["暂停硬拉", "亏损硬拉（Deficit Deadlift）"]
regressions: [HG_003]
suitable_methods: [straight_sets]

notes:
  - "⚠️ 纯增肌计划通常用HG_003（RDL）+HG_002（臀推）替代，SFR更优"
  - "力量导向计划的核心动作，保留时需让其他动作为它让路"
  - "每周最多1-2次，当日不安排其他高轴向负荷动作（深蹲等）"
  - "绝对禁止Myoreps：力竭时脊柱失去保护，风险极高"
  - "需要保护架或训练搭档，不建议独自接近力竭"
```

---

## 编程决策参考

> 供 `programming_rules.md` 快速查阅

### 腘绳肌与臀部训练的核心原则

```
后链完整发展必须覆盖四个机制（缺一不可）:
  1. 腘绳肌 · 髋伸展长发力：HG_003（RDL）→ 拉伸位腘绳肌刺激
  2. 臀大肌 · 髋伸展短发力：HG_002（臀推）→ 顶峰收缩位臀大肌刺激
  3. 臀大肌 · 单侧拉伸：HG_006（反向弓步蹲）→ 长度发力臀大肌
  4. 腘绳肌 · 膝屈曲孤立：HG_001（坐姿腿弯举）→ 膝屈功能孤立刺激

容量分配注意事项:
  腘绳肌 MRV（20组）远低于臀大肌（20+组）
  → 腘绳肌容量保守增加，快肌纤维拉伸损伤恢复慢
  → 臀大肌可高频高容量训练，恢复极快

传统硬拉（HG_007）在纯增肌计划中的定位:
  → 若计划已包含RDL + 臀推 → 通常不需要额外硬拉
  → 若有绝对力量目标 → 保留硬拉，调整其他动作让路
```

### 按训练目标选动作

| 目标 | 首选主升降 | 首选辅助 | 备注 |
|------|------------|----------|------|
| 腘绳肌增肌 | HG_003（RDL）, HG_001 | HG_004, HG_005 | 伸髋+膝屈双重覆盖 |
| 臀大肌增肌 | HG_002（臀推）, HG_006 | HG_003 | 短/长长度双重覆盖 |
| 后链整体发展 | HG_003, HG_002, HG_001 | HG_004 | 标准三件套 |
| 力量发展 | HG_007（传统硬拉）| HG_003 | 注意极高系统疲劳 |
| 腰椎友好后链 | HG_001, HG_002, HG_004 | HG_005 | 完全规避轴向负荷 |

### 按客户条件筛选

| 条件 | 推荐 | 禁用/慎用 |
|------|------|-----------|
| 初学者 | HG_001, HG_002, HG_004 | HG_007慎用（技术要求高）|
| 腰椎伤病 | HG_001, HG_002, HG_004, HG_005 | HG_007绝对禁用，HG_003慎用 |
| 纯增肌导向 | HG_001, HG_002, HG_003, HG_004 | HG_007慎用（SFR低）|
| 腘绳肌拉伤恢复期 | HG_002, HG_004 | HG_003/HG_007禁用（拉伸位损伤风险）|
| 系统疲劳预算紧张 | HG_001, HG_005, HG_004 | HG_007绝对禁用，HG_003慎用 |

### 典型训练日组合示例

```
# 后链增肌日（中阶，有完整器械，最优SFR方案）
1. HG_003 RDL（→见HINGE_001卡片）  4组 × 8-12次  RIR2  （腘绳肌+臀，长发力）
2. HG_002 臀推（→见HINGE_003卡片）  4组 × 10-15次 RIR2  （臀大肌，短发力）
3. HG_001 坐姿腿弯举               3组 × 12-15次 RIR1  （腘绳肌，膝屈曲孤立）
4. HG_005 俯卧腿弯举               2组 Myoreps        （腘绳肌泵感收尾）

# 臀部专项日（女性比基尼/臀部重点）
1. HG_002 臀推                     4组 × 8-12次  RIR2  停顿2秒
2. HG_006 反向弓步蹲               3组 × 12次/侧 RIR2  （臀大肌长发力）
3. HG_003 RDL                      3组 × 10-12次 RIR2  （腘绳肌/臀协同）
4. HG_001 坐姿腿弯举               3组 Myoreps        （腘绳肌收尾）

# 腰椎友好后链日
1. HG_002 臀推                     4组 × 10-15次 RIR2
2. HG_004 45度山羊挺身             3组 × 12-15次 RIR2
3. HG_001 坐姿腿弯举               4组 × 12-15次 RIR1
4. HG_005 俯卧腿弯举               2组 × 15-20次 RIR1

# 力量导向腿日（进阶）
1. HG_007 传统硬拉（→见HINGE_002） 4组 × 4-6次   RIR2  （最前段，CNS完整）
2. HG_002 臀推                     3组 × 10-12次 RIR2
3. HG_001 坐姿腿弯举               3组 × 12-15次 RIR1
```

---

## 更新日志

| 日期 | 变更内容 | 来源 |
|------|----------|------|
| 2025-04 | 初始版本，7个动作（腘绳肌孤立2、臀大肌复合2、后链复合2、力量参考1）| RP Hypertrophy, Israetel, NSCA |
| 2025-04 | v1.1：删除hinge.md，HG_002/003/007从引用卡升级为完整独立卡片；移除所有hinge.md交叉引用 | 架构整合 |
