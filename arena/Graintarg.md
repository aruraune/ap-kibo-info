# Graintarg — Kibo Arena

JP グレイターグ · id `500421` · element Wood Attribute, Earth · tier 5 · race Unique, Scale · role Healing

[← Graintarg](../kibo/Graintarg.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Sowing Season — Arena Special Skill

id `50042104` · JP 種まきの季節 · internal 播种季节 · element Wood Attribute

Fires wheat seeds, restoring Energy and HP to nearby allied Kibo. Also grants on-field allied Kibo an effect that restores their this Kibo's Energy every 1s while waiting to deploy. Can stack.

> Fires wheat seeds that restore HP equal to 2% of this Kibo's Max HP and 18 Energy to nearby allied Kibo, a total of 5 times. Also grants on-field allied Kibo 1 stack of a buff that restores 10 of their own Energy per second while off-field (max 3 stacks).

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Graintarg - Increase Energy — 20*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `500421005` (ConfigTSpElementParams) · maxCount 1, combineType Cover, combineNumber 1, elementType SpElement

  Lv1: valueParam `1#18\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Graintarg - Restore HP — 5% max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2% of MAXHP[0] of target |

  <details><summary>raw data</summary>

  element `500421006` (ConfigTDamageElementParams) · maxCount 1, combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#200\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020421` · JP 特性 · internal 播种

While on-field, periodically restores Deployment Cost.

> While on-field, restores 1 Deployment Cost every 15s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Graintarg - Max HP increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 20% |

  <details><summary>raw data</summary>

  element `510204211` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
