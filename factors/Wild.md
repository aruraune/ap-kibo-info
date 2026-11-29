# Wild

[← factors](README.md)

JP ワイルド · id `533812` · rarity 6 · type Damage Boost

## Wild

id `533812` · JP ワイルド · internal 狂野心性

Increases this Kibo's Kibo Special Skill DMG by 37.5%. Using a Kibo Special Skill consumes 4% of current HP.

> Increases this Kibo's Kibo Special Skill DMG by 37.5%. Using a Kibo Special Skill consumes 4% of current HP.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Skill damage increased by 15%; casting a skill consumes 4% of current HP*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `533812002`

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `533812001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume 4% current HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | -4% of current Max HP of target |

  <details><summary>raw data</summary>

  element `533812002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#-400\|2#0`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Special skill damage increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1500 |

  <details><summary>raw data</summary>

  element `533812003` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1500\|2#0`

  </details>

