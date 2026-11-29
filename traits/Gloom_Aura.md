# Gloom Aura

[← traits](README.md)

## Gloom Aura

id `5101312` · JP 幽闇のオーラ · internal 幽暗氛围

After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

> After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510131202` **ChangeProperty** — 自身及搭档获得暗属性伤害提升10%，持续15秒。 · maxCount -1, combineType Cover, attributeID DARK_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 15 s | `1400` | `1#1400\|2#0` |

## Kibo with this trait

- [Big Chalky & Inky](../kibo/Big_Chalky__Inky.md) — fixed trait
- [Gururu](../kibo/Gururu.md) — fixed trait
- [Lan Xiangzi](../kibo/Lan_Xiangzi.md) — fixed trait
- [Nebulion](../kibo/Nebulion.md) — fixed trait
