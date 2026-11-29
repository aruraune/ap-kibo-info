# Reckless

[← factors](README.md)

JP 無鉄砲 · id `531053` · rarity 2 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## Reckless

id `531053` · JP 無鉄砲 · internal 鲁莽

At the start of battle, reduces DEF by 45 for 15s.

> At the start of battle, reduces DEF by 45 for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `53105301` | ChangeProperty | 因子效果-开战-物防-X (浅红) | 15 s | combineType Coexist, combineNumber -1, attributeID DEF, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#-45\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

