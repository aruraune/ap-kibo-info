# Iron Hooves

[← traits](README.md)

## Iron Hooves

id `5101218` · JP 鉄の蹄 · internal 铁蹄

Scoring a critical hit increases Break Efficiency by 30% for 5s.

> Scoring a critical hit increases Break Efficiency by 30% for 5s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Own toughness-break efficiency increased by 30% for 5s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 5 s | 3000 |

  <details><summary>raw data</summary>

  element `510121802` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3000\|2#0`

  </details>

## Kibo with this trait

- [Heavylo](../kibo/Heavylo.md) — fixed trait
- [Ponylo](../kibo/Ponylo.md) — fixed trait
