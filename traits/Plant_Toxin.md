# Plant Toxin

[← traits](README.md)

## Plant Toxin

id `5101515` · JP 植物の毒素 · internal 植物毒素

When dealing Wood DMG, has a 15% chance to inflict "Poison" on enemies (max 9 stacks, lasts 30s). Deals DMG equal to 0.4% of this Kibo's ATK every 1s. This DMG has 100% DEF Penetration.

> When dealing Wood DMG, has a 15% chance to inflict "Poison" on enemies (max 9 stacks, lasts 30s). Deals DMG equal to 0.4% of this Kibo's ATK every 1s. This DMG has 100% DEF Penetration.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Plant Toxin — When dealing Wood-attribute damage, 15% chance to apply Poison*
  - condition 8 with param 34
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>8500,1,0)`
  - then applies element `14001`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510151501` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Dot Damage** · re-apply: stack (叠加)
  *Developer note (machine-translated): DoT Damage Generic Poison*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 30 s | `target.ELEMENT_LAYERS[14001]*source.ATK[0]*40/10000` |

  <details><summary>raw data</summary>

  element `14001` (ConfigTDotDamageElementParams) · maxCount -1, combineType Overlying, combineNumber 9, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  </details>

## Kibo with this trait

- [Garlicbird](../kibo/Garlicbird.md) — fixed trait
- [Garlicfluff](../kibo/Garlicfluff.md) — fixed trait
