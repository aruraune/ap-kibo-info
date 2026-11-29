# Graintarg — Kibo Arena

JP グレイターグ · id `500421` · element Wood Attribute, Earth · tier 5 · race Unique, Scale · role Healing

[← Graintarg](../kibo/Graintarg.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Flying Leaf - damage — 20% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `505001201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rock Throw - Damage — 160%-Earth attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `50600312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Sowing Season — Arena Special Skill

id `50042104` · JP 種まきの季節 · internal 播种季节 · element Wood Attribute

Fires wheat seeds, restoring Energy and HP to nearby allied Kibo. Also grants on-field allied Kibo an effect that restores their this Kibo's Energy every 1s while waiting to deploy. Can stack.

> Fires wheat seeds that restore HP equal to 2% of this Kibo's Max HP and 18 Energy to nearby allied Kibo, a total of 5 times. Also grants on-field allied Kibo 1 stack of a buff that restores 10 of their own Energy per second while off-field (max 3 stacks).

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **SPR_SEC_BACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Graintarg - Increase Off-field Energy Regen*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 2 |

  <details><summary>raw data</summary>

  element `500419007` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Graintarg - Restore HP — 5% max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2% of current Max HP of target |

  <details><summary>raw data</summary>

  element `500421006` (ConfigTDamageElementParams) · maxCount 1, combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#200\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Graintarg - Increase Energy — 20*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 1800% |

  <details><summary>raw data</summary>

  element `500421005` (ConfigTSpElementParams) · maxCount 1, combineType Cover, combineNumber 1, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#18\|2#0\|7#10000`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Immunity Buff — Immune to the energy element of its own ultimate*

  | Lv | duration |
  |---|---|
  | 1 | 5 s |

  <details><summary>raw data</summary>

  element `500421009` (ConfigTImmuneElementParams) · combineType Cover, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Graintarg - Increase Energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 2000% |

  <details><summary>raw data</summary>

  element `500421000` (ConfigTSpElementParams) · combineType Cover, combineNumber 1, elementType SpElement

  cooldown change (SetCoolDown): formula 3 `A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Graintarg - Restore HP — Percentage-based fixed healing*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current Max HP of self |

  <details><summary>raw data</summary>

  element `500421001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Graintarg - Increase Energy (Mature)*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 2000% |

  <details><summary>raw data</summary>

  element `500421002` (ConfigTSpElementParams) · combineType Cover, combineNumber 1, elementType SpElement

  cooldown change (SetCoolDown): formula 3 `A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Graintarg - Restore HP (Mature) — Percentage-based fixed healing*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current Max HP of self |

  <details><summary>raw data</summary>

  element `500421003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  </details>

## Trait — Arena Trait

id `51020421` · JP 特性 · internal 播种

While on-field, periodically restores Deployment Cost.

> While on-field, restores 1 Deployment Cost every 15s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Rookie - while on the field, restore action points every 15s*
  - then applies element `510200245`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200241` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Change Ki Bo Versus Cost** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Rookie - restore action points — Immediately gain 1 COST*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `510200245` (ConfigTChangeKiBoVersusCostParams) · combineType Cover, combineNumber -1, elementType ChangeKiBoVersusCostElement

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Graintarg - Max HP increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20% |

  <details><summary>raw data</summary>

  element `510204211` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
