# Lief

[← traits](README.md)

## Lief

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101318` · JP リィフ · internal 花灵

Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

> Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Flower Spirit — Crit technique decreased by 20%; own and partner's tuning intensity increased by 30%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -1000 |

  <details><summary>raw data</summary>

  element `510131801` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1000\|2#0`

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Flower Spirit — Own and partner's tuning intensity increased by 30%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 13% |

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
