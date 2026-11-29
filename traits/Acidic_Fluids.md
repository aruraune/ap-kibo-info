# Acidic Fluids

[← traits](README.md)

## Acidic Fluids

id `5101319` · JP 強酸の体液 · internal 强酸体液

Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

> Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510131902` **ChangeProperty** — 每秒减少目标100%自身破韧值的韧性 · maxCount -1, combineType Cover, frequency 1, attributeID BREAK_VALUE, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `-10000` | `1#-10000\|2#0` |

## Kibo with this trait

- [Cheeky](../kibo/Cheeky.md) — fixed trait
- [Cheshabat](../kibo/Cheshabat.md) — fixed trait
- [Drogeco](../kibo/Drogeco.md) — fixed trait
- [Followg](../kibo/Followg.md) — fixed trait
- [Titterbat](../kibo/Titterbat.md) — fixed trait
