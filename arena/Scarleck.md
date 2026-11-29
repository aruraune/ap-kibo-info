# Scarleck — Kibo Arena

JP スカーレック · id `500158` · element Fire Attribute · tier 3 · race Unique, Feather · role Attack

[← Scarleck](../kibo/Scarleck.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Tornado of Crimson Blaze — Arena Special Skill

id `50015810` · JP 紅蓮の竜巻 · internal 烈火龙卷 · element Fire Attribute

Attacks enemies for Fire DMG.

> Creates a fire tornado and moves forward with it, dealing up to 589% of ATK as Fire DMG to enemies.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Scarleck - Exclusive 2 - Blazing Tornado Dash Damage — 228%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 263% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500158014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#26300\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Scarleck - Exclusive 2 - Blazing Tornado Tornado Damage — 40%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 326% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500158015` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#32600\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020158` · JP 特性 · internal 燃喙

Increases this Kibo's ATK. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> Increases own ATK by 20%. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Fire Hawk - Attack up — Within 10s of entering the field, attack increased by 27%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 20% |

  <details><summary>raw data</summary>

  element `510201581` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
