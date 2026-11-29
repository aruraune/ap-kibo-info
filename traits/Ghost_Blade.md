# Ghost Blade

[← traits](README.md)

## Ghost Blade

id `5101616` · JP 幽剣 · internal 幽剑

Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

> Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Spectral Sword — For each mark, own crit damage increases by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | min(2200, 22000% of ELEMENT_LAYERS[150] of sourceplayer + 22000% of ELEMENT_LAYERS[250] of sourceplayer + 22000% of ELEMENT_LAYERS[350] of sourceplayer + 22000% of ELEMENT_LAYERS[450] of sourceplayer + 22000% of ELEMENT_LAYERS[550] of sourceplayer + 22000% of ELEMENT_LAYERS[650] of sourceplayer + 22000% of ELEMENT_LAYERS[750] of sourceplayer + 22000% of ELEMENT_LAYERS[850] of sourceplayer + 22000% of ELEMENT_LAYERS[950] of sourceplayer) |

  <details><summary>raw data</summary>

  element `510161602` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 110012 `F_MIN(N,(sourceplayer.ELEMENT_LAYERS[150]+sourceplayer.ELEMENT_LAYERS[250]+sourceplayer.ELEMENT_LAYERS[350]+sourceplayer.ELEMENT_LAYERS[450]+sourceplayer.ELEMENT_LAYERS[550]+sourceplayer.ELEMENT_LAYERS[650]+sourceplayer.ELEMENT_LAYERS[750]+sourceplayer.ELEMENT_LAYERS[850]+sourceplayer.ELEMENT_LAYERS[950]))*A`

  Lv1: valueParam `1#220`

  </details>

## Kibo with this trait

- [Hellmask](../kibo/Hellmask.md) — fixed trait
