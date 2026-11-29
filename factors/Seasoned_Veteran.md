# Seasoned Veteran

[← factors](README.md)

JP 百戦錬磨 · id `533820` · rarity 6 · type Damage Boost

## Seasoned Veteran

id `533820` · JP 百戦錬磨 · internal 越战越勇

When this Kibo uses a Skill, increases its partner's CRIT DMG by 10% for 10s. Max 5 stacks.

> When this Kibo uses a Skill, increases its partner's CRIT DMG by 10% for 10s. Max 5 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `533820002` | ChangeProperty | 角色暴击伤害+1.2%，持续10秒，最多叠加5层 (闪光) | 10 s | maxCount -1, combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement | `1#120\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

