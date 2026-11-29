# Lan Xiangzi — Kibo Arena

JP 蘭香子 · id `198003` · element Dark, Ice · tier 0 · race  · role  · not released

[← Lan Xiangzi](../kibo/Lan_Xiangzi.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Windblade Flurry — Trait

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

**Cooldown in the Kibo Arena:** 15 s · starts on cooldown for 4 s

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

## Shadow Might — Trait

id `509002` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in the Kibo Arena:** 12 s · starts on cooldown for 2.5 s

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
  *Developer note (machine-translated): [Final] Dark Soul Shadow Burst Formation - Damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.4% of current ATK of self |
  | 2 | none | 62.9% of current ATK of self |
  | 3 | none | 78.7% of current ATK of self |
  | 4 | none | 94.4% of current ATK of self |
  | 5 | none | 104.9% of current ATK of self |

  <details><summary>raw data</summary>

  element `50701354` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9440\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10490\|2#0\|3#0\|7#10000`

  </details>

## Shadow Claw Strike — Arena Special Skill

id `50036001` · JP 暗影の爪撃 · internal 暗影爪袭 · element Dark

Increases this Kibo's CRIT Rate and that of its Dark partner. Then repeatedly attacks enemies for Dark DMG and restores this Kibo's HP. Also inflicts "Laceration" on enemies. "Laceration": Deals Non-elemental DMG to the target every 1s.

> Increases own CRIT Rate and that of its Dark partner by {0} for 16s. The bonus rises by {1} per 100 of this Kibo's base ATK, up to {2}. Claws enemies for up to {3} of ATK as Dark DMG, then dives from the air for up to {4} of ATK as Dark DMG. The dive inflicts "Laceration" on hit. Also restores own HP equal to {5} of ATK. "Laceration": Deals Non-elemental DMG equal to {6} of the source Kibo's ATK every 1s (max 3 stacks, lasts 30s).

| Lv | {0} | {1} | {2} | {3} | {4} | {5} | {6} |
|---|---|---|---|---|---|---|---|
| 1 | 1.5% | 0.2% | 7.5% | 501.6% | 501.6% | 100% | 2% |
| 2 | 1.5% | 0.3% | 9% | 601.8% | 602% | 100% | 2% |
| 3 | 1.5% | 0.4% | 11.3% | 752.4% | 752.4% | 100% | 2% |
| 4 | 1.5% | 0.5% | 13.5% | 903% | 902.8% | 100% | 2% |
| 5 | 1.5% | 0.5% | 15% | 1003.2% | 1003.2% | 100% | 2% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive Crit Rate increase — Crit rate increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(750, 150 + 23.08% of base ATK of source) |
  | 2 | 16 s | min(900, 150 + 28.85% of base ATK of source) |
  | 3 | 16 s | min(1130, 150 + 37.69% of base ATK of source) |
  | 4 | 16 s | min(1350, 150 + 46.15% of base ATK of source) |
  | 5 | 16 s | min(1500, 150 + 51.92% of base ATK of source) |

  <details><summary>raw data</summary>

  element `500360330` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2065 `F_MIN(B,(source.ATK[4]*A)/10000+H)`

  Lv1: valueParam `1#2308\|2#750\|7#10000\|8#150`

  Lv2: valueParam `1#2885\|2#900\|7#10000\|8#150`

  Lv3: valueParam `1#3769\|2#1130\|7#10000\|8#150`

  Lv4: valueParam `1#4615\|2#1350\|7#10000\|8#150`

  Lv5: valueParam `1#5192\|2#1500\|7#10000\|8#150`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Timid Shadow Wings (pet) freeze (short)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500360101` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Vespervamp - Rapid Triple Claw - claw strike 1 (pet) — 15, knockback 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 83.6% of current ATK of self |
  | 2 | none | 100.3% of current ATK of self |
  | 3 | none | 125.4% of current ATK of self |
  | 4 | none | 150.5% of current ATK of self |
  | 5 | none | 167.2% of current ATK of self |

  <details><summary>raw data</summary>

  element `500360001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8360\|2#0\|7#10000`

  Lv2: valueParam `1#10030\|2#0\|7#10000`

  Lv3: valueParam `1#12540\|2#0\|7#10000`

  Lv4: valueParam `1#15050\|2#0\|7#10000`

  Lv5: valueParam `1#16720\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Bat - Life Steal — Life Steal*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | current ATK of self |
  | 2 | none | current ATK of self |
  | 3 | none | current ATK of self |
  | 4 | none | current ATK of self |
  | 5 | none | current ATK of self |

  <details><summary>raw data</summary>

  element `500360329` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#10000`

  Lv2: valueParam `1#10000`

  Lv3: valueParam `1#10000`

  Lv4: valueParam `1#10000`

  Lv5: valueParam `1#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Timid Shadow Wings (pet) freeze (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500360203` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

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

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Timid Shadow Wings (pet) freeze frames (small knock-up)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500360204` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Rapid Triple Claw - ground slam — 15, launch 3*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 125.4% of current ATK of self |
  | 2 | none | 150.5% of current ATK of self |
  | 3 | none | 188.1% of current ATK of self |
  | 4 | none | 225.7% of current ATK of self |
  | 5 | none | 250.8% of current ATK of self |

  <details><summary>raw data</summary>

  element `500360004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12540\|2#0\|7#10000`

  Lv2: valueParam `1#15050\|2#0\|7#10000`

  Lv3: valueParam `1#18810\|2#0\|7#10000`

  Lv4: valueParam `1#22570\|2#0\|7#10000`

  Lv5: valueParam `1#25080\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Bat Girl ground slam freeze frames 1*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500360209` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Bat Girl exclusive skill screen shake (extremely strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500360208` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill freeze (extremely long)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500360210` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Bat Girl exclusive skill screen shake (extremely strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500360207` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Dot Damage** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dot Damage Universal Bleed*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 2 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 3 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 4 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 5 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |

  <details><summary>raw data</summary>

  element `14003` (ConfigTDotDamageElementParams) · maxCount -1, combineType Overlying, combineNumber 3, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  </details>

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Rapid triple claw - claw strike 1 — 15, knockback 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40% of current ATK of self |
  | 2 | none | 40% of current ATK of self |
  | 3 | none | 40% of current ATK of self |
  | 4 | none | 40% of current ATK of self |
  | 5 | none | 40% of current ATK of self |

  <details><summary>raw data</summary>

  element `400070061` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (short)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600024` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Rapid triple claw - claw strike 2 — 15, knockback 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40% of current ATK of self |
  | 2 | none | 40% of current ATK of self |
  | 3 | none | 40% of current ATK of self |
  | 4 | none | 40% of current ATK of self |
  | 5 | none | 40% of current ATK of self |

  <details><summary>raw data</summary>

  element `400070062` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Rapid triple claw - claw strike 3 — 15, knockback 3*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40% of current ATK of self |
  | 2 | none | 40% of current ATK of self |
  | 3 | none | 40% of current ATK of self |
  | 4 | none | 40% of current ATK of self |
  | 5 | none | 40% of current ATK of self |

  <details><summary>raw data</summary>

  element `400070063` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Rapid triple claw - ground stab — 15, launch 3*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 70% of current ATK of self |
  | 2 | none | 70% of current ATK of self |
  | 3 | none | 70% of current ATK of self |
  | 4 | none | 70% of current ATK of self |
  | 5 | none | 70% of current ATK of self |

  <details><summary>raw data</summary>

  element `400070064` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill freeze (extremely long)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600027` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Bleed damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `target.ELEMENT_LAYERS[500360301]*source.ATK[0]*2000/10000` |
  | 2 | none | `target.ELEMENT_LAYERS[500360301]*source.ATK[0]*2000/10000` |
  | 3 | none | `target.ELEMENT_LAYERS[500360301]*source.ATK[0]*2000/10000` |
  | 4 | none | `target.ELEMENT_LAYERS[500360301]*source.ATK[0]*2000/10000` |
  | 5 | none | `target.ELEMENT_LAYERS[500360301]*source.ATK[0]*2000/10000` |

  <details><summary>raw data</summary>

  element `500360303` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#4920\|2#0\|7#10000`

  Lv2: valueParam `1#5910\|2#0\|7#10000`

  Lv3: valueParam `1#7380\|2#0\|7#10000`

  Lv4: valueParam `1#8860\|2#0\|7#10000`

  Lv5: valueParam `1#9850\|2#0\|7#10000`

  </details>
