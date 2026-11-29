# Energizing Dust

[← traits](README.md)

## Energizing Dust

id `5101601` · JP 活性燐粉 · internal 活性磷粉

After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

> After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Kibo and partner character attack increased by 2%, stacks up to 6 times, lasts 30s.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 30 s | 1.7% |

  <details><summary>raw data</summary>

  element `510160102` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 6, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#170\|2#0`

  </details>

## Kibo with this trait

- [Halcy](../kibo/Halcy.md) — fixed trait
- [Halu](../kibo/Halu.md) — fixed trait
- [Lepidelic](../kibo/Lepidelic.md) — fixed trait
- [Phantomfly](../kibo/Phantomfly.md) — fixed trait
