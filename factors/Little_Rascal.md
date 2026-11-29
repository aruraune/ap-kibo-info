# Little Rascal

[← factors](README.md)

JP 悪戯っ子 · id `533802` · rarity 6 · type Target Debuffs

## Little Rascal

id `533802` · JP 悪戯っ子 · internal 捣蛋鬼

Every 10s, randomly applies a debuff to enemies for 16s: DEF -480, ATK -260, or All Elemental DMG Taken +10%.

> Every 10s, randomly applies a debuff to enemies for 16s: DEF -480, ATK -260, or All Elemental DMG Taken +10%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `533802003` | ChangeProperty | 物防-70 | 10 s | combineType Cover, attributeID DEF, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#-70\|2#0` |
| `533802004` | ChangeProperty | 攻击-200 | 10 s | combineType Coexist, combineNumber -1, attributeID DEF, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#-200\|2#0` |
| `533802005` | ConditionalSelection | 随机触发器 | n/a | combineType Coexist, exitBattleClear True, elementType ConditionalSelectionElement | `1#-100\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

