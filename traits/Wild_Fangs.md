# Wild Fangs

[← traits](README.md)

## Wild Fangs

id `5101211` · JP 野生の牙 · internal 獠牙

Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

> Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): When attacking a Break enemy, crit damage increased 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 3200 |

  <details><summary>raw data</summary>

  element `510121101` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID CRI_DMG, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3200\|2#0`

  </details>

## Kibo with this trait

- [Chiko](../kibo/Chiko.md) — fixed trait
- [Galtigar](../kibo/Galtigar.md) — fixed trait
- [Teaga](../kibo/Teaga.md) — fixed trait
