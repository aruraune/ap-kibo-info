# Giant Slayer

[← factors](README.md)

JP 大物食い · id `533811` · rarity 6 · type Damage Boost

## Giant Slayer

id `533811` · JP 大物食い · internal 遇强则强

Deals 25% more DMG to bosses.

> Deals 25% more DMG to bosses.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `533811002` **ChangeProperty** — 伤害增加10% · maxCount -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1000` | `1#1000\|2#0` |

