# Kukul — Kibo Arena

JP クックル · id `500305` · element Wind, Water Attribute · tier 6 · race Unique, Feather · role Attack

[← Kukul](../kibo/Kukul.md) · [arena index](README.md)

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

## Great Whirlwind — Arena Special Skill

id `50030505` · JP 大旋風 · internal 大风旋 · element Wind

Creates a storm field, dealing Wind DMG to enemies inside and inflicting "Armor Break". Can stack. When the field expires, removes "Armor Break" from enemies and deals Wind DMG based on the number of stacks removed. "Armor Break": Increases the target's DMG Taken.

> Creates a storm field, dealing up to 380% of ATK as Wind DMG and applying 1 stack of "Armor Break" to enemies inside (max 150 stacks, lasts 15s). When the field expires, removes all stacks of "Armor Break" from enemies inside and deals Wind DMG equal to 25% of ATK per 1 stack. "Armor Break": Increases the target's DMG Taken by 1%.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Wind Play - damage over time — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500305005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Wind Play - burst — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 220% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500305007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#22000\|2#0\|7#10000`

  </details>

- **WIND_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Reduce enemy wind resistance — 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -1000 |

  <details><summary>raw data</summary>

  element `500305011` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kuku exclusive 1 - Wind Play - spear pull — 36%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25% of ELEMENT_LAYERS[500518022] of target |

  <details><summary>raw data</summary>

  element `500305012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 113 `(target.ELEMENT_LAYERS[H])*I/10000`

  Lv1: valueParam `7#10000\|8#500518022\|9#2500`

  </details>

## Trait — Arena Trait

id `51020306` · JP 特性 · internal 柔软躯体

Reduces Max HP and increases Kibo Special Skill DMG. Continuously restores this Kibo's Energy while waiting to be deployed.

> Reduces own Max HP by 10% and increases Kibo Special Skill DMG by 10%. While off-field, restores 25 Energy to self every second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): HP Reduced by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -10% |

  <details><summary>raw data</summary>

  element `510203061` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): Skill Damage Increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 1000 |

  <details><summary>raw data</summary>

  element `510203062` (ConfigTChangePropertyElementParams) · combineType Block, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>
