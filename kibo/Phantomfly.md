# Phantomfly

JP モルフォーレ · pet id `500185` · unit `220273` · element Wind, Light · tier (petrare) 6 · race Fantasy, Spirit · role Attack

Variant name: 2148278216960000|2148278216960001|2148278216960002

> A hazy legend that lurks in the depths of the Mist-Veiled Forest. Drawn out by powerful obsessions, it offers little in return but capricious tricks. Truth or illusion? Dream or reality? This is the fairy butterfly that no one can touch.

[← index](../README.md)

## Special Skill

### Dazzling Wind — Special Skill

id `50018502` · JP 幻惑の風 · internal (CN) 幻惑之风 · element Wind

*Special Skill*  
Increases its Wind partner's EX Power and grants the party 1 Wind Mark. Then attacks enemies, dealing Wind DMG.

> Releases pollen, increasing the Wind partner's EX Power by {0} for 16s. The bonus rises by {1} per 100 of this Kibo's base EX Power, up to {2}. Grants the party 1 Wind Mark. Then summons 2 bewitching winds that repeatedly attack enemies, dealing up to {3} of ATK as Wind DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 2.7%\|0.7%\|13.5%\|1861.6% | 350 | 0 | 0 |
| 2 | 2.7%\|0.9%\|16.2%\|2233.6% | 350 | 0 | 0 |
| 3 | 2.7%\|1.2%\|20.3%\|2792% | 350 | 0 | 0 |
| 4 | 2.7%\|1.4%\|24.3%\|3350.4% | 350 | 0 | 0 |
| 5 | 2.7%\|1.6%\|27%\|3723.2% | 350 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500185003` | `1#23270\|2#0\|7#10000` | `1#27920\|2#0\|7#10000` | `1#34900\|2#0\|7#10000` | `1#41880\|2#0\|7#10000` | `1#46540\|2#0\|7#10000` |
| `500185009` | `1#990\|2#0\|7#10000` | `1#1150\|2#0\|7#10000` | `1#1320\|2#0\|7#10000` | `1#1480\|2#0\|7#10000` | `1#1650\|2#0\|7#10000` |
| `500185021` | `1#7200\|2#1350\|7#10000\|8#270` | `1#9000\|2#1620\|7#10000\|8#270` | `1#11733\|2#2030\|7#10000\|8#270` | `1#14400\|2#2430\|7#10000\|8#270` | `1#16200\|2#2700\|7#10000\|8#270` |

## Skills

### Whirlwind Array — Skill

id `504033` · JP 旋風陣列 · internal (CN) 旋风阵列 · element Wind

*Skill*  
Summons 4 orbiting tornadoes that merge into a large tornado at the end, dealing Wind DMG to enemies.

> Summons 4 tornadoes that circle the enemy. Each tornado deals up to {0} of ATK as Wind DMG every 1s, lasting 1s. They then merge into a large tornado that deals up to {1} of ATK as Wind DMG every 1s, lasting 3.2s.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 12.2%\|73.6%\|0% | 135 | 0 | 0 |
| 2 | 14.7%\|88%\|0% | 135 | 0 | 0 |
| 3 | 18.4%\|110.4%\|0% | 135 | 0 | 0 |
| 4 | 22%\|132%\|0% | 135 | 0 | 0 |
| 5 | 24.5%\|147.2%\|0% | 135 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 26 s / Kibo Arena 39 s / mounted 3 s · GCD 2 s · Duration (text): 1 s, 3.2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 26 s · Kibo vs. CD: 39 s · mount CD: 3 s · self CD: 26 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50403301` | `1#1220\|2#0\|3#0\|7#10000` | `1#1470\|2#0\|3#0\|7#10000` | `1#1840\|2#0\|3#0\|7#10000` | `1#2200\|2#0\|3#0\|7#10000` | `1#2450\|2#0\|3#0\|7#10000` |
| `50403302` | `1#920\|2#0\|3#0\|7#10000` | `1#1100\|2#0\|3#0\|7#10000` | `1#1380\|2#0\|3#0\|7#10000` | `1#1650\|2#0\|3#0\|7#10000` | `1#1840\|2#0\|3#0\|7#10000` |

### Light Orb Barrage — Skill

id `508022` · JP 光体連射 · internal (CN) 光体连射 · element Light

*Skill*  
Fires 3 bursts of light at enemies, dealing Light DMG.

> Gathers light and fires 3 masses of light at enemies, dealing up to {0} of ATK as Light DMG on hit.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.5%\|0%\|0% | 45 | 0 | 0 |
| 2 | 63%\|0%\|0% | 45 | 0 | 0 |
| 3 | 78.6%\|0%\|0% | 45 | 0 | 0 |
| 4 | 94.5%\|0%\|0% | 45 | 0 | 0 |
| 5 | 105%\|0%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 10 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 10 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 1

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50802201` | `1#1750\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Spirit Butterfly Dance — Co-op Attack

id `50018504` · JP 霊蝶の舞 · internal (CN) 灵蝶舞 · element Wind

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Wind DMG and heavy damage to its Posture Gauge.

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
| `500185002` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Running Instinct — Mounted Skill

id `50018510` · JP 疾走本能 · internal (CN) 疾行本能 · element Wind

*Mounted Skill*  
Passive: While mounted, increases this Kibo's Movement Speed by 5% every 10s. Max 3 stacks. Dismounting removes the effect.

> Passive: While mounted, increases this Kibo's Movement Speed by 5% every 10s. Max 3 stacks. Dismounting removes the effect.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 13 · pet logic tag: 505 · validity condition: 5 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500185016` | `1#500\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50018503` · internal (CN) 宠物大招瞬移

**Cooldown: none · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

## Fixed-slot / world skills

### 2165097308882176 — World skill: Attack

id `504101` · JP 2165097308882176 · internal (CN) 风-解密技能 · element Wind

*Skill*  
Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown: Kibo 1.25 s / base 2.5 s / Kibo Arena 2.5 s / mounted 2.5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.25 s · CD: 2.5 s · Kibo vs. CD: 2.5 s · mount CD: 2.5 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 关卡解密瞬移 — World skill: Support

id `50004505` · internal (CN) 关卡解密瞬移

**Cooldown: Kibo 0.005 s / base 0.01 s / Kibo Arena 0.01 s / mounted 0.005 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 0.005 s · CD: 0.01 s · Kibo vs. CD: 0.01 s · mount CD: 0.005 s · GCD: 6 s · target type: 1 · lock range: 20.0 · cast priority: 3

### 3006919488832768 — World skill: Mining

id `700103` · JP 3006919488832768 · internal (CN) 关卡-沟通-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 3007348985562368 — World skill: Swift Step

id `700203` · JP 3007348985562368 · internal (CN) 关卡-开心-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 3007778482291968 — slot 506

id `700303` · JP 3007778482291968 · internal (CN) 关卡-伤心-风

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 102 · cast priority: 2

### 2182277178066176 — slot 507

id `508101` · JP 2182277178066176 · internal (CN) 光-解密技能 · element Light

*Skill*  
Light Puzzle Skill

> Light Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 108 · cast priority: 2

### 3006940963669248 — slot 508

id `700108` · JP 3006940963669248 · internal (CN) 关卡-沟通-光

**Cooldown: Kibo 1 s / base 2 s / Kibo Arena 2 s / mounted 2 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 2 s · Kibo vs. CD: 2 s · mount CD: 2 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 108 · cast priority: 2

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

### Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal (CN) 光体追击 · element Light

*Skill*  
Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown: Kibo 8 s / base 3 s / Kibo Arena 8 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 3 s · Kibo vs. CD: 8 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Dazzling Wind — Arena Special

id `50018505` · JP 幻惑の風 · internal (CN) 幻惑之风 · element Wind

*Special Skill*  
Creates a tornado ahead. When it hits a Kibo, it explodes, dealing Wind DMG and removing all "Corrosion" stacks from nearby Kibo. Based on the number of stacks removed, deals Wind DMG to enemy Kibo and heals allied Kibo. "Corrosion": Deals Non-elemental DMG and True DMG to the bearer every second.

> Creates a tornado ahead. When it hits a Kibo, it explodes, dealing Wind DMG equal to 305% of ATK and removing all "Corrosion" stacks from nearby Kibo. Per 1 stack removed, deals Wind DMG equal to 24% of ATK to enemy Kibo and restores HP to allied Kibo equal to 12% of ATK. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the bearer's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Cooldown: base 24 s / mounted 12 s · SP 100/460 · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 460 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500185013` | `1#30500\|2#0\|7#10000` |
| `500185018` | `1#1000\|2#0\|7#10000` |
| `500185024` | `1#30500\|2#0\|7#10000` |
| `500185026` | `1#2400\|2#0\|7#10000\|8#500360317\|9#2400` |
| `500185028` | `1#1200\|2#0\|7#10000\|8#500360317\|9#1200` |

## Traits

### Energizing Dust — Trait (fixed)

id `5101601` · JP 活性燐粉 · internal (CN) 活性磷粉

After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

> After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

**Cooldown: — (passive) · Duration (text): 30 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510160102` | `1#170\|2#0` |

[trait page / other Kibo with it](../traits/Energizing_Dust.md)

### Clever and Cute — 102 (fixed)

id `5101514` · JP 利発でかわいい · internal (CN) 机灵可爱

When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

> When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

**Cooldown: — (passive) · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510151401` | `1#1400\|2#0` |
| `510151402` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Clever_and_Cute.md)

### Trait — Arena Trait (fixed)

id `51020185` · JP 特性 · internal (CN) 蝶舞

*Trait*  
Each time "Corrosion" is removed, increases this Kibo's ATK. Can stack. While off-field, continuously restores this Kibo's Energy. "Corrosion": Deals Non-elemental DMG and guaranteed DMG to the target every second.

> Each 1 time "Corrosion" is removed, increases own ATK by 2% (max 20 stacks). While off-field, restores 25 own Energy per second. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510201851` | `1#-1500\|2#0\|7#10000` |
| `510201852` | `1#3000\|2#0\|7#10000` |
| `510201854` | `1#200\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020185.md)

## Factors

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Unstoppable Momentum](../factors/Unstoppable_Momentum.md) (`536026`)
- Recommended: [Unruffled I](../factors/Unruffled_I.md) (`533031`)
- Recommended: [Unruffled II](../factors/Unruffled_II.md) (`533032`)
- Recommended: [Unruffled III](../factors/Unruffled_III.md) (`533033`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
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
