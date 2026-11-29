# Wind Pressure

[← traits](README.md)

## Wind Pressure

id `5101322` · JP 風圧 · internal 风压

After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

> After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510132202` **ChangeProperty** — 自身及搭档获得风属性伤害提升小，持续8秒； · maxCount -1, combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `900` | `1#900\|2#0` |

## Kibo with this trait

- [Heidi](../kibo/Heidi.md) — fixed trait
- [Mokyun](../kibo/Mokyun.md) — fixed trait
- [Wingriff](../kibo/Wingriff.md) — fixed trait
