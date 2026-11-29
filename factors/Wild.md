# Wild

[← factors](README.md)

JP ワイルド · id `533812` · rarity 6 · type Damage Boost

## Wild

id `533812` · JP ワイルド · internal 狂野心性

Increases this Kibo's Kibo Special Skill DMG by 37.5%. Using a Kibo Special Skill consumes 4% of current HP.

> Increases this Kibo's Kibo Special Skill DMG by 37.5%. Using a Kibo Special Skill consumes 4% of current HP.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume 4% current HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | -4% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `533812002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#-400\|2#0`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Special skill damage increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 1500 |

  <details><summary>raw data</summary>

  element `533812003` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1500\|2#0`

  </details>

