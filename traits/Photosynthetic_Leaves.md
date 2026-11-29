# Photosynthetic Leaves

[← traits](README.md)

## Photosynthetic Leaves

id `5101401` · JP 光合成の葉 · internal 光合叶片

Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

> Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Photosynthesis — Increase ATK by 0.25% per second, up to 100%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 0.6% |

  <details><summary>raw data</summary>

  element `510140101` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 40, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#60\|2#0`

  </details>

- **DEF +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Photosynthesis — Increase DEF by 0.25% per second, up to 100%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 0.6% |

  <details><summary>raw data</summary>

  element `510140103` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 40, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#60\|2#0`

  </details>

## Kibo with this trait

- [Seresha](../kibo/Seresha.md) — fixed trait
- [Tsulief](../kibo/Tsulief.md) — fixed trait
- [Tsumo](../kibo/Tsumo.md) — fixed trait
- [Tsurnefi](../kibo/Tsurnefi.md) — fixed trait
