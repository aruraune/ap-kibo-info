# Starmy of the Perishing Light — Kibo Arena

JP 滅びゆく光のスターミィ · id `500753` · element Dark, Fire Attribute · tier 4 · race Unique, Beast · role Support

[← Starmy of the Perishing Light](../kibo/Starmy_of_the_Perishing_Light.md) · [arena index](README.md)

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

## Falling Light — Arena Special Skill

id `50075304` · JP 滅びゆく光 · internal 流光烬灭 · element Dark

Fires a barrage of starlight projectiles, dealing Dark DMG to enemies. Deals additional DMG based on the number of "Corrosion" stacks on the target. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second.

> Releases all stored starlight energy and fires starlight shots at enemies, dealing up to 542% of ATK as Dark DMG. If an enemy hit has "Corrosion", deals additional Dark DMG equal to 24% of ATK per 1 stack of "Corrosion". "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Cooldown in the Kibo Arena:** 8.833 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Kirami exclusive skill damage (small) — 6%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500753058` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2500\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Kirami exclusive skill damage (large) — 40%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 92% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500753059` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#9200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Night Meow exclusive - extra damage based on enemy's [Corrosion] stacks (large) — For each Corrosion stack, additionally add damage equal to 10% of own physical attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*2400/10000` |

  <details><summary>raw data</summary>

  element `500753061` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#2400\|2#0\|7#500360317\|9#2400`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Night Meow exclusive - extra damage based on enemy's [Corrosion] stacks (small) — For each Corrosion stack, additionally add damage equal to 5% of own physical attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*2400/10000` |

  <details><summary>raw data</summary>

  element `500753062` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#2400\|2#0\|7#500360317\|9#2400`

  </details>

## Trait — Arena Trait

id `51020753` · JP 特性 · internal 星落

Dealing DMG to an enemy has a chance to inflict "Corrosion". Continuously restores own Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second.

> Dealing DMG to an enemy has a 30% chance to inflict "Corrosion". While off-field, restores 25 Energy to self every second. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the target's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.
