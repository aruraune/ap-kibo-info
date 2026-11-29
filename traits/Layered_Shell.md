# Layered Shell

[← traits](README.md)

## Layered Shell

id `5101109` · JP 積層の角質 · internal 积层角质

While above 80% HP, reduces DMG Taken by 60%.

> While above 80% HP, reduces DMG Taken by 60%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Layered Keratin — When HP is above 80%, Damage Reduction increased by 200%.*
  - chance roll: formula 222 `IF(self.CURRENT_HEALTH/self.MAXHP[0]>Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]>8000/10000,1,0)`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510110902` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Layered Keratin — When HP is above 80%, Damage Reduction increased by 200%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 6000 |

  <details><summary>raw data</summary>

  element `510110901` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#6000\|2#0`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff Repeat Add Tool — When HP is above 80%, Damage Reduction increased by 200%.*
  - chance roll: formula 222 `IF(self.CURRENT_HEALTH/self.MAXHP[0]>Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]>8000/10000,1,0)`
  - then applies element `510110901`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510110905` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff Remove Tool — When HP is above 80%, Damage Reduction increased by 200%.*
  - chance roll: formula 211 `IF(self.CURRENT_HEALTH/self.MAXHP[0]<Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]<8000/10000,1,0)`
  - then applies element `510110904`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510110903` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): When HP is above 80%, damage reduction increased by 200%.*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |

  <details><summary>raw data</summary>

  element `510110904` (ConfigTImmuneElementParams) · maxCount -1, combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

## Kibo with this trait

- [Granzalos](../kibo/Granzalos.md) — fixed trait
- [Roccolo](../kibo/Roccolo.md) — fixed trait
- [Senzaro](../kibo/Senzaro.md) — fixed trait
