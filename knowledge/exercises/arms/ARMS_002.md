# ARMS_002 · 上斜哑铃弯举（Incline Dumbbell Curl）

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

progressions: ["背对绳索单臂弯举（增加长度发力）"]
regressions: [ARMS_001]
suitable_methods: [straight_sets, drop_sets, pause_reps]

notes:
  - "当前肌肥大科学最推崇的二头肌动作之一，拉伸位发力是增肌核心机制"
  - "与ARMS_001（中长发力）或ARMS_003（短/顶峰发力）搭配可覆盖完整张力曲线"
  - "不适合Myoreps：底部极限拉伸位力竭后肌腱风险过高"
  - "系统疲劳极低，可放在拉日/臂日任意位置"
```
