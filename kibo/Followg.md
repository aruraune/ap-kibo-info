# Followg

JP フォローグ · pet id `500096` · unit `220242` · element Dark · tier (petrare) 3 · race Unique, Molt · role Support

> This Kibo likes to sit still in cool, dim places, shrouded in dark purple mist. It looks a little slow, but its poison leaves enemies so downcast they lose the will to fight.

[← index](../README.md)

## Special Skill

### Poison Orb Tongue — Special Skill

id `50009601` · JP 毒球の舌 · internal (CN) 雾球毒舌 · element Dark

*Special Skill*  
Repeatedly attacks enemies ahead, dealing Dark DMG and increasing the Dark DMG they take.

> Repeatedly lashes enemies with its tongue, dealing up to {0} of ATK as Dark DMG. Also increases enemy Dark DMG Taken by {1} for 16s. The increase rises by {2} per 100 of this Kibo's base ATK, up to {3}.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 987%\|1.5%\|0.2%\|7.5% | 210 | 0 | 0 |
| 2 | 1184%\|1.5%\|0.3%\|9% | 210 | 0 | 0 |
| 3 | 1480%\|1.5%\|0.4%\|11.3% | 210 | 0 | 0 |
| 4 | 1776%\|1.5%\|0.5%\|13.5% | 210 | 0 | 0 |
| 5 | 1973%\|1.5%\|0.5%\|15% | 210 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500096000` | `1#9870\|2#0\|7#10000` | `1#11840\|2#0\|7#10000` | `1#14800\|2#0\|7#10000` | `1#17760\|2#0\|7#10000` | `1#19730\|2#0\|7#10000` |
| `500096006` | `1#-2308\|2#-750\|7#10000\|8#-150` | `1#-2885\|2#-900\|7#10000\|8#-150` | `1#-3769\|2#-1130\|7#10000\|8#-150` | `1#-4615\|2#-1350\|7#10000\|8#-150` | `1#-5192\|2#-1500\|7#10000\|8#-150` |

## Skills

### Ghostfire Barrage — Skill

id `509006` · JP 幽火連射 · internal (CN) 鬼火连射 · element Dark

*Skill*  
Fires 6 Ghostfire Orbs at enemies, dealing Dark DMG and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals continuous Dark DMG to the target.

> Fires 6 slow-moving Ghostfire Orbs at enemies in succession, dealing up to {0} of ATK as Dark DMG on hit and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals {1} of the inflicter's ATK as Dark DMG to the target every 1s for 6s. When it expires, deals {2} of the inflicter's ATK as Dark DMG.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 21%\|3.5%\|10.5% | 20 | 0 | 0 |
| 2 | 25.2%\|4.2%\|12.6% | 20 | 0 | 0 |
| 3 | 31.2%\|5.2%\|15.7% | 20 | 0 | 0 |
| 4 | 37.8%\|6.3%\|18.9% | 20 | 0 | 0 |
| 5 | 42%\|7%\|21% | 20 | 0 | 0 |

**Cooldown: Kibo 4 s / base 5 s / Kibo Arena 7.5 s / mounted 8 s · GCD 2 s · Duration (text): 1 s, 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 5 s · Kibo vs. CD: 7.5 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `509002146` | `1#350\|2#0\|3#0\|7#10000` | `1#420\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#630\|2#0\|3#0\|7#10000` | `1#700\|2#0\|3#0\|7#10000` |
| `509002154` | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` |
| `509002155` | `1#350\|2#0\|3#0\|7#10000` | `1#420\|2#0\|3#0\|7#10000` | `1#520\|2#0\|3#0\|7#10000` | `1#630\|2#0\|3#0\|7#10000` | `1#700\|2#0\|3#0\|7#10000` |
| `510002002` | `1#17480\|2#0\|3#0\|7#10000` | `1#20980\|2#0\|3#0\|7#10000` | `1#26220\|2#0\|3#0\|7#10000` | `1#31470\|2#0\|3#0\|7#10000` | `1#34960\|2#0\|3#0\|7#10000` |

### Dark Bouncer — Skill

id `509096` · JP ダークバウンサー · element Dark

*Skill*  
Charges briefly and fires 1 Dark Bouncer forward, dealing Dark DMG to enemies hit.

> Charges briefly, then fires 1 Dark Bouncer ahead. It bounces after landing and deals {0} of ATK as Dark DMG each time it hits an enemy.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 52.4%\|0% | 35 | 0 | 0 |
| 2 | 62.9%\|0% | 35 | 0 | 0 |
| 3 | 78.7%\|0% | 35 | 0 | 0 |
| 4 | 94.4%\|0% | 35 | 0 | 0 |
| 5 | 104.9%\|0% | 35 | 0 | 0 |

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 8 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50909601` | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Folrog's Fierce Strike — Co-op Attack

id `50009604` · JP フォローグの猛撃 · internal (CN) 雾球猛砸 · element Dark

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Dark DMG and heavy damage to their Posture Gauge.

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
| `500096002` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Mounted Skill

### Charged Leap — Mounted Skill

id `50009605` · JP チャージジャンプ · internal (CN) 宠物合击技能 · element Dark

*Mounted Skill*  
Charges up, then leaps high.

> Charges up, then leaps high.

**Cooldown: Kibo 4 s / base 12 s / Kibo Arena 18 s / mounted 12 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 12 s · Kibo vs. CD: 18 s · mount CD: 12 s · self CD: 2 s · GCD: 2 s · target type: 1 · lock range: 20.0 · skill tag: 13 · pet logic tag: 505 · cast priority: 4

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50009603` · internal (CN) 宠物大招瞬移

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

### 2147917439698176 — Fixed slot 602

id `500101` · JP 2147917439698176 · internal (CN) 宠物近战攻击通用瞬移技能

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

### 2147921734665472 — Fixed slot 604

id `500102` · JP 2147921734665472 · internal (CN) 宠物通用瞬移技能-行为树黑板传送

**Cooldown: none**

**Logic** — logic type (6 = passive): 0 · target type: 1 · lock range: 20.0 · cast priority: 3

## Kibo Arena skills

### Dark Star — Skill

id `5090012` · JP 暗星 · internal (CN) 暗星 · element Dark

*Skill*  
Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown: Kibo 1 s / base 3 s / Kibo Arena 3 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1 s · CD: 3 s · Kibo vs. CD: 3 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

### Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal (CN) 暗影巨力 · element Dark

*Skill*  
Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown: Kibo 8 s / base 5 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 5 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Poison Orb Tongue — Arena Special

id `50009606` · JP 毒球の舌 · internal (CN) 雾球毒舌 · element Dark

*Special Skill*  
Hits enemies ahead repeatedly, dealing Dark DMG and repeatedly pushing them back.

> Extends its tongue and hits enemies repeatedly, dealing up to 494% of ATK as Dark DMG and repeatedly knocking them back.

**Cooldown: base 18 s / mounted 12 s · SP 100/560**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 560 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500096003` | `1#24700\|2#0\|7#10000` |

## Traits

### Acidic Fluids — Trait (fixed)

id `5101319` · JP 強酸の体液 · internal (CN) 强酸体液

Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

> Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

**Cooldown: — (passive) · Duration (text): 2 s, 10 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510131902` | `1#-10000\|2#0` |

[trait page / other Kibo with it](../traits/Acidic_Fluids.md)

### Trait — Arena Trait (fixed)

id `51020096` · JP 特性 · internal (CN) 雾气环绕

*Trait*  
Reduces Max HP and increases Kibo Special Skill DMG. Continuously restores this Kibo's Energy while waiting to be deployed.

> Reduces own Max HP by 10% and increases Kibo Special Skill DMG by 20%. While off-field, restores 25 own Energy per second.

**Cooldown: — (passive)**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510200962` | `1#-1000\|2#0\|7#10000` |
| `510200963` | `1#2000\|2#0\|7#10000` |

[trait page / other Kibo with it](../traits/Trait_51020096.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Cheerleader I](../factors/Cheerleader_I.md) (`532083`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Innate factor pool: [Cheerleader III](../factors/Cheerleader_III.md) (`532085`)
- Innate factor pool: [Cooperative I](../factors/Cooperative_I.md) (`532074`)
- Innate factor pool: [Cooperative II](../factors/Cooperative_II.md) (`532075`)
- Innate factor pool: [Cooperative III](../factors/Cooperative_III.md) (`532076`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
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
