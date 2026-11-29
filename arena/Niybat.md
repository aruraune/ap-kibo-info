# Niybat — Kibo Arena

JP ニィバット · id `500574` · element Dark, Wind · tier 5 · race Fantasy, Spirit · role Attack

[← Niybat](../kibo/Niybat.md) · [arena index](README.md)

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

## Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame bullet (Dark attribute) - damage — 160%-Dark attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `509002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Night Ambush — Arena Special Skill

id `50057404` · JP 暗夜襲撃 · internal 暗夜袭 · element Dark

Deals Dark DMG to nearby enemies. Restores this Kibo's HP based on the "Corrosion" stacks on itself and its target. "Corrosion": Deals Non-elemental DMG and Fixed DMG to the target every 1s. Stacks.

> Builds up energy and detonates it, dealing Dark DMG equal to 267% of ATK to nearby enemies. Each time this Kibo Special Skill hits, restores HP equal to 3% of this Kibo's ATK per 1 stack of "Corrosion" on itself and the target. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Cooldown in the Kibo Arena:** 5 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Freeze Frame** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Small Freeze Frame*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500574002` (ConfigTFreezeFrameElementParams) · combineType Cover, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Continuous Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 78% of current ATK of self |

  <details><summary>raw data</summary>

  element `500574007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7800\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Niybat Skill Screen Shake (Small)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500574005` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Timid Shadow Wings - Heal based on enemy's [Corrosion] stacks — Heal for [enemy Corrosion stacks] * 30% ATK HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*300/10000` |

  <details><summary>raw data</summary>

  element `510468010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Timid Shadow Wings - Heal based on own [Corrosion] stacks — Heal for [own Corrosion stacks] * 30% ATK HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.ELEMENT_LAYERS[500360317]*source.ATK[0]*300/10000` |

  <details><summary>raw data</summary>

  element `510468011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 119 `source.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Dash Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 126% of current ATK of self |

  <details><summary>raw data</summary>

  element `500574012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12600\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Large Freeze Frame*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500574000` (ConfigTFreezeFrameElementParams) · combineType Cover, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Burst Major Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 63% of current ATK of self |

  <details><summary>raw data</summary>

  element `500574008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6300\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Niybat - Skill Screen Shake (Large)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500574010` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Lifesteal damage - First hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `500575000` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

## Trait — Arena Trait

id `51020361` · JP 特性 · internal 暗影血翼

The lower its HP, the more its ATK increases. While off-field, continuously restores own Energy. When dealing Dark DMG to an enemy, applies 1 stack of "Corrosion" each to self and the enemy. "Corrosion": Deals Non-elemental DMG and guaranteed DMG to the target every second. Can stack.

> Increases own ATK by 0.3% for every 1% HP lost. While off-field, restores 25 Energy to self every second. When dealing Dark DMG to an enemy, inflicts 1 stack of "Corrosion" on self and enemy. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the target's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: block (阻挡)
  *Developer note (machine-translated): Wing of the Timid Shadow - gains attack each second based on HP*
  - then applies element `510468013`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510468014` (ConfigTTriggerElementParams) · combineType Block, combineNumber 1, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Timid Shadow Wings - ATK increases based on lost HP — For every 3% HP lost, ATK +1.5%, up to +150% ATK*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1 s | `F_MIN(3000/10000,(self.MAXHP[0]-self.CURRENT_HEALTH)/self.MAXHP[0]*3000/10000)` |

  <details><summary>raw data</summary>

  element `510468013` (ConfigTChangePropertyElementParams) · maxCount 9999, combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 240 `F_MIN(B/10000,(self.MAXHP[0]-self.CURRENT_HEALTH)/self.MAXHP[0]*A/10000)`

  Lv1: valueParam `1#3000\|2#3000\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wing of the Timid Shadow deals damage and applies Corrosion*
  - condition 4 with param 1
  - condition 4 with param 2
  - condition 4 with param 3
  - condition 4 with param 4
  - then applies element `500360317`
  - then applies element `500360317`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510468016` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Corrosion — Within 10s, deals 0.4% max HP damage per second, 20% of which is true damage*

  | Lv | duration |
  |---|---|
  | 1 | 10 s |

  <details><summary>raw data</summary>

  element `500360317` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 20, elementType BuffElement

  </details>

- **Trigger** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Corrosion base trigger — Triggers once every 1s*
  - then applies element `500360321`
  - then applies element `500360322`

  | Lv | duration |
  |---|---|
  | 1 | 114.514 s |

  <details><summary>raw data</summary>

  element `500360320` (ConfigTTriggerElementParams) · combineType Overlying, combineNumber 1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Corrosion damage - non-true damage — Damage of 0.32% max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360317]*target.MAXHP[0]*32/10000` |

  <details><summary>raw data</summary>

  element `500360321` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 122 `target.ELEMENT_LAYERS[H]*target.MAXHP[0]*I/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Corrosion damage - true damage — True damage of 0.08% max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360317]*target.MAXHP[0]*8/10000` |

  <details><summary>raw data</summary>

  element `500360322` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 122 `target.ELEMENT_LAYERS[H]*target.MAXHP[0]*I/10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Timid Shadow Wings - Heal based on enemy's [Corrosion] stacks — Heal for [enemy Corrosion stacks] * 30% ATK HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360317]*source.ATK[0]*300/10000` |

  <details><summary>raw data</summary>

  element `510468010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#0\|2#0\|7#10000\|8#500360317\|9#300`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Timid Shadow Wings - Heal based on own [Corrosion] stacks — Heal for [own Corrosion stacks] * 30% ATK HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.ELEMENT_LAYERS[500360317]*source.ATK[0]*300/10000` |

  <details><summary>raw data</summary>

  element `510468011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 119 `source.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#0\|2#0\|7#10000\|8#500360317\|9#300`

  </details>
