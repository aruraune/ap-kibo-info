# Tushan Xiaoyu

JP 塗山小玉 · id `500640` · element Wind, Light · tier 0 · race Unique, Beast · role Support

> A Kibo shrouded in mystery. No information is available yet.

[← index](../README.md) · [Kibo Arena version](../arena/Tushan_Xiaoyu.md)

## Special Skill

### Silkbloom Bondfire — Special Skill

id `50061001` · JP 綺芳縁火 · internal 绮芳缘火 · element Fire Attribute

Gathers flames and attacks enemies for Fire DMG. Grants all allies "Bond" and 1 Fire Mark. "Bond": Increases Fire DMG dealt. "Interwoven Bonds": Gained when "Bond" reaches 9 stacks. Further increases Fire DMG dealt.

> Gathers 3 flames to attack enemies, dealing {0} of ATK as Fire DMG per 1 flame to enemies hit. Grants all allies 1 Fire Mark and 3 stacks of "Bond". If "Interwoven Bonds" is already active, fires 2 additional spirit fox flames and 1 enhanced spirit fox flame, dealing {1} of base ATK as Fire DMG per 1 flame to enemies in the area. "Bond": Increases Fire DMG dealt by {2} per 1 stack, plus {3} for every 100 base EX Power of the inflicting Kibo, up to {4}, for 16s. "Interwoven Bonds": Gained at 9 stacks of "Bond". Increases Fire DMG dealt by an additional {5}.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} |
|---|---|---|---|---|---|---|
| 1 | 278.3% | 579.9% | 0.3% | 0.2% | 3% | 5% |
| 2 | 334% | 695.9% | 0.3% | 0.2% | 3% | 5% |
| 3 | 417.5% | 869.8% | 0.3% | 0.2% | 3% | 5% |
| 4 | 501% | 1043.8% | 0.3% | 0.2% | 3% | 5% |
| 5 | 556.7% | 1159.8% | 0.3% | 0.2% | 3% | 5% |

**Cooldown in battle:** 18 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500610002` **Damage** — 【正式】绯红灵焰-子弹伤害 (35%-火属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*27830)/10000` | `1#27830\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*33400)/10000` | `1#33400\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*41750)/10000` | `1#41750\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*50100)/10000` | `1#50100\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*55670)/10000` | `1#55670\|2#0\|7#10000` |

- `500610003` **Damage** — 【正式】绯红灵焰-强化子弹爆炸伤害 (35%-火属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*57990)/10000` | `1#57990\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*69590)/10000` | `1#69590\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*86980)/10000` | `1#86980\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*104380)/10000` | `1#104380\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*115980)/10000` | `1#115980\|2#0\|7#10000` |

## Skills

### Blazing Shot — Skill

id `501003` · JP 烈火弾 · internal 烈焰弹 · element Fire Attribute

Launches a blazing Fireball at enemies, dealing Fire DMG.

> Fires 1 blazing Fireball at enemies, dealing {0} of ATK as Fire DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 87.4% | 0% | 0% |
| 2 | 104.9% | 0% | 0% |
| 3 | 131.1% | 0% | 0% |
| 4 | 157.3% | 0% | 0% |
| 5 | 174.8% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50701314` **Damage** — 【正式】烈焰弹-伤害 (70%-火属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*8740)/10000` | `1#8740\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*10490)/10000` | `1#10490\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*13110)/10000` | `1#13110\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*15730)/10000` | `1#15730\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*17480)/10000` | `1#17480\|2#0\|3#0\|7#10000` |

### Windblade Flurry — Skill

id `504005` · JP 風刃連撃 · internal 连续风刃 · element Wind

Fires a series of wind blades at the target, dealing Wind DMG.

> Fires 6 Wind Blades at the target in succession, dealing {0} of ATK as Wind DMG per 1 blade that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 29.1% | 0% | 0% |
| 2 | 35% | 0% | 0% |
| 3 | 43.7% | 0% | 0% |
| 4 | 52.4% | 0% | 0% |
| 5 | 58.3% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50701306` **Damage** — 【正式】连续风刃-伤害 (17%-风属性-魔法) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(2910*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2910\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(3500*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3500\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(4370*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#4370\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(5240*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5240\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(5830*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5830\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Silkbloom Spiritfox's Strike — Co-op Attack

id `50061004` · JP 綺華の霊狐の打撃 · internal 灵狐击打 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500610001` **Damage** — 【正式】琦华灵狐合击技能（击破break）伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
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

### 风-解密技能 — world skill: Attack

id `504101` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-风 — world skill: Mining

id `700103`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-风 — world skill: Swift Step

id `700203`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-风 — slot 506

id `700303`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 光-解密技能 — slot 507

id `508101` · element Light

*No in-game name or description: the game has no player text for this skill.*

Light Puzzle Skill

> Light Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡-沟通-光 — slot 508

id `700108`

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

id `50061003`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Interwoven Bonds — Trait

id `520174` · JP 繋がる縁 · internal 结缘

Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

> Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `520174002` **ChangeProperty** — 结缘-【缘】效果-火属性伤害提升 (0.3%+（每100自身调谐强度+0.18%），不超过3%) · combineType Overlying, combineNumber 9, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `F_MIN(300,(source.MASTERY[4]*1800)/10000+30)` | `1#1800\|2#300\|7#10000\|8#30` |

- `520174003` **ChangeProperty** — 结缘-【缘结成！】效果-火属性伤害提升 (5%) · maxCount -1, combineType Overlying, combineNumber 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `500` | `1#500\|2#0\|7#10000\|8#500` |

[other Kibo with this trait](../traits/Interwoven_Bonds_520174.md)

### 锁血 — Trait

id `500111`

*No in-game name or description: the game has no player text for this skill.*

[other Kibo with this trait](../traits/锁血.md)
