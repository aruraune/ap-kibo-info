# Kronek — Kibo Arena

JP クローネック · id `500260` · element Wood Attribute · tier 5 · race Unique, Beast · role Support

[← Kronek](../kibo/Kronek.md) · [arena index](README.md)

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

## Breath of the Deep Green — Arena Special Skill

id `50026056` · JP 万緑の息吹 · internal 萝冠之息 · element Wood Attribute

Creates a beam of Wood energy at the target location, dealing Wood DMG to nearby enemies. Each of the first 4 times a Kibo Special Skill is used, increases this skill's DMG, area, and number of hits.

> Creates a beam of Wood energy at the target location, dealing Wood DMG equal to 290% of ATK to nearby enemies. After each of the first 4 uses of a Kibo Special Skill, this skill deals 25% more DMG, covers a wider area, and hits more times.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flattail - Exclusive 1 - Flower Word Falling Star — 391% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 290% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500260015` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#29000\|2#0\|7#10000`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Special skill damage increased by 67.5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 2500 |

  <details><summary>raw data</summary>

  element `500260022` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 4, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2500\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020260` · JP 特性 · internal 萝冠

Increases nearby allied Kibo's ATK. Allied Wood Kibo also gain Healing Received.

> Increases nearby allied Kibo's ATK by 10%. Allied Wood Kibo also gain 15% Healing Received.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Attack buff effect — Attack increased by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 10% |

  <details><summary>raw data</summary>

  element `510202603` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **SUFFER_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Healing received buff effect — Healing received increased by 14%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 0.15 |

  <details><summary>raw data</summary>

  element `510202605` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1500\|2#0\|7#10000`

  </details>
