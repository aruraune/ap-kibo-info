# Garlicbird — Kibo Arena

JP 蒜鳥 · id `500897` · element Wood Attribute · tier 3 · race Unique, Feather · role One Hit

[← Garlicbird](../kibo/Garlicbird.md) · [arena index](README.md)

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

## Soaked in Flavor — Arena Special Skill

id `50089710` · JP 味しみしみ · internal 【擂台】蒜鸟-宠物大招 · element Wood Attribute

Leaps and slams the ground 3 times in succession. Each hit deals Wood DMG and leaves acrid smoke. Enemies that touch the smoke take more Wood DMG.

> Leaps and slams into the ground 3 times. Each slam deals Wood DMG equal to 456% of ATK to enemies hit and leaves an irritating mist. Enemies that touch the mist take 20% more Wood DMG.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Garlicbird - Ultimate - Stage 1 & 2 — 17%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 137% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500897007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13700\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Garlicbird - Ultimate - Stage 3 — 17%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 182% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500897008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#18200\|2#0`

  </details>

- **WOOD_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Garlicbird - Pungent Gas - Wood Vulnerability*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1 s | -2000 |

  <details><summary>raw data</summary>

  element `500897009` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID WOOD_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020897` · JP 特性 · internal 蒜绒-部署支援

While on-field, periodically restores Deployment Cost.

> While on-field, restores 1 Deployment Cost every 15s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Garlic Bulb - HP increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 20% |

  <details><summary>raw data</summary>

  element `510208972` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
