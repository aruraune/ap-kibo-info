# Maelshark — Kibo Arena

JP メイルジャーク · id `500295` · element Water Attribute, Fire Attribute · tier 5 · race Unique, Scale · role Attack

[← Maelshark](../kibo/Maelshark.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Maelshark's infiltration — Arena Special Skill

id `50029510` · JP メイルジャークの潜行 · internal 潜行狂鲨 · element Water Attribute

Swims forward and rams enemies, dealing Water DMG. For a short time afterward, dealing DMG to an enemy affected by "Damp" removes the effect and deals additional Water DMG. "Damp": A shared Water effect. Some Kibo can use it to trigger other powerful effects.

> Swims forward close to the ground, then bursts out and rams enemies, dealing up to 524% of ATK as Water DMG. For a short time afterward, dealing DMG to an enemy affected by "Soaked" removes that effect and deals additional Water DMG equal to 70% of ATK. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Stealth Burst - Slash damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 204% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500295402` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20400\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive 1 - Stealth Burst - Impact - Water — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 524% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500295405` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#52400\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Maelshark - Extra damage to [Wet] — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 70% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500295412` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `510200295` · JP 特性 · internal 水火不容

Each use of a Kibo Special Skill increases this Kibo's ATK. Stacks. Continuously restores this Kibo's Energy while off-field.

> Each use of a Kibo Special Skill increases own ATK by 5% (max 10 stacks, lasts 15s). While waiting to deploy, restores 25 own Energy per second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Huntburn Shark Detonation Damage — 160%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `101003229` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16000\|2#0\|7#10000`

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Huntburn Shark Attack Boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 5% |

  <details><summary>raw data</summary>

  element `510200297` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 10, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#500\|2#0\|7#10000`

  </details>
