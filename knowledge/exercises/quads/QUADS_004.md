# QUADS_004 · 史密斯机前蹲（Feet Forward Smith Squat）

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
