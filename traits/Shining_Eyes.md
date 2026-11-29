# Shining Eyes

[← traits](README.md)

## Shining Eyes

id `5101222` · JP 輝く瞳 · internal 辉瞳

Deals 14% more DMG to Dark enemies.

> Deals 14% more DMG to Dark enemies.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510122201` **ChangeProperty** — 辉瞳 (对暗属性敌人伤害提高20%。) · maxCount -1, combineType Cover, frequency 9999999, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1400` | `1#1400\|2#0` |

## Kibo with this trait

- [Downybrinny](../kibo/Downybrinny.md) — fixed trait
