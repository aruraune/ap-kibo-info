# Mimic — Kibo Arena

JP ミミック · id `500602` · element Dark · tier 3 · race Fantasy, Elemental · role Support

[← Mimic](../kibo/Mimic.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Gloomy Mist — Arena Special Skill

id `50060204` · JP 仄暗い霧 · internal 幽幽雾气 · element Dark

Breathes mist ahead. Enemies inside take continuous Dark DMG and increased Dark DMG Taken, and are inflicted with "Slow". "Slow": Reduces the target's Movement Speed.

> Continuously breathes mist forward, dealing up to 164% of ATK as Dark DMG to enemies inside and increasing the Dark DMG they take by 20%. Also inflicts "Slow" for 10s. When the mist clears, deals Dark DMG equal to 357% of ATK to enemies still inside. "Slow": Reduces the bearer's Movement Speed by 20%.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - Damage — 45.4%, five times total, 227 total*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 82% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500602021` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#8200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Mist - Burst Damage — 143%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 357% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500602023` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#35700\|2#0\|7#10000`

  </details>

- **DARK_DEFENSE +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic Mist - Dark Resist Down*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -20% |

  <details><summary>raw data</summary>

  element `500602034` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `510200602` · JP 特性 · internal 宝藏

While on-field, increases the DEF of allied Kibo on the field. When near death, restores Energy to allied Kibo.

> While on-field, increases DEF of on-field allied Kibo by 15%. When near defeat, restores 100 Energy to allied Kibo.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic - Defense increase for allies within range — 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1 s | 15% |

  <details><summary>raw data</summary>

  element `510468029` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1500\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic - Energy on Death — Immediately gain 200 energy*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510602014` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>
