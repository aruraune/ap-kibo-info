# Graintarg

JP グレイターグ · id `500421` · element Wood Attribute, Earth · tier 5 · race Unique, Scale · role Healing

> Once quick and lively, Graintarg is now much more laid-back. It's often seen lounging beside its pile of grain, calmly waiting for Grainy and Grenard to bring tribute. Its chest scales are covered with carefully selected plump grains. Grainy and Grenard often marvel at the collection, and every time, Graintarg puffs out its chest, looking terribly pleased with itself.

[← index](../README.md) · [Kibo Arena version](../arena/Graintarg.md)

## Special Skill

### Sowing Season — Special Skill

id `50042101` · JP 種まきの季節 · internal 播种季节 · element Wood Attribute

Releases 5 unripe wheat seeds. When an ally picks one up, it restores Energy and HP to that ally. The seeds ripen after 5s, restoring more when picked up.

> Releases 5 unripe wheat seeds. Picking one up restores {0} Energy and HP equal to {1} of this Kibo's Max HP to the ally. The seeds ripen after 5s. Picking up a ripe seed restores {2} Energy and HP equal to {3} of this Kibo's Max HP.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 1% | 0.7% | 2% | 0.9% |
| 2 | 1.2% | 0.9% | 2.4% | 1.1% |
| 3 | 1.5% | 1.1% | 3% | 1.4% |
| 4 | 1.8% | 1.3% | 3.6% | 1.7% |
| 5 | 2% | 1.4% | 4% | 1.9% |

**Cooldown in battle:** 30 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500421000` **Sp** — 粒粒大王-增加能量 · combineType Cover, combineNumber 1, elementType SpElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#10000\|2#0` |
  | 2 | none |  | `1#12000\|2#0` |
  | 3 | none |  | `1#15000\|2#0` |
  | 4 | none |  | `1#18000\|2#0` |
  | 5 | none |  | `1#20000\|2#0` |

- `500421001` **Damage** — 粒粒大王-回复生命 (百分比固定回血) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*70)/10000` | `1#70\|2#0` |
  | 2 | none | `10000/10000` | `(self.MAXHP[0]*90)/10000` | `1#90\|2#0` |
  | 3 | none | `10000/10000` | `(self.MAXHP[0]*110)/10000` | `1#110\|2#0` |
  | 4 | none | `10000/10000` | `(self.MAXHP[0]*130)/10000` | `1#130\|2#0` |
  | 5 | none | `10000/10000` | `(self.MAXHP[0]*140)/10000` | `1#140\|2#0` |

- `500421002` **Sp** — 粒粒大王-增加能量（成熟） · combineType Cover, combineNumber 1, elementType SpElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#20000\|2#0` |
  | 2 | none |  | `1#24000\|2#0` |
  | 3 | none |  | `1#30000\|2#0` |
  | 4 | none |  | `1#36000\|2#0` |
  | 5 | none |  | `1#40000\|2#0` |

- `500421003` **Damage** — 粒粒大王-回复生命（成熟） (百分比固定回血) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*90)/10000` | `1#90\|2#0` |
  | 2 | none | `10000/10000` | `(self.MAXHP[0]*110)/10000` | `1#110\|2#0` |
  | 3 | none | `10000/10000` | `(self.MAXHP[0]*140)/10000` | `1#140\|2#0` |
  | 4 | none | `10000/10000` | `(self.MAXHP[0]*170)/10000` | `1#170\|2#0` |
  | 5 | none | `10000/10000` | `(self.MAXHP[0]*190)/10000` | `1#190\|2#0` |

## Skills

### Seed Rain — Skill

id `505032` · JP 種の弾雨 · internal 种子倾泻 · element Wood Attribute

Rapidly fires seeds in a cone ahead, dealing Wood DMG to enemies.

> Rapidly fires seeds across a cone ahead, dealing up to {0} of ATK as Wood DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 84.8% |
| 2 | 102.4% |
| 3 | 128% |
| 4 | 153.6% |
| 5 | 171.2% |

**Cooldown in battle:** 17 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50503202` **Damage** — 【正式】种子机关枪-伤害12.5% (-木属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(530*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#530\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(640*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#640\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(800*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#800\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(960*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#960\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(1070*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1070\|2#0\|3#0\|7#10000` |

### Rockfall Rain — Skill

id `506022` · JP 落石の雨 · internal 落石雨 · element Earth

Summons 3 falling rocks above the target location, dealing Earth DMG to enemies.

> Summons 3 falling rocks above the target location, dealing {0} of ATK as Earth DMG to enemies in the area per 1 rock.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17.5% | 0% | 0% |
| 2 | 21% | 0% | 0% |
| 3 | 26.2% | 0% | 0% |
| 4 | 31.5% | 0% | 0% |
| 5 | 35% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50602201` **Damage** — 【正式】落石L2-伤害 (35%-地属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(1750*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1750\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(2100*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2100\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(2620*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2620\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(3150*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3150\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(3500*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3500\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Graintarg's Heavy Strike — Co-op Attack

id `50042103` · JP グレイターグの重撃 · internal 大王重击 · element Wood Attribute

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

- `500421004` **Damage** — 【正式】专属—粒粒大王击破 (20%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(25110*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#25110\|2#0` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(35160*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#35160\|2#0` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(45200*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#45200\|2#0` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(55250*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#55250\|2#0` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(65290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#65290\|2#0` |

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

### 地-解密技能 — slot 507

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡-沟通-地 — slot 508

id `700104`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 粒粒大王-宠物大招瞬移 — helper (blink)

id `50042102`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Inspiring Grain — Trait

id `5101405` · JP 鼓舞の穀粒 · internal 振奋谷粒

When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

> When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510140502` **ChangeProperty** — 并获得暴击提升10%，持续5秒； · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 5 s | `400` | `1#400\|2#0` |

- `510140503` **Damage** — 搭档及自身恢复25%最大生命值 · maxCount -1, combineType Coexist, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*1500)/10000` | `1#1500\|2#0` |

[other Kibo with this trait](../traits/Inspiring_Grain.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Full of Energy](../factors/Full_of_Energy.md) (`533803`)
- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Persistent I](../factors/Persistent_I.md) (`532092`)
- Innate factor pool: [Persistent II](../factors/Persistent_II.md) (`532093`)
- Innate factor pool: [Persistent III](../factors/Persistent_III.md) (`532094`)
- Innate factor pool: [Indomitable I](../factors/Indomitable_I.md) (`532095`)
- Innate factor pool: [Indomitable II](../factors/Indomitable_II.md) (`532096`)
- Innate factor pool: [Indomitable III](../factors/Indomitable_III.md) (`532097`)
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
