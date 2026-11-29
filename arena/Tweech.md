# Tweech — Kibo Arena

JP ツイーチ · id `500605` · element Wind · tier 4 · race Unique, Feather · role Healing

[← Tweech](../kibo/Tweech.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wind bullet - damage — 20%-Wind attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `50400511` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wind Blade - Damage — 160% - Wind Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `50100312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Restorative Dust — Arena Special Skill

id `50060506` · JP 回復の粉塵 · internal 治疗粉尘 · element Wind

Continuously restores HP to nearby allied Kibo.

> Circles in the air, healing nearby allied Kibo up to 3 times. Restores 3.2% of this Kibo's Max HP per 1 heal.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Healing — target 8%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 3.2% of current Max HP of self |

  <details><summary>raw data</summary>

  element `500605003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#320\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020606` · JP 特性 · internal 信使

When using a Kibo Special Skill, increases this Kibo's Healing Bonus. Can stack. While off-field, continuously restores this Kibo's Energy.

> Using a Kibo Special Skill increases own Healing Bonus by 6%, up to 5 stacks. While waiting to be deployed, restores 25 Energy to self every second.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Flying Letter Sparrow - passive: trigger for healing amount increase after self uses a skill*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510206064`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510206065` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_HEALUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Homiro - passive healing effect increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 600 |

  <details><summary>raw data</summary>

  element `510206064` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#600\|2#0\|7#10000`

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Homiro - passive — HP Reduced by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -10% |

  <details><summary>raw data</summary>

  element `510206062` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

- **SHOOT_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Homiro - passive — Healing effect increased by 42%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 3000 |

  <details><summary>raw data</summary>

  element `510206063` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>
