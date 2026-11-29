# Rulief — Kibo Arena

JP ルリィフ · id `500165` · element Lightning · tier 2 · race Fantasy, Spirit · role Support

[← Rulief](../kibo/Rulief.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal 雷弹 · element Lightning

Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Rulief's Concerto — Arena Special Skill

id `50016505` · JP ルリィフの協奏 · internal 雷鸣协奏 · element Lightning

Plays a thunderous note, increasing DMG dealt by allied Lightning Kibo on the field.

> Plays a thunderous note, increasing Lightning DMG dealt by on-field allied Kibo by 20% for 15s.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `500165008` **ChangeProperty** — 【擂台】增加雷属性增伤 (专属1) · maxCount -1, combineType Cover, combineNumber 1, frequency -1, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 15 s | `2000` | `1#2000\|2#0\|7#10000` |

## Trait — Arena Trait

id `51020166` · JP 特性 · internal 电蕊

While off-field, continuously restores this Kibo's Energy.

> While off-field, restores 25 own Energy per second.
