# Lief

[← traits](README.md)

## Lief

id `5101318` · JP リィフ · internal 花灵

Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

> Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Flower Spirit — Crit technique decreased by 20%; own and partner's tuning intensity increased by 30%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -1000 |

  <details><summary>raw data</summary>

  element `510131801` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1000\|2#0`

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Flower Spirit — Own and partner's tuning intensity increased by 30%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 13% |

  <details><summary>raw data</summary>

  element `510131802` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1300\|2#0`

  </details>

## Kibo with this trait

- [Fulief](../kibo/Fulief.md) — fixed trait
- [Fumo](../kibo/Fumo.md) — fixed trait
- [Furnefi](../kibo/Furnefi.md) — fixed trait
- [Reemo](../kibo/Reemo.md) — fixed trait
- [Rulief](../kibo/Rulief.md) — fixed trait
- [Rulnefi](../kibo/Rulnefi.md) — fixed trait
