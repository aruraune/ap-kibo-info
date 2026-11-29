# Pull of Starlight

[← factors](README.md)

JP 星灯りの引力 · id `536001` · rarity 5 · type Special Effects

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Pull of Starlight

id `536001` · JP 星灯りの引力 · internal 星光引力

After using a Kibo Special Skill, increases this Kibo's Energy recovery rate by 19% for 16s.

> After using a Kibo Special Skill, increases this Kibo's Energy recovery rate by 19% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SPGETUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mana regen efficiency +19%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1900 |

  <details><summary>raw data</summary>

  element `536001002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1900\|2#0`

  </details>

## Kibo that list it

- [Nebulion](../kibo/Nebulion.md) — innate factor pool
