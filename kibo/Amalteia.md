# Amalteia

JP アマルテイア · id `500364` · element Water Attribute, Light · tier 8 · race Unique, Beast · role Support

> A mysterious Kibo said to have brought the Spring of Blessings to Fleece. Once the city-state had grown strong enough to weather its own storms, Amalteia quietly disappeared. The residents still believe that somewhere, kindhearted Amalteia watches over Fleece.

[← index](../README.md) · [Kibo Arena version](../arena/Amalteia.md)

## Special Skill

### Radiant Nectar — Special Skill

id `50036401` · JP 輝光の甘露 · internal 辉光甘泉 · element Water Attribute

Increases Water and Light DMG dealt by all allies and restores their HP.

> Lets out a clear cry, increasing all allies' Water and Light DMG by {0} for 16s. Adds {1} to the bonus for every 1000 base Max HP this Kibo has, up to {2}. Also restores HP to all allies equal to {3} of this Kibo's Max HP.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 2.7% | 0.3% | 13.5% | 3.5% |
| 2 | 2.7% | 0.4% | 16.2% | 4.2% |
| 3 | 2.7% | 0.5% | 20.3% | 5.3% |
| 4 | 2.7% | 0.6% | 24.3% | 6.3% |
| 5 | 2.7% | 0.7% | 27% | 7% |

**Cooldown in battle:** 18 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500364011` **ChangeProperty** — 【正式】水增伤增加 (生命上限%+C) · combineType Cover, combineNumber -1, attributeID WATER_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 2063 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `F_MIN(1350,(source.MAXHP[4]*309)/10000+270)` | `1#309\|2#1350\|7#10000\|8#270` |
  | 2 | -0.001 s | `F_MIN(1620,(source.MAXHP[4]*386)/10000+270)` | `1#386\|2#1620\|7#10000\|8#270` |
  | 3 | -0.001 s | `F_MIN(2030,(source.MAXHP[4]*503)/10000+270)` | `1#503\|2#2030\|7#10000\|8#270` |
  | 4 | -0.001 s | `F_MIN(2430,(source.MAXHP[4]*617)/10000+270)` | `1#617\|2#2430\|7#10000\|8#270` |
  | 5 | -0.001 s | `F_MIN(2700,(source.MAXHP[4]*694)/10000+270)` | `1#694\|2#2700\|7#10000\|8#270` |

- `500364015` **ChangeProperty** — 【正式】光增伤增加 (生命上限%+C) · combineType Cover, combineNumber -1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 2063 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `F_MIN(1350,(source.MAXHP[4]*309)/10000+270)` | `1#309\|2#1350\|7#10000\|8#270` |
  | 2 | -0.001 s | `F_MIN(1620,(source.MAXHP[4]*386)/10000+270)` | `1#386\|2#1620\|7#10000\|8#270` |
  | 3 | -0.001 s | `F_MIN(2030,(source.MAXHP[4]*503)/10000+270)` | `1#503\|2#2030\|7#10000\|8#270` |
  | 4 | -0.001 s | `F_MIN(2430,(source.MAXHP[4]*617)/10000+270)` | `1#617\|2#2430\|7#10000\|8#270` |
  | 5 | -0.001 s | `F_MIN(2700,(source.MAXHP[4]*694)/10000+270)` | `1#694\|2#2700\|7#10000\|8#270` |

- `500364016` **Damage** — 【正式】治疗 (生命上限%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*350)/10000` | `1#350\|2#0\|8#1\|9#1` |
  | 2 | none | `10000/10000` | `(self.MAXHP[0]*420)/10000` | `1#420\|2#0\|8#1\|9#1` |
  | 3 | none | `10000/10000` | `(self.MAXHP[0]*530)/10000` | `1#530\|2#0\|8#1\|9#1` |
  | 4 | none | `10000/10000` | `(self.MAXHP[0]*630)/10000` | `1#630\|2#0\|8#1\|9#1` |
  | 5 | none | `10000/10000` | `(self.MAXHP[0]*700)/10000` | `1#700\|2#0\|8#1\|9#1` |

## Skills

### Water Jet Blast — Skill

id `502051` · JP 水流激射 · internal 激射水流 · element Water Attribute

Fires a powerful jet of water ahead, dealing Water DMG.

> Fires a powerful jet of water ahead, dealing {0} of ATK as Water DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50205101` **Damage** — 【正式】水流L1-激光伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*(2190*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2190\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*(2620*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#2620\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*(3280*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3280\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*(3930*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#3930\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*(4370*(10000+IF(source.HERO_GRADE>=1,0,0)+IF(source.HERO_GRADE>=2,0,0)+IF(source.HERO_GRADE>=4,0,0)+IF(source.HERO_GRADE>=6,0,0))/10000))/10000` | `1#4370\|2#0\|3#0\|7#10000` |

### Water Pillar Chain — Skill

id `502074` · JP 水柱連環 · internal 连环水柱 · element Water Attribute

Repeatedly raises Water Pillars near enemies for a short time, dealing Water DMG.

> For a short time, repeatedly raises Water Pillars at random points near enemies, dealing {0} of ATK as Water DMG per 1 pillar.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 40.8% | 0% | 0% |
| 2 | 48.9% | 0% | 0% |
| 3 | 61.2% | 0% | 0% |
| 4 | 73.4% | 0% | 0% |
| 5 | 81.6% | 0% | 0% |

**Cooldown in battle:** 26 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `50207401` **Damage** — 【正式】水柱L4-水柱伤害 (35%) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*4080)/10000` | `1#4080\|2#0\|3#0\|7#10000` |
  | 2 | none | `10000/10000` | `(self.ATK[0]*4890)/10000` | `1#4890\|2#0\|3#0\|7#10000` |
  | 3 | none | `10000/10000` | `(self.ATK[0]*6120)/10000` | `1#6120\|2#0\|3#0\|7#10000` |
  | 4 | none | `10000/10000` | `(self.ATK[0]*7340)/10000` | `1#7340\|2#0\|3#0\|7#10000` |
  | 5 | none | `10000/10000` | `(self.ATK[0]*8160)/10000` | `1#8160\|2#0\|3#0\|7#10000` |

## Co-op Attack

### Radiant Torrent — Co-op Attack

id `50036404` · JP 輝光の奔流 · internal 辉光急流 · element Water Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Fires a Water Pillar at enemies, dealing {0} of ATK as Water DMG and heavy damage to their Posture Gauges.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500364041` **Damage** — 合击伤害 · combineType Cover, combineNumber -1, elementType DamageElement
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

### Water - Puzzle Skill — world skill: Attack

id `502101` · JP 水 - 謎解きスキル · internal 水-解密技能 · element Water Attribute

Water Element Puzzle Skill

> Water Element Puzzle Skill

**Cooldown in battle:** 4.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-水 — world skill: Mining

id `700102`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-水 — world skill: Swift Step

id `700202`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-水 — slot 506

id `700302`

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

id `50036403`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Ancient Bloodline — Trait

id `5101602` · JP 太古の血脈 · internal 远古血脉

All allies become immune to "Laceration" and "Poison".

> All allies become immune to "Laceration" and "Poison".

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510160201` **Immune** — 远古血脉 (全队免疫流血、中毒效果。) · maxCount -1, combineType Cover, elementType ImmuneElement
  - duration ms: formula 5 `A`

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | -0.001 s |  | `1#-1\|2#0` |

[other Kibo with this trait](../traits/Ancient_Bloodline.md)

### Heavy Wave — Trait

id `5101607` · JP 重波 · internal 层浪

Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

> Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510160702` **ChangeProperty** — 全队水属性的队友伤害提升 (0.7%，最高7%) · maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 5 s | `70` | `1#70\|2#0` |

- `510160703` **ChangeProperty** — 全队光属性的队友伤害提升 (0.7%，最高7%) · maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 5 s | `70` | `1#70\|2#0` |

[other Kibo with this trait](../traits/Heavy_Wave.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Friend of Nature](../factors/Friend_of_Nature.md) (`536010`)
- Recommended: [Gentle I](../factors/Gentle_I.md) (`533046`)
- Recommended: [Gentle II](../factors/Gentle_II.md) (`533047`)
- Recommended: [Gentle III](../factors/Gentle_III.md) (`533048`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
