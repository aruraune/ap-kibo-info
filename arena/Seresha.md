# Seresha — Kibo Arena

JP セレーシャ · id `500537` · element Wood Attribute, Light · tier 8 · race Fantasy, Spirit · role Healing

[← Seresha](../kibo/Seresha.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Bountiful Field — Arena Special Skill

id `50053705` · JP 豊穣領域 · internal 丰收领域 · element Light

Creates a field of abundance, continuously restoring HP to allied Kibo inside and increasing their Wood and Light DMG.

> Creates a field of abundance for 8s. Every 1s, restores 2% of each allied Kibo's Max HP to that Kibo while inside. Increases the Wood and Light DMG dealt by allied Kibo inside by 20% each.

**Cooldown in the Kibo Arena:** 13.8 s

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500537011` **Damage** — 【擂台】丰收女神-领域治疗 · combineType Block, elementType DamageElement
  - function_1: formula 1 `G/10000`
  - function_2: formula 108 `(target.MAXHP[0]*A)/10000`

  | Lv | duration | function_1 | function_2 | valueParam |
  |---|---|---|---|---|
  | 1 | none | `10000/10000` | `(target.MAXHP[0]*200)/10000` | `1#200\|2#0` |

- `500537012` **ChangeProperty** — 【擂台】丰收女神-领域-木伤增加 · maxCount 999999, combineType Block, combineNumber 1, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000` | `1#2000\|2#0` |

- `500537013` **ChangeProperty** — 【擂台】丰收女神-领域-光伤增加 · maxCount 999999, combineType Block, combineNumber 1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000` | `1#2000\|2#0` |

## Trait — Arena Trait

id `51020537` · JP 特性 · internal 丰饶

Increases this Kibo's Healing Bonus and reduces this Kibo's Max HP. Continuously restores this Kibo's Energy while off-field.

> Increases own Healing Bonus by 30% and reduces Max HP by 10%. While off-field, restores 25 own Energy per second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510205371` **ChangeProperty** — 【擂台】柯瑞夏-被动-生命值下降 (10%) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-1000/10000` | `1#-1000\|2#0` |

- `510205372` **ChangeProperty** — 【擂台】柯瑞夏-被动-治疗效果上升 (42%) · combineType Cover, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `3000` | `1#3000\|2#0` |
