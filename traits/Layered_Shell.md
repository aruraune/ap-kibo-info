# Layered Shell

[← traits](README.md)

## Layered Shell

id `5101109` · JP 積層の角質 · internal 积层角质

While above 80% HP, reduces DMG Taken by 60%.

> While above 80% HP, reduces DMG Taken by 60%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Layered Keratin — When HP is above 80%, Damage Reduction increased by 200%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 6000 |

  <details><summary>raw data</summary>

  element `510110901` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#6000\|2#0`

  </details>

## Kibo with this trait

- [Granzalos](../kibo/Granzalos.md) — fixed trait
- [Roccolo](../kibo/Roccolo.md) — fixed trait
- [Senzaro](../kibo/Senzaro.md) — fixed trait
