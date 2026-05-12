# user_data/clients/forrest_001/profile.md
# 最后更新: 2026-04-22
# 更新原因: 首次建档

# ── 一、基础信息（静态）──────────────────────────
client_id: forrest_001
name: Forrest
gender: male
age: 28
height_cm: 180
weight_kg: 76
bmi: 23.5
coach_id: ""
created_date: 2026-04-22

# ── 二、训练能力（随进展更新）────────────────────
training_age: intermediate
training_age_months: 24

strength_benchmarks:
  squat_kg:
  bench_kg:
  deadlift_kg:
  overhead_press_kg:
  last_updated: 2026-04-22

# ── 三、训练偏好与约束（相对静态）───────────────
goal: hypertrophy
priority_muscles:
  - chest
  - back
  - arms
  - abs

training_days_per_week: 4
session_duration_min: 60
equipment: gym_full

injuries:
  - body_part: wrist_tfcc
    severity: recovered
    notes: "TFCC损伤已恢复2周，训练时戴护腕，避免手腕压力过大的动作"

excluded_exercises: ["手腕压力过大的动作（如直杠弯举、窄握卧推等）"]
previous_program: "推拉腿手臂四分化"

# ── 四、系统推断（自动生成）─────────────────────
training_level: intermediate
split_recommendation: upper_lower_4day
injury_override: true
bmi_flag: normal

# ── 五、当前训练计划（每新周期更新）─────────────
current_plan:
  plan_id: plan_20260422_W1of4
  split: upper_lower_4day
  created_date: 2026-04-22
  cycle_week: 1
  cycle_total: 4

  weekly_volume:
    chest: 12
    back: 14
    shoulders: 10
    quads: 8
    hamstrings_glutes: 6
    biceps: 8
    triceps: 8
    calves: 2
    abs: 12

  volume_phase:
    chest: MEV
    back: MEV
    shoulders: MEV
    quads: MEV
    hamstrings_glutes: MEV
    biceps: MEV
    triceps: MEV

# ── 六、进阶状态追踪（每周更新）─────────────────
progression_state:
  last_updated: 2026-04-22

  working_weights:
    incline_dumbbell_press_kg:
    squat_kg:
    deadlift_kg:
    pulldown_kg:

  stall_tracker:
    incline_dumbbell_press: 0
    squat: 0
    deadlift: 0
    pulldown: 0

  deload_history: []

# ── 七、教练备注（自由文本）─────────────────────
coach_notes: |
  2026-04-22: 首次建档，TFCC恢复中，需避免手腕高压动作
