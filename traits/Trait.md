# Trait

[← traits](README.md)

## Trait

id `51020042` · JP 特性 · internal 重锤

Deals more DMG to enemies under crowd control. Continuously restores this Kibo's Energy while off-field.

> Deals 40% more DMG to enemies under crowd control. While off-field, restores 25 own Energy per second.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Gladiator Lizard - Suppression — Damage dealt to enemies in a controlled state increases by 38%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 4000 |

  <details><summary>raw data</summary>

  element `510200422` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#4000\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger*
  - then applies element `510202468`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202466` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 25 |

  <details><summary>raw data</summary>

  element `510202463` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger 2*
  - then applies element `510202463`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202467` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Immune to Charge*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `510202468` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All-In III - Skill damage increased by 200% — Skill CD increased by 50%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20000 |

  <details><summary>raw data</summary>

  element `51020021` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

## Kibo with this trait

- [Airo](../kibo/Airo.md) — Arena trait
- [Giganshaula](../kibo/Giganshaula.md) — Arena trait
- [Trimanda](../kibo/Trimanda.md) — Arena trait
