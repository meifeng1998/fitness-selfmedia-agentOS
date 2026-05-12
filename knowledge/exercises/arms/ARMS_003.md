# ARMS_003 · 牧师凳弯举（Preacher Curl）

```yaml
id: ARMS_003
name_zh: 牧师凳弯举
name_en: Preacher Curl
level: beginner
equipment: [preacher_curl_bench_or_machine, ez_bar_or_dumbbell]

muscles:
  primary: 肱二头肌（尤其短头）
  secondary: 肱肌
  stabilizer: 极低（托板完全固定大臂）

torque_angle: short_to_mid      # 中段和顶部收缩位张力最大，底部几乎无力矩
fatigue_type:
  local: very_high              # 托板完全消除借力，孤立压榨效率极高
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-15", rpe: "7-9",  notes: "感受顶峰收缩" }
  pump:        { reps: "15-25", rpe: "6-7",  notes: "Myoreps效果极佳" }

tempo: "2-0-1-1"                # 稳定离心，顶峰停顿1秒，避免底部弹动

cues:
  - "腋窝压紧托板顶端，大臂后侧完全贴紧垫子全程不离开"
  - "想象用二头肌收缩的力量把手腕拉向下巴"
  - "顶峰停顿1秒，感受短头最大收缩"
  - "离心缓慢下放，不要在底部弹动（肌腱风险）"
  - "器械版：调整座椅高度，确保大臂充分贴合垫面"

errors:
  - error: "底部反弹借力"
    consequence: "肌腱承受极端剪切力，有撕裂风险"
    fix: "底部缓慢停顿后再发力，绝不弹动"
  - error: "腋窝离开托板（肩膀借力）"
    consequence: "失去固定点，代偿增加"
    fix: "腋窝死死卡住，只有前臂在运动"
  - error: "重量过大导致站起来用体重压"
    consequence: "动作变形，孤立意义完全丧失"
    fix: "降低重量，保持坐姿稳定"

contraindications:
  - { condition: "肱二头肌远端肌腱损伤史", action: "使用器械版本（阻力更均匀），严格限制底部下放幅度" }

variants:
  - name: 器械牧师凳弯举（Machine Preacher Curl）
    difference: "全程恒定阻力曲线，对肌腱压力更均匀；最适合高次数Myoreps"
    swap_condition: "有肘部/肌腱不适，或训练结尾积累代谢压力时"
  - name: 蜘蛛弯举（Spider Curl）
    difference: "俯卧在上斜凳前侧，手臂垂直悬空；底部重力方向不同，顶峰收缩感极强"
    swap_condition: "无牧师凳设备，有上斜凳时替代"
  - name: 集中弯举（Concentration Curl）
    difference: "坐姿单臂，肘支撑在大腿内侧；孤立性高，适合感受训练"
    swap_condition: "左右不平衡，或需要感受连接时"
  - name: 单臂哑铃牧师凳弯举（Single Arm Dumbbell Preacher Curl）
    difference: "单侧训练，更容易感受目标肌肉"
    swap_condition: "左右力量差异明显时"

progressions: [ARMS_001]
regressions: ["器械牧师凳弯举"]
suitable_methods: [straight_sets, myoreps, drop_sets]

notes:
  - "覆盖收缩/顶峰位张力，与ARMS_002（拉伸位）形成完美互补"
  - "系统疲劳极低，适合放在臂日或拉日末段积累代谢压力"
  - "器械版比自由重量版对肌腱更友好，推荐初学者优先使用器械版"
  - "底部弹动是这个动作最危险的错误，任何情况下都不允许"
```
