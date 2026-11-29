# Sapphiras — Kibo Arena

JP サピーラス · id `500714` · element Ice, Earth · tier 4 · race Unique, Beast · role Support

[← Sapphiras](../kibo/Sapphiras.md) · [arena index](README.md)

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

## A rotation of Sapphiras — Arena Special Skill

id `50071404` · JP サピーラスの回旋 · internal 蓝角旋转 · element Ice

Attacks enemies, dealing Ice DMG and inflicting "Freeze". "Freeze": The target cannot act.

> Spins and attacks ahead, firing icicles and dealing up to 387% of ATK as Ice DMG on hit. Each 1 icicle stays on the ground for 5s. On hit, deals Ice DMG equal to 130% of ATK and inflicts "Freeze" for 3s. "Freeze": The target cannot act.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sapphiras Blue Horn Charge - Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 165% of current ATK of self |

  <details><summary>raw data</summary>

  element `500714007` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16500\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Sapphiras Blue Horn Charge - Explosion Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 222% of current ATK of self |

  <details><summary>raw data</summary>

  element `500714011` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#22200\|2#0\|7#10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Sapphiras Blue Horn Spike Shot - Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 130% of current ATK of self |

  <details><summary>raw data</summary>

  element `500714008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13000\|2#0\|7#10000`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Reduce target's ATK debuff*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | -5% |

  <details><summary>raw data</summary>

  element `500714009` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 3, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-500\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020715` · JP 特性 · internal 冰刺护甲

When taking DMG, deals Ice DMG to nearby enemies and inflicts "Frostbite". "Frostbite": Reduces the target's Healing Received. Stacks.

> When taking DMG, deals Ice DMG equal to 50% of ATK to nearby enemies and inflicts 5 stacks of "Frostbite". Can trigger up to 1 time every 5s. "Frostbite": Reduces the bearer's Healing Received by 1.6% per 1 stack. Lasts 12s, max 50 stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Blue Crystal Spike - Ice Crystal Shell - Triggered on hit*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510207153` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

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

  Lv1: valueParam `1#-160\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Cobaltag - trait Ice Spike explosion damage — 50%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 50% of current ATK of self |

  <details><summary>raw data</summary>

  element `510207154` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#5000\|2#0\|7#10000`

  </details>

- **Shield** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Cobaltag - Resonance Shield - add shield — Shield equal to 5% Max HP*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 6% of current Max HP of target |

  <details><summary>raw data</summary>

  element `510207152` (ConfigTShieldElementParams) · combineType Cover, combineNumber -1, elementType ShieldElement

  shield: formula 108 `(target.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#600\|2#10000\|7#10000`

  </details>
