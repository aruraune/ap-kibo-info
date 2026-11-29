# Jovial II

[← factors](README.md)

JP 愉快・優良 · id `532045` · rarity 4 · type Damage Boost

Mutates into: [Jovial III](Jovial_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Jovial II

id `532045` · JP 愉快・優良 · internal 愉快·优良

When an enemy becomes Broken, increases this Kibo's EX DMG by 75%.

> When an enemy becomes Broken, increases this Kibo's EX DMG by 75%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532045001` **ChangeProperty** — 攻-破界Ⅱ (目标处于break时，超限伤害提高20%) · maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `7500/10000` | `1#7500\|2#0` |

## Kibo that list it

- [Breios](../kibo/Breios.md) — innate factor pool
- [Flamme](../kibo/Flamme.md) — innate factor pool
- [Flyly](../kibo/Flyly.md) — innate factor pool
- [Harcha](../kibo/Harcha.md) — innate factor pool
- [Igneep](../kibo/Igneep.md) — innate factor pool
- [Pyonru](../kibo/Pyonru.md) — innate factor pool
- [Raithump](../kibo/Raithump.md) — innate factor pool
- [Staray](../kibo/Staray.md) — innate factor pool
- [Sweega](../kibo/Sweega.md) — innate factor pool
