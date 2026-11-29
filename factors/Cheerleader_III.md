# Cheerleader III

[← factors](README.md)

JP 応援上手・卓越 · id `532085` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Cheerleader III

id `532085` · JP 応援上手・卓越 · internal 啦啦队·卓越

After this Kibo uses its Kibo Special Skill, increases all allies' EX Power by 5% and EX CRIT Rate by 6% for 10s. Does not stack.

> After this Kibo uses its Kibo Special Skill, increases all allies' EX Power by 5% and EX CRIT Rate by 6% for 10s. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532085002` **ChangeProperty** — 全队超限强度提升5%，持续10秒，不可叠加。 · maxCount -1, combineType Cover, combineNumber 3, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `500/10000` | `1#500\|2#0` |

- `532085003` **ChangeProperty** — 全队超超限会心提升6%，持续10秒，不可叠加。 · maxCount -1, combineType Cover, combineNumber 3, attributeID MASTERY_INC, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `600` | `1#600\|2#0` |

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
