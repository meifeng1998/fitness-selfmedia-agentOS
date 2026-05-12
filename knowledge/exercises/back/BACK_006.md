# BACK_006 · 杠铃俯身划船（Barbell Bent Over Row）

```yaml
id: BACK_006
name_zh: 杠铃俯身划船
name_en: Barbell Bent Over Row
level: intermediate
equipment: [barbell, rack]

muscles:
  primary: [背阔肌, 菱形肌, 中下斜方肌]
  secondary: [肱二头肌, 大圆肌, 后束三角肌]
  stabilizer: [竖脊肌（等长高强度）, 核心, 腘绳肌]

torque_angle: mid               # 顶部收缩位张力最高
fatigue_type:
  local: high
  systemic: very_high           # ⚠️ 竖脊肌强力等长收缩，系统疲劳极高
  axial_load: very_high         # ⚠️ 脊柱轴向压力极大，腰椎负担重

rep_ranges:
  strength:    { reps: "3-6",  rpe: "8-9",  notes: "力量导向，作为辅助硬拉的动作" }
  hypertrophy: { reps: "6-10", rpe: "7-9",  notes: "中等重量，控制技术不退化" }

tempo: "2-1-1-1"                # 控制离心，底部肩胛前伸，向心爆发，顶部挤压停顿1秒

cues:
  - "起始：躯干前倾45-60度，膝盖微屈，背部全程中立"
  - "双手想象成钩子：用手肘向后上方发力，而非手腕上拉"
  - "底部：让肩胛骨充分前伸，感受中背部拉伸"
  - "顶部：手肘超过躯干，肩胛骨充分后缩，在顶峰停顿1秒"
  - "全程保持腹压：深吸气撑满腹腔，锁住核心"

errors:
  - error: "躯干直立（变成直立划船）"
    consequence: "动作模式改变，背阔肌参与角度错误"
    fix: "躯干保持前倾45-60度，不超过30度"
  - error: "圆背（腰椎屈曲）"
    consequence: "腰椎间盘压力极大，有受伤风险"
    fix: "降低重量，专注脊柱中立，核心全程收紧"
  - error: "用腰部反弹借力"
    consequence: "腰椎剪切力大幅增加，有受伤风险"
    fix: "严禁弹震，全程控制动作"
  - error: "握距过宽"
    consequence: "肩关节外旋过大，增加肩部压力"
    fix: "握距略比肩宽，手腕在肘部正下方"

contraindications:
  - { condition: "腰椎间盘突出（任何程度）", action: "禁用，替换为BACK_003/BACK_004" }
  - { condition: "训练年限<1年", action: "慎用，先建立足够的核心稳定性再引入" }
  - { condition: "纯增肌导向计划", action: "慎用，系统疲劳极高，SFR不如绳索/器械划船" }

variants:
  - name: 反握杠铃划船（Underhand/Supinated Barbell Row）
    difference: "反握改变肘部轨迹使其更贴近身体，背阔肌参与增加，肱二头肌参与显著增加"
    swap_condition: "希望更多激活背阔肌而非菱形肌，或正握腕关节不适时"
  - name: 杠铃拉至胸部划船（Barbell Row to Chest）
    difference: "手肘更外展，杠铃拉至胸部而非腹部，更多激活菱形肌和中斜方肌上部"
    swap_condition: "以中上背部宽度/厚度为重点，需要改变刺激角度时"
  - name: 躯干屈伸划船（Barbell Flexion Row）
    difference: "利用躯干轻微前后屈伸增加动作幅度，拉伸感更强；借力风险高，需要经验"
    swap_condition: "进阶用户需要增加ROM刺激，且有足够的核心控制能力时"
  - name: 弧形杆划船（Cambered Bar Row）
    difference: "弧形杆允许哑铃向下延伸更深，拉伸幅度比直杆大，底部刺激更强"
    swap_condition: "有弧形杆设备，追求更大拉伸幅度时"
  - name: T杆划船（T-Bar Row）
    difference: "一端固定，负荷更稳定，脊柱压力略低于自由杠铃；机械优势类似俯身划船"
    swap_condition: "有T杆设备，需要在自由重量和器械之间折中时"
  - name: 反握EZ杆划船（Underhand EZ Bar Row）
    difference: "EZ杆弯曲角度减少腕关节尺偏压力，同时保留反握的背阔肌激活优势"
    swap_condition: "腕关节有不适，需要反握但无法承受直杆时"

progressions: ["暂停划船（Pause Row）"]
regressions: [BACK_003, BACK_005]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "⚠️ 系统疲劳极高，每周不超过2次，且当日不建议再安排其他高轴向负荷动作（如深蹲、硬拉）"
  - "力量导向计划的主升降选择，纯增肌计划SFR远低于绳索/器械替代方案"
  - "需要扎实的核心稳定能力，不适合初学者"
  - "若选用本动作，当日后续背部训练全部改为低系统疲劳动作（BACK_004/BACK_007）"
```
