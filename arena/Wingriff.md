# Wingriff — Kibo Arena

JP ウィングリフ · id `500056` · element Wind, Light · tier 6 · race Unique, Beast · role Attack

[← Wingriff](../kibo/Wingriff.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Gale's Sacred Feather — Arena Special Skill

id `50005604` · JP 疾風の聖羽 · internal 疾风圣羽 · element Wind

Fires a barrage of feathers ahead and detonates them, dealing Wind DMG repeatedly and restoring this Kibo's Energy.

> Fires 9 feathers forward, dealing Wind DMG equal to 78% of ATK per 1 feather. Also detonates the remaining feathers, dealing Wind DMG equal to 62.4% of ATK. Restores 100 Energy to self.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wing Attack - bullet damage — Wind attribute damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 78% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500056005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7800\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wing Attack - Storm Damage — Wind attribute damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 62.4% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500056007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6240\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Wingriff - ultimate energy recovery*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `500056012` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020056` · JP 特性 · internal 狂风不息

Gains 1 stack of "Stored Wind" each time a Kibo Special Skill is used. Can stack. At certain stack counts, "Stored Wind" enhances that Kibo Special Skill. "Stored Wind": Each 1 stack increases the holder's Kibo Special Skill DMG and Energy recovery.

> Gains 1 stack of "Stored Wind" each time a Kibo Special Skill is used (max 20 stacks). At certain stack counts, "Stored Wind" enhances that Kibo Special Skill: 5 stacks: When using a Special Skill, summons 1 additional tornado that moves toward the target, dealing Wind DMG equal to 160% of ATK. 10 stacks: When using a Special Skill, summons 1 additional tornado that moves toward the target, dealing Wind DMG equal to 160% of ATK. 15 stacks: All DMG dealt gains 20% DEF Penetration. "Stored Wind": Each 1 stack increases Kibo Special Skill DMG by 1.5% and Energy recovery by 10%.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Wingriff - Relentless Gale - skill damage increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 150 |

  <details><summary>raw data</summary>

  element `510200561` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 20, frequency 1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#150\|2#0\|7#10000`

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Wingriff - Relentless Gale - skill energy recovery increase (stacks only)*

  | Lv | duration |  |
  |---|---|
  | 1 | -0.001 s |  |

  <details><summary>raw data</summary>

  element `510200562` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 20, elementType BuffElement

  Lv1: valueParam `1#300\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Wingriff - Relentless Gale - damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `510200564` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4000\|2#0\|7#10000`

  </details>

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Wingriff - Relentless Gale - defense penetration*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 2000 |

  <details><summary>raw data</summary>

  element `510200567` (ConfigTChangePropertyElementParams) · combineType Cover, frequency 1, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Windwing Griffon - Ceaseless Gale - Skill energy regen (actual increase)*

  | Lv | duration |  |
  |---|---|
  | 1 | none |  |

  <details><summary>raw data</summary>

  element `510200570` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  Lv1: valueParam `1#10\|2#0\|7#10000`

  </details>
