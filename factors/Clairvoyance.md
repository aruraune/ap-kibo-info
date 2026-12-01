# Clairvoyance

[← factors](README.md)

JP 千里眼 · id `533806` · rarity 6 · type Damage Boost

## Clairvoyance

id `533806` · JP 千里眼 · internal 慧眼无双

Increases allied Kibo's CRIT Rate by 8% and CRIT DMG by 20%. Does not stack.

> Increases allied Kibo's CRIT Rate by 8% and CRIT DMG by 20%. Does not stack.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All-team Kibo crit rate +3.6%, crit damage +7.2%, non-stackable*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `533806001` (ConfigTBuffElementParams) · time -1, combineType Cover, combineNumber -1, elementType BuffElement

  Lv1: valueParam `1#360\|2#0`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit rate +3.6% — Flash*

  duration: -1 (as stored) · amount: 720

  <details><summary>raw data</summary>

  element `533806002` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, combineNumber -1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#720\|2#0`

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit DMG +7.2% — Flash*

  duration: -1 (as stored) · amount: 720

  <details><summary>raw data</summary>

  element `533806003` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, combineNumber -1, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

