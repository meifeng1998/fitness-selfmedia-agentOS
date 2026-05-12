# BACK_005 · 单臂哑铃划船（Single Arm Dumbbell Row）

```yaml
id: BACK_005
name_zh: 单臂哑铃划船
name_en: Single Arm Dumbbell Row
level: beginner
equipment: [dumbbell, bench]

muscles:
  primary: [背阔肌, 菱形肌]
  secondary: [肱二头肌, 后束三角肌, 大圆肌]
  stabilizer: [核心, 竖脊肌（轻度）]

torque_angle: long              # 底部哑铃自然悬垂，背阔肌拉伸张力极高
fatigue_type:
  local: high
  systemic: low                 # 一手支撑凳子分担重量，系统疲劳低
  axial_load: low

rep_ranges:
  hypertrophy: { reps: "10-15", rpe: "7-9",  notes: "每侧计数，注意左右重量一致" }
  pump:        { reps: "15-20", rpe: "6-7",  notes: "高次数泵感效果好" }

tempo: "2-1-1-0"                # 缓慢离心，底部肩膀自然下沉停顿1秒，向心爆发

cues:
  - "拉向臀部/腰部方向，而非直直向上拉向胸口（以最大化背阔肌参与）"
  - "底部让肩膀充分下沉，感受背阔肌从腋下向腰部被完全拉伸"
  - "顶部手肘超过躯干即可，不要过度后拉导致后束三角肌代偿"
  - "支撑侧手臂伸直，不要用支撑手借力推"
  - "核心收紧，避免腰部旋转过多"

errors:
  - error: "拉向胸口而非腰部（轨迹太垂直）"
    consequence: "菱形肌/斜方肌主导，背阔肌参与不足"
    fix: "意识到手肘轨迹是斜向后拉，终点在髋部附近"
  - error: "底部肩膀不下沉（缩短ROM）"
    consequence: "背阔肌拉伸不充分"
    fix: "每次底部让肩膀自然向下垂，感受腋下拉伸"
  - error: "躯干过度旋转借力"
    consequence: "借助惯性，有效刺激下降"
    fix: "控制躯干旋转幅度，或改用膝盖支撑凳子版本"

contraindications:
  - { condition: "腰椎间盘急性突出", action: "改用膝盖和手同时支撑凳子的版本，减少腰椎弯曲压力" }

variants:
  - name: 膝盖+手支撑单臂划船（Knee-on-Bench Row）
    difference: "一侧膝盖和手同时支撑凳子，脊柱更中立，腰椎压力更低"
    swap_condition: "腰椎有轻微不适，需要更多支撑时"
  - name: 站姿单臂绳索划船（Single Arm Cable Row）
    difference: "绳索提供全程恒定张力，拉伸位张力优于哑铃；可调节拉绳高度改变刺激角度"
    swap_condition: "需要更高拉伸位张力，或需要调整刺激角度时"

progressions: [BACK_006]
regressions: [BACK_004]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "左右不平衡问题的重要纠正工具，单侧训练暴露力量差异"
  - "长度发力优势显著，底部悬垂拉伸是增肌价值所在"
  - "系统疲劳低，可放在背日中后段作为辅助动作"
  - "重量选择：通常比双臂划船同侧重量高约20-30%"
```
