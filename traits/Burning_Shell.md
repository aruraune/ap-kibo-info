# Burning Shell

[← traits](README.md)

## Burning Shell

id `5101102` · JP 燃える外殻 · internal 燃火外壳

Increases this Kibo's DEF by 18%. When taking DMG, has a 10% chance to inflict "Burn" on enemies, dealing Fire DMG equal to 4% of ATK every 1s for 16s.

> Increases this Kibo's DEF by 18%. When taking DMG, has a 10% chance to inflict "Burn" on enemies, dealing Fire DMG equal to 4% of ATK every 1s for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510110202` | ChangeProperty | 防御力增加30% | -0.001 s | maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#1800\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Almaro](../kibo/Almaro.md) — fixed trait
- [Grago](../kibo/Grago.md) — fixed trait
- [Magmalos](../kibo/Magmalos.md) — fixed trait
