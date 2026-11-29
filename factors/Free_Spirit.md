# Free Spirit

[← factors](README.md)

JP 自由奔放 · id `536017` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Free Spirit

id `536017` · JP 自由奔放 · internal 无拘无束

Increases the Wind DMG of this Kibo and its partner by 20%.

> Increases the Wind DMG of this Kibo and its partner by 20%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **WIND_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wind Spirit Haste — Wind damage of self and partner +10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 3.2 s | 2000 |

  <details><summary>raw data</summary>

  element `536017001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0`

  </details>

- **SPEED_RATIO flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wind Spirit Haste — Movement speed of self and partner +10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 3.2 s | 0 |

  <details><summary>raw data</summary>

  element `536017002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#0\|2#0`

  </details>

## Kibo that list it

- [Griffa](../kibo/Griffa.md) — innate factor pool
- [Griffon](../kibo/Griffon.md) — innate factor pool
- [Wingriff](../kibo/Wingriff.md) — innate factor pool
