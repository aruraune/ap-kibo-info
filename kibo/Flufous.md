# Flufous

JP フルーフォウス · pet id `500249` · unit `220424` · element Lightning · tier (petrare) 4 · race Unique, Beast · role Attack

> Beneath the fur around its neck, Flufous has a special layer of hair that quickly puffs into a ring when enough air passes through it. The ring is soft and fluffy, like a donut. Its long, slender tail, covered in spines, is its secret weapon.

[← index](../README.md)

## Special Skill

### Overload Discharge — Special Skill

id `50024901` · JP オーバーロード放電 · internal (CN) 过载放电 · element Lightning

*Special Skill*  
Rams enemies and creates an electric field, dealing Lightning DMG. Consumes 1 Lightning Mark to deal EX DMG 1 time.

> Charges the enemy and unleashes a burst of lightning, dealing up to {0} of ATK as Lightning DMG. Also releases 5 roaming orbs of ball lightning. Every 4s for 10s, the orbs discharge at nearby enemies, dealing {1} of ATK as Lightning DMG per 1 discharge. Consumes 1 Lightning Mark to deal EX DMG 1 time.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 651.7%\|855.4% | 280 | 0 | 0 |
| 2 | 781.9%\|1026.2% | 280 | 0 | 0 |
| 3 | 977.1%\|1282.4% | 280 | 0 | 0 |
| 4 | 1172.4%\|1539.2% | 280 | 0 | 0 |
| 5 | 1303.4%\|1710.2% | 280 | 0 | 0 |

**Cooldown: Kibo 6 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 4 s, 10 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500249000` | `1#6110\|2#0\|7#10000` | `1#7330\|2#0\|7#10000` | `1#9160\|2#0\|7#10000` | `1#10990\|2#0\|7#10000` | `1#12220\|2#0\|7#10000` |
| `500249001` | `1#6110\|2#0\|7#10000` | `1#7330\|2#0\|7#10000` | `1#9160\|2#0\|7#10000` | `1#10990\|2#0\|7#10000` | `1#12220\|2#0\|7#10000` |
| `500249002` | `1#12220\|2#0\|7#10000` | `1#14660\|2#0\|7#10000` | `1#18320\|2#0\|7#10000` | `1#21990\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` |
| `500249006` | `1#-410\|2#0\|7#10000` | `1#-410\|2#0\|7#10000` | `1#-410\|2#0\|7#10000` | `1#-410\|2#0\|7#10000` | `1#-410\|2#0\|7#10000` |
| `500249008` | `1#16290\|2#0\|7#10000` | `1#19550\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` |
| `500249017` | `1#6110\|2#0\|7#10000` | `1#6110\|2#0\|7#10000` | `1#6110\|2#0\|7#10000` | `1#6110\|2#0\|7#10000` | `1#6110\|2#0\|7#10000` |

## Skills

### Lightning Swarm — Skill

id `507114` · JP 稲妻の群れ · internal (CN) 闪电集群 · element Lightning

*Skill*  
Unleashes several bursts of Chain Lightning in succession, dealing Lightning DMG to enemies.

> Unleashes 8 bursts of Chain Lightning in succession, dealing {0} of ATK as Lightning DMG to enemies hit every 0.15s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 14.4% | 135 | 0 | 0 |
| 2 | 17.3% | 135 | 0 | 0 |
| 3 | 21.6% | 135 | 0 | 0 |
| 4 | 25.9% | 135 | 0 | 0 |
| 5 | 28.8% | 135 | 0 | 0 |

**Cooldown: Kibo 6 s / base 6 s / Kibo Arena 6 s / mounted 6 s · Duration (text): 0.15 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 6 s · Kibo vs. CD: 6 s · mount CD: 6 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 80 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50711401` | `1#1440\|2#0\|3#0\|7#10000` | `1#1730\|2#0\|3#0\|7#10000` | `1#2160\|2#0\|3#0\|7#10000` | `1#2590\|2#0\|3#0\|7#10000` | `1#2880\|2#0\|3#0\|7#10000` |

### Lightning Orb Ring — Skill

id `507082` · JP 雷球輪射 · internal (CN) 雷球轮射 · element Lightning

*Skill*  
Launches small Thunder Balls in quick succession over 2 volleys, dealing Lightning DMG to enemies. After every 5 uses of this skill, the next 1 use fires 1 large Thunder Ball and several small Thunder Balls at once, dealing Lightning DMG to enemies.

> Fires 8 small Lightning Orbs in 2 volleys, dealing {0} of ATK as Lightning DMG per 1 orb. After every 5 uses of this skill, the next 1 use fires 1 large Lightning Orb and 12 small ones at once. The large orb deals {1} of ATK as Lightning DMG to enemies it hits every 0.1s. The small orbs deal {2} of ATK as Lightning DMG per 1 orb.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 5.8%\|5.8%\|5.8% | 45 | 0 | 0 |
| 2 | 7%\|7%\|7% | 45 | 0 | 0 |
| 3 | 8.7%\|8.7%\|8.7% | 45 | 0 | 0 |
| 4 | 10.5%\|10.5%\|10.5% | 45 | 0 | 0 |
| 5 | 11.7%\|11.7%\|11.7% | 45 | 0 | 0 |

**Cooldown: Kibo 1 s / base 1 s / Kibo Arena 1 s / mounted 1 s · Duration (text): 0.1 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 1 s · Kibo vs. CD: 1 s · mount CD: 1 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50708205` | `1#580\|2#0\|3#0\|7#10000` | `1#700\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` | `1#1170\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Flufous's Sweep — Co-op Attack

id `50024904` · JP フルーフォウスのなぎ払い · internal (CN) 翼鼠挥击 · element Lightning

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Punches the enemy, dealing {0} of ATK as Lightning DMG and heavy damage to its Posture Gauge.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 251.1% | 10 | 0 | 0 |
| 2 | 351.6% | 10 | 0 | 0 |
| 3 | 452% | 10 | 0 | 0 |
| 4 | 552.5% | 10 | 0 | 0 |
| 5 | 652.9% | 10 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500249011` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50024903` · internal (CN) 宠物大招瞬移 · element Lightning

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2177982210770176 — World skill: Attack

id `507101` · JP 2177982210770176 · internal (CN) 雷-解密技能 · element Lightning

*Skill*  
Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006928078767360 — World skill: Mining

id `700105` · JP 3006928078767360 · internal (CN) 关卡-沟通-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 3007357575496960 — World skill: Swift Step

id `700205` · JP 3007357575496960 · internal (CN) 关卡-开心-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 3007787072226560 — slot 506

id `700305` · JP 3007787072226560 · internal (CN) 关卡-伤心-雷

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 107 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal (CN) 雷弹 · element Lightning

*Skill*  
Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal (CN) 爆裂雷弹 · element Lightning

*Skill*  
Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Overload Discharge — Arena Special

id `50024905` · JP オーバーロード放電 · internal (CN) 过载放电 · element Lightning

*Special Skill*  
Rams enemies and releases a field of lightning, dealing Lightning DMG.

> Charges enemies and releases lightning energy, dealing up to 562% of ATK as Lightning DMG to enemies.

**Cooldown: base 24 s / mounted 12 s · SP 100/470**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 470 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500249012` | `1#18200\|2#0\|7#10000` |
| `500249013` | `1#19800\|2#0\|7#10000` |
| `500249014` | `1#9300\|2#0\|7#10000` |
| `500249015` | `1#2360\|2#0\|7#10000` |

## Traits

### Warm Down — Trait (fixed)

id `5101213` · JP 温かい綿毛 · internal (CN) 温暖绒毛

Increases DMG dealt by its Kibo Skills by 80%.

> Increases DMG dealt by its Kibo Skills by 80%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510121301` | `1#8000\|2#0` |

[trait page / other Kibo with it](../traits/Warm_Down.md)

### Trait — Arena Trait (fixed)

id `5102249` · JP 特性 · internal (CN) 雷翼

*Trait*  
Dealing DMG to enemies increases the Lightning DMG they take.

> Dealing DMG to an enemy increases the Lightning DMG that enemy takes by 20% for 10s.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 4 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510224902` | `1#-2000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_5102249.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Competitive I](../factors/Competitive_I.md) (`533010`)
- Recommended: [Competitive II](../factors/Competitive_II.md) (`533011`)
- Recommended: [Competitive III](../factors/Competitive_III.md) (`533012`)
- Recommended: [Formidable I](../factors/Formidable_I.md) (`533034`)
- Recommended: [Formidable II](../factors/Formidable_II.md) (`533035`)
- Recommended: [Formidable III](../factors/Formidable_III.md) (`533036`)
- Recommended: [Compassionate I](../factors/Compassionate_I.md) (`533082`)
- Recommended: [Compassionate II](../factors/Compassionate_II.md) (`533083`)
- Recommended: [Compassionate III](../factors/Compassionate_III.md) (`533084`)
- Recommended: [Vigorous I](../factors/Vigorous_I.md) (`533085`)
- Recommended: [Vigorous II](../factors/Vigorous_II.md) (`533086`)
- Recommended: [Vigorous III](../factors/Vigorous_III.md) (`533087`)
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
