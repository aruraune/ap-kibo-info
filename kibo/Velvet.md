# Velvet

JP ベルベット · pet id `500755` · unit `220480` · element Light, Fire Attribute · tier (petrare) 9 · race Unique, Beast · role Attack · special

> Lively Velvet brings encouragement and good luck to everyone nearby. The ribbon on Velvet's head and the bell around Velvet's neck are matching accessories from Maple. Velvet sees them as a sign of Maple's special affection and treasures them dearly.

[← index](../README.md)

## Special Skill

### Fluff Beam — Special Skill

id `50075503` · JP もふもふ光線 · internal (CN) 绒心光线 · element Light

*Special Skill*  
Attacks enemies, dealing Light DMG. Increases this Kibo's ATK based on the number of hits.

> Spins and fires pillars of light on both sides, dealing up to {0} of ATK as Light DMG to enemies hit. Each hit increases own ATK by {1} (max 20 stacks). Lasts until the skill ends.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1759.2%\|1.8% | 495 | 0 | 0 |
| 2 | 2110.8%\|1.8% | 495 | 0 | 0 |
| 3 | 2638.8%\|1.8% | 495 | 0 | 0 |
| 4 | 3166.4%\|1.8% | 495 | 0 | 0 |
| 5 | 3518%\|1.8% | 495 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500755007` | `1#43980\|2#0` | `1#52770\|2#0` | `1#65970\|2#0` | `1#79160\|2#0` | `1#87950\|2#0` |
| `500755015` | `1#54970\|2#0` |  |  |  |  |
| `500755024` | `1#180\|2#0` |  |  |  |  |

## Skills

### Charged Radiant Star — Skill

id `508029` · JP チャージ耀星 · internal (CN) 蓄能耀星 · element Light

*Skill*  
Fires a homing radiant star at enemies, dealing Light DMG. After every 6 uses of this skill, the next cast turns the radiant star into a focal point that fires a beam at enemies, dealing Light DMG.

> Condenses radiance and fires 4 homing stars, dealing up to {0} of ATK as Light DMG per 1 star that hits an enemy. After every 6 uses, on the next use the stars become a radiant focus that locks on and fires 10 beams. Each 1 beam that hits an enemy deals {1} of ATK as Light DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 13.1%\|13.1%\|0% | 45 | 0 | 0 |
| 2 | 15.7%\|15.7%\|0% | 45 | 0 | 0 |
| 3 | 19.7%\|19.7%\|0% | 45 | 0 | 0 |
| 4 | 23.6%\|23.6%\|0% | 45 | 0 | 0 |
| 5 | 26.2%\|26.2%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 1 s / Kibo Arena 1.5 s / mounted 1 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 1 s · Kibo vs. CD: 1.5 s · mount CD: 1 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10|7 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50802901` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |
| `50802902` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |

### Radiant Whirlwind — Skill

id `508026` · JP 光耀旋風 · internal (CN) 光耀旋风 · element Light

*Skill*  
Summons spears of light above the enemy and turns them into a whirlwind of light, dealing Light DMG.

> Gathers light and drops 4 spears of light above the target location, dealing {0} of ATK as Light DMG per 1 spear that hits. The spears then become a whirlwind of light, dealing {1} of ATK as Light DMG to enemies in range every 0.5s for 3s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 6.4%\|6%\|0% | 80 | 0 | 0 |
| 2 | 7.7%\|7.2%\|0% | 80 | 0 | 0 |
| 3 | 9.6%\|9%\|0% | 80 | 0 | 0 |
| 4 | 11.5%\|10.7%\|0% | 80 | 0 | 0 |
| 5 | 12.8%\|11.9%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 7.5 s / mounted 5 s · Duration (text): 0.5 s, 3 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 7.5 s · mount CD: 5 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 80 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50802601` | `1#640\|2#0\|3#0\|7#10000` | `1#770\|2#0\|3#0\|7#10000` | `1#960\|2#0\|3#0\|7#10000` | `1#1150\|2#0\|3#0\|7#10000` | `1#1280\|2#0\|3#0\|7#10000` |
| `50802602` | `1#600\|2#0\|3#0\|7#10000` | `1#720\|2#0\|3#0\|7#10000` | `1#890\|2#0\|3#0\|7#10000` | `1#1070\|2#0\|3#0\|7#10000` | `1#1190\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Velvet Bomb — Co-op Attack

id `50075505` · JP ベルベットボム · internal (CN) 丝绒砰砰 · element Light

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Light DMG and heavy damage to their Posture Gauge.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 251.1% | 10 | 0 | 0 |
| 2 | 351.6% | 10 | 0 | 0 |
| 3 | 452% | 10 | 0 | 0 |
| 4 | 552.5% | 10 | 0 | 0 |
| 5 | 652.9% | 10 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 5 s / Kibo Arena 3 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 5 s · Kibo vs. CD: 3 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500755008` | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50075504` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2182277178066176 — World skill: Attack

id `508101` · JP 2182277178066176 · internal (CN) 光-解密技能 · element Light

*Skill*  
Light Puzzle Skill

> Light Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 108 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006940963669248 — World skill: Mining

id `700108` · JP 3006940963669248 · internal (CN) 关卡-沟通-光

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 108 · cast priority: 2

### 3007370460398848 — World skill: Swift Step

id `700208` · JP 3007370460398848 · internal (CN) 关卡-开心-光

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 108 · cast priority: 2

### 3007799957128448 — slot 506

id `700308` · JP 3007799957128448 · internal (CN) 关卡-伤心-光

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 108 · cast priority: 2

### 2152212406994176 — slot 507

id `501101` · JP 2152212406994176 · internal (CN) 火-解密技能 · element Fire Attribute

*Skill*  
Fire Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

### 3006910898898176 — slot 508

id `700101` · JP 3006910898898176 · internal (CN) 关卡-沟通-火

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 101 · cast priority: 2

## Kibo Arena skills

### Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal (CN) 光体连射 · element Light

*Skill*  
Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal (CN) 爆裂火球 · element Fire Attribute

*Skill*  
Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Fluff Beam — Arena Special

id `50075509` · JP もふもふ光線 · internal (CN) 绒心光线 · element Light

*Special Skill*  
Spins and fires pillars of energy, dealing Light DMG to enemies.

> Spins and fires pillars of energy to either side, dealing up to 442% of ATK as Light DMG to enemies hit.

**Cooldown: base 24 s / mounted 12 s · SP 100/460**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 460 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500755018` | `1#22100\|2#0` |
| `500755021` | `1#100\|2#0` |

## Traits

### Charge Sigil — Trait (fixed)

id `5101502` · JP チャージの紋様 · internal (CN) 聚能花纹

Gaining a Mark restores 1 Energy to this Kibo.

> Gaining a Mark restores 1 Energy to this Kibo.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510150202` | `1#1\|2#0` |

[trait page / other Kibo with it](../traits/Charge_Sigil.md)

### Warm Down — 102 (fixed)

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

id `51020755` · JP 特性 · internal (CN) 绒心能量

*Trait*  
While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery. Increases this Kibo's ATK when deployed.

> While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s. When deployed, increases own ATK by 20% for 10s.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510755001` | `1#2000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020755.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Crafty and Cute](../factors/Crafty_and_Cute.md) (`536005`)

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
