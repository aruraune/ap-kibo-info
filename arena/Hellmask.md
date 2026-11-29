# Hellmask — Kibo Arena

JP 獄鬼面 · id `500321` · element Dark, Fire Attribute · tier 5 · race Fantasy, Spirit · role One Hit

[← Hellmask](../kibo/Hellmask.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Hellfire Flash — Arena Special Skill

id `50032104` · JP 獄炎一閃 · internal 【擂台】狱火一闪 · element Dark

Releases a burst of energy around itself, then dashes forward and slashes enemies, dealing Dark DMG and increasing the Dark DMG they take. Deals heavy additional Dark DMG to enemies with at least 10 stacks of "Corrosion". "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> Detonates energy around self, dashes forward, and slashes enemies for up to 341% of ATK as Dark DMG. Finishes by detonating nearby flames for up to 121% of ATK as Dark DMG and increasing enemy Dark DMG Taken by 20% for 16s. On hit, if the enemy has at least 10 stacks of "Corrosion", removes all "Corrosion" stacks and deals DMG equal to 25% of the target's Max HP. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Hellmask fire ring damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 121% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12100\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Hellmask slash damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 68% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6800\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Hellmask final finishing slash damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 62% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Hellmask final finishing slash additional multi-hit — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Hellmask final finishing slash additional multi-hit launch — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 121% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321015` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12100\|2#0\|7#10000`

  </details>

- **DARK_DEFENSE set to** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Hellmask lowers target's dark resistance*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -0.2 |

  <details><summary>raw data</summary>

  element `500321016` (ConfigTChangePropertyElementParams) · maxCount 9999, combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Hellmask detonation damage — 200% of target's max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25% of MAXHP[0] of self |

  <details><summary>raw data</summary>

  element `500321019` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#2500\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Dash Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 84% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321020` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8400\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `510200639` · JP 特性 · internal 薄金鬼特性

When an attack hits an enemy, has a chance to inflict "Corrosion". Continuously restores own Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> On hit, has a 30% chance to inflict 1 stack of "Corrosion" on enemies. While off-field, restores 25 own Energy per second. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (lasts 10s, max 20 stacks).
