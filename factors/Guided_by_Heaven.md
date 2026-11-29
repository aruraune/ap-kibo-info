# Guided by Heaven

[← factors](README.md)

JP 天の導き · id `536009` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Guided by Heaven

id `536009` · JP 天の導き · internal 应天而行

While a weather effect is active, increases this Kibo's ATK by 20%. This bonus ends when the weather effect ends.

> While a weather effect is active, increases this Kibo's ATK by 20%. This bonus ends when the weather effect ends.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `536009001` **ChangeProperty** — 气象掌控 (处于任何天气状态，攻击提高20%；) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 0 | `100/10000` | `1#100\|2#0` |

