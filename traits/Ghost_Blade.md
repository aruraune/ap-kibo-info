# Ghost Blade

[← traits](README.md)

## Ghost Blade

id `5101616` · JP 幽剣 · internal 幽剑

Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

> Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Spectral Sword — For each mark, own crit damage increases by 10%*
  - condition 8 with param 2
  - then applies element `510161602`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510161601` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Spectral Sword — For each mark, own crit damage increases by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(2200, 22000% of [150] ELEMENT_LAYERS of sourceplayer + 22000% of [250] ELEMENT_LAYERS of sourceplayer + 22000% of [350] ELEMENT_LAYERS of sourceplayer + 22000% of [450] ELEMENT_LAYERS of sourceplayer + 22000% of [550] ELEMENT_LAYERS of sourceplayer + 22000% of [650] ELEMENT_LAYERS of sourceplayer + 22000% of [750] ELEMENT_LAYERS of sourceplayer + 22000% of [850] ELEMENT_LAYERS of sourceplayer + 22000% of [950] ELEMENT_LAYERS of sourceplayer) |

  <details><summary>raw data</summary>

  element `510161602` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 110012 `F_MIN(N,(sourceplayer.ELEMENT_LAYERS[150]+sourceplayer.ELEMENT_LAYERS[250]+sourceplayer.ELEMENT_LAYERS[350]+sourceplayer.ELEMENT_LAYERS[450]+sourceplayer.ELEMENT_LAYERS[550]+sourceplayer.ELEMENT_LAYERS[650]+sourceplayer.ELEMENT_LAYERS[750]+sourceplayer.ELEMENT_LAYERS[850]+sourceplayer.ELEMENT_LAYERS[950]))*A`

  Lv1: valueParam `1#220`

  </details>

## Kibo with this trait

- [Hellmask](../kibo/Hellmask.md) — fixed trait
