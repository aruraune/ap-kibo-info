# Hunter's Nose

[← traits](README.md)

## Hunter's Nose

id `5101209` · JP ハンターの嗅覚 · internal 猎手嗅觉

Deals 14% more DMG to targets taking damage over time.

> Deals 14% more DMG to targets taking damage over time.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Hunter's Scent — When the target has a debuff, damage increased by 15%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 1400 |

  <details><summary>raw data</summary>

  element `510120901` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

## Kibo with this trait

- [Schnelf](../kibo/Schnelf.md) — fixed trait
- [Sweega](../kibo/Sweega.md) — fixed trait
- [Ur](../kibo/Ur.md) — fixed trait
- [Ur](../kibo/Ur_501017.md) — fixed trait
