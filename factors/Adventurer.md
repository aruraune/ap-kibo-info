# Adventurer

[← factors](README.md)

JP 冒険家 · id `533801` · rarity 6 · type Damage Boost

## Adventurer

id `533801` · JP 冒険家 · internal 冒险家

At 100% HP, reduces this Kibo's DEF by 75 and increases All Elemental DMG by 40%.

> At 100% HP, reduces this Kibo's DEF by 75 and increases All Elemental DMG by 40%.

**Stat bonus**

- **NORMAL_SHOOTDMGUP +2110** (无属性伤害增幅) — `skillsub_attrup` `51#2110`
- **FIRE_SHOOTDMGUP +2110** (火属性伤害增幅) — `skillsub_attrup` `52#2110`
- **WIND_SHOOTDMGUP +2110** (风属性伤害增幅) — `skillsub_attrup` `53#2110`
- **EARTH_SHOOTDMGUP +2110** (地属性伤害增幅) — `skillsub_attrup` `54#2110`
- **WOOD_SHOOTDMGUP +2110** (木属性伤害增幅) — `skillsub_attrup` `55#2110`
- **ICE_SHOOTDMGUP +2110** (冰属性伤害增幅) — `skillsub_attrup` `56#2110`
- **WATER_SHOOTDMGUP +2110** (水属性伤害增幅) — `skillsub_attrup` `57#2110`
- **ELEC_SHOOTDMGUP +2110** (雷属性伤害增幅) — `skillsub_attrup` `58#2110`
- **LIGHT_SHOOTDMGUP +2110** (光属性伤害增幅) — `skillsub_attrup` `59#2110`
- **DARK_SHOOTDMGUP +2110** (暗属性伤害增幅) — `skillsub_attrup` `60#2110`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Glass Cannon — Full HP Defense -30, All Element Damage +21.1%*
  - chance roll: formula 225 `IF(self.CURRENT_HEALTH/self.MAXHP[0]=Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]=10000/10000,1,0)`
  - then applies element `533801002`

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `533801001` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  Lv1: valueParam `1#-30\|2#0`

  </details>

- **DEF flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Full HP Defense -30*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | none | -30 |

  <details><summary>raw data</summary>

  element `533801002` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DEF, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

