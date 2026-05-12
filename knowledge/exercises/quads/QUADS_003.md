# QUADS_003 · 保加利亚分腿蹲（Bulgarian Split Squat）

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
