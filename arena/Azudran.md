# Azudran — Kibo Arena

JP アズドラーン · id `500026` · element Water Attribute, Wood Attribute · tier 6 · race Special Lifeforms · role One Hit

[← Azudran](../kibo/Azudran.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Torrent of the Azure Spirit — Arena Special Skill

id `50002618` · JP 碧霊の奔流 · internal 碧灵激流 · element Water Attribute

Attacks enemies for Water DMG and increases their Water DMG Taken. This Kibo Special Skill deals more DMG while this Kibo's HP is high.

> Fires 2 jets of water in succession, dealing up to 588% of ATK as Water DMG to enemies hit and increasing the Water DMG they take by 10% for 6s. While above 80% HP, this Kibo Special Skill deals 20% more DMG.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500026060` **ChangeProperty** — 【擂台】水龙激流-水元素抗性下降2 (39%，持续16秒) · combineType Cover, attributeID WATER_DEFENSE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 6 s | `-1000` | `1#-1000\|2#0\|7#10000` |

- `500026061` **Damage** — 【擂台】水龙激流-伤害-击飞 (27.41) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*33950)/10000` | `1#33950\|2#0\|7#10000` |

- `500026062` **Damage** — 【擂台】水龙激流-伤害-远击飞 (27.41) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*29400)/10000` | `1#29400\|2#0\|7#10000` |

- `500026064` **ChangeProperty** — 【擂台】生命高于75%时，伤害增幅57% · combineType Coexist, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 3 s | `2000` | `1#2000\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020026` · JP 特性 · internal 碧羽

When dealing DMG while "Soaked" is active, consumes "Soaked" to create 1 water tornado at its location, dealing Water DMG to enemies. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

> When dealing DMG while "Soaked", consumes "Soaked" to create a water tornado at its location that moves toward the target. Deals Water DMG equal to 50% of ATK to enemies every 1s. Can trigger up to 1 time every 4s. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200262` **Damage** — 【擂台】碧羽灵龙-特性-水龙卷伤害 (5.3) · combineType Coexist, combineNumber -1, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 101 `(self.ATK[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.ATK[0]*1000)/10000` | `1#1000\|2#0\|7#10000` |
