# Lepidelic

JP ハルシヨン · pet id `500045` · unit `200204` · element Wind, Light · tier (petrare) 5 · race Fantasy, Spirit · role Attack

Variant name: 2147676921538560|2147676921538561|2147676921538562

> Lepidelic are thought to be fairies that live in harmony with the forest. They communicate by twirling in dance, giving rise to strange tales of a "fairy ball." The misunderstanding stems from how wary they are of outsiders and how fiercely they defend their territory. Stray into a nest and a Lepidelic may strike back with magic unique to its kind.

[← index](../README.md)

## Special Skill

### Lepidelic's Wing Dust — Special Skill

id `50004501` · JP ハルシヨンの燐粉 · internal (CN) 幻蝶磷粉 · element Wind

*Special Skill*  
Increases its Wind partner's EX Power and deals Wind DMG to enemies.

> Increases the Wind partner's EX Power by {0} for 16s. The bonus rises by {1} per 100 of own base EX Power, up to {2}. Also launches a whirlwind at enemies, dealing up to {3} of ATK as Wind DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 2.1%\|0.6%\|10.5%\|1551.3% | 350 | 0 | 0 |
| 2 | 2.1%\|0.7%\|12.6%\|1861.5% | 350 | 0 | 0 |
| 3 | 2.1%\|0.9%\|15.8%\|2326.8% | 350 | 0 | 0 |
| 4 | 2.1%\|1.1%\|18.9%\|2792.1% | 350 | 0 | 0 |
| 5 | 2.1%\|1.3%\|21%\|3102.6% | 350 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 1.75 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 1.75 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500045026` | `1#5600\|2#1050\|7#10000\|8#210` | `1#7000\|2#1260\|7#10000\|8#210` | `1#9133\|2#1580\|7#10000\|8#210` | `1#11200\|2#1890\|7#10000\|8#210` | `1#12600\|2#2100\|7#10000\|8#210` |
| `500045028` | `1#110\|2#0\|7#10000` | `1#120\|2#0\|7#10000` | `1#140\|2#0\|7#10000` | `1#160\|2#0\|7#10000` | `1#180\|2#0\|7#10000` |
| `500045036` | `1#110\|2#0\|7#10000` | `1#120\|2#0\|7#10000` | `1#140\|2#0\|7#10000` | `1#160\|2#0\|7#10000` | `1#180\|2#0\|7#10000` |
| `500045038` | `1#51710\|2#0\|7#10000` | `1#62050\|2#0\|7#10000` | `1#77560\|2#0\|7#10000` | `1#93070\|2#0\|7#10000` | `1#103420\|2#0\|7#10000` |

## Skills

### Wind Shot Salvo — Skill

id `504065` · JP 風弾乱射 · internal (CN) 风弹乱射 · element Wind

*Skill*  
Fires a barrage of Wind Shots, dealing Wind DMG to enemies.

> Fires a barrage of wind shots ahead, dealing up to {0} of ATK as Wind DMG to enemies.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 170.4%\|0%\|0% | 80 | 0 | 0 |
| 2 | 204.6%\|0%\|0% | 80 | 0 | 0 |
| 3 | 255.6%\|0%\|0% | 80 | 0 | 0 |
| 4 | 306.9%\|0%\|0% | 80 | 0 | 0 |
| 5 | 340.8%\|0%\|0% | 80 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 6 s / Kibo Arena 25.5 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 6 s · Kibo vs. CD: 25.5 s · mount CD: 5 s · self CD: 17 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 80 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50406501` | `1#5680\|2#0\|3#0\|7#10000` | `1#6820\|2#0\|3#0\|7#10000` | `1#8520\|2#0\|3#0\|7#10000` | `1#10230\|2#0\|3#0\|7#10000` | `1#11360\|2#0\|3#0\|7#10000` |

### Double Spiral Wind Shot — Skill

id `504062` · JP ダブル螺旋風弾 · internal (CN) 双旋风弹 · element Wind

*Skill*  
Fires 2 spiraling wind shots, dealing Wind DMG to enemies. After every 4 uses, the 5th use fires 1 whirlwind shot to deal Wind DMG.

> Fires 2 Spiral Wind Shots at enemies, dealing up to {0} of ATK as Wind DMG over 3.5s. After every 4 uses of this skill, the 5th use fires 1 Whirlwind Shot that deals up to {1} of ATK as Wind DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 41.6%\|94.4%\|0% | 45 | 0 | 0 |
| 2 | 50.4%\|113.2%\|0% | 45 | 0 | 0 |
| 3 | 63.2%\|141.6%\|0% | 45 | 0 | 0 |
| 4 | 75.2%\|170%\|0% | 45 | 0 | 0 |
| 5 | 84%\|188.8%\|0% | 45 | 0 | 0 |

**Cooldown: Kibo 2.5 s / base 1 s / Kibo Arena 1.5 s / mounted 5 s · Duration (text): 3.5 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 1 s · Kibo vs. CD: 1.5 s · mount CD: 5 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 10|7 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50406204` | `1#520\|2#0\|3#0\|7#10000` | `1#630\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#940\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` |
| `50406205` | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3540\|2#0\|3#0\|7#10000` | `1#4250\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Lepidelic's Dance — Co-op Attack

id `50004504` · JP ハルシヨンの舞 · internal (CN) 幻蝶舞 · element Wind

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

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500045024` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50004503` · internal (CN) 宠物大招瞬移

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

### Lepidelic's Wing Dust — Arena Special

id `500045109` · JP ハルシヨンの燐粉 · internal (CN) 幻蝶磷粉 · element Wind

*Special Skill*  
Releases pollen, dealing Wind DMG and removing all "Corrosion" stacks from nearby Kibo. Based on the number of stacks removed, deals Wind DMG to enemy Kibo and heals allied Kibo. "Corrosion": Deals Non-elemental DMG and True DMG to the bearer every second. Stacks.

> Releases pollen, dealing Wind DMG equal to 204% of ATK and removing all "Corrosion" stacks from nearby Kibo. Per 1 stack removed, deals Wind DMG equal to 24% of ATK to enemy Kibo and restores HP to allied Kibo equal to 12% of ATK. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the bearer's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Cooldown: base 24 s / mounted 1.75 s · SP 100/560 · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 24 s · mount CD: 1.75 s · SP cost: 100 · Kibo SP max: 560 · target type: 3 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500045034` | `1#2400\|2#0\|7#10000` |
| `500045039` | `1#2400\|2#0\|7#10000\|8#500360317\|9#2400` |
| `500045040` | `1#20400\|2#0\|7#10000` |
| `500045042` | `1#1200\|2#0\|7#10000\|8#500360317\|9#1200` |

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
