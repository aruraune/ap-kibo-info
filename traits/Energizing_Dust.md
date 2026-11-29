# Energizing Dust

[← traits](README.md)

## Energizing Dust

id `5101601` · JP 活性燐粉 · internal 活性磷粉

After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

> After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510160102` **ChangeProperty** — 奇波和搭档角色攻击力上升2%，最多叠加6层，持续30秒。 · maxCount -1, combineType Overlying, combineNumber 6, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 30 s | `170/10000` | `1#170\|2#0` |

## Kibo with this trait

- [Halcy](../kibo/Halcy.md) — fixed trait
- [Halu](../kibo/Halu.md) — fixed trait
- [Lepidelic](../kibo/Lepidelic.md) — fixed trait
- [Phantomfly](../kibo/Phantomfly.md) — fixed trait
