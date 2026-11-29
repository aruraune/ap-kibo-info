# Trickster

[← factors](README.md)

JP 曲者 · id `536003` · rarity 5 · type Target Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Trickster

id `536003` · JP 曲者 · internal 狡黠如风

When this Kibo deals DMG, has a 5% chance to reduce enemy DEF by 17% for 10s.

> When this Kibo deals DMG, has a 5% chance to reduce enemy DEF by 17% for 10s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `536003002` **ChangeProperty** — 防御下降10%，持续10秒 · maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `-1700/10000` | `1#-1700\|2#0` |

