# Passive Skill - Energy Recovery

[← traits](README.md)

## Passive Skill - Energy Recovery

id `10900260` · JP パッシブスキル - エネルギー回復 · internal 被动技能 - 能量回复 · element Light

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive energy recovery 1 — Triggers every 0.1s, +0.055 points, full recovery in 181s*
  - then applies element `1300`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `1301` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge per second, 0.55 sp — Triggers every 0.1s, +0.055 energy, full recovery in 181s*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 1.39% |

  <details><summary>raw data</summary>

  element `1300` (ConfigTSpElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType SpElement

  cooldown change (SetCoolDown): formula 3 `A/10000`

  </details>

## Kibo with this trait

- [Vivian's Griffon](../kibo/Vivians_Griffon.md) — fixed trait
