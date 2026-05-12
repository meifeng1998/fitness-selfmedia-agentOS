# ARMS_008 · 腕弯举（Wrist Curl）

```yaml
id: ARMS_008
name_zh: 腕弯举
name_en: Wrist Curl
level: beginner
equipment: [barbell_or_dumbbell_or_cable]

muscles:
  primary: 前臂屈肌群（指浅屈肌、桡侧腕屈肌等）
  secondary: 无
  stabilizer: 极低

torque_angle: mid_to_long       # 底部手指充分伸展时拉伸最充分
fatigue_type:
  local: very_high              # 完全孤立前臂屈肌，局部代谢压力极高
  systemic: none
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "15-20", rpe: "7-9",  notes: "前臂耐劳度高，低次数大重量易伤腕" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps/递减组泵感极佳" }

tempo: "2-1-1-1"                # 底部拉伸停顿1秒，顶峰挤压停顿1秒

cues:
  - "前臂完全支撑在平凳或大腿上，只有手腕悬空"
  - "底部：杠铃从手掌滚落至手指末端（手指微开），感受前臂充分拉伸"
  - "向心：先卷起手指，再卷起手腕，完整的屈腕动作"
  - "顶部：手腕尽量向上弯曲，感受前臂屈肌顶峰收缩"
  - "前臂绝不抬离支撑面借力"

errors:
  - error: "前臂抬离凳面借力"
    consequence: "失去支撑点，前臂其他肌群代偿"
    fix: "前臂全程贴紧支撑面"
  - error: "使用过大重量导致ROM只有几毫米"
    consequence: "有效刺激极低"
    fix: "使用能做完整ROM的重量"
  - error: "底部不放到手指伸展（缩短ROM）"
    consequence: "拉伸刺激不足"
    fix: "让杠铃充分滚至指尖，感受充分拉伸"

contraindications:
  - { condition: "腕管综合征", action: "禁用" }
  - { condition: "急性腕关节扭伤", action: "禁用至完全恢复" }

variants:
  - name: 哑铃腕弯举（Dumbbell Wrist Curl）
    difference: "单侧或双侧均可，腕关节角度更自由"
    swap_condition: "无杠铃设备，或需要单侧训练时"
  - name: 绳索腕弯举（Cable Wrist Curl）
    difference: "全程恒定张力，拉伸位也有充分刺激"
    swap_condition: "需要更均匀阻力曲线时"
  - name: 背后杠铃腕弯举（Behind the Back Barbell Wrist Curl）
    difference: "站姿，杠铃在背后；手腕自然中立，部分人感受更好"
    swap_condition: "坐姿版感受不佳时尝试"
  - name: 反向腕弯举（Reverse Wrist Curl）
    difference: "正握训练前臂伸肌群，是腕弯举的拮抗动作"
    swap_condition: "需要均衡发展前臂，或有腕伸肌虚弱问题时"

progressions: []
regressions: []
suitable_methods: [straight_sets, myoreps, drop_sets]

notes:
  - "前臂在硬拉/划船/所有握持动作中已受大量刺激，编程前检查是否需要专项训练"
  - "前臂极耐疲劳，可高频训练；系统疲劳为零，不影响任何其他肌群"
  - "握力不足影响其他动作（硬拉/划船）时，此动作有间接提升全身训练效果的价值"
```
