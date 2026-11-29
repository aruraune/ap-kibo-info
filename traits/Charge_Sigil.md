# Charge Sigil

[← traits](README.md)

## Charge Sigil

id `5101502` · JP チャージの紋様 · internal 聚能花纹

Gaining a Mark restores 1 Energy to this Kibo.

> Gaining a Mark restores 1 Energy to this Kibo.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Soul Burn — When obtaining a mark, own energy increases by 5*
  - condition 8 with param 41
  - then applies element `510150202`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510150201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Restore 5 energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 100% |

  <details><summary>raw data</summary>

  element `510150202` (ConfigTSpElementParams) · maxCount -1, combineType Cover, combineNumber -1, exitBattleClear True, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#1\|2#0`

  </details>

## Kibo with this trait

- [Kuku](../kibo/Kuku.md) — fixed trait
- [Kukul](../kibo/Kukul.md) — fixed trait
- [Kukulk](../kibo/Kukulk.md) — fixed trait
- [Pepperbird](../kibo/Pepperbird.md) — fixed trait
- [Pepperling](../kibo/Pepperling.md) — fixed trait
- [Velvet](../kibo/Velvet.md) — fixed trait
