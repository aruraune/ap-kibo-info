# Galtigar — Kibo Arena

JP ガルティガー · id `500256` · element Ice · tier 5 · race Unique, Beast · role Attack

[← Galtigar](../kibo/Galtigar.md) · [arena index](README.md)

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

## Ice Fang Sweep — Arena Special Skill

id `50025604` · JP 氷牙のなぎ払い · internal 冰牙横扫 · element Ice

Increases this Kibo's CRIT DMG and repeatedly attacks enemies, dealing Ice DMG.

> Increases own CRIT DMG dealt by 40% for 16s. Also repeatedly attacks enemies, dealing up to 660% of ATK as Ice DMG.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Crit DMG increased by 2 — Crit DMG increased by [9.18%] for 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 4000 |

  <details><summary>raw data</summary>

  element `500256013` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 11 `A`

  Lv1: valueParam `1#4000\|2#0\|7#10000`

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
  *Developer note (machine-translated): [Arena] Exclusive - Galtigar Slash (Right 1) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 120% of current ATK of self |

  <details><summary>raw data</summary>

  element `500256007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Galtigar Slash (Left 2) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 150% of current ATK of self |

  <details><summary>raw data</summary>

  element `500256008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#15000\|2#0\|7#10000`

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
  *Developer note (machine-translated): [Arena] Exclusive - Galtigar Ice Fang — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 185% of current ATK of self |

  <details><summary>raw data</summary>

  element `500256009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#18500\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Galtigar Ice Surface Shatter — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 205% of current ATK of self |

  <details><summary>raw data</summary>

  element `500256010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20500\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `5102256` · JP 特性 · internal 冰牙

Inflicts "Chill" when dealing DMG to an enemy. "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

> Dealing DMG to an enemy inflicts 3 stacks of "Chill" (cooldown: 0.2s). "Chill": At 10 stacks, becomes "Freeze". "Freeze": The target cannot act.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sharpfang Tiger Trait*
  - then applies element `50300007`
  - then applies element `50300002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510225602` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Inject 3 stacks of Freeze ailment accumulation*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `50300007` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze ailment accumulation*

  | Lv | duration |
  |---|---|
  | 1 | 10 s |

  <details><summary>raw data</summary>

  element `50300001` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 10, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Trigger on detecting Freeze ailment accumulation stacks*
  - condition 7 with param 50300001
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[50300001]>9,10000,0)`
  - then applies element `50300003`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `50300002` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: mutually exclusive (互斥)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze buff - 3s - has floating text — Encapsulate buff icon, Freeze ailment cleanse, Freeze control effect*

  | Lv | duration |
  |---|---|
  | 1 | 3 s |

  <details><summary>raw data</summary>

  element `50300003` (ConfigTBuffElementParams) · maxCount -1, combineType MutuallyExclusive, combineNumber 1, elementType BuffElement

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

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Cleanse all + immunity to Freeze ailment accumulation*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |

  <details><summary>raw data</summary>

  element `50300004` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>
