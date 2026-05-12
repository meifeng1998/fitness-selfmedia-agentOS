# QUADS_006 · 前蹲（Front Squat）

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
