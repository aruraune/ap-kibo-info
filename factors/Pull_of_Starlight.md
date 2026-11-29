# Pull of Starlight

[← factors](README.md)

JP 星灯りの引力 · id `536001` · rarity 5 · type Special Effects

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Pull of Starlight

id `536001` · JP 星灯りの引力 · internal 星光引力

After using a Kibo Special Skill, increases this Kibo's Energy recovery rate by 19% for 16s.

> After using a Kibo Special Skill, increases this Kibo's Energy recovery rate by 19% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `536001002` **ChangeProperty** — 回蓝效率提升19% · maxCount -1, combineType Cover, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 16 s | `1900` | `1#1900\|2#0` |

## Kibo that list it

- [Nebulion](../kibo/Nebulion.md) — innate factor pool
