# Dur — Kibo Arena

JP ドゥル · id `500132` · element Earth · tier 1 · race Common · role Attack

[← Dur](../kibo/Dur.md) · [arena index](README.md)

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

## Dur's Fur Everywhere — Arena Special Skill

id `50013205` · JP ドゥルの毛まみれ · internal 一地嘟噜毛 · element Earth

Rams forward, dealing Earth DMG to enemies.

> Spreads its wings and rushes forward, dealing Earth DMG equal to 707% of ATK to enemies hit.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Dulu - Exclusive 2 - A Pile of Dulu Fur — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 707% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500132003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#70700\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020132` · JP 特性 · internal 轻灵身躯

When dealing DMG to enemies, has a chance to restore Energy to allied Kibo. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> Dealing DMG to an enemy has a 30% chance to restore 20 Energy to allied Kibo. While off-field, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Dulu - Energy Fullness - Energy Refund on Hit — Immediately gain 232 energy*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510132005` (ConfigTSpElementParams) · combineType Coexist, combineNumber 9999, elementType SpElement

  Lv1: valueParam `1#20\|2#0\|7#10000`

  </details>
