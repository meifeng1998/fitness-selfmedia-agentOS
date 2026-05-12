# QUADS_007 · 腿伸展（Leg Extension）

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
