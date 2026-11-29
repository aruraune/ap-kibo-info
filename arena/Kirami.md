# Kirami — Kibo Arena

JP キラミィ · id `500117` · element Light · tier 4 · race Unique, Beast · role Attack

[← Kirami](../kibo/Kirami.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Torrent of Starlight — Arena Special Skill

id `50011704` · JP 星灯りの奔流 · internal 星光迸发 · element Light

Fires a barrage of starlight shots, dealing Light DMG to enemies. Deals additional DMG based on the target's "Corrosion" stacks. "Corrosion": Deals Non-elemental DMG and Fixed DMG to the target every 1s.

> Releases all stored starlight and fires starlight projectiles at enemies, dealing up to 287% of ATK as Light DMG. When it hits an enemy afflicted with "Corrosion", deals additional Light DMG equal to 20% of ATK per 1 stack of "Corrosion". "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the bearer's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Cooldown in the Kibo Arena:** 7.35 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Kirami exclusive skill damage (small) — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500117010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2500\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Kirami exclusive skill damage (large) — 60%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 62% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500117011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Kirami exclusive - additional damage based on the number of [Corrosion] stacks on the enemy (small) — For each Corrosion stack, additionally add damage equal to 5% of own physical attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*2000/10000` |

  <details><summary>raw data</summary>

  element `500117013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#2000\|2#0\|7#500360317\|9#2000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Kirami exclusive - additional damage based on the number of [Corrosion] stacks on the enemy (large) — For each Corrosion stack, additionally add damage equal to 10% of own physical attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*2000/10000` |

  <details><summary>raw data</summary>

  element `500117014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#2000\|2#0\|7#500360317\|9#2000`

  </details>

## Trait — Arena Trait

id `51020753` · JP 特性 · internal 星落

Dealing DMG to an enemy has a chance to inflict "Corrosion". Continuously restores own Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second.

> Dealing DMG to an enemy has a 30% chance to inflict "Corrosion". While off-field, restores 25 Energy to self every second. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the target's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.
