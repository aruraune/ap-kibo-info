# Luporime — Kibo Arena

JP フィンヴォルフ · id `500022` · element Ice · tier 4 · race Unique, Beast · role Attack

[← Luporime](../kibo/Luporime.md) · [arena index](README.md)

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

## Frost Blade — Arena Special Skill

id `50002208` · JP フロストブレード · internal 冰霜刃 · element Ice

Sweeps the area ahead, dealing Ice DMG to enemies.

> Sweeps the area ahead, dealing up to 657% of ATK as Ice DMG to enemies.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Luporime-exclusive 1-Frost Blade Sweep damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 657% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500022070` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#65700\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `5102022` · JP 特性 · internal 霜咬

Inflicts "Chill" when dealing DMG to an enemy. "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

> Dealing DMG to an enemy inflicts 3 stacks of "Chill" (cooldown: 0.2s). "Chill": At 10 stacks, becomes "Freeze". "Freeze": The target cannot act.
