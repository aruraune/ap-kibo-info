# Challenger's Spirit

[← factors](README.md)

JP 挑戦者魂 · id `533804` · rarity 6 · type Damage Boost

## Challenger's Spirit

id `533804` · JP 挑戦者魂 · internal 迎难而上

Increases Break Efficiency against bosses by 52%.

> Increases Break Efficiency against bosses by 52%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Toughness break efficiency against bosses +5%*
  - condition 2 with param 2
  - then applies element `533804002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `533804001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Toughness break efficiency against bosses +5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `533804002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber -1, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0`

  </details>

