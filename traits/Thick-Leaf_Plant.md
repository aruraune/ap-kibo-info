# Thick-Leaf Plant

[← traits](README.md)

## Thick-Leaf Plant

id `5101219` · JP 厚葉の植物 · internal 大叶植物

After using a Kibo Special Skill, recovers 14% of this Kibo's Max HP and increases ATK by 20% for 6s.

> After using a Kibo Special Skill, recovers 14% of this Kibo's Max HP and increases ATK by 20% for 6s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK increased 20% for 6s;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 6 s | 20% |

  <details><summary>raw data</summary>

  element `510121902` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency 999999, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Restore 20% max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 14% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `510121903` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#1400\|2#0`

  </details>

## Kibo with this trait

- [Birdling](../kibo/Birdling.md) — fixed trait
- [Birdling](../kibo/Birdling_500297.md) — fixed trait
- [Cabbird](../kibo/Cabbird.md) — fixed trait
- [Cabbird](../kibo/Cabbird_500298.md) — fixed trait
