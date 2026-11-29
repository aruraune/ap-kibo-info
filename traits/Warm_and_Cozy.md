# Warm and Cozy

[← traits](README.md)

## Warm and Cozy

id `5101402` · JP ぽかぽか · internal 暖绒绒

Increases all allies' Healing Received by 14%.

> Increases all allies' Healing Received by 14%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510140201` **ChangeProperty** — 绒绒绒 (全队受治疗效果增加14%) · maxCount -1, combineType Cover, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1400` | `1#1400\|2#0` |

## Kibo with this trait

- [Clodime](../kibo/Clodime.md) — fixed trait
- [Homiro](../kibo/Homiro.md) — fixed trait
- [Melomey](../kibo/Melomey.md) — fixed trait
- [Popoty](../kibo/Popoty.md) — fixed trait
- [Tweech](../kibo/Tweech.md) — fixed trait
- [Whoappo](../kibo/Whoappo.md) — fixed trait
