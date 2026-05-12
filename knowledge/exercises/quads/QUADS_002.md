# QUADS_002 · 腿举（Leg Press）

```yaml
id: QUADS_002
name_zh: 腿举
name_en: Leg Press
level: beginner
equipment: [leg_press_machine]

muscles:
  primary: 股四头肌整体
  secondary: [臀大肌, 内收肌]
  stabilizer: 极低（器械提供全部稳定）

torque_angle: mid               # 中等长度发力，全程张力较均匀
fatigue_type:
  local: high
  systemic: medium_high         # 无轴向负荷，但双腿大重量，系统疲劳中高
  axial_load: none              # ✅ 完全无脊柱轴向压力

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "可用极大重量安全训练" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps/递减组效果极佳" }

tempo: "2-0-1-0"                # 控制离心，不在底部过度停顿避免腰椎失去支撑

cues:
  - "双脚踩在踏板偏低偏中位置（股四头肌主导），不要踩太高"
  - "下降时膝盖追随脚尖方向，不要内扣"
  - "全程保持下背部贴紧座椅靠背，绝对不能让尾骨离开坐垫"
  - "顶部不要完全锁死膝关节，保持股四头肌持续张力"
  - "推起时感受脚掌全面踩地，而非只用脚跟发力"

errors:
  - error: "底部过度下降导致腰椎屈曲（尾骨抬起）"
    consequence: "腰椎椎间盘压力极大，有急性受伤风险"
    fix: "立即缩短ROM，下降至大腿与身体约90度即停"
  - error: "顶部膝关节完全锁死"
    consequence: "关节承受过大剪切力"
    fix: "顶部保持轻微屈曲（5-10度），维持肌肉张力"
  - error: "脚位太高（臀部主导）"
    consequence: "股四头肌刺激不足"
    fix: "将双脚移低至踏板中部，感受膝盖向前移动"

contraindications:
  - { condition: "孕期或严重高血压", action: "慎用大重量（动作产生极高腹内压）" }
  - { condition: "髌骨肌腱炎急性期", action: "限制ROM或改用QUADS_007腿伸展（BFR）" }

variants:
  - name: 单腿腿举（Single Leg Press）
    difference: "独立训练每侧，暴露左右不平衡，股四头肌孤立感更强"
    swap_condition: "左右腿力量不对称，或需要增加拉伸幅度时"
  - name: 窄距腿举
    difference: "双脚靠拢，更多刺激股外侧肌"
    swap_condition: "以股外侧肌为重点时"
  - name: 高脚位腿举（High Foot Leg Press）
    difference: "脚踩踏板上部，更多臀大肌和腘绳肌参与，可覆盖后链"
    swap_condition: "同日需要股四头肌与臀腿兼顾训练时"

progressions: [QUADS_001]
regressions: [QUADS_007]
suitable_methods: [straight_sets, myoreps, drop_sets, BFR]

notes:
  - "腰椎伤病客户的首选下肢复合动作，完全无轴向负荷"
  - "可用远大于自由深蹲的重量，有助于建立腿部力量信心"
  - "高次数（20-30次）配合Myoreps是积累股四头肌代谢压力的高效手段"
  - "系统疲劳中高，腿日编排时注意与其他高疲劳动作的顺序"
```
