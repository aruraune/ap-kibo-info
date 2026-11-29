# Amalteia — Kibo Arena

JP アマルテイア · id `500364` · element Water Attribute, Light · tier 8 · race Unique, Beast · role Support

[← Amalteia](../kibo/Amalteia.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Radiant Nectar — Arena Special Skill

id `50036405` · JP 輝光の甘露 · internal 辉光甘泉 · element Water Attribute

Restores Energy to allied Kibo and increases the Water and Light DMG of allied Kibo on the field.

> Lets out a leisurely cry, restoring 100 Energy to allied Kibo and increasing on-field allied Kibo's Water DMG by 20% and Light DMG by 20% for 10s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **WATER_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Water damage bonus increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 2000 |

  <details><summary>raw data</summary>

  element `500364043` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID WATER_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Amalteia - Energy recovery — Instantly gain 300 energy*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `500364045` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020364` · JP 特性 · internal 灵息

Using a Kibo Special Skill increases the ATK of allied Kibo on the field. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> Using a Kibo Special Skill increases the ATK of allied Kibo on the field by 10% for 10s. While waiting to be deployed, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Amalteia - Attack increase — 22%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 10% |

  <details><summary>raw data</summary>

  element `510203642` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>
