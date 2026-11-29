# Mokyun — Kibo Arena

JP モーキュン · id `500371` · element Wind · tier 3 · race Unique, Feather · role Support

[← Mokyun](../kibo/Mokyun.md) · [arena index](README.md)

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

## Mokyun's Express Delivery — Arena Special Skill

id `50037104` · JP モーキュンの速達 · internal 摩空速运 · element Wind

Increases Energy Recovery Efficiency and Kibo Special Skill DMG for allied Kibo on the field.

> Increases Energy Recovery Efficiency and Kibo Special Skill DMG of on-field allied Kibo by 20% and 20%, respectively, for 10s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SPGETUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mokyun Ball - ally energy recovery speed increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 2000 |

  <details><summary>raw data</summary>

  element `500371013` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 11 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mokyun Ball - skill damage increased -*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 2000 |

  <details><summary>raw data</summary>

  element `500371016` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020371` · JP 特性 · internal 援助补给

While on-field, periodically restores Energy to the nearest allied Kibo. Continuously restores this Kibo's Energy while off-field.

> While on-field, restores 30 Energy to the nearest allied Kibo every 3s. While off-field, restores 25 Energy to self every second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mokyun Ball - Support Supply - energy recovery*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510203711` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#30\|2#0\|7#10000`

  </details>
