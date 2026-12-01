# Drablaze

<img src="../img/kibo/500766.png" width="256" alt="Drablaze">

JP ドラグブレイズ · id `500766` · element Fire Attribute · tier 6 · race Unique, Scale · role Attack

> Drablaze rules over volcanoes and magma. Its sturdy shell can withstand any heat, and its fiery breath melts solid rock. Noble and never cruel, Drablaze guards its fiery domain and preserves the balance there. Unless provoked, it won't leave its territory of its own accord. Legend has it that anyone who earns Drablaze's approval may ride on its back, crossing blazing magma and seas of fire as if riding a moving volcano.

[← index](../README.md) · [Kibo Arena version](../arena/Drablaze.md)

## Evolution

| <img src="../img/kibo/500764.png" width="96" alt=""><br>[Draphy](../kibo/Draphy.md) | → Lv40 | <img src="../img/kibo/500765.png" width="96" alt=""><br>[Draforg](../kibo/Draforg.md) | → Lv60 | <img src="../img/kibo/500766.png" width="96" alt=""><br>**Drablaze** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Smithing | 10–70 |
| Mining | 10–70 |

Home talents: Mining Pioneer I–III, Mining Intuition I–III, Reliable Light Eater I–III, Forging Pioneer I–III, Reliable Light Eater I–III

## Special Skill

### Dragonfire Descent — Special Skill

<img src="../img/skill/tex_icon_petskill_500766_01_1.png" width="48" alt="">

id `50076601` · JP 竜炎降臨 · internal 龙炎降世 · element Fire Attribute

Increases CRIT Rate and CRIT DMG for this Kibo and Fire partner. Then repeatedly attacks enemies, dealing Fire DMG.

> Grants self and Fire partner "Wildfire", increasing CRIT Rate by {0} and CRIT DMG by {1} for 16s. A fire dragon descends from the sky and slams into the target area, dealing up to {2} of ATK as Fire DMG to enemies. It then breathes scorching fire, dealing up to {3} of ATK as Fire DMG to enemies. Its breath leaves embers that explode after the 2nd sweep, dealing up to {4} of ATK as additional Fire DMG to enemies in the area.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 8% | 15% | 407.3% | 542.3% | 407.3% |
| 2 | 9.6% | 18% | 488.5% | 651.7% | 488.6% |
| 3 | 12% | 22.5% | 610.8% | 814.2% | 610.7% |
| 4 | 14.4% | 27% | 733.1% | 977.7% | 733.1% |
| 5 | 16% | 30% | 814.3% | 1086.1% | 814.4% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate cast-Heavy — L5, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512002` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ground Slam Long Knockback damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 135.7% of current ATK[0] of self |
  | 2 | none | 162.9% of current ATK[0] of self |
  | 3 | none | 203.6% of current ATK[0] of self |
  | 4 | none | 244.3% of current ATK[0] of self |
  | 5 | none | 271.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500766032` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13570\|2#0`

  Lv2: valueParam `1#16290\|2#0`

  Lv3: valueParam `1#20360\|2#0`

  Lv4: valueParam `1#24430\|2#0`

  Lv5: valueParam `1#27150\|2#0`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Freeze Frame - 8/4 — 8-frame freeze/4 follow-up frames*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500766043` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ground Slam Long Knockback damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 67.9% of current ATK[0] of self |
  | 2 | none | 81.4% of current ATK[0] of self |
  | 3 | none | 101.8% of current ATK[0] of self |
  | 4 | none | 122.2% of current ATK[0] of self |
  | 5 | none | 135.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500766040` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6790\|2#0`

  Lv2: valueParam `1#8140\|2#0`

  Lv3: valueParam `1#10180\|2#0`

  Lv4: valueParam `1#12220\|2#0`

  Lv5: valueParam `1#13570\|2#0`

  </details>

- **Fx** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Exclusive] - Ground slam screen shake — Y-axis*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500766031` (ConfigTFxElementParams) · combineType Cover, combineNumber -1, elementType FxElement

  </details>

- **Fx** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Exclusive] - Ground slam screen shake — Y-axis*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500766039` (ConfigTFxElementParams) · combineType Cover, combineNumber -1, elementType FxElement

  </details>

- **Fx** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Exclusive] - Ground slam screen shake — Y-axis*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500766037` (ConfigTFxElementParams) · combineType Cover, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Flamethrower damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 135.7% of current ATK[0] of self |
  | 2 | none | 162.9% of current ATK[0] of self |
  | 3 | none | 203.6% of current ATK[0] of self |
  | 4 | none | 244.3% of current ATK[0] of self |
  | 5 | none | 271.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500766014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13570\|2#0`

  Lv2: valueParam `1#16290\|2#0`

  Lv3: valueParam `1#20360\|2#0`

  Lv4: valueParam `1#24430\|2#0`

  Lv5: valueParam `1#27150\|2#0`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Flamethrower freeze frames — 2 frames*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500766015` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Flamethrower damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 67.9% of current ATK[0] of self |
  | 2 | none | 81.4% of current ATK[0] of self |
  | 3 | none | 101.8% of current ATK[0] of self |
  | 4 | none | 122.2% of current ATK[0] of self |
  | 5 | none | 135.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500766021` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6790\|2#0`

  Lv2: valueParam `1#8140\|2#0`

  Lv3: valueParam `1#10180\|2#0`

  Lv4: valueParam `1#12220\|2#0`

  Lv5: valueParam `1#13570\|2#0`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Flamethrower freeze frames — 2 frames*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500766022` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Spray damage (multi-hit) — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 33.9% of current ATK[0] of self |
  | 2 | none | 40.7% of current ATK[0] of self |
  | 3 | none | 50.9% of current ATK[0] of self |
  | 4 | none | 61.1% of current ATK[0] of self |
  | 5 | none | 67.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500766023` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3390\|2#0`

  Lv2: valueParam `1#4070\|2#0`

  Lv3: valueParam `1#5090\|2#0`

  Lv4: valueParam `1#6110\|2#0`

  Lv5: valueParam `1#6790\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Spray damage (multi-hit) — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 27.1% of current ATK[0] of self |
  | 2 | none | 32.6% of current ATK[0] of self |
  | 3 | none | 40.7% of current ATK[0] of self |
  | 4 | none | 48.9% of current ATK[0] of self |
  | 5 | none | 54.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500766042` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2710\|2#0`

  Lv2: valueParam `1#3260\|2#0`

  Lv3: valueParam `1#4070\|2#0`

  Lv4: valueParam `1#4890\|2#0`

  Lv5: valueParam `1#5430\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Explosion - Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 67.9% of current ATK[0] of self |
  | 2 | none | 81.4% of current ATK[0] of self |
  | 3 | none | 101.8% of current ATK[0] of self |
  | 4 | none | 122.2% of current ATK[0] of self |
  | 5 | none | 135.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500766024` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6790\|2#0`

  Lv2: valueParam `1#8140\|2#0`

  Lv3: valueParam `1#10180\|2#0`

  Lv4: valueParam `1#12220\|2#0`

  Lv5: valueParam `1#13570\|2#0`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Freeze Frame - 8/4 — 8-frame freeze/4 follow-up frames*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500766025` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Explosion - Damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 90.5% of current ATK[0] of self |
  | 2 | none | 108.6% of current ATK[0] of self |
  | 3 | none | 135.7% of current ATK[0] of self |
  | 4 | none | 162.9% of current ATK[0] of self |
  | 5 | none | 181% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500766041` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#9050\|2#0`

  Lv2: valueParam `1#10860\|2#0`

  Lv3: valueParam `1#13570\|2#0`

  Lv4: valueParam `1#16290\|2#0`

  Lv5: valueParam `1#18100\|2#0`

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

  element `500766026` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

  element `500766027` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

  element `500766028` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

  element `500766029` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

  element `500766044` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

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

  element `500262014` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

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

  element `500262015` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive Crit Damage increase — Crit Damage increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1500 |
  | 2 | 16 s | 1800 |
  | 3 | 16 s | 2250 |
  | 4 | 16 s | 2700 |
  | 5 | 16 s | 3000 |

  <details><summary>raw data</summary>

  element `500766066` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 11 `A`

  Lv1: valueParam `1#1500`

  Lv2: valueParam `1#1800`

  Lv3: valueParam `1#2250`

  Lv4: valueParam `1#2700`

  Lv5: valueParam `1#3000`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive Crit Rate increase — Crit rate increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 800 |
  | 2 | 16 s | 960 |
  | 3 | 16 s | 1200 |
  | 4 | 16 s | 1440 |
  | 5 | 16 s | 1600 |

  <details><summary>raw data</summary>

  element `500766065` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#800`

  Lv2: valueParam `1#960`

  Lv3: valueParam `1#1200`

  Lv4: valueParam `1#1440`

  Lv5: valueParam `1#1600`

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit Damage increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 3886 |
  | 2 | 15 s | 4800 |
  | 3 | 15 s | 6171 |
  | 4 | 15 s | 7543 |
  | 5 | 15 s | 8457 |

  <details><summary>raw data</summary>

  element `500766059` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3886\|2#3200\|7#10000\|8#480\|9#480`

  Lv2: valueParam `1#4800\|2#3840\|7#10000\|8#480\|9#480`

  Lv3: valueParam `1#6171\|2#4800\|7#10000\|8#480\|9#480`

  Lv4: valueParam `1#7543\|2#5760\|7#10000\|8#480\|9#480`

  Lv5: valueParam `1#8457\|2#6400\|7#10000\|8#480\|9#480`

  </details>

## Skills

### Meteor Shower — Skill

<img src="../img/skill/tex_icon_petskill_501010_1.png" width="48" alt="">

id `501015` · JP メテオシャワー · internal 陨石雨 · element Fire Attribute

Rains multiple meteors near the target location, dealing Fire DMG.

> Rains 6 meteors near the target location, dealing {0} of ATK as Fire DMG per 1 meteor.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.3% | 0% | 0% |
| 2 | 25.6% | 0% | 0% |
| 3 | 32% | 0% | 0% |
| 4 | 38.3% | 0% | 0% |
| 5 | 42.6% | 0% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

  element `308111015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Meteor Shower - Explosion Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.3% of current ATK[0] of self |
  | 2 | none | 25.6% of current ATK[0] of self |
  | 3 | none | 32% of current ATK[0] of self |
  | 4 | none | 38.3% of current ATK[0] of self |
  | 5 | none | 42.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50101502` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2130\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3200\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3830\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4260\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Fire Attribute Floating Cannon Flamethrower - Damage — 7%-Fire Attribute-Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 65.6% of current ATK[0] of self |
  | 2 | none | 78.7% of current ATK[0] of self |
  | 3 | none | 98.3% of current ATK[0] of self |
  | 4 | none | 118% of current ATK[0] of self |
  | 5 | none | 131.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50101501` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6560\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#9830\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#11800\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#13110\|2#0\|3#0\|7#10000`

  </details>

### Spreading Flame Pillars — Skill

<img src="../img/skill/tex_icon_PetSkillPool_501023_1.png" width="48" alt="">

id `501026` · JP 火柱拡散 · internal 扩散火柱 · element Fire Attribute

Raises 1 Flame Pillar at the target location, then spreads a few Flame Pillars around it, dealing Fire DMG.

> Raises 1 Flame Pillar at the target location, dealing {0} of ATK as Fire DMG. Then spreads 2 more Flame Pillars outward, dealing {1} of ATK as Fire DMG per 1 pillar.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 15.7% | 28.9% |
| 2 | 18.9% | 34.6% |
| 3 | 23.6% | 43.3% |
| 4 | 28.3% | 52% |
| 5 | 31.5% | 57.7% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spreading Fire Pillar (Small) Fire Pillar Center Burst - Damage — 35% - Fire Attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15.7% of current ATK[0] of self |
  | 2 | none | 18.9% of current ATK[0] of self |
  | 3 | none | 23.6% of current ATK[0] of self |
  | 4 | none | 28.3% of current ATK[0] of self |
  | 5 | none | 31.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50102604` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1890\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2830\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3150\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spreading Fire Pillar (Small) - Small Fireball Collision Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.9% of current ATK[0] of self |
  | 2 | none | 9.4% of current ATK[0] of self |
  | 3 | none | 11.8% of current ATK[0] of self |
  | 4 | none | 14.2% of current ATK[0] of self |
  | 5 | none | 15.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50102605` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#790\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#940\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1180\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1420\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1570\|2#0\|3#0\|7#10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Spreading Fire Pillar (Small) Small Fire Pillar Center Burst - Damage — 35% - Fire Attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21% of current ATK[0] of self |
  | 2 | none | 25.2% of current ATK[0] of self |
  | 3 | none | 31.5% of current ATK[0] of self |
  | 4 | none | 37.8% of current ATK[0] of self |
  | 5 | none | 42% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50102606` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2520\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3780\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4200\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Drablaze's Strong Wings — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_1.png" width="48" alt="">

id `50076604` · JP ドラグブレイズの堅翼 · internal 燎焰坚翼 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Slashes forward, dealing {0} of ATK as Fire DMG to enemies in the area and heavy damage to their Posture Gauges.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Pet] Fire Dragon Combo - Freeze frames — 4-frame freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500766011` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Pet] Fire Dragon - Combo screen shake — 14 ~0.8*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500766012` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Pet] Spirit Dragon - Combo Skill (Break) Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500766013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

  </details>

## Mounted Skill

### Blazing Storm — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50076607_1.png" width="48" alt="">

id `50076607` · JP 熾炎ストーム · internal 炽炎风暴 · element Fire Attribute

Breathes fire forward, dealing up to {0} of ATK as Fire DMG to enemies.

> Breathes fire forward, dealing up to {0} of ATK as Fire DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 1224% |

**Cooldown in battle:** 30 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Mount Skill — 10%-Fire Attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 24% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500766057` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2400\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final][Damage] Thunder - Electric Orb Damage - 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | current ATK[0] of self |

  <details><summary>raw data</summary>

  element `55060102` (ConfigTDamageElementParams) · maxCount 9999, combineType Cover, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Fireball - damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## World / fixed-slot skills

### 火-解密技能 — world skill: Attack

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Fire attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-火 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700101`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-火 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700201`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-火 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700301`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 燎焰炽龙-大招瞬移 — helper (blink)

id `50076603`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Dragonfire — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `520169` · JP 竜炎 · internal 龙炎

At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

> At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attack reduction trigger*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `520169004`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520169003` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): -18 Damage Bonus*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -1800 |

  <details><summary>raw data</summary>

  element `520169004` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 3, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1800\|2#0`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill damage increased by 60%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 5400 |

  <details><summary>raw data</summary>

  element `520169002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#5400\|2#0`

  </details>

[other Kibo with this trait](../traits/Dragonfire.md)

### Dragon Bloodline — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101201` · JP 竜族の血脈 · internal 龙族血脉

Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

> Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dragon Bloodline — Attack and HP increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 4.7% |

  <details><summary>raw data</summary>

  element `510120101` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#470\|2#0`

  </details>

- **MAXHP +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dragon Bloodline — Attack and HP increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 4.7% |

  <details><summary>raw data</summary>

  element `510120102` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#470\|2#0`

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dragon Bloodline — Defense increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 4.7% |

  <details><summary>raw data</summary>

  element `510120103` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#470\|2#0`

  </details>

[other Kibo with this trait](../traits/Dragon_Bloodline.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Overheat](../factors/Overheat.md) (`536024`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
- Recommended: [Competitive I](../factors/Competitive_I.md) (`533010`)
- Recommended: [Competitive II](../factors/Competitive_II.md) (`533011`)
- Recommended: [Competitive III](../factors/Competitive_III.md) (`533012`)
- Recommended: [Formidable I](../factors/Formidable_I.md) (`533034`)
- Recommended: [Formidable II](../factors/Formidable_II.md) (`533035`)
- Recommended: [Formidable III](../factors/Formidable_III.md) (`533036`)
- Recommended: [Gentle I](../factors/Gentle_I_533082.md) (`533082`)
- Recommended: [Gentle II](../factors/Gentle_II_533083.md) (`533083`)
- Recommended: [Gentle III](../factors/Gentle_III_533084.md) (`533084`)
- Recommended: [Vigorous I](../factors/Vigorous_I.md) (`533085`)
- Recommended: [Vigorous II](../factors/Vigorous_II.md) (`533086`)
- Recommended: [Vigorous III](../factors/Vigorous_III.md) (`533087`)
