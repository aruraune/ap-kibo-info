# Charisma

[← factors](README.md)

JP カリスマ · id `533808` · rarity 6 · type Damage Boost

## Charisma

id `533808` · JP カリスマ · internal 领袖风范

Increases allied Kibo ATK by 9% and DMG Dealt by 12.5%. Does not stack.

> Increases allied Kibo ATK by 9% and DMG Dealt by 12.5%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `533808001` | ChangeProperty | 全队奇波攻击力+1.4% | -0.001 s | maxCount -1, combineType Cover, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#140\|2#0` |
| `533808002` | ChangeProperty | 全队奇波伤害增幅+2.0% | -0.001 s | maxCount -1, combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement | `1#200\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

