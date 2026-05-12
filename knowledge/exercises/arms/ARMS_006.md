# ARMS_006 · 锤式弯举（Hammer Curl）

```yaml
id: ARMS_006
name_zh: 锤式弯举
name_en: Hammer Curl
level: beginner
equipment: [dumbbell_or_cable_rope]

muscles:
  primary: [肱肌（Brachialis）, 肱桡肌（Brachioradialis）]
  secondary: 肱二头肌（轻度，中立握减少其参与）
  stabilizer: 核心（轻度）

torque_angle: mid               # 中段力矩最大
fatigue_type:
  local: high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-15", rpe: "7-9" }
  pump:        { reps: "15-20", rpe: "6-7",  notes: "Myoreps效果好" }

tempo: "2-0-1-1"                # 控制离心，顶峰停顿1秒

cues:
  - "对握（掌心相对），大臂固定在体侧"
  - "想象用手里的哑铃像锤子一样敲击前三角肌"
  - "底部完全伸直，顶部小臂贴近大臂"
  - "全程不借用躯干晃动"
  - "可交替进行，也可双侧同时"

errors:
  - error: "向心时大臂向前摆（肩屈曲）"
    consequence: "变成前平举，肱肌孤立性下降"
    fix: "大臂钉死体侧，只有前臂运动"
  - error: "使用过大重量摇晃"
    consequence: "借力，有效刺激下降"
    fix: "降低重量，每次干净次数"

contraindications:
  - { condition: "几乎无禁忌", action: "是手肘问题客户最安全的弯举变式" }

variants:
  - name: 绳索锤式弯举（Cable Rope Hammer Curl）
    difference: "绳索提供全程恒定张力，拉伸位也有刺激；推荐为进阶首选"
    swap_condition: "需要更均匀阻力曲线，或训练结尾泵感时"
  - name: 跨胸锤式弯举（Cross-body Hammer Curl）
    difference: "哑铃向对侧胸口方向弯举，改变肱桡肌的拉力角度"
    swap_condition: "需要变换刺激角度时"
  - name: 反握弯举（Reverse Curl）
    difference: "正握（手背朝上），更多刺激肱桡肌和前臂伸肌，减少肱二头肌参与"
    swap_condition: "需要专门训练前臂伸肌侧，或追求手臂外侧宽度时"

progressions: ["绳索锤式弯举"]
regressions: []
suitable_methods: [straight_sets, myoreps]

notes:
  - "⚠️ 主要目标是肱肌和肱桡肌，不计入肱二头肌每周组数"
  - "肱肌位于肱二头肌深层，发展肱肌可将二头肌'托起'，视觉上增加手臂峰值"
  - "中立握对手肘和腕关节最友好，是肘部有不适时的首选弯举"
  - "系统疲劳极低，可在任何训练日任意位置出现"
```
