# Vespervamp

<img src="../img/kibo/500360.png" width="256" alt="Vespervamp">

JP ナイトフォール · id `500360` · element Dark, Wind · tier 6 · race Fantasy, Spirit · role Attack

Variant name: Variant Vespervamp

> A mysterious nightmare deep in the Mist-Veiled Forest, said to hide by day and emerge at night. Like the thick mist that blankets the night, it lets no one make out its true nature.

[← index](../README.md) · [Kibo Arena version](../arena/Vespervamp.md)

## Evolution

| <img src="../img/kibo/500573.png" width="96" alt=""><br>[Batty](../kibo/Batty.md) | → Lv30 | <img src="../img/kibo/500574.png" width="96" alt=""><br>[Niybat](../kibo/Niybat.md) | → Lv45 | <img src="../img/kibo/500575.png" width="96" alt=""><br>[Shadiva](../kibo/Shadiva.md) | → Lv60, Crimson Moon Mistbloom ×1 | <img src="../img/kibo/500360.png" width="96" alt=""><br>**Vespervamp** |
|---|---|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Handiwork | 30–45 |
| Smithing | 30–45 |

Home talents: Innate Spinner I–III, Innate Tanner I–III, Spinning Pioneer I–III, Tanning Pioneer I–III, Reliable Light Eater I–III, Forging Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 3 points

  <img src="../img/spawn/500360_100.jpg" width="480" alt="Sprout Valley">


## Special Skill

### Shadow Claw Strike — Special Skill

<img src="../img/skill/tex_icon_petskill_500360_01_9.png" width="48" alt="">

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

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive Crit Rate increase — Crit rate increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(750, 150 + 23.08% of base ATK[4] of source) |
  | 2 | 16 s | min(900, 150 + 28.85% of base ATK[4] of source) |
  | 3 | 16 s | min(1130, 150 + 37.69% of base ATK[4] of source) |
  | 4 | 16 s | min(1350, 150 + 46.15% of base ATK[4] of source) |
  | 5 | 16 s | min(1500, 150 + 51.92% of base ATK[4] of source) |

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
  | 1 | none | 83.6% of current ATK[0] of self |
  | 2 | none | 100.3% of current ATK[0] of self |
  | 3 | none | 125.4% of current ATK[0] of self |
  | 4 | none | 150.5% of current ATK[0] of self |
  | 5 | none | 167.2% of current ATK[0] of self |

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
  | 1 | none | current ATK[0] of self |
  | 2 | none | current ATK[0] of self |
  | 3 | none | current ATK[0] of self |
  | 4 | none | current ATK[0] of self |
  | 5 | none | current ATK[0] of self |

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
  | 1 | none | 125.4% of current ATK[0] of self |
  | 2 | none | 150.5% of current ATK[0] of self |
  | 3 | none | 188.1% of current ATK[0] of self |
  | 4 | none | 225.7% of current ATK[0] of self |
  | 5 | none | 250.8% of current ATK[0] of self |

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
  | 1 | none | 40% of current ATK[0] of self |
  | 2 | none | 40% of current ATK[0] of self |
  | 3 | none | 40% of current ATK[0] of self |
  | 4 | none | 40% of current ATK[0] of self |
  | 5 | none | 40% of current ATK[0] of self |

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
  | 1 | none | 40% of current ATK[0] of self |
  | 2 | none | 40% of current ATK[0] of self |
  | 3 | none | 40% of current ATK[0] of self |
  | 4 | none | 40% of current ATK[0] of self |
  | 5 | none | 40% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `400070062` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Rapid triple claw - claw strike 3 — 15, knockback 3*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40% of current ATK[0] of self |
  | 2 | none | 40% of current ATK[0] of self |
  | 3 | none | 40% of current ATK[0] of self |
  | 4 | none | 40% of current ATK[0] of self |
  | 5 | none | 40% of current ATK[0] of self |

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
  | 1 | none | 70% of current ATK[0] of self |
  | 2 | none | 70% of current ATK[0] of self |
  | 3 | none | 70% of current ATK[0] of self |
  | 4 | none | 70% of current ATK[0] of self |
  | 5 | none | 70% of current ATK[0] of self |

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

## Skills

### Shadow Might — Skill

<img src="../img/skill/tex_icon_petskill_509002_9.png" width="48" alt="">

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

**Cooldown in battle:** 8 s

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

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dark Soul Shadow Burst Formation - Damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.4% of current ATK[0] of self |
  | 2 | none | 62.9% of current ATK[0] of self |
  | 3 | none | 78.7% of current ATK[0] of self |
  | 4 | none | 94.4% of current ATK[0] of self |
  | 5 | none | 104.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701354` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9440\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10490\|2#0\|3#0\|7#10000`

  </details>

### Wind Pillar Barrage — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504053_2.png" width="48" alt="">

id `504053` · JP 風柱連発 · internal 多重风柱 · element Wind

Conjures successive cyclones, then summons 1 Wind Pillar to deal Wind DMG to enemies.

> Summons cyclones at the target location in succession. Per 1 cyclone, deals {0} of ATK as Wind DMG to enemies 1 time. Finally summons 1 Wind Pillar that continuously deals up to {1} of ATK as Wind DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 4.7% | 23.5% | 0% |
| 2 | 5.7% | 28.5% | 0% |
| 3 | 7.1% | 35.5% | 0% |
| 4 | 8.5% | 42.5% | 0% |
| 5 | 9.5% | 47.5% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Cyclone - Damage — 17%-Wind attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.7% of current ATK[0] of self |
  | 2 | none | 5.7% of current ATK[0] of self |
  | 3 | none | 7.1% of current ATK[0] of self |
  | 4 | none | 8.5% of current ATK[0] of self |
  | 5 | none | 9.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50405301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#470\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#710\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#850\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#950\|2#0\|3#0\|7#10000`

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

## Co-op Attack

### Vespervamp Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50036003` · JP ナイトフォールの打撃 · internal 怯影打击 · element Dark

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 251.1% | 65% |
| 2 | 351.6% | % |
| 3 | 452% | % |
| 4 | 552.5% | % |
| 5 | 652.9% | % |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dreadwing Shadow Wing combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500360005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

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
  *Developer note (machine-translated): Shy Dance Steps five-hit combo - attack 1 — 7. Knockback 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK[0] of self |
  | 2 | none | 20% of current ATK[0] of self |
  | 3 | none | 20% of current ATK[0] of self |
  | 4 | none | 20% of current ATK[0] of self |
  | 5 | none | 20% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `400070031` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Shy Dance Quintuple - Attack 2 — 7. Knockback 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK[0] of self |
  | 2 | none | 20% of current ATK[0] of self |
  | 3 | none | 20% of current ATK[0] of self |
  | 4 | none | 20% of current ATK[0] of self |
  | 5 | none | 20% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `400070032` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Shy Dance Quintuple - Attack 3 — 7. Knockback 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK[0] of self |
  | 2 | none | 20% of current ATK[0] of self |
  | 3 | none | 20% of current ATK[0] of self |
  | 4 | none | 20% of current ATK[0] of self |
  | 5 | none | 20% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `400070033` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Shy Dance Quintuple - Attack 4 — 7. Knockback 3*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |
  | 2 | none | 35% of current ATK[0] of self |
  | 3 | none | 35% of current ATK[0] of self |
  | 4 | none | 35% of current ATK[0] of self |
  | 5 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `400070034` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] - Small Ground Slam — Rapid Barrage \| Launch*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 50% of current ATK[0] of self |
  | 2 | none | 50% of current ATK[0] of self |
  | 3 | none | 50% of current ATK[0] of self |
  | 4 | none | 50% of current ATK[0] of self |
  | 5 | none | 50% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `400070035` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Mounted Skill

### Niybat's Raging Tide — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50036007_9.png" width="48" alt="">

id `50036007` · JP ニィバットの狂潮 · internal 夜蝠狂潮 · element Dark

Frenzies and summons a flock of bats to attack nearby enemies, dealing up to {0} of ATK as Dark DMG.

> Frenzies and summons a flock of bats to attack nearby enemies, dealing up to {0} of ATK as Dark DMG.

| Lv | {0} |
|---|---|
| 1 | 1525.2% |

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

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Screen shake — Weak*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500360332` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Screen shake — Weak*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500360333` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Mount skill - damage — 15, knockback 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 24.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500360324` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2460\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 暗-解密技能 — world skill: Attack

id `509101` · element Dark

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-暗 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700109`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-暗 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700209`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-暗 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700309`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 风-解密技能 — slot 507

id `504101` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡-沟通-风 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700103`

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

id `50036002` · element Dark

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Wild Bite — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101210` · JP 野性の咬撃 · internal 野性撕咬

Grants this Kibo 7% Lifesteal.

> Grants this Kibo 7% Lifesteal.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **LEECH flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Vampiric Fang — Own lifesteal increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510121001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID LEECH, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

[other Kibo with this trait](../traits/Wild_Bite.md)

### Shadow Dance — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101615` · JP 影舞 · internal 影舞

When attacking an enemy affected by "Laceration", increases this Kibo's CRIT DMG by 22%.

> When attacking an enemy affected by "Laceration", increases this Kibo's CRIT DMG by 22%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): When attacking a bleeding target, crit damage increases by 22%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 2200 |

  <details><summary>raw data</summary>

  element `510161501` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- `510161502`: no config asset
[other Kibo with this trait](../traits/Shadow_Dance.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lying in Wait](../factors/Lying_in_Wait.md) (`536019`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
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
