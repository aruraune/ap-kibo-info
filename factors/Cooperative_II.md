# Cooperative II

[← factors](README.md)

JP 協調・優良 · id `532075` · rarity 4 · type Damage Boost

Mutates into: [Cooperative III](Cooperative_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Cooperative II

id `532075` · JP 協調・優良 · internal 协调·优良

After this Kibo uses its Kibo Special Skill, increases all allies' EX DMG by 3% for 30s, up to 9%.

> After this Kibo uses its Kibo Special Skill, increases all allies' EX DMG by 3% for 30s, up to 9%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MASTERY +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Overlimit Damage increases by 1.5%, up to a maximum of 4.5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 30 s | 3% |

  <details><summary>raw data</summary>

  element `532075002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 3, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#300\|2#0`

  </details>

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
