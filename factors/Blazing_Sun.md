# Blazing Sun

[← factors](README.md)

JP 烈日 · id `536020` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Blazing Sun

id `536020` · JP 烈日 · internal 炽阳

Increases all allies' Fire DMG by 5%, and increases their CRIT Rate and ATK by 5% each. Does not stack.

> Increases all allies' Fire DMG by 5%, and increases their CRIT Rate and ATK by 5% each. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **FIRE_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Disenchant — Team Fire Element Damage increased by 6*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 500 |

  <details><summary>raw data</summary>

  element `536020001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0`

  </details>

- `536020002`: no config asset
- `536020003`: no config asset
## Kibo that list it

- [Bluebloom Kit](../kibo/Bluebloom_Kit.md) — innate factor pool
- [Dreambloom Nine-Tail](../kibo/Dreambloom_Nine-Tail.md) — innate factor pool
- [Silkbloom Spiritfox](../kibo/Silkbloom_Spiritfox.md) — innate factor pool
