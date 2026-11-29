# Acidic Fluids

[← traits](README.md)

## Acidic Fluids

id `5101319` · JP 強酸の体液 · internal 强酸体液

Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

> Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Strong acid body fluid — When dealing damage, 30% chance to apply Corrosion to the target, reducing the target's toughness by 100% of your own toughness-break value per second, lasting 10s, stackable up to 5 layers.*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>7000,1,0)`
  - then applies element `14004`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510131901` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Dot Damage** · re-apply: block (阻挡)
  *Developer note (machine-translated): Dot damage generic curse*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 10 s | 4% of current ATK of self |

  <details><summary>raw data</summary>

  element `14004` (ConfigTDotDamageElementParams) · combineType Block, combineNumber 1, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **BREAK_VALUE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Reduce target's toughness by 100% of own toughness-break value per second*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -10000 |

  <details><summary>raw data</summary>

  element `510131902` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency 1, attributeID BREAK_VALUE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-10000\|2#0`

  </details>

## Kibo with this trait

- [Cheeky](../kibo/Cheeky.md) — fixed trait
- [Cheshabat](../kibo/Cheshabat.md) — fixed trait
- [Drogeco](../kibo/Drogeco.md) — fixed trait
- [Followg](../kibo/Followg.md) — fixed trait
- [Titterbat](../kibo/Titterbat.md) — fixed trait
