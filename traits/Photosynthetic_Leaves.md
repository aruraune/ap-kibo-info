# Photosynthetic Leaves

[← traits](README.md)

## Photosynthetic Leaves

id `5101401` · JP 光合成の葉 · internal 光合叶片

Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

> Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510140101` **ChangeProperty** — 光合作用 (每秒提升0.25%的攻击，最高提高100%) · maxCount -1, combineType Overlying, combineNumber 40, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `60/10000` | `1#60\|2#0` |

- `510140103` **ChangeProperty** — 光合作用 (每秒提升0.25%的防御，最高100%) · maxCount -1, combineType Overlying, combineNumber 40, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `60/10000` | `1#60\|2#0` |

## Kibo with this trait

- [Seresha](../kibo/Seresha.md) — fixed trait
- [Tsulief](../kibo/Tsulief.md) — fixed trait
- [Tsumo](../kibo/Tsumo.md) — fixed trait
- [Tsurnefi](../kibo/Tsurnefi.md) — fixed trait
