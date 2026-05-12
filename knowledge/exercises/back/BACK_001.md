# BACK_001 · 引体向上（Pull-Up）

```yaml
id: BACK_001
name_zh: 引体向上
name_en: Pull-Up
level: intermediate
equipment: [pull_up_bar]

muscles:
  primary: 背阔肌
  secondary: [肱二头肌, 菱形肌, 下斜方肌, 大圆肌]
  stabilizer: [核心, 肩袖]

torque_angle: mid_to_long       # 底部悬垂位背阔肌拉伸最充分
fatigue_type:
  local: high
  systemic: medium_high         # 无轴向负荷，但全身悬垂对握力和核心有一定消耗
  axial_load: none              # ✅ 脊柱零压迫，对腰椎友好

rep_ranges:
  strength:    { reps: "3-6",   rpe: "8-9",  notes: "可负重，力量导向" }
  hypertrophy: { reps: "6-12",  rpe: "7-9",  notes: "主要增肌区间" }
  pump:        { reps: "12-20", rpe: "6-7",  notes: "辅助引体向上或弹力带辅助" }

tempo: "2-1-1-0"                # 2秒离心控制下放，底部完全伸直停顿1秒，爆发拉起

cues:
  - "起始：肩膀主动下沉后缩，不要耸肩悬挂"
  - "拉起：挺胸，想象将手肘向下砸向裤兜，而不是单纯弯曲手臂"
  - "顶部：下巴过杆，感受背阔肌最大收缩"
  - "下放：控制2秒，底部完全伸直，感受背阔肌充分拉伸"
  - "全程核心收紧，避免身体摆荡借力"

errors:
  - error: "只做半程（底部不完全伸直）"
    consequence: "背阔肌拉伸不充分，丧失长度发力优势"
    fix: "每次下放至手臂完全伸直再拉起"
  - error: "耸肩借力（斜方肌代偿）"
    consequence: "斜方肌主导，背阔肌刺激不足"
    fix: "起始时肩胛骨主动下沉，提示'肩膀离开耳朵'"
  - error: "身体前后摆荡（Kipping）"
    consequence: "借助动量，目标肌群有效刺激大幅下降"
    fix: "核心收紧，控制每一次动作，从静止开始拉"
  - error: "头颈前伸代替躯干上移"
    consequence: "颈椎压力增加，实际幅度不足"
    fix: "眼睛看前方，用背部发力而非头颈前伸"

contraindications:
  - { condition: "急性肩袖损伤", action: "禁用，替换为BACK_002高位下拉" }
  - { condition: "肘关节炎/网球肘", action: "慎用，考虑改用对握引体向上减少肘关节压力" }
  - { condition: "完全做不到1个", action: "使用辅助引体向上器械或弹力带辅助，见variants" }

variants:
  - name: 宽握引体向上（Wide Grip Pull-Up）
    difference: "肘部更外展，更多刺激背阔肌外侧宽度；ROM略小，肩关节外展压力略大"
    swap_condition: "以背阔肌宽度为优先目标，肩关节无问题时"
  - name: 对握/平行握引体向上（Parallel Grip Pull-Up）
    difference: "肘关节压力最小，肱二头肌参与增加，许多人背阔肌感受反而更好"
    swap_condition: "肘关节有不适，或标准正握感受不佳时"
  - name: 反握引体向上（Chin-Up）
    difference: "反握使肱二头肌参与显著增加，同时刺激背阔肌；对部分人更易感受背阔肌收缩"
    swap_condition: "同时需要刺激肱二头肌，或动作感受明显优于正握时"
  - name: 辅助引体向上（Assisted Pull-Up）
    difference: "器械或弹力带减少实际负重，保持完整动作模式"
    swap_condition: "暂时无法完成1个标准引体向上，用于积累动作经验"
  - name: 负重引体向上（Weighted Pull-Up）
    difference: "腰带悬挂杠片增加外部阻力，进阶力量发展"
    swap_condition: "标准引体向上已能连续完成12+次，需要增加强度"

progressions: ["负重引体向上"]
regressions: [BACK_002]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "打造背阔肌宽度的首选动作，无脊柱轴向压迫，对腰椎极其友好"
  - "放在拉日/背日最前段，CNS最完整时完成"
  - "与任一水平拉动作搭配是背部训练的黄金组合"
  - "握力常成为瓶颈，可使用助力带延长有效组数"
  - "协同肌疲劳：肱二头肌会被消耗，同日二头专项训练组数相应减少2组"
```
