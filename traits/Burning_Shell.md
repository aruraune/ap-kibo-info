# Burning Shell

[← traits](README.md)

## Burning Shell

id `5101102` · JP 燃える外殻 · internal 燃火外壳

Increases this Kibo's DEF by 18%. When taking DMG, has a 10% chance to inflict "Burn" on enemies, dealing Fire DMG equal to 4% of ATK every 1s for 16s.

> Increases this Kibo's DEF by 18%. When taking DMG, has a 10% chance to inflict "Burn" on enemies, dealing Fire DMG equal to 4% of ATK every 1s for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Defense +30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 18% |

  <details><summary>raw data</summary>

  element `510110202` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1800\|2#0`

  </details>

## Kibo with this trait

- [Almaro](../kibo/Almaro.md) — fixed trait
- [Grago](../kibo/Grago.md) — fixed trait
- [Magmalos](../kibo/Magmalos.md) — fixed trait
