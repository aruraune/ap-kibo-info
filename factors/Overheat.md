# Overheat

[← factors](README.md)

JP オーバーヒート · id `536024` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Overheat

id `536024` · JP オーバーヒート · internal 过热

Increases this Kibo's Fire DMG by 10% and CRIT DMG by 15%.

> Increases this Kibo's Fire DMG by 10% and CRIT DMG by 15%.

**Stat bonus**

- **FIRE_SHOOTDMGUP +1000** (火属性伤害增幅) — `skillsub_attrup` `52#1000`
- **CRI_DMG +1500** (暴击伤害) — `skillsub_attrup` `8#1500`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning Mastery — When holding 3 or more Fire Tuning Sigils, All Damage +30%*
  - condition 13 with param 150
  - chance roll: formula 110001 `IF((self.ELEMENT_LAYERS[150]+self.ELEMENT_LAYERS[250]+self.ELEMENT_LAYERS[350]+self.ELEMENT_LAYERS[450]+self.ELEMENT_LAYERS[550]+self.ELEMENT_LAYERS[650]+self.ELEMENT_LAYERS[750]+self.ELEMENT_LAYERS[850]+self.ELEMENT_LAYERS[950])>=M,1,0)` → `IF((self.ELEMENT_LAYERS[150]+self.ELEMENT_LAYERS[250]+self.ELEMENT_LAYERS[350]+self.ELEMENT_LAYERS[450]+self.ELEMENT_LAYERS[550]+self.ELEMENT_LAYERS[650]+self.ELEMENT_LAYERS[750]+self.ELEMENT_LAYERS[850]+self.ELEMENT_LAYERS[950])>=2,1,0)`
  - then applies element `536024002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `536024001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All Damage +30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 3000 |

  <details><summary>raw data</summary>

  element `536024002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

## Kibo that list it

- [Drablaze](../kibo/Drablaze.md) — innate factor pool
- [Draforg](../kibo/Draforg.md) — innate factor pool
- [Draphy](../kibo/Draphy.md) — innate factor pool
