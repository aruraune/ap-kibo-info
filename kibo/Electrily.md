# Electrily

JP エレキリー · id `500069` · element Lightning, Light · tier 6 · race Unique, Molt · role Attack

> An unusual Kibo resembling a praying mantis, though its body is built more like a machine. So little was known about it that it was once thought to be a relic of the Dragonkin civilization. Later research showed that it simply uses inorganic metal in place of the structures other Kibo use for mimicry. Why it evolved this way remains a mystery.

[← index](../README.md) · [Kibo Arena version](../arena/Electrily.md)

## Special Skill

### Playful Spin — Special Skill

id `50006901` · JP 無邪気な回旋 · internal 稚气回旋 · element Lightning

Deals Lightning DMG to enemies and increases its Lightning partner's EX CRIT Rate.

> Spins, dealing up to {0} of ATK as Lightning DMG to nearby enemies. Also increases the Lightning partner's base EX CRIT Rate by {1} for 16s. The bonus rises by {2} per 100 of this Kibo's EX Power, up to {3}.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 1830.3% | 1.5% | 0.5% | 9% |
| 2 | 2196.5% | 1.5% | 0.6% | 10.8% |
| 3 | 2745.7% | 1.5% | 0.8% | 13.5% |
| 4 | 3294.8% | 1.5% | 1% | 16.2% |
| 5 | 3660.6% | 1.5% | 1.1% | 18% |

**Cooldown in battle:** 24 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500069001` **Damage** — 【正式】旋转挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*32030)/10000` | `1#32030\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*38440)/10000` | `1#38440\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*48050)/10000` | `1#48050\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*57660)/10000` | `1#57660\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*64060)/10000` | `1#64060\|2#0\|7#10000` |

- `500069005` **Damage** — 【正式】旋转挥砍伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*54910)/10000` | `1#54910\|2#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*65890)/10000` | `1#65890\|2#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*82370)/10000` | `1#82370\|2#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*98840)/10000` | `1#98840\|2#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*109820)/10000` | `1#109820\|2#0\|7#10000` |

- `500069006` **ChangeProperty** — 【正式】提升攻击力 · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `600/10000` | `1#600\|2#0\|7#10000` |
  | 2 | 16 s | `600/10000` | `1#600\|2#0\|7#10000` |
  | 3 | 16 s | `600/10000` | `1#600\|2#0\|7#10000` |
  | 4 | 16 s | `600/10000` | `1#600\|2#0\|7#10000` |
  | 5 | 16 s | `600/10000` | `1#600\|2#0\|7#10000` |

- `500069012` **ChangeProperty** — 【正式】提升雷属性角色超限会心率-属性变更 · combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `F_MIN(900,(source.MASTERY[4]*5000)/10000+150)` | `1#5000\|2#900\|7#10000\|8#150` |
  | 2 | 16 s | `F_MIN(1080,(source.MASTERY[4]*6200)/10000+150)` | `1#6200\|2#1080\|7#10000\|8#150` |
  | 3 | 16 s | `F_MIN(1350,(source.MASTERY[4]*8000)/10000+150)` | `1#8000\|2#1350\|7#10000\|8#150` |
  | 4 | 16 s | `F_MIN(1620,(source.MASTERY[4]*9800)/10000+150)` | `1#9800\|2#1620\|7#10000\|8#150` |
  | 5 | 16 s | `F_MIN(1800,(source.MASTERY[4]*11000)/10000+150)` | `1#11000\|2#1800\|7#10000\|8#150` |

## Skills

### Lightning Spear — Skill

id `507051` · JP 雷槍 · internal 雷矛 · element Lightning

Throws 1 lightning spear at the enemy, dealing Lightning DMG on hit and sticking in the ground. The spear explodes, dealing Lightning DMG to enemies in the area and inflicting "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks, interrupting the target's actions.

> Throws 1 lightning spear at the enemy, dealing up to {0} of ATK as Lightning DMG on hit. The spear embeds in the ground, then explodes after a delay, dealing {1} of ATK as Lightning DMG to enemies in the area and inflicting 3 stacks of "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks. Interrupts the target's actions every 3s for 9s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 13.2% | 8.7% |
| 2 | 15.8% | 10.5% |
| 3 | 19.6% | 13.2% |
| 4 | 23.6% | 15.6% |
| 5 | 26.2% | 17.4% |

**Cooldown in battle:** 4 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50705101` **Damage** — 【正式】雷矛-落矛伤害 (5%) · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(660*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#660\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(790*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#790\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(980*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#980\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(1180*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1180\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(1310*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#1310\|2#0\|3#0\|7#10000` |

- `50705102` **Damage** — 【正式】雷矛-爆炸伤害 (6%) · combineType Cover, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(290*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#290\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(350*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#350\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(440*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#440\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(520*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#520\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(580*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#580\|2#0\|3#0\|7#10000` |

### Explosive Lightning Shot — Skill

id `507012` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Thunder Ball. It explodes on hitting an enemy, dealing Lightning DMG to enemies within the blast.

> Fires 1 Lightning Orb. It explodes on hit, dealing up to {0} of ATK as Lightning DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 63% | 0% | 0% |
| 3 | 78.6% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.8% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50701202` **Damage** — 【正式】雷爆弹-伤害 (15%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(2620*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2620\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(3150*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3150\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(3930*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3930\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(4720*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#4720\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(5240*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#5240\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Electrily's Charge — Co-op Attack

id `50006903` · JP エレキリーの突撃 · internal 导电冲击 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Lightning DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500069000` **Damage** — 【正式】合击技能（击破break）伤害 (10%) · combineType Coexist, combineNumber -1, elementType DamageElement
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

### 雷-解密技能 — world skill: Attack

id `507101` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-雷 — world skill: Mining

id `700105`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-雷 — world skill: Swift Step

id `700205`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-雷 — slot 506

id `700305`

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

id `50006902`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Conductive Body — Trait

id `5101303` · JP 導電体 · internal 导电体

Increases Lightning DMG dealt by Lightning allies by 14%.

> Increases Lightning DMG dealt by Lightning allies by 14%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510130301` **ChangeProperty** — 导电体 (队伍中所有雷属性角色和奇波的雷属性伤害增加13%。) · maxCount -1, combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1400` | `1#1400\|2#0` |

[other Kibo with this trait](../traits/Conductive_Body.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Herald of Thunder](../factors/Herald_of_Thunder.md) (`536016`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
