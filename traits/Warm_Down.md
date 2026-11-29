# Warm Down

[← traits](README.md)

## Warm Down

id `5101213` · JP 温かい綿毛 · internal 温暖绒毛

Increases DMG dealt by its Kibo Skills by 80%.

> Increases DMG dealt by its Kibo Skills by 80%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510121301` **ChangeProperty** — 凝光绒羽 (奇波技能（非特技）伤害提高50%。) · maxCount -1, combineType Cover, frequency 999999, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `8000` | `1#8000\|2#0` |

## Kibo with this trait

- [Ballmou](../kibo/Ballmou.md) — fixed trait
- [Flufous](../kibo/Flufous.md) — fixed trait
- [Frau](../kibo/Frau.md) — fixed trait
- [Velvet](../kibo/Velvet.md) — fixed trait
