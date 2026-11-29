# Amalteia — Kibo Arena

JP アマルテイア · id `500364` · element Water Attribute, Light · tier 8 · race Unique, Beast · role Support

[← Amalteia](../kibo/Amalteia.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Water Ball - Damage — 20% - Water element - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `502001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Water Attribute) - Damage — 160% - Water Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `502002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Radiant Nectar — Arena Special Skill

id `50036405` · JP 輝光の甘露 · internal 辉光甘泉 · element Water Attribute

Restores Energy to allied Kibo and increases the Water and Light DMG of allied Kibo on the field.

> Lets out a leisurely cry, restoring 100 Energy to allied Kibo and increasing on-field allied Kibo's Water DMG by 20% and Light DMG by 20% for 10s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Immunity Buff*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |

  <details><summary>raw data</summary>

  element `500364042` (ConfigTImmuneElementParams) · combineType Cover, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Amalteia - Energy recovery — Instantly gain 300 energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 10000% |

  <details><summary>raw data</summary>

  element `500364045` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>

- **WATER_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Water damage bonus increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 2000 |

  <details><summary>raw data</summary>

  element `500364043` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID WATER_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Light DMG Bonus Increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 2000 |

  <details><summary>raw data</summary>

  element `500364046` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

## Trait — Arena Trait

id `51020364` · JP 特性 · internal 灵息

Using a Kibo Special Skill increases the ATK of allied Kibo on the field. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> Using a Kibo Special Skill increases the ATK of allied Kibo on the field by 10% for 10s. While waiting to be deployed, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Surprise Attack - (Opening) Restores energy per second while in hand — 30 points per second, lasting 10s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 20 |

  <details><summary>raw data</summary>

  element `510202464` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Amalteia - Ultimate Cast Trigger — Water-attribute allies' Attack increases*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510203642`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510203641` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Amalteia - Attack increase — 22%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 10% |

  <details><summary>raw data</summary>

  element `510203642` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>
