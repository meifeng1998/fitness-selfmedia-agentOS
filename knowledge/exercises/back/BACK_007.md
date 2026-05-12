# BACK_007 · 直臂下拉（Straight Arm Pulldown）

```yaml
id: BACK_007
name_zh: 直臂下拉
name_en: Straight Arm Pulldown
level: beginner
equipment: [cable_machine, straight_bar_or_rope]

muscles:
  primary: 背阔肌（尤其是下部）
  secondary: [大圆肌, 肱三头肌长头]
  stabilizer: [核心, 肩袖]

torque_angle: long              # 手臂抬高时背阔肌拉伸张力极高
fatigue_type:
  local: high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "12-20", rpe: "7-9",  notes: "中等次数，感受背阔肌全程发力" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps压榨背阔肌代谢压力极佳" }

tempo: "2-0-1-1"                # 缓慢离心保持张力，向心爆发，底部停顿1秒

cues:
  - "手臂保持微屈并全程固定（不是真正'直臂'，微屈保护肘关节）"
  - "用背阔肌的力量将绳索/杆向下压成弧线，终点在大腿前侧"
  - "顶部手臂抬高感受背阔肌从腋下向腰部的完全拉伸"
  - "全程肩膀保持下沉，不要随动作耸肩"
  - "想象腋下夹着两个橙子，用背阔肌发力挤压它们"

errors:
  - error: "手臂弯曲过多（变成下拉）"
    consequence: "肱二头肌介入，失去孤立背阔肌的意义"
    fix: "手臂保持轻微弯曲并固定，全程角度不变"
  - error: "顶部不抬高手臂（ROM不完整）"
    consequence: "背阔肌拉伸不充分，丧失长度发力优势"
    fix: "允许手臂抬至与地面平行甚至略高"
  - error: "用动量甩动"
    consequence: "有效刺激大幅下降"
    fix: "降低重量，全程主动控制"

contraindications:
  - { condition: "肩关节活动受限", action: "缩小顶部ROM，不强求手臂完全抬高" }

variants:
  - name: 绳索直臂下拉（Rope Straight Arm Pulldown）
    difference: "绳索末端分叉，终点可旋转向大腿两侧，ROM更大，拉伸感更强"
    swap_condition: "需要更大动作幅度，或单手版本时"
  - name: 哑铃仰卧上拉（Dumbbell Pullover）
    difference: "仰卧在凳子上，重力方向不同但背阔肌拉伸机制相似；胸大肌也有参与"
    swap_condition: "无绳索设备，需要背阔肌孤立训练时"
  - name: 器械仰卧上拉（Machine Pullover）
    difference: "固定轨迹，全程恒定阻力，系统疲劳极低，孤立性最高"
    swap_condition: "有专用Pullover器械，追求最高孤立性时"

progressions: []
regressions: []
suitable_methods: [straight_sets, drop_sets, myoreps]

notes:
  - "背阔肌最纯粹的孤立动作，完全排除肱二头肌的限制"
  - "系统疲劳极低，适合放在背日末段收尾，积累最后的代谢压力"
  - "作为引体向上/下拉的补充，强化背阔肌下部的拉伸刺激"
  - "感受不到背阔肌的初学者，用此动作建立背阔肌神经连接效果极佳"
```
