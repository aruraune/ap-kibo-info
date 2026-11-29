# Cooperative I

[← factors](README.md)

JP 協調・普通 · id `532074` · rarity 3 · type Damage Boost

Mutates into: [Cooperative II](Cooperative_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Cooperative I

id `532074` · JP 協調・普通 · internal 协调·普通

After this Kibo uses its Kibo Special Skill, increases all allies' EX DMG by 2% for 30s, up to 6%.

> After this Kibo uses its Kibo Special Skill, increases all allies' EX DMG by 2% for 30s, up to 6%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532074002` **ChangeProperty** — 使用特技后，全队超限伤害提高1%，最多提高3% · maxCount -1, combineType Overlying, combineNumber 3, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 30 s | `200/10000` | `1#200\|2#0` |

## Kibo that list it

- [Almaro](../kibo/Almaro.md) — innate factor pool
- [Cheeky](../kibo/Cheeky.md) — innate factor pool
- [Cheshabat](../kibo/Cheshabat.md) — innate factor pool
- [Drogeco](../kibo/Drogeco.md) — innate factor pool
- [Followg](../kibo/Followg.md) — innate factor pool
- [Frogremi](../kibo/Frogremi.md) — innate factor pool
- [Frogure](../kibo/Frogure.md) — innate factor pool
- [Grago](../kibo/Grago.md) — innate factor pool
- [Magmalos](../kibo/Magmalos.md) — innate factor pool
- [Piad](../kibo/Piad.md) — innate factor pool
- [Titterbat](../kibo/Titterbat.md) — innate factor pool
