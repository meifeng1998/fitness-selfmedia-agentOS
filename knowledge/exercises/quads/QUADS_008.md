# QUADS_008 · 腰带深蹲（Belt Squat）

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
