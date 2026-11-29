# Thundel — Kibo Arena

JP サンデル · id `500174` · element Lightning · tier 1 · race Fantasy, Elemental · role Attack

[← Thundel](../kibo/Thundel.md) · [arena index](README.md)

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

## Lightning Spirit's Ring — Arena Special Skill

id `50017405` · JP 雷霊の鳴環 · internal 灵偶雷环 · element Lightning

Expands a ring of lightning, dealing Lightning DMG to nearby enemies. Then changes the weather to "Thunderstorm". "Thunderstorm": Increases CRIT Rate of all on-field Lightning Kibo and inflicts "Shock" on all Kibo. "Shock": Taking a Lightning critical hit calls down 1 lightning bolt that deals Lightning DMG to the target.

> Expands a ring of lightning, dealing Lightning DMG equal to 177% of ATK to nearby enemies. Then resonates with the Star Vessels to change the weather to "Thunderstorm" for 30s. "Thunderstorm": Increases the CRIT Rate of all on-field Lightning Kibo by 20% and inflicts "Shock" on all on-field Kibo. "Shock": Taking a Lightning critical hit calls down 1 lightning bolt that deals Lightning DMG equal to 3% of the target's Max HP.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Thundel - exclusive 2 - damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 177% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500174009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#17700\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020175` · JP 特性 · internal 雷核

While on-field, increases Energy Recovery Efficiency of allied Lightning Kibo on the field. When near defeat, restores Energy to allied Lightning Kibo. While off-field, continuously restores this Kibo's Energy.

> While on-field, increases Energy Recovery Efficiency of allied Lightning Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Lightning Kibo. While off-field, restores 25 own Energy per second.
