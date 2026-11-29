# Self-Cleansing

[← traits](README.md)

## Self-Cleansing

id `5101404` · JP 自浄 · internal 自清洁

Every 20s, removes 1 damage-over-time effect each from this Kibo and partner.

> Every 20s, removes 1 damage-over-time effect each from this Kibo and partner.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510140401` **rigger** — 流体生物 (每20秒，移除自身及搭档1个负面效果。) · maxCount -1, combineType Cover, elementType TriggerElement

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | -0.001 s |  | `1#0\|2#0` |

## Kibo with this trait

- [Rainel](../kibo/Rainel.md) — fixed trait
- [Rainy](../kibo/Rainy.md) — fixed trait
- [Tidalest](../kibo/Tidalest.md) — fixed trait
