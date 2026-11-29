# Burning Shell

[← traits](README.md)

## Burning Shell

id `5101102` · JP 燃える外殻 · internal 燃火外壳

Increases this Kibo's DEF by 18%. When taking DMG, has a 10% chance to inflict "Burn" on enemies, dealing Fire DMG equal to 4% of ATK every 1s for 16s.

> Increases this Kibo's DEF by 18%. When taking DMG, has a 10% chance to inflict "Burn" on enemies, dealing Fire DMG equal to 4% of ATK every 1s for 16s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Burning Shell — Defense increased by 30%, when taking damage, chance to apply Burn to target*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>9000,1,0)`
  - then applies element `14002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510110201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Dot Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dot damage generic burn*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 16 s | 4% of current ATK of self |

  <details><summary>raw data</summary>

  element `14002` (ConfigTDotDamageElementParams) · maxCount -1, combineType Cover, combineNumber 1, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Defense +30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 18% |

  <details><summary>raw data</summary>

  element `510110202` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1800\|2#0`

  </details>

## Kibo with this trait

- [Almaro](../kibo/Almaro.md) — fixed trait
- [Grago](../kibo/Grago.md) — fixed trait
- [Magmalos](../kibo/Magmalos.md) — fixed trait
