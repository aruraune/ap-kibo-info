# Thick Fur

[← traits](README.md)

## Thick Fur

id `5101105` · JP 厚い毛皮 · internal 厚实毛发

This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

> This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **FIRE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fire damage taken increased 30% — Fire damage taken increased 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -600 |

  <details><summary>raw data</summary>

  element `510110501` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-600\|2#0`

  </details>

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lightning damage taken increased 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -600 |

  <details><summary>raw data</summary>

  element `510110502` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-600\|2#0`

  </details>

- **WIND_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Other damage reduction increased 20% - Wind*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 2000 |

  <details><summary>raw data</summary>

  element `510110503` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0`

  </details>

## Kibo with this trait

- [Camereus](../kibo/Camereus.md) — fixed trait
- [Gadori](../kibo/Gadori.md) — fixed trait
- [Gayak](../kibo/Gayak.md) — fixed trait
- [Kikugi](../kibo/Kikugi.md) — fixed trait
