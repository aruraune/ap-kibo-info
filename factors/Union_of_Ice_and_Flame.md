# Union of Ice and Flame

[← factors](README.md)

JP 氷炎の融合 · id `536021` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Union of Ice and Flame

id `536021` · JP 氷炎の融合 · internal 冰火交融

While holding a Fire Mark, increases this Kibo's CRIT Rate by 7%. While holding an Ice Mark, increases this Kibo's ATK by 7%.

> While holding a Fire Mark, increases this Kibo's CRIT Rate by 7%. While holding an Ice Mark, increases this Kibo's ATK by 7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536021001` | ChangeProperty | 冰火双雄 (拥有火调谐时，暴击增加5%) | -0.001 s | maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#500\|2#0` |
| `536021002` | ChangeProperty | 冰火双雄 (拥有冰调谐时攻击力提高5%) | -0.001 s | maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#500\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

