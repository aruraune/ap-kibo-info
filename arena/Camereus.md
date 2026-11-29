# Camereus — Kibo Arena

JP カメレウス · id `500035` · element Wood Attribute · tier 2 · race Common · role Support

[← Camereus](../kibo/Camereus.md) · [arena index](README.md)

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

## Stalwart Protection — Arena Special Skill

id `500035105` · JP 厚い守護 · internal 厚实守护 · element Wood Attribute

Taunts nearby enemies and increases DEF of allied Kibo on the field. Also grants those Kibo a buff that restores their this Kibo's Energy every second while off-field.

> Taunts nearby enemies and increases the DEF of allied Kibo on the field by 30% for 6s. Also grants those allies 1 stack of a buff that restores 10 Energy to them every second while off-field. Max 3 stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **SPR_SEC_BACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Leafcrown Camel - Increase backline energy regen*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 10 |

  <details><summary>raw data</summary>

  element `500035034` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#10\|2#0\|7#10000`

  </details>

- **DEF +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical defense increased 38% for 6s — Leafcrown Camel exclusive 1*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 6 s | 30% |

  <details><summary>raw data</summary>

  element `500035029` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive - Taunt — 10s*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |

  <details><summary>raw data</summary>

  element `500035027` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 5 `A` (ms)

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invincible during pet ultimate*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `600041` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to damage*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |

  <details><summary>raw data</summary>

  element `600042` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to control and knock-up*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

## Trait — Arena Trait

id `51020035` · JP 特性 · internal 叶甲

Increases nearby allies' ATK. Wood allies also gain Healing Received.

> Increases nearby allies' ATK by 10%. Wood allies also gain 15% Healing Received.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Leaf-Crown Camel - Unity Aura*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200356` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Attack buff effect — Attack increased 6%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 10% |

  <details><summary>raw data</summary>

  element `510200352` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **MATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Attack buff effect — Attack increased 6%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1.5 s | 6% |

  <details><summary>raw data</summary>

  element `510200353` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID MATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **SUFFER_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unity - Healing received buff effect — Healing received increased 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1500 |

  <details><summary>raw data</summary>

  element `510200354` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1500\|2#0\|7#10000`

  </details>
