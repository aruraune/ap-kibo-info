# Lan Xiangzi

JP 蘭香子 · pet id `198003` · unit `220352` · element Dark, Ice · tier (petrare) 0 · race  · role  · **not released**

[← index](../README.md)

## Special Skill

### Bountiful Field — Special Skill

id `50053701` · JP 豊穣領域 · internal (CN) 丰收领域 · element Light

*Special Skill*  
Creates a Bountiful Field that continuously heals all allies and increases their ATK and DEF.

> Creates a field of abundance for 7.5s. Every 0.5s, restores HP to allies in the field equal to {0} of this Kibo's Max HP. Increases their ATK by {1}, plus {2} for every 1000 base Max HP this Kibo has, up to {3}. Also increases their DEF by {4}, plus {5} for every 1000 base Max HP, up to {6}.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 0.5%\|1.5%\|0.2%\|7.5%\|3.6%\|0.4%\|18% | 420 | 0 | 0 |
| 2 | 0.6%\|1.5%\|0.2%\|9%\|3.6%\|0.5%\|21.6% | 420 | 0 | 0 |
| 3 | 0.8%\|1.5%\|0.3%\|11.3%\|3.6%\|0.7%\|27% | 420 | 0 | 0 |
| 4 | 1%\|1.5%\|0.3%\|13.5%\|3.6%\|0.8%\|32.4% | 420 | 0 | 0 |
| 5 | 1.1%\|1.5%\|0.4%\|15%\|3.6%\|0.9%\|36% | 420 | 0 | 0 |

**Cooldown: Kibo 8 s / base 24 s / Kibo Arena 3 s / mounted 12 s · SP 100/100 · Duration (text): 0.5 s, 7.5 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 24 s · Kibo vs. CD: 3 s · mount CD: 12 s · SP cost: 100 · Kibo SP max: 100 · target type: 2 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500537002` | `1#50\|2#0\|7#10000\|8#0` | `1#60\|2#0\|7#10000\|8#0` | `1#80\|2#0\|7#10000\|8#0` | `1#100\|2#0\|7#10000\|8#0` | `1#110\|2#0\|7#10000\|8#0` |
| `500537004` | `1#171\|2#750\|7#10000\|8#150` | `1#214\|2#900\|7#10000\|8#150` | `1#280\|2#1130\|7#10000\|8#150` | `1#343\|2#1350\|7#10000\|8#150` | `1#386\|2#1500\|7#10000\|8#150` |
| `500537009` | `1#411\|2#1800\|7#10000\|8#360` | `1#514\|2#2160\|7#10000\|8#360` | `1#669\|2#2700\|7#10000\|8#360` | `1#823\|2#3240\|7#10000\|8#360` | `1#926\|2#3600\|7#10000\|8#360` |

## Skills

### Windblade Flurry — Skill

id `504005` · JP 風刃連撃 · internal (CN) 连续风刃 · element Wind

*Skill*  
Fires a series of wind blades at the target, dealing Wind DMG.

> Fires 6 Wind Blades at the target in succession, dealing {0} of ATK as Wind DMG per 1 blade that hits.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 29.1%\|0%\|0% | 115 | 0 | 0 |
| 2 | 35%\|0%\|0% | 115 | 0 | 0 |
| 3 | 43.7%\|0%\|0% | 115 | 0 | 0 |
| 4 | 52.4%\|0%\|0% | 115 | 0 | 0 |
| 5 | 58.3%\|0%\|0% | 115 | 0 | 0 |

**Cooldown: Kibo 4 s / base 8 s / Kibo Arena 15 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 8 s · Kibo vs. CD: 15 s · mount CD: 8 s · self CD: 10 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701306` | `1#2910\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#5830\|2#0\|3#0\|7#10000` |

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

## Co-op Attack

### Power of Plenty — Co-op Attack

id `50053704` · JP 豊穣の力 · internal (CN) 丰收之力 · element Light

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

**Cooldown: Kibo 2.5 s / base 5 s / Kibo Arena 5 s / mounted 2.5 s · GCD 6 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2.5 s · CD: 5 s · Kibo vs. CD: 5 s · mount CD: 2.5 s · GCD: 6 s · target type: 1 · lock range: 20.0 · skill tag: 15 · cast priority: 3

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500537000` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50053702` · internal (CN) 宠物大招瞬移 · element Light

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

### 2160802341586176 — slot 507

id `503101` · JP 2160802341586176 · internal (CN) 冰-解密技能 · element Ice

*Skill*  
Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown: Kibo 2 s / base 4 s / Kibo Arena 4 s / mounted 4 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 2 s · CD: 4 s · Kibo vs. CD: 4 s · mount CD: 4 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 105 · cast priority: 2

### 3006932373734656 — slot 508

id `700106` · JP 3006932373734656 · internal (CN) 关卡-沟通-冰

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

### Windblade Flurry — Trait

id `504005` · JP 風刃連撃 · internal (CN) 连续风刃 · element Wind

*Skill*  
Fires a series of wind blades at the target, dealing Wind DMG.

> Fires 6 Wind Blades at the target in succession, dealing {0} of ATK as Wind DMG per 1 blade that hits.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 29.1%\|0%\|0% | 115 | 0 | 0 |
| 2 | 35%\|0%\|0% | 115 | 0 | 0 |
| 3 | 43.7%\|0%\|0% | 115 | 0 | 0 |
| 4 | 52.4%\|0%\|0% | 115 | 0 | 0 |
| 5 | 58.3%\|0%\|0% | 115 | 0 | 0 |

**Cooldown: Kibo 4 s / base 8 s / Kibo Arena 15 s / mounted 8 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 4 s · CD: 8 s · Kibo vs. CD: 15 s · mount CD: 8 s · self CD: 10 s · public CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701306` | `1#2910\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#5830\|2#0\|3#0\|7#10000` |

### Shadow Might — slot 102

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

### Shadow Claw Strike — Arena Special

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

## Traits

### Gloom Aura — Trait (fixed)

id `5101312` · JP 幽闇のオーラ · internal (CN) 幽暗氛围

After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

> After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

**Cooldown: — (passive) · Duration (text): 15 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `510131202` | `1#1400\|2#0` |

[trait page / other Kibo with it](../traits/Gloom_Aura.md)
