# Birdling — Kibo Arena

JP キャベッコ · id `500297` · element Wood Attribute · tier 3 · race Unique, Feather · role Attack

[← Birdling](../kibo/Birdling_500297.md) · [arena index](README.md)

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

## Seed Bomb — Arena Special Skill

id `50002310` · JP 種爆弾 · internal 种子爆弹 · element Wood Attribute

Fires seeds, dealing Wood DMG to enemies.

> Fires seeds at enemies, dealing Wood DMG equal to 445% of ATK.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Damage element — Single trigger, deal [type] damage 128 to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 445% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500023009` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#44500\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020024` · JP 特性 · internal 叶绿素

While on-field, periodically restores Deployment Cost.

> While on-field, restores 1 Deployment Cost every 15s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Change Ki Bo Versus Cost** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Rookie - when an allied Kibo on the field dies, restore COST — Immediately gain 1 COST*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510200243` (ConfigTChangeKiBoVersusCostParams) · combineType Cover, combineNumber -1, elementType ChangeKiBoVersusCostElement

  Lv1: valueParam `1#1\|2#0\|7#10000`

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Rookie - HP increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 20% |

  <details><summary>raw data</summary>

  element `510200244` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **Change Ki Bo Versus Cost** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Rookie - restore action points — Immediately gain 1 COST*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510200245` (ConfigTChangeKiBoVersusCostParams) · combineType Cover, combineNumber -1, elementType ChangeKiBoVersusCostElement

  Lv1: valueParam `1#1\|2#0\|7#10000`

  </details>
