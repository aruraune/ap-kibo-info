# Herald of Thunder

[← factors](README.md)

JP 雷鳴の遣い · id `536016` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Herald of Thunder

id `536016` · JP 雷鳴の遣い · internal 雷暴使者

When gaining a Lightning Mark, increases this Kibo's ATK by 13.5% for 16s.

> When gaining a Lightning Mark, increases this Kibo's ATK by 13.5% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Electromagnetic Storm — Overlimit CRIT of Lightning elemental damage +20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 13.5% |

  <details><summary>raw data</summary>

  element `536016001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1350\|2#0`

  </details>

## Kibo that list it

- [Electrily](../kibo/Electrily.md) — innate factor pool
- [Electrocutter](../kibo/Electrocutter.md) — innate factor pool
