# Foundy — Kibo Arena

JP ファウンディ · id `500209` · element Wood Attribute · tier 4 · race Unique, Beast · role Support

[← Foundy](../kibo/Foundy.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Forest Guardian's Bind — Arena Special Skill

id `50020906` · JP 森の守護者の拘束 · internal 森境束缚 · element Wood Attribute

Attacks enemies, dealing Wood DMG and inflicting "Bind". "Bind": The target cannot move.

> Summons a thicket. Its vines extend to deal Wood DMG equal to 414% of ATK to enemies and inflict "Bind" for 5s. "Bind": The bearer cannot move.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500209008` | Damage | 【擂台】宠物 森境鹿 森境束缚 伤害 (246%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#41400\|2#0\|7#10000` |
| `500209009` | Control | 【擂台】宠物 森境鹿 森境束缚 控制效果 (5s) | n/a | combineType Cover, elementType ControlElement | `1#5000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020209` · JP 特性 · internal 鹿茸生长

Using a Special Skill shields and heals allied Kibo on the field and grants them a buff that restores their Energy every second while off-field. The buff stacks. Continuously restores this Kibo's Energy while off-field.

> Using a Kibo Special Skill shields allied Kibo on the field for 5% of this Kibo's Max HP and restores 0.5% of each target's Max HP every second for 10s. Also grants those allies 1 stack of a buff that restores 10 Energy to them every second while off-field. Max 3 stacks. While off-field, restores 25 Energy to self every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510202092` | Damage | 【擂台】森境鹿-恢复 (回复1%最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#50\|2#0\|7#10000` |
| `510202093` | Shield | 【擂台】森境鹿-特性-大招触发护盾 (5%最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#500\|2#10000\|7#10000` |
| `510202095` | ChangeProperty | 【擂台】森境鹿-提升后台回能 | -0.001 s | combineType Overlying, combineNumber 3, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement | `1#10\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
