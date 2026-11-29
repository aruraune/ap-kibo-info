# Great Wolf Ur

JP 大狼ウル · pet id `500356` · unit `220327` · element Ice · tier (petrare) 5 · race Unique, Beast · role Attack · special

> The will of the wolf pack came down upon Ur, bringing about a great transformation. Ur grew much larger, with a richer, more magnificent coat. A howl can summon phantoms of fellow wolves to join the fight. When the pack's resonance peaks, their power over ice and snow is strong enough to change the weather. Now Ur runs across the land the ancestors once knew. One heartbeat joins the pack's, and a will carried across the ages has at last taken shape here.

[← index](../README.md)

## Special Skill

### Ice Pillar Storm — Special Skill

id `50035601` · JP 氷柱ストーム · internal (CN) 冰锥风暴 · element Ice

*Special Skill*  
Fires several Ice Pillars at the target enemy, dealing Ice DMG and inflicting "Freeze". Also increases Ice DMG dealt by this Kibo and partner.

> Grants self and partner "Ice DMG Up (S)", increasing Ice DMG by {0}. Then summons a storm of Ice Pillars in 3 waves. Within 1 wave, hits 9 times, dealing {1} of ATK as Ice DMG per 1 hit. Fires a large Ice Pillar afterward, dealing {2} of ATK as Ice DMG and Freezing enemies for 5s. When the Ice Pillar shatters, deals {3} of ATK as Ice DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 4.5%\|45.2%\|162.9%\|244.3% | 280 | 0 | 0 |
| 2 | 4.5%\|54.3%\|195.5%\|293.2% | 280 | 0 | 0 |
| 3 | 4.5%\|67.9%\|244.3%\|366.5% | 280 | 0 | 0 |
| 4 | 4.5%\|81.4%\|293.2%\|439.8% | 280 | 0 | 0 |
| 5 | 4.5%\|90.5%\|325.8%\|488.6% | 280 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 5 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500356001` | `1#4520\|2#0\|7#10000` | `1#5430\|2#0\|7#10000` | `1#6790\|2#0\|7#10000` | `1#8140\|2#0\|7#10000` | `1#9050\|2#0\|7#10000` |
| `500356003` | `1#16290\|2#0\|7#10000` | `1#19550\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` |
| `500356007` | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#36650\|2#0\|7#10000` | `1#43980\|2#0\|7#10000` | `1#48860\|2#0\|7#10000` |

## Skills

### Ice Pillar Barrage — Skill

id `503004` · JP 氷柱連射 · internal (CN) 冰矛连射 · element Ice

*Skill*  
Fires several ice pillars at the target, dealing Ice DMG.

> Fires 14 ice pillars in succession at the target. Each 1 pillar deals {0} of ATK as Ice DMG to enemies hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 17.5%\|0%\|0% | 115 | 0 | 0 |
| 2 | 21%\|0%\|0% | 115 | 0 | 0 |
| 3 | 26.2%\|0%\|0% | 115 | 0 | 0 |
| 4 | 31.5%\|0%\|0% | 115 | 0 | 0 |
| 5 | 35%\|0%\|0% | 115 | 0 | 0 |

**Cooldown: Kibo 4 s / base 8 s / Kibo Arena 12 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 8 s · Kibo vs. CD: 12 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701371` | `1#1750\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` |

### Flash-Freeze Laser — Skill

id `503074` · JP 急速冷凍レーザー · internal (CN) 速冻光线 · element Ice

*Skill*  
Fires a continuous, long beam at enemies while also launching ice pillars. Both deal Ice DMG on hit.

> Fires a continuous long beam at enemies and launches 5 Ice Pillars during the beam. The beam and Ice Pillars deal up to {0} of ATK as Ice DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 157.4%\|0%\|0% | 125 | 0 | 0 |
| 2 | 188.6%\|0%\|0% | 125 | 0 | 0 |
| 3 | 235.3%\|0%\|0% | 125 | 0 | 0 |
| 4 | 282.6%\|0%\|0% | 125 | 0 | 0 |
| 5 | 314.3%\|0%\|0% | 125 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 24 s / Kibo Arena 36 s / mounted 24 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 24 s · Kibo vs. CD: 36 s · mount CD: 24 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 25.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50307401` | `1#1840\|2#0\|3#0\|7#10000` | `1#2200\|2#0\|3#0\|7#10000` | `1#2750\|2#0\|3#0\|7#10000` | `1#3300\|2#0\|3#0\|7#10000` | `1#3670\|2#0\|3#0\|7#10000` |
| `50307402` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1630\|2#0\|3#0\|7#10000` | `1#1960\|2#0\|3#0\|7#10000` | `1#2180\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Ice Shards — Co-op Attack

id `50035604` · JP 氷の破片 · internal (CN) 冰棘碎片 · element Ice

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Summons ice spikes to attack enemies, dealing {0} of ATK as Ice DMG and heavy damage to their Posture Gauge.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 251.1% | 10 | 0 | 0 |
| 2 | 351.6% | 10 | 0 | 0 |
| 3 | 452% | 10 | 0 | 0 |
| 4 | 552.5% | 10 | 0 | 0 |
| 5 | 652.9% | 10 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500356006` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50035603` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 50002207 — slot 401

id `50002207`

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 10.0 · cast priority: 1

### 2160802341586176 — World skill: Attack

id `503101` · JP 2160802341586176 · internal (CN) 冰-解密技能 · element Ice

*Skill*  
Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006932373734656 — World skill: Mining

id `700106` · JP 3006932373734656 · internal (CN) 关卡-沟通-冰

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 3007361870464256 — World skill: Swift Step

id `700206` · JP 3007361870464256 · internal (CN) 关卡-开心-冰

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 3007791367193856 — slot 506

id `700306` · JP 3007791367193856 · internal (CN) 关卡-伤心-冰

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal (CN) 冰锥 · element Ice

*Skill*  
Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Ice Spear — Skill

id `5030013` · JP 氷の槍 · internal (CN) 冰矛 · element Ice

*Skill*  
Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Ice Pillar Storm — Arena Special

id `50035605` · JP 氷柱ストーム · internal (CN) 冰锥风暴 · element Ice

*Special Skill*  
Attacks with ice pillars multiple times, dealing Ice DMG and inflicting "Freeze" on enemies hit.

> Conjures an Ice Pillar Tempest and fires 3 waves of pillars. Each wave deals Ice DMG equal to 24% of ATK 9 times. Then fires a giant ice pillar, dealing Ice DMG equal to 137% of ATK and inflicting "Freeze" for 3s on enemies hit. When the giant pillar bursts, it deals Ice DMG equal to 152% of ATK. "Freeze": The target cannot act.

**Cooldown: base 24 s / mounted 12 s · SP 100/510 · Duration (text): 3 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500356009` | `1#2400\|2#0\|7#10000` |
| `500356010` | `1#13700\|2#0\|7#10000` |
| `500356012` | `1#15200\|2#0\|7#10000` |

## Traits

### Rise of the Great Wolf — Trait (fixed)

id `5101639` · JP 大狼降臨 · internal (CN) 狼神降临

Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

> Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

**Cooldown: — (passive) · Duration (text): 40 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510163902` | `1#100\|2#0` |
| `510163903` | `1#500\|2#0` |

[trait page / other Kibo with it](../traits/Rise_of_the_Great_Wolf.md)

### Trait — Arena Trait (fixed)

id `51020356` · JP 特性 · internal (CN) 霜爪

*Trait*  
Continuously restores this Kibo's Energy while off-field. Dealing DMG to enemies inflicts "Frostbite". Stacks. "Frostbite": Reduces the target's Healing Received.

> While off-field, restores 25 Energy to self every second. Dealing DMG to an enemy inflicts 1 stack of "Frostbite". "Frostbite": Reduces the bearer's Healing Received by 1.6% per 1 stack. Lasts 12s, max 50 stacks.

**Cooldown: — (passive) · Duration (text): 12 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Trait_51020356.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Fierce III](../factors/Fierce_III.md) (`532052`)
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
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

## Skill level unlocks (pet_skill)

| pet Lv | skill Lv |
|---|---|
| 21 | 2 |
| 41 | 3 |
| 61 | 4 |
| 81 | 5 |
