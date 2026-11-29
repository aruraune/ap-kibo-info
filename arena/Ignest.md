# Ignest — Kibo Arena

JP イグネスト · id `500007` · element Fire Attribute · tier 1 · race Fantasy, Elemental · role Support

[← Ignest](../kibo/Ignest.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Scorching Flame Ring — Arena Special Skill

id `50000730` · JP 灼熱の炎環 · internal 灼焰火环 · element Fire Attribute

Creates a ring of fire around self to deal Fire DMG to enemies, then changes the weather to "Scorching Sun". "Scorching Sun": All on-field Fire Kibo deal more Fire DMG. Kibo of other elements take continuous Fire DMG.

> Creates a ring of fire around self, dealing Fire DMG equal to 120% of ATK to nearby enemies. Then resonates with the Star Vessel to change the weather to "Scorching Sun" for 30s. "Scorching Sun": Increases Fire DMG dealt by all on-field Fire Kibo by 30%. On-field Kibo of other elements take Fire DMG equal to 1% of their Max HP every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500007080` | Damage | 【擂台】火灵偶-专属2-热情如火伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020007` · JP 特性 · internal 爆炎

While on-field, increases allied Fire Kibo's Energy Recovery Efficiency. When near death, restores Energy to allied Fire Kibo. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Fire Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Fire Kibo. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510200072` | ChangeProperty | 【擂台】焰灵偶-能量充盈-加回能效果 (回能效率提升43%) | 2 s | combineType Overlying, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |
| `510200075` | Sp | 【擂台】焰灵偶-能量充盈-死亡回能 (立即加232点能量) | n/a | combineType Cover, elementType SpElement | `1#300\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
