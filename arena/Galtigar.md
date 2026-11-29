# Galtigar — Kibo Arena

JP ガルティガー · id `500256` · element Ice · tier 5 · race Unique, Beast · role Attack

[← Galtigar](../kibo/Galtigar.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal 冰锥 · element Ice

Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Ice Spear — Skill

id `5030013` · JP 氷の槍 · internal 冰矛 · element Ice

Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Ice Fang Sweep — Arena Special Skill

id `50025604` · JP 氷牙のなぎ払い · internal 冰牙横扫 · element Ice

Increases this Kibo's CRIT DMG and repeatedly attacks enemies, dealing Ice DMG.

> Increases own CRIT DMG dealt by 40% for 16s. Also repeatedly attacks enemies, dealing up to 660% of ATK as Ice DMG.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500256007` | Damage | 【擂台】专属—利牙虎斩击（右1） (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12000\|2#0\|7#10000` |
| `500256008` | Damage | 【擂台】专属—利牙虎斩击（左2） (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#15000\|2#0\|7#10000` |
| `500256009` | Damage | 【擂台】专属—利牙虎冰牙 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#18500\|2#0\|7#10000` |
| `500256010` | Damage | 【擂台】专属—利牙虎冰面破碎 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#20500\|2#0\|7#10000` |
| `500256013` | ChangeProperty | 【擂台】暴击伤害提升2  (暴击伤害提升【9.18%】，持续16秒) | 16 s | combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement | `1#4000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `5102256` · JP 特性 · internal 冰牙

Inflicts "Chill" when dealing DMG to an enemy. "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

> Dealing DMG to an enemy inflicts 3 stacks of "Chill" (cooldown: 0.2s). "Chill": At 10 stacks, becomes "Freeze". "Freeze": The target cannot act.
