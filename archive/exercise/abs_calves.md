# 腹肌与小腿动作库 (Abs & Calves Exercise Library)
> 动作模式：脊柱屈曲（腹肌）/ 核心等长稳定（深层核心）/ 踝关节跖屈（小腿）
> 核心机制：腹直肌通过将胸腔拉向骨盆（或反向）产生脊柱屈曲；小腿由腓肠肌（跨膝踝双关节，膝伸直时激活）和比目鱼肌（单关节，屈膝时仍完全激活）组成，两者必须分别针对训练。
> 阻力曲线：两个肌群均对**底部拉伸位停顿**高度敏感——腹肌在躯干后仰时被拉长，小腿在脚跟下沉时被拉长；两者都有强大的弹性势能，必须在拉伸极点强制停顿才能消除借力、产生实质刺激。
> ⚠️ 腹肌容量特别说明：深蹲/硬拉已提供大量等长核心刺激，动态脊柱屈曲才能产生腹直肌肥大，需按实际缺口安排。

---

### 各子部位训练容量参考（RP）

| 子部位 | MV | MEV | MAV | MRV | 备注 |
|--------|-----|-----|-----|-----|------|
| 腹直肌（Abs） | 0组 | 0-4组 | 16-20组 | 25+组 | 复合动作已有等长刺激；动态屈曲才能肥大 |
| 深层核心（Core Stability） | — | — | — | — | 通过深蹲/硬拉充分训练，无需专项（除康复目的）|
| 腓肠肌（Gastrocnemius） | 6组 | 8组 | 12-16组 | 20+组 | 需膝关节伸直激活；底部2秒停顿是关键 |
| 比目鱼肌（Soleus） | 4组 | 6组 | 10-14组 | 18+组 | 屈膝时腓肠肌失活，才能完全孤立 |

---

## 第一层：索引表（每次必须加载）

> 供 `programming_rules.md` 做选择决策用，无需加载完整卡片。

| ID | 动作 | 子部位 | 器械 | 类型 | 难度 | SFR | 可作主升降 | 长度发力 | 系统疲劳 |
|----|------|--------|------|------|------|-----|------------|----------|----------|
| AC_001 | 绳索卷腹 | 腹直肌 | 绳索 | 孤立 | 初阶 | High | ✅ 首选 | 中长 | 极低 |
| AC_002 | 悬垂举腿 | 腹直肌（下部）| 自重 | 孤立 | 中阶 | High | ✅ 首选 | 中长 | 中（握力）|
| AC_003 | 腿举器提踵 | 腓肠肌 | 器械 | 孤立 | 初阶 | High | ✅ 首选 | 长 | 极低 |
| AC_004 | 坐姿提踵 | 比目鱼肌 | 器械 | 孤立 | 初阶 | High | ✅ 首选 | 长 | 极低 |
| AC_005 | 站姿器械提踵 | 腓肠肌 | 器械 | 孤立 | 初阶 | High | ✅ 可选 | 长 | 中低 |
| AC_006 | 下斜板仰卧起坐 | 腹直肌 | 自重/器械 | 复合 | 初阶 | Medium | ✅ 可选 | 长 | 低 |
| AC_007 | 平板支撑/中空身体 | 深层核心 | 自重 | 等长 | 初阶 | Medium | ❌ 辅助 | 中 | 低 |

**索引字段说明**
- `SFR`：刺激疲劳比，High = 肌肉刺激多且系统疲劳低
- `长度发力`：长 = 拉伸位张力高（增肌优势）
- `系统疲劳`：对CNS和全身恢复能力的消耗
- ⚠️ 小腿提踵类动作：**底部2秒强制停顿**是消除跟腱弹性势能的关键，所有提踵动作均适用
- ⚠️ 腹直肌：深蹲/硬拉已有大量等长核心刺激，动态脊柱屈曲才能产生肥大

---

## 第二层：详细卡片（按需加载）

---

### AC_001 · 绳索卷腹（Rope Crunch）

```yaml
id: AC_001
name_zh: 绳索卷腹
name_en: Cable Rope Crunch
level: beginner
equipment: [cable_machine, rope_attachment]

muscles:
  primary: 腹直肌整体
  secondary: 无（高度孤立）
  stabilizer: 腹内外斜肌（轻度）

torque_angle: mid_to_long       # 绳索提供全程恒定张力，直立时腹肌被适度拉伸
fatigue_type:
  local: very_high              # 完全孤立腹直肌，代谢压力极高
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "感受胸腔向骨盆的主动卷曲" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps效果极佳" }

tempo: "2-1-1-1"                # 2秒缓慢离心，直立位停顿1秒感受拉伸，向心卷曲，底部挤压停顿1秒

cues:
  - "采取跪姿，双手将绳索握于头两侧耳朵位置"
  - "固定髋关节：臀部不要向后坐，全程髋部保持静止"
  - "想象腹肌是手风琴折叠处：用腹肌收缩的力量将胸腔向骨盆方向拉近"
  - "底部：尽力含胸驼背，感受脊柱完全屈曲，腹肌最大收缩"
  - "离心时允许背部适度反弓，感受腹直肌被拉伸"

errors:
  - error: "将动作做成'磕头'或'鞠躬'（髋关节主导）"
    consequence: "脊柱没有发生屈曲，腹直肌几乎不参与"
    fix: "固定臀部不动，感受胸腔向下卷，而不是整个上身前倾"
  - error: "用手臂向下拉绳索借力"
    consequence: "三角肌/肱三头肌代偿，腹肌刺激不足"
    fix: "手肘固定，想象手只是绳索的固定点，发力来自腹肌"
  - error: "动作幅度过小（没有完全屈曲）"
    consequence: "有效刺激大幅减少"
    fix: "底部努力让额头接近膝盖，感受腹肌完全收缩"

contraindications:
  - { condition: "腰椎间盘突出急性期", action: "禁用，改用AC_007等长核心支撑" }

variants:
  - name: 器械卷腹（Machine Crunch）
    difference: "固定轨迹，适合初学者建立腹肌神经连接；阻力曲线较绳索更均匀"
    swap_condition: "初学者，或无法掌握绳索卷腹技术时"
  - name: 站姿绳索卷腹（Standing Cable Crunch）
    difference: "站立执行，核心稳定要求更高，可变换刺激角度"
    swap_condition: "跪姿膝盖不适，或需要变换动作角度时"
  - name: 瑞士球卷腹（Swiss Ball Crunch）
    difference: "球面增加腹肌底部拉伸幅度，但无法精确渐进负荷"
    swap_condition: "无绳索设备，需要增加ROM时"

progressions: ["增加重量（绳索/器械均可精确调节）"]
regressions: [AC_006]
suitable_methods: [straight_sets, myoreps, pause_reps]

notes:
  - "腹肌增肌的首选动作：可精确渐进超负荷（插销调重），系统疲劳极低"
  - "腹肌恢复极快，可每周高频出现（3-5次）"
  - "与AC_002（悬垂举腿）搭配覆盖腹直肌上部（卷腹）和下部（骨盆后倾）"
  - "深蹲/硬拉日安排在训练末段，不影响主升降表现"
```

---

### AC_002 · 悬垂举腿（Hanging Leg Raise）

```yaml
id: AC_002
name_zh: 悬垂举腿
name_en: Hanging Leg Raise
level: intermediate
equipment: [pull_up_bar_or_ab_straps]

muscles:
  primary: 腹直肌（尤其下部，骨盆后倾产生脊柱屈曲）
  secondary: [髂腰肌, 前臂握力]
  stabilizer: [肩袖, 核心稳定肌群]

torque_angle: mid_to_long       # 底部完全悬垂时腹肌拉伸，向心时骨盆后倾产生脊柱屈曲
fatigue_type:
  local: high
  systemic: medium              # 全身悬垂对握力和肩部稳定肌有一定消耗
  axial_load: none              # ✅ 悬垂状态下脊柱无压迫，对腰椎有牵引作用

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "强调骨盆后倾，而非单纯抬腿" }
  pump:        { reps: "15-25", rpe: "6-7" }

tempo: "2-0-1-1"                # 控制下放避免摇摆，底部完全放松停顿，向心时骨盆主动后倾，顶部停顿1秒

cues:
  - "不要只是把腿抬起来（那是屈髋肌在工作）"
  - "关键动作：向心时主动将骨盆向上卷起，试图让骨盆去碰触胸腔"
  - "腿举至水平线以上，确保发生实质性的脊柱屈曲"
  - "底部完全悬垂，避免身体惯性摇摆"
  - "全程核心收紧，不要用腿的惯性甩起"

errors:
  - error: "身体前后摇摆借力"
    consequence: "借助动量，腹肌有效刺激大幅下降"
    fix: "核心收紧，从静止位置开始每次动作"
  - error: "只屈髋不卷骨盆（腿抬至水平线就停）"
    consequence: "髂腰肌主导，腹直肌几乎不参与"
    fix: "腿必须抬过水平线，感受骨盆主动翻转"
  - error: "握力不足导致动作提前终止"
    consequence: "腹肌还未力竭，握力先失败"
    fix: "使用腹肌训练悬挂带（Ab Straps）转移握力限制"

contraindications:
  - { condition: "肩关节急性损伤", action: "禁用，改用罗马椅抬腿或AC_001绳索卷腹" }
  - { condition: "握力不足", action: "改用罗马椅版本（Captain's Chair Leg Raise），消除握力限制" }

variants:
  - name: 罗马椅抬腿（Captain's Chair Leg Raise）
    difference: "手臂支撑在垫板上，完全消除握力限制；适合初学者过渡"
    swap_condition: "握力不足，或肩关节无法承受悬垂重量时"
  - name: 悬垂直腿举腿（Hanging Straight Leg Raise）
    difference: "膝关节不弯曲，腘绳肌张力增加，动作难度更高"
    swap_condition: "进阶用户追求更高难度时"
  - name: 平躺反向卷腹（Lying Reverse Crunch）
    difference: "仰卧在凳子上，骨盆后倾机制相同但无需悬垂；是最安全的版本"
    swap_condition: "初学者，或无单杠设备时"

progressions: ["悬垂直腿举腿", "负重悬垂举腿"]
regressions: ["罗马椅抬腿", "平躺反向卷腹"]
suitable_methods: [straight_sets, pause_reps]

notes:
  - "腹直肌下部发展的核心动作，骨盆后倾是关键——不是单纯抬腿"
  - "悬垂状态下脊柱有牵引效果，对腰椎实际上是有益的"
  - "握力疲劳是主要瓶颈，建议搭配Ab Straps以充分力竭腹肌"
  - "与AC_001（绳索卷腹）搭配覆盖腹直肌完整刺激"
```

---

### AC_003 · 腿举器提踵（Leg Press Calf Raise）

```yaml
id: AC_003
name_zh: 腿举器提踵
name_en: Leg Press Calf Raise
level: beginner
equipment: [leg_press_machine]

muscles:
  primary: 腓肠肌（Gastrocnemius）
  secondary: 比目鱼肌（轻度）
  stabilizer: 极低（器械完全支撑）

torque_angle: long              # ✅ 底部脚跟下沉时腓肠肌拉伸最充分
fatigue_type:
  local: very_high              # 完全孤立小腿，局部代谢压力极高
  systemic: very_low            # 腿举器支撑，脊柱和上肢完全卸载
  axial_load: none              # ✅ 完全无脊柱轴向压力

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "底部2秒强制停顿是关键" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps/递减组效果极佳" }

tempo: "2-2-1-1"                # 2秒离心，底部停顿2秒消除跟腱弹性势能，推起，顶峰停顿1秒

cues:
  - "脚掌前三分之一踩在踏板边缘，脚跟悬空"
  - "膝关节微屈锁定（不完全锁死也不改变角度）"
  - "底部：脚跟尽可能深地下沉，感受小腿后侧撕裂般的拉伸，停顿2秒"
  - "向心：用踝关节推起，将脚掌踮至最高点"
  - "顶部：尽力立起脚尖，停顿1秒感受腓肠肌最大收缩"

errors:
  - error: "底部不停顿（用跟腱弹性反弹）"
    consequence: "完全借助跟腱弹性势能，腓肠肌肌肉收缩几乎为零"
    fix: "底部强制停顿2秒，这是小腿练不大的最主要原因"
  - error: "膝关节角度在动作中改变（屈膝借力）"
    consequence: "腓肠肌激活减少，变成微型腿举"
    fix: "膝关节全程锁定在微屈位置，不要随动作变化"
  - error: "动作幅度过小（脚跟不完全下沉）"
    consequence: "拉伸刺激不足，小腿增肌效果极差"
    fix: "每次底部让脚跟完全下沉至最低点"

contraindications:
  - { condition: "跟腱炎急性期", action: "减轻重量，缩短底部拉伸幅度" }
  - { condition: "足底筋膜炎", action: "限制底部下沉幅度，不追求极限拉伸" }

variants:
  - name: 单腿腿举提踵（Single Leg Press Calf Raise）
    difference: "单侧训练，暴露左右不平衡，拉伸感更强"
    swap_condition: "左右小腿发展不对称时"

progressions: [AC_005]
regressions: []
suitable_methods: [straight_sets, myoreps, drop_sets]

notes:
  - "腓肠肌增肌的首选动作：零轴向负荷 + 极佳的拉伸位刺激"
  - "⭐ 比站姿提踵对脊柱更友好，腰椎伤病客户的首选小腿动作"
  - "底部2秒停顿是区分有效训练和无效弹跳的核心规则"
  - "系统疲劳极低，可在每次训练日末段附加3-4组，不影响其他动作"
```

---

### AC_004 · 坐姿提踵（Seated Calf Raise）

```yaml
id: AC_004
name_zh: 坐姿提踵
name_en: Seated Calf Raise
level: beginner
equipment: [seated_calf_raise_machine]

muscles:
  primary: 比目鱼肌（Soleus）        # ✅ 屈膝使腓肠肌完全失活，完美孤立
  secondary: 腓肠肌（极低，屈膝已失活）
  stabilizer: 极低

torque_angle: long              # 底部脚跟下沉时比目鱼肌拉伸充分
fatigue_type:
  local: high
  systemic: very_low
  axial_load: none

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "比目鱼肌慢肌纤维比例高，对高次数反应极佳" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps代谢压力极高" }

tempo: "2-2-1-1"                # 同样必须底部停顿2秒，消除跟腱弹性势能

cues:
  - "将大腿护垫调节至大腿略高于水平位，压紧大腿"
  - "底部：脚跟下沉至最低点，停顿2秒，感受小腿深层（比目鱼肌）被拉伸"
  - "向心：将脚掌踮起至最高点"
  - "顶部：停顿1秒，感受深层小腿的收缩"
  - "想象用脚后跟的力量将大腿护垫向上顶起"

errors:
  - error: "底部不停顿（弹跳借力）"
    consequence: "与站姿提踵同理，跟腱代劳，比目鱼肌几乎不工作"
    fix: "底部强制停顿2秒，无例外"
  - error: "护垫位置过高（大腿高于水平）"
    consequence: "踝关节ROM受限，拉伸不充分"
    fix: "调节护垫至大腿略低于或平行水平面"
  - error: "上半身前后晃动借力"
    consequence: "失去孤立优势"
    fix: "躯干稳定，只有踝关节在运动"

contraindications:
  - { condition: "无专用坐姿提踵机器", action: "改用哑铃坐姿提踵（哑铃放在膝盖上方）" }

variants:
  - name: 哑铃坐姿提踵（Dumbbell Seated Calf Raise）
    difference: "哑铃替代器械护垫，同样屈膝孤立比目鱼肌；可在任何有凳子的地方进行"
    swap_condition: "无专用器械时"
  - name: 单腿坐姿提踵
    difference: "单侧训练，暴露左右不平衡"
    swap_condition: "左右小腿发展不对称时"

progressions: ["增加重量"]
regressions: []
suitable_methods: [straight_sets, myoreps, drop_sets]

notes:
  - "⭐ 不可缺少：只有坐姿（屈膝）才能完全孤立比目鱼肌，站姿提踵无法替代"
  - "比目鱼肌发展决定小腿的侧面宽度和整体厚度，仅练站姿会导致小腿发展不完整"
  - "与AC_003（腿举提踵）组合是小腿完整发展的标准配置"
  - "底部2秒停顿规则同样适用，不得省略"
```

---

### AC_005 · 站姿器械提踵（Standing Calf Machine Raise）

```yaml
id: AC_005
name_zh: 站姿器械提踵
name_en: Standing Calf Machine Raise
level: beginner
equipment: [standing_calf_machine]

muscles:
  primary: 腓肠肌（Gastrocnemius）
  secondary: 比目鱼肌
  stabilizer: [竖脊肌（等长）, 核心]

torque_angle: long              # 底部脚跟下沉时腓肠肌拉伸最充分
fatigue_type:
  local: very_high
  systemic: low                 # 脊柱承受一定轴向负荷，但比深蹲低得多
  axial_load: medium            # ⚠️ 肩部承受重量，脊柱有轴向压力

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "底部2秒停顿是绝对原则" }
  pump:        { reps: "20-30", rpe: "6-7",  notes: "Myoreps效果极佳" }

tempo: "2-2-1-1"                # 2秒离心，底部停顿2秒，推起，顶峰停顿1秒

cues:
  - "脚掌前三分之一踩在踏板边缘，脚跟充分悬空"
  - "膝关节微屈锁定，全程不变"
  - "底部：脚跟沉至最低，停顿2秒，消除跟腱弹性势能"
  - "向心：踮起脚尖推向天花板，感受腓肠肌完全收缩"
  - "想象像芭蕾舞演员一样立起脚尖"

errors:
  - error: "弹跳式快速上下（利用跟腱弹性）"
    consequence: "这是小腿练不大的首要原因，肌肉几乎不做任何工作"
    fix: "底部停顿2秒是不可商量的规则"
  - error: "膝盖弯曲借力"
    consequence: "腓肠肌激活减少"
    fix: "膝关节微屈锁定，全程保持"
  - error: "ROM不完整（脚跟不完全下沉）"
    consequence: "拉伸刺激不足"
    fix: "脚跟完全下沉至踏板以下"

contraindications:
  - { condition: "腰椎伤病", action: "改用AC_003腿举器提踵（零轴向负荷）" }
  - { condition: "跟腱炎急性期", action: "减轻重量，限制底部拉伸幅度" }

variants:
  - name: 史密斯机提踵（Smith Machine Calf Raise）
    difference: "史密斯机固定轨迹，稳定性更高；效果与站姿器械版基本相同"
    swap_condition: "无专用站姿提踵机，有史密斯机时"
  - name: 台阶提踵（Stair Calf Raise）
    difference: "站在台阶边缘，自重或手持哑铃；无需专用器械，ROM更自由"
    swap_condition: "无专用器械，随时随地可训练"
  - name: 驴式提踵（Donkey Calf Raise）
    difference: "俯身弯腰状态下的直腿提踵；腓肠肌在髋关节屈曲下被进一步拉伸，刺激更强"
    swap_condition: "进阶用户追求更极端的腓肠肌拉伸时"
  - name: 单腿台阶提踵（Single Leg Stair Calf Raise）
    difference: "单侧自重训练，暴露左右不平衡，拉伸感最强"
    swap_condition: "左右小腿不对称，或无器械时的高效替代"

progressions: ["负重台阶提踵", "驴式提踵"]
regressions: [AC_003]
suitable_methods: [straight_sets, myoreps, drop_sets]

notes:
  - "经典腓肠肌动作，与AC_003互为替代而非叠加（腰椎无问题时可选其一）"
  - "有轴向负荷，腰椎伤病客户优先选AC_003腿举器提踵"
  - "底部2秒停顿是所有提踵动作的核心规则，不得省略"
  - "系统疲劳低，适合放在训练日末段"
```

---

### AC_006 · 下斜板仰卧起坐（Decline Sit-Up）

```yaml
id: AC_006
name_zh: 下斜板仰卧起坐
name_en: Decline Sit-Up / Slant Board Sit-Up
level: beginner
equipment: [decline_bench]

muscles:
  primary: 腹直肌整体
  secondary: 髂腰肌（屈髋参与）
  stabilizer: [核心稳定肌群]

torque_angle: long              # 躯干后仰低于水平面时腹直肌被极度拉伸
fatigue_type:
  local: high
  systemic: low
  axial_load: low               # 脊柱屈曲动作有一定椎间盘剪切力

rep_ranges:
  hypertrophy: { reps: "10-20", rpe: "7-9",  notes: "可负重（胸前抱杠铃片）增加阻力" }
  pump:        { reps: "20-30", rpe: "6-7" }

tempo: "3-1-1-0"                # 3秒缓慢离心下放，底部后仰停顿1秒感受拉伸，脊柱节节卷起

cues:
  - "不要直挺挺地坐起来（那是屈髋动作，腹直肌不工作）"
  - "想象脊柱是一条锁链：从胸椎开始一节一节向上卷曲离开垫子"
  - "底部：允许背部反弓获得拉伸，感受腹直肌被充分拉长"
  - "向心：先卷腰再卷胸，最后才是头部跟上"
  - "不要用惯性将自己甩起来"

errors:
  - error: "全程保持背部笔直坐起"
    consequence: "变成纯粹的屈髋动作，腹直肌几乎不工作"
    fix: "强调脊柱屈曲：胸腔向骨盆卷曲，而非整个上身前倾"
  - error: "底部用惯性反弹"
    consequence: "丧失离心拉伸刺激"
    fix: "底部停顿1秒后再发力"
  - error: "腰椎承受过大压力（下斜角度过大）"
    consequence: "椎间盘压力过高，不适感强"
    fix: "调节下斜板角度，在有效刺激的前提下保持舒适"

contraindications:
  - { condition: "腰椎间盘突出（任何程度）", action: "禁用，改用AC_001绳索卷腹或AC_007等长支撑" }
  - { condition: "下背部有伤病史", action: "慎用，优先选择AC_001" }

variants:
  - name: 触脚踝仰卧起坐（Reaching Sit-Up）
    difference: "坐起时手向脚踝方向伸展，增加腹肌上部收缩感"
    swap_condition: "需要变换刺激角度时"
  - name: V字两头起（V-Up）
    difference: "仰卧同时抬起上身和双腿，腹直肌上下同时受力"
    swap_condition: "进阶用户追求更高难度时"
  - name: 负重下斜板仰卧起坐
    difference: "胸前抱杠铃片增加负荷，实现渐进超负荷"
    swap_condition: "自重版本已过于轻松时"

progressions: [AC_001]
regressions: ["平地卷腹"]
suitable_methods: [straight_sets]

notes:
  - "长度发力优势：下斜板让腹直肌在底部被充分拉伸，比平地仰卧起坐刺激更强"
  - "主要限制是髂腰肌大量参与，以及对腰椎的剪切力"
  - "腰椎健康的用户可使用，腰椎有任何问题时优先选择AC_001"
  - "不建议使用Myoreps：力竭时腰椎失去稳定保护，风险较高"
```

---

### AC_007 · 平板支撑/中空身体支撑（Plank / Hollow Body Hold）

```yaml
id: AC_007
name_zh: 平板支撑 / 中空身体支撑
name_en: Plank / Hollow Body Hold
level: beginner
equipment: [none]

muscles:
  primary: [腹横肌, 腹直肌（等长）, 核心深层稳定肌群]
  secondary: [三角肌前束, 股四头肌]
  stabilizer: 全身链接

torque_angle: mid               # 等长收缩，无动态ROM
fatigue_type:
  local: medium                 # 等长收缩对肌肥大刺激有限，主要是稳定性训练
  systemic: low
  axial_load: none

rep_ranges:
  stability:   { duration: "30-60秒/组", notes: "核心稳定和康复目的" }
  advanced:    { duration: "60-120秒/组 或 负重版", notes: "进阶用户" }

tempo: "等长收缩，保持静止"

cues:
  - "不要只是'撑'在那里，主动将全身绷紧如同一块钢板"
  - "收紧臀部（骨盆后倾），消除腰椎过度前凸"
  - "想象用小臂向脚尖方向拉地面，增加腹肌等长收缩张力"
  - "中空身体版：仰卧，双臂双腿同时离地，腰椎完全贴地，感受腹横肌激活"
  - "保持正常呼吸，不要憋气（尤其高血压用户）"

errors:
  - error: "塌腰（腰椎超伸）"
    consequence: "受力完全转移到下背部，腹肌不工作"
    fix: "收紧臀部和腹部，骨盆后倾消除腰椎弓起"
  - error: "臀部撅得过高"
    consequence: "核心不需要稳定，失去训练意义"
    fix: "身体保持从头到脚的一条直线"
  - error: "憋气"
    consequence: "血压大幅升高，高血压用户有风险"
    fix: "保持均匀呼吸，不要屏息"

contraindications:
  - { condition: "严重高血压（未控制）", action: "避免长时间憋气，保持正常呼吸或选择动态腹肌动作" }

variants:
  - name: 侧平板支撑（Side Plank）
    difference: "侧向等长支撑，主要训练腹内外斜肌和腰方肌"
    swap_condition: "需要训练核心侧向稳定性时"
  - name: 健腹轮前滚（Ab Wheel Rollout）
    difference: "动态抗伸展动作，离心阶段腹直肌极度拉伸；是平板支撑的进阶版"
    swap_condition: "进阶用户追求更强烈的核心抗伸展刺激"
  - name: 中空身体支撑（Hollow Body Hold）
    difference: "仰卧版等长收缩，腰椎完全贴地，更专注腹横肌深层激活"
    swap_condition: "用于热身激活或体操/功能性训练目的"

progressions: ["负重平板支撑", "健腹轮前滚"]
regressions: ["跪姿平板支撑"]
suitable_methods: [straight_sets]

notes:
  - "⚠️ 对肌肥大的直接刺激有限（等长收缩），不是腹肌增大的主要手段"
  - "主要价值：核心抗伸展稳定性、腰椎保护、康复和热身激活"
  - "大重量深蹲/硬拉已充分训练核心稳定，进阶用户通常不需要额外平板支撑"
  - "初学者和康复阶段的用户价值最高"
```

---

## 编程决策参考

> 供 `programming_rules.md` 快速查阅

### 训练核心原则

```
腹肌编程检查（必须执行）:
  深蹲/硬拉日已有大量等长核心刺激
  → 若以腹肌肥大为目标，必须额外安排动态脊柱屈曲动作（AC_001/AC_002）
  → 若以核心稳定为目标，深蹲/硬拉已足够，AC_007仅作辅助

小腿完整发展必须包含两类动作:
  1. 直腿提踵（AC_003/AC_005）→ 刺激腓肠肌（膝伸直激活）
  2. 坐姿提踵（AC_004）→ 刺激比目鱼肌（屈膝腓肠肌失活）
  → 只做直腿版会导致比目鱼肌发展缺失，小腿侧面宽度不足

所有提踵动作的不可妥协规则:
  底部脚跟下沉至最低 → 强制停顿2秒 → 推起至最高点 → 顶部停顿1秒
  → 跳过底部停顿 = 跟腱完成所有工作 = 小腿不生长
```

### 按训练目标选动作

| 目标 | 首选主升降 | 首选辅助 | 备注 |
|------|------------|----------|------|
| 腹肌整体增肌 | AC_001, AC_002 | — | 绳索卷腹+悬垂举腿覆盖上下部 |
| 腹肌渐进超负荷 | AC_001 | AC_006 | 绳索/器械可精确调节重量 |
| 核心稳定/康复 | AC_007 | — | 非增肌目的 |
| 腓肠肌增肌 | AC_003 | AC_005 | 腰椎友好优先AC_003 |
| 比目鱼肌增肌 | AC_004 | — | 唯一孤立比目鱼肌的动作 |
| 小腿整体发展 | AC_003 + AC_004 | — | 两类缺一不可 |

### 按客户条件筛选

| 条件 | 推荐 | 禁用/慎用 |
|------|------|-----------|
| 腰椎伤病 | AC_001, AC_003, AC_004, AC_007 | AC_006绝对禁用，AC_005慎用（轴向负荷）|
| 腰椎间盘突出 | AC_001, AC_003, AC_004 | AC_006禁用，AC_002可用（悬垂牵引有益）|
| 握力不足 | AC_001, AC_003, AC_004, AC_005 | AC_002（悬垂）改为罗马椅版本 |
| 跟腱炎 | AC_004（限ROM）| AC_003/AC_005限制拉伸幅度 |
| 初学者 | AC_001, AC_003, AC_004, AC_007 | AC_002慎用（技术要求较高）|

### 典型编排方式（末段附加）

```
# 每次训练日末段附加（推荐方式，系统疲劳极低）

# 腿日末段
1. AC_003 腿举器提踵         4组 × 12-15次  RIR1  底部停顿2秒
2. AC_004 坐姿提踵           3组 × 15-20次  RIR1  底部停顿2秒
3. AC_001 绳索卷腹           3组 × 15-20次  RIR1

# 推日末段
1. AC_005 站姿器械提踵       3组 Myoreps         底部停顿2秒
2. AC_002 悬垂举腿           3组 × 12-15次  RIR1

# 拉日末段
1. AC_003 腿举器提踵         4组 × 15-20次  RIR1
2. AC_001 绳索卷腹           3组 Myoreps

# 独立腹肌+小腿专项日
1. AC_003 腿举器提踵         4组 × 12-15次  RIR1  （腓肠肌）
2. AC_004 坐姿提踵           3组 × 15-20次  RIR1  （比目鱼肌）
3. AC_001 绳索卷腹           4组 × 15-20次  RIR1  （腹直肌上下部）
4. AC_002 悬垂举腿           3组 × 12-15次  RIR1  （腹直肌下部）
```

---

## 更新日志

| 日期 | 变更内容 | 来源 |
|------|----------|------|
| 2025-04 | 初始版本，7个动作（腹直肌3、深层核心1、腓肠肌2、比目鱼肌1）| RP Hypertrophy, Israetel, NSCA |
