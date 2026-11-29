# Udda — Kibo Arena

JP ウッダ · id `500516` · element Wood Attribute · tier 5 · race Fantasy, Spirit · role Attack

[← Udda](../kibo/Udda.md) · [arena index](README.md)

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

## Scattershot — slot 3

id `50051607` · JP 散弾 · internal 散射子弹 · element Wood Attribute

For a short time, attacks continuously fire seeds at enemies, dealing Wood DMG on hit.

> For 9s, changes its attack to firing 3 seeds at enemies in succession. Deals {0} of ATK as Wood DMG per 1 seed that hits.

| Lv | {0} |
|---|---|
| 1 | 121% |

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Scattering Thorns - Bullet Damage — 77%-Wood element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500516013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3900\|2#0\|7#10000`

  </details>

## Scattershot — Arena Special Skill

id `50051605` · JP 散弾 · internal 散射子弹 · element Wood Attribute

For a short time, attacks continuously fire seeds at enemies. On hit, deals Wood DMG and inflicts "Armor Break". Stacks. "Armor Break": The target takes more DMG.

> For 9s, changes its attack to firing 3 seeds at enemies in succession. Each 1 seed deals Wood DMG equal to 39% of ATK on hit. Also applies 2 stacks of "Armor Break" (max 150 stacks, lasts 15s). "Armor Break": The target takes 1% more DMG.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Scattering Thorns - Bullet Damage — 77%-Wood element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500516013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3900\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020518` · JP 特性 · internal 森浮浮特性

Increases this Kibo's ATK based on its distance to the nearest enemy.

> Increases own ATK based on distance to the nearest enemy. The farther away the enemy, the greater the increase, up to 30%.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK increase when far from enemies-1 — ATK increased by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 10% |

  <details><summary>raw data</summary>

  element `510205181` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK increase when far from enemies-2 — ATK increased by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 10% |

  <details><summary>raw data</summary>

  element `510205182` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK increase when far from enemies-3 — ATK increased by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 10% |

  <details><summary>raw data</summary>

  element `510205183` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>
