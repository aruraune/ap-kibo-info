# Jadeion — Kibo Arena

JP ジェイディオン · id `500871` · element Ice · tier 8 · race Unique, Scale · role Support

[← Jadeion](../kibo/Jadeion.md) · [arena index](README.md)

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

## Frost Blossom Flurry — Arena Special Skill

id `50087110` · JP 氷華乱舞 · internal 冰菱矩阵 · element Ice

Fires multiple clusters of ice, dealing Ice DMG to enemies, increasing their Ice DMG Taken, and inflicting "Chill". "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

> Fires multiple clusters of ice, dealing up to 634% of ATK as Ice DMG and increasing enemy Ice DMG Taken by 20% for 16s. Also inflicts up to 10 stacks of "Chill". "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Ice Rhombus Matrix - high damage — X% - Ice attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 122% of current ATK of self |

  <details><summary>raw data</summary>

  element `500871006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12200\|2#0\|7#10000`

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

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze ailment accumulation*

  | Lv | duration |
  |---|---|
  | 1 | 10 s |

  <details><summary>raw data</summary>

  element `50300001` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 10, elementType BuffElement

  </details>

- **ICE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Ice Rhombus Matrix - ice resistance decreased — Ice resistance decreased [5% + Overlimit Intensity/100*2%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -0.2 |

  <details><summary>raw data</summary>

  element `500871007` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Generic Ice attribute - Inject 5 stacks of Freeze ailment accumulation*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `50300009` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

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
  *Developer note (machine-translated): [Arena] Ice Rhombus Matrix - low damage — 15% - Ice attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 30% of current ATK of self |

  <details><summary>raw data</summary>

  element `500871008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Super Ice Laser - drone laser damage — 15% - Ice attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15% of current ATK of self |

  <details><summary>raw data</summary>

  element `500871004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Rhombus Matrix - Ice laser damage — X% - Ice attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.3% of current ATK of self |

  <details><summary>raw data</summary>

  element `500871001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **ICE_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Deprecated] Ice Rhombus Matrix - Ice resistance down — Ice resistance decreased [5% + Overlimit Intensity/100*2%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | max(-1500, -500 − 2% of base MASTERY of source) |

  <details><summary>raw data</summary>

  element `500871002` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2081 `F_MAX(B,(source.MASTERY[4]*A)/10000+H)`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Deprecated] Ice Rhombus Matrix - Freeze for 2s*

  | Lv | duration |
  |---|---|
  | 1 | 2 s |

  <details><summary>raw data</summary>

  element `500871003` (ConfigTControlElementParams) · combineType Cover, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

## Trait — Arena Trait

id `51020871` · JP 特性 · internal 玉鳞玄龙-冰天气

On entering the field, changes the weather to "Frost and Snow". "Frost and Snow": Increases Ice DMG dealt by all on-field Ice Kibo and continuously applies "Chill" to on-field Kibo of other elements. "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

> On entry, resonates with a Star Vessel to change the weather to "Frost and Snow" for 30s. "Frost and Snow": All Ice Kibo on the field deal 30% more Ice DMG. All other Kibo on the field gain 1 stack of "Chill" every second. "Chill": At 10 stacks, becomes "Freeze". "Freeze": The bearer cannot act.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Triggers weather when Jadeion enters the field*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510208714` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Weather Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Weather control - Ice attribute*

  | Lv | duration |
  |---|---|
  | 1 | 30 s |

  <details><summary>raw data</summary>

  element `510208711` (ConfigTWeatherControlElementParams) · combineType Cover, elementType WeatherControlElement

  </details>
