# Vespervamp

JP ナイトフォール · pet id `500360` · unit `220346` · element Dark, Wind · tier (petrare) 6 · race Fantasy, Spirit · role Attack

Variant name: Variant Vespervamp

> A mysterious nightmare deep in the Mist-Veiled Forest, said to hide by day and emerge at night. Like the thick mist that blankets the night, it lets no one make out its true nature.

[← index](../README.md)

## Special Skill

### Shadow Claw Strike — Special Skill

id `50036001` · JP 暗影の爪撃 · internal (CN) 暗影爪袭 · element Dark

*Special Skill*  
Increases this Kibo's CRIT Rate and that of its Dark partner. Then repeatedly attacks enemies for Dark DMG and restores this Kibo's HP. Also inflicts "Laceration" on enemies. "Laceration": Deals Non-elemental DMG to the target every 1s.

> Increases own CRIT Rate and that of its Dark partner by {0} for 16s. The bonus rises by {1} per 100 of this Kibo's base ATK, up to {2}. Claws enemies for up to {3} of ATK as Dark DMG, then dives from the air for up to {4} of ATK as Dark DMG. The dive inflicts "Laceration" on hit. Also restores own HP equal to {5} of ATK. "Laceration": Deals Non-elemental DMG equal to {6} of the source Kibo's ATK every 1s (max 3 stacks, lasts 30s).

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 1.5%\|0.2%\|7.5%\|501.6%\|501.6%\|100%\|2% | 420 | 0 | 0 |
| 2 | 1.5%\|0.3%\|9%\|601.8%\|602%\|100%\|2% | 420 | 0 | 0 |
| 3 | 1.5%\|0.4%\|11.3%\|752.4%\|752.4%\|100%\|2% | 420 | 0 | 0 |
| 4 | 1.5%\|0.5%\|13.5%\|903%\|902.8%\|100%\|2% | 420 | 0 | 0 |
| 5 | 1.5%\|0.5%\|15%\|1003.2%\|1003.2%\|100%\|2% | 420 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 1 s, 16 s, 30 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500360001` | `1#8360\|2#0\|7#10000` | `1#10030\|2#0\|7#10000` | `1#12540\|2#0\|7#10000` | `1#15050\|2#0\|7#10000` | `1#16720\|2#0\|7#10000` |
| `500360004` | `1#12540\|2#0\|7#10000` | `1#15050\|2#0\|7#10000` | `1#18810\|2#0\|7#10000` | `1#22570\|2#0\|7#10000` | `1#25080\|2#0\|7#10000` |
| `500360303` | `1#4920\|2#0\|7#10000` | `1#5910\|2#0\|7#10000` | `1#7380\|2#0\|7#10000` | `1#8860\|2#0\|7#10000` | `1#9850\|2#0\|7#10000` |
| `500360329` | `1#10000` | `1#10000` | `1#10000` | `1#10000` | `1#10000` |
| `500360330` | `1#2308\|2#750\|7#10000\|8#150` | `1#2885\|2#900\|7#10000\|8#150` | `1#3769\|2#1130\|7#10000\|8#150` | `1#4615\|2#1350\|7#10000\|8#150` | `1#5192\|2#1500\|7#10000\|8#150` |

## Skills

### Shadow Might — Skill

id `509002` · JP 暗影の巨力 · internal (CN) 暗影巨力 · element Dark

*Skill*  
Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4%\|0%\|0% | 35 | 0 | 0 |
| 2 | 62.9%\|0%\|0% | 35 | 0 | 0 |
| 3 | 78.7%\|0%\|0% | 35 | 0 | 0 |
| 4 | 94.4%\|0%\|0% | 35 | 0 | 0 |
| 5 | 104.9%\|0%\|0% | 35 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 8 s / Kibo Arena 12 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 8 s · Kibo vs. CD: 12 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701354` | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

### Wind Pillar Barrage — Skill

id `504053` · JP 風柱連発 · internal (CN) 多重风柱 · element Wind

*Skill*  
Conjures successive cyclones, then summons 1 Wind Pillar to deal Wind DMG to enemies.

> Summons cyclones at the target location in succession. Per 1 cyclone, deals {0} of ATK as Wind DMG to enemies 1 time. Finally summons 1 Wind Pillar that continuously deals up to {1} of ATK as Wind DMG to enemies.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 4.7%\|23.5%\|0% | 80 | 0 | 0 |
| 2 | 5.7%\|28.5%\|0% | 80 | 0 | 0 |
| 3 | 7.1%\|35.5%\|0% | 80 | 0 | 0 |
| 4 | 8.5%\|42.5%\|0% | 80 | 0 | 0 |
| 5 | 9.5%\|47.5%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 8 s / base 17 s / Kibo Arena 25.5 s / mounted 16 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 17 s · Kibo vs. CD: 25.5 s · mount CD: 16 s · self CD: 17 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 5

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50405301` | `1#470\|2#0\|3#0\|7#10000` | `1#570\|2#0\|3#0\|7#10000` | `1#710\|2#0\|3#0\|7#10000` | `1#850\|2#0\|3#0\|7#10000` | `1#950\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Vespervamp Strike — Co-op Attack

id `50036003` · JP ナイトフォールの打撃 · internal (CN) 怯影打击 · element Dark

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 251.1%\|65% | 10 | 0 | 0 |
| 2 | 351.6% | 10 | 0 | 0 |
| 3 | 452% | 10 | 0 | 0 |
| 4 | 552.5% | 10 | 0 | 0 |
| 5 | 652.9% | 10 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500360005` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Niybat's Raging Tide — Mounted Skill

id `50036007` · JP ニィバットの狂潮 · internal (CN) 夜蝠狂潮 · element Dark

*Mounted Skill*  
Frenzies and summons a flock of bats to attack nearby enemies, dealing up to {0} of ATK as Dark DMG.

> Frenzies and summons a flock of bats to attack nearby enemies, dealing up to **1525.2%** of ATK as Dark DMG.

**Cooldown: Kibo 2.5 s / base 30 s / Kibo Arena 5 s / mounted 30 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 30 s · Kibo vs. CD: 5 s · mount CD: 30 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 501 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500360324` | `1#2460\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50036002` · internal (CN) 宠物大招瞬移 · element Dark

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2186572145362176 — World skill: Attack

id `509101` · JP 2186572145362176 · internal (CN) 暗-解密技能 · element Dark

*Skill*  
**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.01 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.01 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006945258636544 — World skill: Mining

id `700109` · JP 3006945258636544 · internal (CN) 关卡-沟通-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 3007374755366144 — World skill: Swift Step

id `700209` · JP 3007374755366144 · internal (CN) 关卡-开心-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 3007804252095744 — slot 506

id `700309` · JP 3007804252095744 · internal (CN) 关卡-伤心-暗

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 109 · cast priority: 2

### 2165097308882176 — slot 507

id `504101` · JP 2165097308882176 · internal (CN) 风-解密技能 · element Wind

*Skill*  
Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 3006919488832768 — slot 508

id `700103` · JP 3006919488832768 · internal (CN) 关卡-沟通-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Wind Shot — Skill

id `5040012` · JP 風弾 · internal (CN) 风弹 · element Wind

*Skill*  
Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown: Kibo 1 s / base 5 s / Kibo Arena 3 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 5 s · Kibo vs. CD: 3 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal (CN) 暗影巨力 · element Dark

*Skill*  
Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 5 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 5 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Shadow Claw Strike — Arena Special

id `50036004` · JP 暗影の爪撃 · internal (CN) 暗影爪袭 · element Dark

*Special Skill*  
Charges at enemies and claws them repeatedly, dealing Dark DMG. Restores this Kibo's HP based on the number of "Corrosion" stacks on both sides. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> Charges at enemies and claws them for up to 345% of ATK as Dark DMG. Then leaps and dives at the target, dealing up to 146% of ATK as Dark DMG. Each time this Kibo Special Skill hits, restores HP equal to 3% of own ATK per 1 stack of "Corrosion" on itself and the target. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Cooldown: base 24 s / Kibo Arena 6 s / mounted 12 s · SP 100/510 · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · Kibo vs. CD: 6 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 510 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500360305` | `1#6300\|2#0\|7#10000` |
| `500360307` | `1#7800\|2#0\|7#10000` |
| `500360327` | `1#14600\|2#0\|7#10000` |

## Traits

### Wild Bite — Trait (fixed)

id `5101210` · JP 野性の咬撃 · internal (CN) 野性撕咬

Grants this Kibo 7% Lifesteal.

> Grants this Kibo 7% Lifesteal.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510121001` | `1#700\|2#0` |

[trait page / other Kibo with it](../traits/Wild_Bite.md)

### Shadow Dance — 102 (fixed)

id `5101615` · JP 影舞 · internal (CN) 影舞

When attacking an enemy affected by "Laceration", increases this Kibo's CRIT DMG by 22%.

> When attacking an enemy affected by "Laceration", increases this Kibo's CRIT DMG by 22%.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510161502` | `1#2200\|2#0` |

[trait page / other Kibo with it](../traits/Shadow_Dance.md)

### Trait — Arena Trait (fixed)

id `51020361` · JP 特性 · internal (CN) 暗影血翼

*Trait*  
The lower its HP, the more its ATK increases. While off-field, continuously restores this Kibo's Energy. When dealing Dark DMG to an enemy, applies 1 stack of "Corrosion" each to this Kibo and the enemy. "Corrosion": Deals Non-elemental DMG and guaranteed DMG to the target every second. Can stack.

> Increases own ATK by 0.3% for every 1% HP lost. While off-field, restores 25 Energy to self every second. When dealing Dark DMG to an enemy, inflicts 1 stack of "Corrosion" on self and enemy. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the target's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510468010` | `1#0\|2#0\|7#10000\|8#500360317\|9#300` |
| `510468011` | `1#0\|2#0\|7#10000\|8#500360317\|9#300` |
| `510468013` | `1#3000\|2#3000\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020361.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lying in Wait](../factors/Lying_in_Wait.md) (`536019`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Unruffled I](../factors/Unruffled_I.md) (`533031`)
- Recommended: [Unruffled II](../factors/Unruffled_II.md) (`533032`)
- Recommended: [Unruffled III](../factors/Unruffled_III.md) (`533033`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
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
