# Great Wolf Ur — Kibo Arena

JP 大狼ウル · id `501018` · element Ice · tier 5 · race Unique, Beast · role Attack

[← Great Wolf Ur](../kibo/Great_Wolf_Ur_501018.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal 冰锥 · element Ice

Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Ice Spike - Damage — 20% - Ice Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `503001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Ice Spear — Skill

id `5030013` · JP 氷の槍 · internal 冰矛 · element Ice

Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Ice Attribute) - Damage — 160% - Ice Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `50300311` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Ice Pillar Storm — Arena Special Skill

id `50035605` · JP 氷柱ストーム · internal 冰锥风暴 · element Ice

Attacks with ice pillars multiple times, dealing Ice DMG and inflicting "Freeze" on enemies hit.

> Conjures an Ice Pillar Tempest and fires 3 waves of pillars. Each wave deals Ice DMG equal to 24% of ATK 9 times. Then fires a giant ice pillar, dealing Ice DMG equal to 137% of ATK and inflicting "Freeze" for 3s on enemies hit. When the giant pillar bursts, it deals Ice DMG equal to 152% of ATK. "Freeze": The target cannot act.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Great Wolf Ur - big bullet freeze frame — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500356004` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber 1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600012` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Great Wolf Ur - small bullet damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 24% of current ATK of self |

  <details><summary>raw data</summary>

  element `500356009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2400\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Great Wolf Ur - large bullet damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 137% of current ATK of self |

  <details><summary>raw data</summary>

  element `500356010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#13700\|2#0\|7#10000`

  </details>

- **Control** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze effect - 3s (has floating text)*

  | Lv | duration |
  |---|---|
  | 1 | 3 s |

  <details><summary>raw data</summary>

  element `50300012` (ConfigTControlElementParams) · combineType Block, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Great Wolf Ur - large bullet ground break damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 152% of current ATK of self |

  <details><summary>raw data</summary>

  element `500356012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#15200\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020356` · JP 特性 · internal 霜爪

Continuously restores this Kibo's Energy while off-field. Dealing DMG to enemies inflicts "Frostbite". Stacks. "Frostbite": Reduces the target's Healing Received.

> While off-field, restores 25 Energy to self every second. Dealing DMG to an enemy inflicts 1 stack of "Frostbite". "Frostbite": Reduces the bearer's Healing Received by 1.6% per 1 stack. Lasts 12s, max 50 stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Ur - Wolf God Descent - attack trigger — Apply 1 stack of Chill to the target*
  - then applies element `510203562`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510203561` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Ulr Wolf God Descent - Chill — Reduce healing received by 1%*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510203562` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 50, elementType BuffElement

  </details>

- **SUFFER_HEALUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Chill - healing received reduced — 1%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 12 s | -160 |

  <details><summary>raw data</summary>

  element `510203563` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 50, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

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
