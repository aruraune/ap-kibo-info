# Reverse Conversion

[← traits](README.md)

## Reverse Conversion

id `5101314` · JP 逆変換 · internal 逆向转化

Taking damage over time increases this Kibo's ATK by 10% for 15s.

> Taking damage over time increases this Kibo's ATK by 10% for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510131401` **ChangeProperty** — 神秘空间 (获得Debuff时，攻击提升20%，持续15秒。) · maxCount -1, combineType Cover, frequency -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 15 s | `1000/10000` | `1#1000\|2#0` |

## Kibo with this trait

- [Mimic](../kibo/Mimic.md) — fixed trait
