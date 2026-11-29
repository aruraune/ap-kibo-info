# Starmy of the Perishing Light

JP 滅びゆく光のスターミィ · pet id `500753` · unit `220412` · element Dark, Fire Attribute · tier (petrare) 4 · race Unique, Beast · role Support · special

> Starmy of the Falling Light grew up alongside Ruby. Ruby took the name from the countless light novels she read. Ruby's Starmy absorbs starlight far more efficiently than an ordinary Starmy, keeping its magic reserves full. It often shines a light on her hands as she works, just as effectively as an ordinary lamp. Ruby and Starmy both enjoy that little exchange: one offering light, the other receiving it.

[← index](../README.md)

## Special Skill

### Falling Light — Special Skill

id `50075301` · JP 滅びゆく光 · internal (CN) 流光烬灭 · element Dark

*Special Skill*  
Fires starlight projectiles that deal Dark DMG to enemies and inflict "Incineration". "Incineration": Reduces the target's DEF.

> Releases all stored starlight, firing 6 starlight projectiles that deal {0} of ATK as Dark DMG per 1 projectile. Then fires 1 gleaming projectile that deals {1} of ATK as Dark DMG to enemies. Each starlight projectile that hits inflicts "Incineration" on the enemy. "Incineration": Reduces enemy DEF by {2} for 16s. Max 10 stacks.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 44.6%\|141.6%\|1.6% | 210 | 0 | 0 |
| 2 | 53.5%\|170%\|1.6% | 210 | 0 | 0 |
| 3 | 66.9%\|212.5%\|1.6% | 210 | 0 | 0 |
| 4 | 80.3%\|255%\|1.6% | 210 | 0 | 0 |
| 5 | 89.2%\|283.3%\|1.6% | 210 | 0 | 0 |

**Cooldown: Kibo 6 s / base 18 s / Kibo Arena 3 s / mounted 8 s · SP 100/100 · Duration (text): 16 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 6 s · CD: 18 s · Kibo vs. CD: 3 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 100 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `500753018` | `1#14160\|2#0\|7#10000` | `1#17000\|2#0\|7#10000` | `1#21250\|2#0\|7#10000` | `1#25500\|2#0\|7#10000` | `1#28330\|2#0\|7#10000` |
| `500753020` | `1#4460\|2#0\|7#10000` | `1#5350\|2#0\|7#10000` | `1#6690\|2#0\|7#10000` | `1#8030\|2#0\|7#10000` | `1#8920\|2#0\|7#10000` |
| `500753060` | `1#-160\|2#0\|7#10000` |  |  |  |  |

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

### Shadow Barrage — Skill

id `509001` · JP 暗影連射 · internal (CN) 暗影连射 · element Dark

*Skill*  
Fires 3 small shadow orbs at enemies, dealing Dark DMG.

> Fires 3 small shadow orbs at enemies, dealing {0} of ATK as Dark DMG on hit per 1 orb.

| Lv | values ({0}\|{1}\|…) | power | CD shown | SP shown |
|---|---|---|---|---|
| 1 | 7.3%\|0%\|0% | 10 | 0 | 0 |
| 2 | 8.7%\|0%\|0% | 10 | 0 | 0 |
| 3 | 10.9%\|0%\|0% | 10 | 0 | 0 |
| 4 | 13.1%\|0%\|0% | 10 | 0 | 0 |
| 5 | 14.6%\|0%\|0% | 10 | 0 | 0 |

**Cooldown: Kibo 1.5 s / base 3 s / Kibo Arena 4.5 s / mounted 3 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 1.5 s · CD: 3 s · Kibo vs. CD: 4.5 s · mount CD: 3 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 40.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 2

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| `50701353` | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Starmy of the Perishing Light — Co-op Attack

id `50075303` · JP 滅びゆく光のスターミィ · internal (CN) 烬灭星喵 · element Dark

*Co-op Attack*  
Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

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
| `500753053` | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

## Helper skills

### 宠物大招瞬移 — Blink (helper)

id `50011802` · internal (CN) 宠物大招瞬移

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

### Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal (CN) 爆裂火球 · element Fire Attribute

*Skill*  
Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown: Kibo 8 s / base 8 s / Kibo Arena 8 s / mounted 5 s · GCD 2 s**

**Logic** — logic type (6 = passive): 0 · Kibo CD (default): 8 s · CD: 8 s · Kibo vs. CD: 8 s · mount CD: 5 s · self CD: 2 s · GCD: 2 s · Kibo SP per attack: 110.0 · target type: 1 · lock range: 20.0 · skill tag: 13 · cast priority: 3

### Falling Light — Arena Special

id `50075304` · JP 滅びゆく光 · internal (CN) 流光烬灭 · element Dark

*Special Skill*  
Fires a barrage of starlight projectiles, dealing Dark DMG to enemies. Deals additional DMG based on the number of "Corrosion" stacks on the target. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second.

> Releases all stored starlight energy and fires starlight shots at enemies, dealing up to 542% of ATK as Dark DMG. If an enemy hit has "Corrosion", deals additional Dark DMG equal to 24% of ATK per 1 stack of "Corrosion". "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Cooldown: base 18 s / Kibo Arena 8.833 s / mounted 8 s · SP 100/460 · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 0 · CD: 18 s · Kibo vs. CD: 8.833 s · mount CD: 8 s · SP cost: 100 · Kibo SP max: 460 · target type: 1 · lock range: 20.0 · skill tag: 14 · cast priority: 99

**Element values** (valueParam `key#value`, values usually ×1/10000)

| element | Lv1 |
|---|---|
| `500753058` | `1#2500\|2#0\|7#10000` |
| `500753059` | `1#9200\|2#0\|7#10000` |
| `500753061` | `1#2400\|2#0\|7#500360317\|9#2400` |
| `500753062` | `1#2400\|2#0\|7#500360317\|9#2400` |

## Traits

### Starlight — Trait (fixed)

id `520181` · JP 星灯り · internal (CN) 星光

Gains 1 stack of "Starlight" every 20s (max 2 stacks). Each 1 stack of "Starlight" adds 6 starlight shots when using a Kibo Special Skill. After using the skill, removes all "Starlight" stacks.

> Gains 1 stack of "Starlight" every 20s (max 2 stacks). Each 1 stack of "Starlight" adds 6 starlight shots when using a Kibo Special Skill. After using the skill, removes all "Starlight" stacks.

**Cooldown: — (passive) · Duration (text): 20 s**

**Logic** — logic type (6 = passive): 6 · Kibo CD (default): 100000000 (never: passive placeholder) · CD: 200000000 (never: passive placeholder) · Kibo vs. CD: 200000000 (never: passive placeholder) · mount CD: 200000000 (never: passive placeholder) · GCD: 6 s · target type: 3 · lock range: 20.0 · skill tag: 21 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Starlight_520181.md)

### Trait — Arena Trait (fixed)

id `51020753` · JP 特性 · internal (CN) 星落

*Trait*  
Dealing DMG to an enemy has a chance to inflict "Corrosion". Continuously restores this Kibo's Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second.

> Dealing DMG to an enemy has a 30% chance to inflict "Corrosion". While off-field, restores 25 Energy to self every second. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the target's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Cooldown: — (passive) · Duration (text): 10 s**

**Logic** — logic type (6 = passive): 6 · GCD: 6 s · target type: 3 · lock range: 20.0 · validity condition: 3 · cast priority: 4

[trait page / other Kibo with it](../traits/Trait_51020753.md)

## Factors

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Fierce II](../factors/Fierce_II.md) (`532051`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
