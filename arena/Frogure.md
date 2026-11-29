# Frogure — Kibo Arena

JP フログーレ · id `500369` · element Wind, Lightning · tier 4 · race Unique, Molt · role Support

[← Frogure](../kibo/Frogure.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Croaking Concert — Arena Special Skill

id `50036904` · JP ケロケロ演奏 · internal 呱乐演奏 · element Wind

Plays a tune that continuously restores HP and Energy to allied Kibo on the field.

> Plays music for 5s. Every 1s, restores HP to allied Kibo on the field equal to 2% of this Kibo's Max HP and restores 15 Energy. When the music ends, restores additional HP equal to 2% of this Kibo's Max HP and 30 Energy to allied Kibo on the field.

*11111111111111111111*

**Cooldown in the Kibo Arena:** 7.9 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500369009` **Damage** — 【擂台】专属1-恢复 · combineType Cover, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*200)/10000` | `1#200\|2#0\|7#10000` |

- `500369010` **Damage** — 【擂台】专属1-恢复-最终 · combineType Cover, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 104 `(self.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(self.MAXHP[0]*200)/10000` | `1#200\|2#0\|7#10000` |

- `500369011` **Sp** — 【擂台】专属1-增加能量 · combineType Cover, combineNumber 1, elementType SpElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#15\|2#0\|7#10000` |

- `500369012` **Sp** — 【擂台】专属1-增加能量-最终 · combineType Cover, combineNumber 1, elementType SpElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | none |  | `1#30\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020370` · JP 特性 · internal 演奏

Increases Wind and Lightning DMG of allied Kibo on the field. Continuously restores own Energy while off-field.

> Increases the Wind and Lightning DMG of allied Kibo on the field by 20% each. While off-field, restores 25 Energy to self every second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510203702` **ChangeProperty** — 【擂台】音霸蛙-特性提升风元素伤害 (提升15%) · maxCount -1, combineType Cover, combineNumber 1, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000` | `1#2000\|2#0\|7#10000` |

- `510203703` **ChangeProperty** — 【擂台】音霸蛙-特性提升雷元素伤害 (提升15%) · maxCount -1, combineType Cover, combineNumber 1, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000` | `1#2000\|2#0\|7#10000` |
