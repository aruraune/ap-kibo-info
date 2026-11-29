# Luxurious Fur

[← traits](README.md)

## Luxurious Fur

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

## Kibo with this trait

- [Flattail](../kibo/Flattail.md) — fixed trait
- [Kronek](../kibo/Kronek.md) — fixed trait
- [Leafo](../kibo/Leafo.md) — fixed trait
- [Reidos](../kibo/Reidos.md) — fixed trait
