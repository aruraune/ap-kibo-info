# Sharbit — Kibo Arena

JP シャルビット · id `500081` · element Ice · tier 6 · race Fantasy, Spirit · role One Hit

[← Sharbit](../kibo/Sharbit.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal 冰锥 · element Ice

Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Ice Spike - Damage — 20% - Ice Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `503001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Ice Spear — Skill

id `5030013` · JP 氷の槍 · internal 冰矛 · element Ice

Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Ice Attribute) - Damage — 160% - Ice Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `50300311` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Rhythm of Snow — Arena Special Skill

id `50008106` · JP 雪の律動 · internal 雪律 · element Ice

Rains 7 ice spears on the target in succession, dealing Ice DMG.

> Rains 7 ice spears on the target in succession, dealing Ice DMG equal to 78% of ATK per 1 spear.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Sharbit - Exclusive 1 - Lament of Winter - First hit damage - High launch — 72%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 78% of current ATK of self |

  <details><summary>raw data</summary>

  element `500081051` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#7800\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Sharbit - Exclusive 1 - Lament of Winter screen shake 2 - damage screen shake — Y-8 frames*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500081037` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **ICE_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Sharbit - Exclusive 2 - Eternal Frost Curse - Ice RES decrease — 8%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 20 s | -800 |

  <details><summary>raw data</summary>

  element `500081052` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, frequency 1, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-800\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020081` · JP 特性 · internal 碎冰

When dealing DMG to an enemy affected by "Freeze", deals additional Ice DMG and grants self "Icebreaker". Can stack. "Freeze": The target cannot act. "Icebreaker": Increases Ice DMG dealt and DEF Penetration.

> When dealing DMG to an enemy affected by "Freeze", deals additional Ice DMG equal to 2% of the target's Max HP and grants self "Icebreaker" (max 99 stacks). "Freeze": The target cannot act. "Icebreaker": Increases Ice DMG dealt by 2% and DEF Penetration by 2%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sharbit - trigger on attacking frozen target (ultimate trigger)*
  - condition 12 with param 50300012
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510200816`
  - then applies element `510200815`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200811` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Sharbit - trait - Ice Shatter Buff — Each stack increases ice element damage by 2% + DEF penetration by 2%*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200816` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 99, elementType BuffElement

  </details>

- **ICE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Own Ice element DMG increased by 2%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 200 |

  <details><summary>raw data</summary>

  element `510200813` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 99, attributeID ICE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#200\|2#0\|7#10000`

  </details>

- **PERPIERCING flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Physical DMG penetration increased by 1%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 200 |

  <details><summary>raw data</summary>

  element `510200814` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 99, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Sharbit - Trait - Extra damage on hitting frozen enemies — 2% Max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2% of current Max HP of target |

  <details><summary>raw data</summary>

  element `510200815` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#200\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sharbit - trigger on attacking frozen target (skill trigger)*
  - condition 12 with param 50300012
  - condition 11 with param 13
  - then applies element `510200816`
  - then applies element `510200815`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200818` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sharbit - stacks reach 50 — Visual*
  - condition 7 with param 510200816
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[510200816]>49,10000,0)`
  - then applies element `510200810`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200819` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sharbit - passive full 50 stacks visual*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200810` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>
