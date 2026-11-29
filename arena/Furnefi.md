# Furnefi — Kibo Arena

JP フルネフィ · id `500125` · element Wind · tier 2 · race Fantasy, Spirit · role Support

[← Furnefi](../kibo/Furnefi.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Furnefi's Flight Dance — Arena Special Skill

id `50012505` · JP フルネフィの飛舞 · internal 飞绒漫舞 · element Wind

Continuously restores Energy to allied Kibo in range. Allies below 50% Energy recover more.

> Creates a wind field at its location and stirs up tufts of down. Every 2s, restores 38 Energy to allied Kibo inside. Allied Kibo below 50% Energy recover an additional 12 Energy every 2s for 8s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500125006` | Sp | 【擂台】恢复能量 | n/a | combineType Cover, elementType SpElement | `1#38\|2#0\|7#10000` |
| `500125007` | Sp | 【擂台】低能量额外回能 | n/a | combineType Cover, elementType SpElement | `1#12\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020125` · JP 特性 · internal 援助之风

While on-field, continuously restores Energy to the nearest allied Kibo. While off-field, continuously restores this Kibo's Energy.

> While on-field, restores 100 Energy to the nearest allied Kibo every 10s. While off-field, restores 25 Energy to self every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510201252` | Sp | 【擂台】岚音花-弱势补能-回能 | n/a | combineType Cover, elementType SpElement | `1#100\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
