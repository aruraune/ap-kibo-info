# Reidos

JP レイドス · id `500751` · element Wood Attribute · tier 4 · race Unique, Beast · role Support

> "Reidos" is exceptionally rare among the deer. Plants sprout and flowers bloom wherever it steps. The deer often follow in its tracks, as if it were the guardian spirit of the forest. Reidos was the first visitor to Metsa's Garden of Evergreen. Curious about the Forest Elf who had come to the woods, it brought her branches in its mouth while she wondered how to care for the plants scattered across the land... Metsa never set out to tame Reidos. Even so, it always chooses to walk beside her, more like a guardian bestowed by the land and its wilds than an ordinary companion.

[← index](../README.md) · [Kibo Arena version](../arena/Reidos.md)

## Special Skill

### Forest Guardian's Blessing — Special Skill

id `50075101` · JP 森の守護者の祝福 · internal 森境祝福 · element Wood Attribute

Immediately removes damage-over-time effects from all allies and increases their Wood DMG. Also grants all allies 1 Wood Mark.

> Immediately removes damage-over-time effects from all allies and increases their Wood DMG by {0}, plus {1} for every 100 base EX Power this Kibo has, up to {2}, for 16s. Grants all allies 1 Wood Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 1.5% | 0.4% | 7.5% |
| 2 | 1.5% | 0.5% | 9% |
| 3 | 1.5% | 0.7% | 11.3% |
| 4 | 1.5% | 0.8% | 13.5% |
| 5 | 1.5% | 0.9% | 15% |

**Cooldown in battle:** 18 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500751006` **ChangeProperty** — 拉缇亚-木属性伤害提升 · combineType Cover, combineNumber 1, frequency 999, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `F_MIN(750,(source.MASTERY[4]*4000)/10000+150)` | `1#4000\|2#750\|7#10000\|8#150` |
  | 2 | 16 s | `F_MIN(900,(source.MASTERY[4]*5000)/10000+150)` | `1#5000\|2#900\|7#10000\|8#150` |
  | 3 | 16 s | `F_MIN(1130,(source.MASTERY[4]*6533)/10000+150)` | `1#6533\|2#1130\|7#10000\|8#150` |
  | 4 | 16 s | `F_MIN(1350,(source.MASTERY[4]*8000)/10000+150)` | `1#8000\|2#1350\|7#10000\|8#150` |
  | 5 | 16 s | `F_MIN(1500,(source.MASTERY[4]*9000)/10000+150)` | `1#9000\|2#1500\|7#10000\|8#150` |

## Skills

### Ring of Thorns — Skill

id `505083` · JP 茨の包囲 · internal 荆棘围猎 · element Wood Attribute

Fires 3 homing thorns that explode on hit and raise spikes from the ground, dealing Wood DMG and inflicting "Laceration". "Laceration": Deals continuous Non-elemental DMG to the target.

> Fires 3 homing thorns that track the target from different directions. They explode on hit and thrust up Rock Pillars, dealing {0} of ATK as Wood DMG to enemies and inflicting "Laceration" for 30s. "Laceration": Per 1 stack, the target takes {1} of the inflicter's ATK as Non-elemental DMG every second.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 28.4% | 2% | 0% |
| 2 | 34.1% | 2% | 0% |
| 3 | 42.6% | 2% | 0% |
| 4 | 51.1% | 2% | 0% |
| 5 | 56.8% | 2% | 0% |

**Cooldown in battle:** 17 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50508301` **Damage** — 【正式】多发根茎穿刺-伤害 (35%-木属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(2840*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2840\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(3410*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3410\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(4260*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#4260\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(5110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5110\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(5680*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5680\|2#0\|3#0\|7#10000` |

### Rapid-Fire Energy Shot — Skill

id `505135` · JP 連射エネルギー弾 · internal 连射能量弹 · element Wood Attribute

Fires 6 enhanced Energy Shots in succession. They slowly home in on enemies and deal Wood DMG.

> Fires 6 enhanced energy shots in succession. They slowly home in on enemies, dealing {0} of ATK as Wood DMG per 1 shot.

| Lv | {0} |
|---|---|
| 1 | 8.7% |
| 2 | 10.5% |
| 3 | 13.1% |
| 4 | 15.7% |
| 5 | 17.5% |

**Cooldown in battle:** 10 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50513501` **Damage** — 【正式】连发能量球-伤害 (20%-木属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 4 `source.ATK[0]*A/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `source.ATK[0]*870/10000` | `1#870\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `source.ATK[0]*1050/10000` | `1#1050\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `source.ATK[0]*1310/10000` | `1#1310\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `source.ATK[0]*1570/10000` | `1#1570\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `source.ATK[0]*1750/10000` | `1#1750\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Reidos's Strike — Co-op Attack

id `50075104` · JP レイドスの一撃 · internal 莱朵斯之击 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500751000` **Damage** — 【正式】宠物森境鹿合击技能（击破break）伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(25110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#25110\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(35160*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#35160\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(45200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#45200\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(55250*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#55250\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(65290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#65290\|2#0\|7#10000` |

## World / fixed-slot skills

### 木-解密技能 — world skill: Attack

id `505101` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

Wood Puzzle Skill

> Wood Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-木 — world skill: Mining

id `700107`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-木 — world skill: Swift Step

id `700207`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-木 — slot 506

id `700307`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50075103`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Luxurious Fur — Trait

id `5101111` · JP 豪奢な毛皮 · internal 华贵皮毛

Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

> Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510111102` **ChangeProperty** — 爆伤提升15% · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 15 s | `650` | `1#650\|2#0` |

- `510111103` **ChangeProperty** — 🇰超限会心提升15% · maxCount -1, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 15 s | `650` | `1#650\|2#0` |

[other Kibo with this trait](../traits/Luxurious_Fur.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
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
- Recommended: [Gentle I](../factors/Gentle_I_533082.md) (`533082`)
- Recommended: [Gentle II](../factors/Gentle_II_533083.md) (`533083`)
- Recommended: [Gentle III](../factors/Gentle_III_533084.md) (`533084`)
- Recommended: [Vigorous I](../factors/Vigorous_I.md) (`533085`)
- Recommended: [Vigorous II](../factors/Vigorous_II.md) (`533086`)
- Recommended: [Vigorous III](../factors/Vigorous_III.md) (`533087`)
