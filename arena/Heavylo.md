# Heavylo — Kibo Arena

JP ヘヴィーロ · id `500468` · element Earth · tier 4 · race Unique, Beast · role One Hit

[← Heavylo](../kibo/Heavylo.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Rock Spike — Skill

id `5060011` · JP 岩錐 · internal 岩锥 · element Earth

Fires 3 stone spikes in succession, dealing Earth DMG to enemies.

> Fires 3 stone spikes forward in succession, dealing Earth DMG equal to 20% of ATK per 1 spike to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rock Spike - Damage — 20% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of ATK[0] of self |
  | 2 | none | 20% of ATK[0] of self |
  | 3 | none | 20% of ATK[0] of self |
  | 4 | none | 20% of ATK[0] of self |
  | 5 | none | 20% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `506001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2000\|2#0\|3#0\|7#10000`

  </details>

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Heavy Ground-Shaking Strike — Arena Special Skill

id `50046806` · JP 地揺れの重撃 · internal 震袭连踏 · element Earth

Fires a shockwave at enemies, repeatedly dealing Earth DMG and increasing this Kibo's DEF. Can stack.

> Stomps the ground and sends 1 homing shockwave at the target, dealing up to 504% of ATK as Earth DMG. The shockwave can explode up to 3 times. Each 1 enemy hit by a blast increases own DEF by 6% (lasts 20s, max 5 stacks).

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Heavylo Stomp - Damage — 189% - Earth - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 168% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500468006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16800\|2#0\|7#10000`

  </details>

- **DEF +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Heavylo Hoof - Defense increased by 6%, stackable up to 5 times — 6% increase, 5 stacks, 20s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 20 s | 6% |

  <details><summary>raw data</summary>

  element `500468009` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, frequency 99999, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#600\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `510200468` · JP 特性 · internal 大地能量

When taking DMG, restores Energy to allied Kibo on the field.

> When taking DMG, restores 65 Energy to on-field allied Kibo. Can trigger up to 1 time every 5s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Heavylo Hoof - Energy restored when taking damage — Immediately gain 50 energy*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510468023` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#65\|2#0\|7#10000`

  </details>
