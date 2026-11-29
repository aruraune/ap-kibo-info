# Tushan Xiaoyu

JP 塗山小玉 · id `500640` · element Wind, Light · tier 0 · race Unique, Beast · role Support

> A Kibo shrouded in mystery. No information is available yet.

[← index](../README.md) · [Kibo Arena version](../arena/Tushan_Xiaoyu.md)

## Special Skill

### Silkbloom Bondfire — Special Skill

id `50061001` · JP 綺芳縁火 · internal 绮芳缘火 · element Fire Attribute

Gathers flames and attacks enemies for Fire DMG. Grants all allies "Bond" and 1 Fire Mark. "Bond": Increases Fire DMG dealt. "Interwoven Bonds": Gained when "Bond" reaches 9 stacks. Further increases Fire DMG dealt.

> Gathers 3 flames to attack enemies, dealing {0} of ATK as Fire DMG per 1 flame to enemies hit. Grants all allies 1 Fire Mark and 3 stacks of "Bond". If "Interwoven Bonds" is already active, fires 2 additional spirit fox flames and 1 enhanced spirit fox flame, dealing {1} of base ATK as Fire DMG per 1 flame to enemies in the area. "Bond": Increases Fire DMG dealt by {2} per 1 stack, plus {3} for every 100 base EX Power of the inflicting Kibo, up to {4}, for 16s. "Interwoven Bonds": Gained at 9 stacks of "Bond". Increases Fire DMG dealt by an additional {5}.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} |
|---|---|---|---|---|---|---|
| 1 | 278.3% | 579.9% | 0.3% | 0.2% | 3% | 5% |
| 2 | 334% | 695.9% | 0.3% | 0.2% | 3% | 5% |
| 3 | 417.5% | 869.8% | 0.3% | 0.2% | 3% | 5% |
| 4 | 501% | 1043.8% | 0.3% | 0.2% | 3% | 5% |
| 5 | 556.7% | 1159.8% | 0.3% | 0.2% | 3% | 5% |

**Cooldown in battle:** 18 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invincible during pet ultimate*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `600041` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to damage*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `600042` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to control and knock-up*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Controller Vibration - Pet - Ultimate Cast - Light — L1, 0.15s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512004` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174004` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 9, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] Effect - Fire Attribute Damage Increase — 0.3% + (0.18% per 100 own Tuning Strength), up to 3%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(300, 30 + 18% of base MASTERY of source) |
  | 2 | -1 (as stored) | min(300, 30 + 18% of base MASTERY of source) |
  | 3 | -1 (as stored) | min(300, 30 + 18% of base MASTERY of source) |
  | 4 | -1 (as stored) | min(300, 30 + 18% of base MASTERY of source) |
  | 5 | -1 (as stored) | min(300, 30 + 18% of base MASTERY of source) |

  <details><summary>raw data</summary>

  element `520174002` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 9, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>0,10000,0)`
  - then applies element `520174009`
  - then applies element `520174006`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520174005` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (1-3 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174009` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 3 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>3,10000,0)`
  - then applies element `520174010`
  - then applies element `520174007`

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174006` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (4-6 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174010` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (1-3 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `520174015` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 6 stacks*
  - condition 13 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>6,10000,0)`
  - then applies element `520174011`
  - then applies element `520174008`

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174007` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (7-9 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174011` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (4-6 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `520174016` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - 9 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>8,10000,0)`
  - then applies element `520174012`

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174008` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed] buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174012` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed!] Effect - Fire Attribute Damage Increase — 5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |
  | 2 | -1 (as stored) | 500 |
  | 3 | -1 (as stored) | 500 |
  | 4 | -1 (as stored) | 500 |
  | 5 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `520174003` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Attribute Resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `150` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Resonance ATK boost ATK boost — ATK boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 0.5% |
  | 2 | -1 (as stored) | 0.5% |
  | 3 | -1 (as stored) | 0.5% |
  | 4 | -1 (as stored) | 0.5% |
  | 5 | -1 (as stored) | 0.5% |

  <details><summary>raw data</summary>

  element `151` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Crimson Spirit Flame - bullet damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 278.3% of current ATK of self |
  | 2 | none | 334% of current ATK of self |
  | 3 | none | 417.5% of current ATK of self |
  | 4 | none | 501% of current ATK of self |
  | 5 | none | 556.7% of current ATK of self |

  <details><summary>raw data</summary>

  element `500610002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#27830\|2#0\|7#10000`

  Lv2: valueParam `1#33400\|2#0\|7#10000`

  Lv3: valueParam `1#41750\|2#0\|7#10000`

  Lv4: valueParam `1#50100\|2#0\|7#10000`

  Lv5: valueParam `1#55670\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dreambloom Nine-Tail - Crimson Blaze Fireball - Damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |
  | 2 | none | 35% of current ATK of self |
  | 3 | none | 35% of current ATK of self |
  | 4 | none | 35% of current ATK of self |
  | 5 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `500611000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Crimson Spirit Flame - Enhanced Bullet Explosion Damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 579.9% of current ATK of self |
  | 2 | none | 695.9% of current ATK of self |
  | 3 | none | 869.8% of current ATK of self |
  | 4 | none | 1043.8% of current ATK of self |
  | 5 | none | 1159.8% of current ATK of self |

  <details><summary>raw data</summary>

  element `500610003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#57990\|2#0\|7#10000`

  Lv2: valueParam `1#69590\|2#0\|7#10000`

  Lv3: valueParam `1#86980\|2#0\|7#10000`

  Lv4: valueParam `1#104380\|2#0\|7#10000`

  Lv5: valueParam `1#115980\|2#0\|7#10000`

  </details>

## Skills

### Blazing Shot — Skill

id `501003` · JP 烈火弾 · internal 烈焰弹 · element Fire Attribute

Launches a blazing Fireball at enemies, dealing Fire DMG.

> Fires 1 blazing Fireball at enemies, dealing {0} of ATK as Fire DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 87.4% | 0% | 0% |
| 2 | 104.9% | 0% | 0% |
| 3 | 131.1% | 0% | 0% |
| 4 | 157.3% | 0% | 0% |
| 5 | 174.8% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Bomb - Damage — 70% - Fire attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 87.4% of current ATK of self |
  | 2 | none | 104.9% of current ATK of self |
  | 3 | none | 131.1% of current ATK of self |
  | 4 | none | 157.3% of current ATK of self |
  | 5 | none | 174.8% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701314` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#8740\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#10490\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#13110\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#15730\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#17480\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600012` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600025` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

### Windblade Flurry — Skill

id `504005` · JP 風刃連撃 · internal 连续风刃 · element Wind

Fires a series of wind blades at the target, dealing Wind DMG.

> Fires 6 Wind Blades at the target in succession, dealing {0} of ATK as Wind DMG per 1 blade that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 29.1% | 0% | 0% |
| 2 | 35% | 0% | 0% |
| 3 | 43.7% | 0% | 0% |
| 4 | 52.4% | 0% | 0% |
| 5 | 58.3% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Continuous Wind Blade - damage — 17%-Wind attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 29.1% of current ATK of self |
  | 2 | none | 35% of current ATK of self |
  | 3 | none | 43.7% of current ATK of self |
  | 4 | none | 52.4% of current ATK of self |
  | 5 | none | 58.3% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701306` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2910\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3500\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#4370\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5830\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Co-op Attack

### Silkbloom Spiritfox's Strike — Co-op Attack

id `50061004` · JP 綺華の霊狐の打撃 · internal 灵狐击打 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Qihua Spiritfox combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK of self |
  | 2 | none | 351.6% of current ATK of self |
  | 3 | none | 452% of current ATK of self |
  | 4 | none | 552.5% of current ATK of self |
  | 5 | none | 652.9% of current ATK of self |

  <details><summary>raw data</summary>

  element `500610001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## World / fixed-slot skills

### 风-解密技能 — world skill: Attack

id `504101` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-风 — world skill: Mining

id `700103`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-风 — world skill: Swift Step

id `700203`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-风 — slot 506

id `700303`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 光-解密技能 — slot 507

id `508101` · element Light

*No in-game name or description: the game has no player text for this skill.*

Light Puzzle Skill

> Light Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light Attribute Decryption — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `500045008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-光 — slot 508

id `700108`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50061003`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Interwoven Bonds — Trait

id `520174` · JP 繋がる縁 · internal 结缘

Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

> Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - Trigger — After casting ultimate or normal skill, stack 1 layer of [Bond]*
  - condition 11 with param 13
  - condition 11 with param 15
  - then applies element `520174004`
  - then applies element `520174004`
  - then applies element `520174005`
  - then applies element `520174005`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520174001` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |

  <details><summary>raw data</summary>

  element `520174004` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 9, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] Effect - Fire Attribute Damage Increase — 0.3% + (0.18% per 100 own Tuning Strength), up to 3%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(300, 30 + 18% of base MASTERY of source) |

  <details><summary>raw data</summary>

  element `520174002` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 9, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#1800\|2#300\|7#10000\|8#30`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>0,10000,0)`
  - then applies element `520174009`
  - then applies element `520174006`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520174005` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (1-3 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |

  <details><summary>raw data</summary>

  element `520174009` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 3 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>3,10000,0)`
  - then applies element `520174010`
  - then applies element `520174007`

  | Lv | duration |
  |---|---|
  | 1 | 16 s |

  <details><summary>raw data</summary>

  element `520174006` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (4-6 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |

  <details><summary>raw data</summary>

  element `520174010` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (1-3 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |

  <details><summary>raw data</summary>

  element `520174015` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 6 stacks*
  - condition 13 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>6,10000,0)`
  - then applies element `520174011`
  - then applies element `520174008`

  | Lv | duration |
  |---|---|
  | 1 | 16 s |

  <details><summary>raw data</summary>

  element `520174007` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (7-9 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |

  <details><summary>raw data</summary>

  element `520174011` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (4-6 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |

  <details><summary>raw data</summary>

  element `520174016` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - 9 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>8,10000,0)`
  - then applies element `520174012`

  | Lv | duration |
  |---|---|
  | 1 | 16 s |

  <details><summary>raw data</summary>

  element `520174008` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed] buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |

  <details><summary>raw data</summary>

  element `520174012` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed!] Effect - Fire Attribute Damage Increase — 5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `520174003` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0\|7#10000\|8#500`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - Bond Formed Tail Visual Trigger - Menghua Nine-Tailed Fox*
  - condition 7 with param 520174012
  - then applies element `520174021`
  - then applies element `520174025`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520174018` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed] Tail Visual - Menghua Nine-Tailed Fox*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |

  <details><summary>raw data</summary>

  element `520174021` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - Bond Formed Switch Ultimate Sub-skill - Menghua Nine-Tailed Fox — Switch to enhanced form*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |

  <details><summary>raw data</summary>

  element `520174025` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

[other Kibo with this trait](../traits/Interwoven_Bonds_520174.md)

### 锁血 — Trait

id `500111`

*No in-game name or description: the game has no player text for this skill.*

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Special** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Chimera HP lock — Used in prologue*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `400011159` (ConfigTSpecialElementParams) · combineType Cover, elementType SpecialElement

  </details>

[other Kibo with this trait](../traits/锁血.md)
