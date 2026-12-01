# Bedrock Armor

[← traits](README.md)

## Bedrock Armor

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101309` · JP 磐岩の装甲 · internal 磐岩护甲

Increases Earth allies' ATK by 30% of this Kibo's base DEF.

> Increases Earth allies' ATK by 30% of this Kibo's base DEF.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510130902` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 5101309*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 30% of base DEF[4] of self |

  <details><summary>raw data</summary>

  element `510130901` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 22 `(self.DEF[4]*A)/10000`

  Lv1: valueParam `1#3000\|2#0`

  </details>

## Kibo with this trait

- [Bromol](../kibo/Bromol.md) — fixed trait
- [Bron](../kibo/Bron.md) — fixed trait
