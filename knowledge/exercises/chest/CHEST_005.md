# CHEST_005 · 蝴蝶机夹胸（Pec Deck Flye）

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
