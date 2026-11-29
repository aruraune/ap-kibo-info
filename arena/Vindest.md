# Vindest — Kibo Arena

JP バインデスト · id `500149` · element Wood Attribute · tier 1 · race Fantasy, Elemental · role Attack

[← Vindest](../kibo/Vindest.md) · [arena index](README.md)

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

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Energy Orb - damage — 160%-Wood element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `50500312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Energy Orb Rework - damage — 12.5% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 12.5% of current ATK of self |

  <details><summary>raw data</summary>

  element `50513101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Overgrowing Vines — Arena Special Skill

id `50014905` · JP 繁茂する蔓 · internal 繁生枝蔓 · element Wood Attribute

Attacks enemies, dealing Wood DMG and inflicting "Bind". "Bind": The target cannot move.

> Summons branches that strike ahead, dealing Wood DMG equal to 342% of ATK to enemies and inflicting "Bind" for 5s. "Bind": The bearer cannot move.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Branching Bloom - damage over time — 5% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 342% of current ATK of self |

  <details><summary>raw data</summary>

  element `500149005` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#34200\|2#0\|7#10000`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Bind control effect*

  | Lv | duration |
  |---|---|
  | 1 | 5 s |

  <details><summary>raw data</summary>

  element `500149006` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 11 `A` (ms)

  Lv1: valueParam `1#5000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020149` · JP 特性 · internal 能量充盈

While on-field, increases the Energy Recovery Efficiency of allied Wood Kibo on the field. When near death, restores Energy to allied Wood Kibo. Continuously restores this Kibo's Energy while off-field.

> While on-field, increases Energy Recovery Efficiency of allied Wood Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Wood Kibo. While off-field, restores 25 own Energy per second.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Vine Spirit Doll - Energy Full - Death Trigger — All allied Kibo recover 300 energy*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510201491` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger*
  - then applies element `510202468`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202466` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 25 |

  <details><summary>raw data</summary>

  element `510202463` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger 2*
  - then applies element `510202463`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202467` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Immune to Charge*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `510202468` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Vine Spirit Doll - Increase ally energy recovery*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510201492` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Vine Sprite - Energy Surge - death energy regen — Instantly gain 300 energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 30000% |

  <details><summary>raw data</summary>

  element `510201494` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#300\|2#0\|7#10000`

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): HP increased by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 30% |

  <details><summary>raw data</summary>

  element `5102102` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Trigger** · re-apply: mutually exclusive (互斥)
  *Developer note (machine-translated): Self exits field (trigger) — Triggers after casting ultimate*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `5102103`

  | Lv | duration |
  |---|---|
  | 1 | 114.514 s |

  <details><summary>raw data</summary>

  element `5102104` (ConfigTTriggerElementParams) · combineType MutuallyExclusive, combineNumber -1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Self exits field — 200%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 200% of current Max HP of self |

  <details><summary>raw data</summary>

  element `5102103` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Natural Decay III - Ultimate damage increase — 70%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 7000 |

  <details><summary>raw data</summary>

  element `51020105` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **SPGETUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Vine Sprite - Energy Surge - energy regen effect — Wood attribute Kibo energy regen efficiency +20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 2 s | 2000 |

  <details><summary>raw data</summary>

  element `510201493` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
