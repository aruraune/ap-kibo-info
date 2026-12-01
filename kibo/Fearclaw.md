# Fearclaw

<img src="../img/kibo/500815.png" width="256" alt="Fearclaw">

JP フィアーク · id `500815` · element Dark, Earth · tier 4 · race Fantasy, Automaton · role Attack

> Fearing light, Fearclaw typically appears in farmland, near mountains of dead grass, or on desolate paths. Fearing light, he only quietly appears after dusk. He hugs a small wooden sword tightly, cherishing it as if it's his only support. Though timid, he follows his innate instincts to protect the quiet night. If someone enters his territory, Fearclaw, he somehow lifts and wields the wooden sword—with little power as an attack, yet desperately trying to distance himself from danger.

[← index](../README.md) · [Kibo Arena version](../arena/Fearclaw.md)

## Evolution

| <img src="../img/kibo/500815.png" width="96" alt=""><br>**Fearclaw** | → Lv60 | <img src="../img/kibo/500816.png" width="96" alt=""><br>[Nightmit](../kibo/Nightmit.md) |
|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Handiwork | 25–45 |
| Smithing | 25–45 |
| Element | 25–45 |

Home talents: Innate Spinner I–III, Innate Miller I–III, Innate Tanner I–III, Earth Element Master I–III, Innate Element Crafter I–III, Elemental Pioneer I–III, Tanning Pioneer I–III, Spinning Pioneer I–III, Milling Pioneer I–III, Reliable Light Eater I–III, Forging Pioneer I–III, Dark Element Master I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 11 points

  <img src="../img/spawn/500815_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Shadow Blade — Special Skill

<img src="../img/skill/tex_icon_petskill_500816_01_9.png" width="48" alt="">

id `50081501` · JP 暗影の刃 · internal 暗影刀刃 · element Dark, Earth

Attacks repeatedly, dealing Dark DMG to enemies. The final hit deals additional DMG based on the enemy's missing HP. Can spend 1 Dark Mark to deal EX DMG 1 time.

> Hits enemies repeatedly for up to {0} of ATK as Dark DMG. Follows up with the scythe, dealing {1} of ATK as Dark DMG 1 time and {2} of the enemy's missing HP as Dark DMG 1 time. Total DMG cannot exceed {3} of own ATK. Can consume 1 Dark Mark to deal EX DMG 1 time.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 916.4% | 122.2% | 16% | 183.2% |
| 2 | 1099.6% | 146.6% | 20% | 219.9% |
| 3 | 1374.1% | 183.2% | 24% | 274.9% |
| 4 | 1649.1% | 219.9% | 28% | 329.8% |
| 5 | 1832.3% | 244.3% | 32% | 366.5% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Mid Combo - Weak - 1/7 - Base Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 122.2% of current ATK[0] of self |
  | 2 | none | 146.6% of current ATK[0] of self |
  | 3 | none | 183.2% of current ATK[0] of self |
  | 4 | none | 219.9% of current ATK[0] of self |
  | 5 | none | 244.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500815007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#12220\|2#0`

  Lv2: valueParam `1#14660\|2#0`

  Lv3: valueParam `1#18320\|2#0`

  Lv4: valueParam `1#21990\|2#0`

  Lv5: valueParam `1#24430\|2#0`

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
  *Developer note (machine-translated): Exclusive 1 - Mid Combo - Weak - 2/7 - Base Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 122.2% of current ATK[0] of self |
  | 2 | none | 146.6% of current ATK[0] of self |
  | 3 | none | 183.2% of current ATK[0] of self |
  | 4 | none | 219.9% of current ATK[0] of self |
  | 5 | none | 244.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500815004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#12220\|2#0`

  Lv2: valueParam `1#14660\|2#0`

  Lv3: valueParam `1#18320\|2#0`

  Lv4: valueParam `1#21990\|2#0`

  Lv5: valueParam `1#24430\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Mid Combo - Weak - 3/7 - Base Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 122.2% of current ATK[0] of self |
  | 2 | none | 146.6% of current ATK[0] of self |
  | 3 | none | 183.2% of current ATK[0] of self |
  | 4 | none | 219.9% of current ATK[0] of self |
  | 5 | none | 244.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500815008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#12220\|2#0`

  Lv2: valueParam `1#14660\|2#0`

  Lv3: valueParam `1#18320\|2#0`

  Lv4: valueParam `1#21990\|2#0`

  Lv5: valueParam `1#24430\|2#0`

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
  *Developer note (machine-translated): Exclusive 1 - Mid Combo - Strong - 4/7 - Base Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 122.2% of current ATK[0] of self |
  | 2 | none | 146.6% of current ATK[0] of self |
  | 3 | none | 183.2% of current ATK[0] of self |
  | 4 | none | 219.9% of current ATK[0] of self |
  | 5 | none | 244.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500815005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#12220\|2#0`

  Lv2: valueParam `1#14660\|2#0`

  Lv3: valueParam `1#18320\|2#0`

  Lv4: valueParam `1#21990\|2#0`

  Lv5: valueParam `1#24430\|2#0`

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
  *Developer note (machine-translated): Exclusive 1 - Mid Combo - Weak - 5/7 - Base Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 101.8% of current ATK[0] of self |
  | 2 | none | 122.2% of current ATK[0] of self |
  | 3 | none | 152.7% of current ATK[0] of self |
  | 4 | none | 183.2% of current ATK[0] of self |
  | 5 | none | 203.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500815009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#10180\|2#0`

  Lv2: valueParam `1#12220\|2#0`

  Lv3: valueParam `1#15270\|2#0`

  Lv4: valueParam `1#18320\|2#0`

  Lv5: valueParam `1#20360\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Finisher - 6/7 - Base Damage — 25%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 122.2% of current ATK[0] of self |
  | 2 | none | 146.6% of current ATK[0] of self |
  | 3 | none | 183.2% of current ATK[0] of self |
  | 4 | none | 219.9% of current ATK[0] of self |
  | 5 | none | 244.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500815002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#12220\|2#0`

  Lv2: valueParam `1#14660\|2#0`

  Lv3: valueParam `1#18320\|2#0`

  Lv4: valueParam `1#21990\|2#0`

  Lv5: valueParam `1#24430\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Finisher - 7/7 - Extra Damage — MIN(35%,70%*Enemy's Lost HP)*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | min(183.2% of current ATK[0] of self, -16% of CURRENT_HEALTH of target + 16% of current Max HP[0] of target) |
  | 2 | none | min(219.9% of current ATK[0] of self, -20% of CURRENT_HEALTH of target + 20% of current Max HP[0] of target) |
  | 3 | none | min(274.9% of current ATK[0] of self, -24% of CURRENT_HEALTH of target + 24% of current Max HP[0] of target) |
  | 4 | none | min(329.8% of current ATK[0] of self, -28% of CURRENT_HEALTH of target + 28% of current Max HP[0] of target) |
  | 5 | none | min(366.5% of current ATK[0] of self, -32% of CURRENT_HEALTH of target + 32% of current Max HP[0] of target) |

  <details><summary>raw data</summary>

  element `500815001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 50081601 `F_MIN((self.ATK[0]*B)/10000,(target.MAXHP[0]-target.CURRENT_HEALTH)*A/10000)`

  Lv1: valueParam `1#1600\|2#18320`

  Lv2: valueParam `1#2000\|2#21990`

  Lv3: valueParam `1#2400\|2#27490`

  Lv4: valueParam `1#2800\|2#32980`

  Lv5: valueParam `1#3200\|2#36650`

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

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (long)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600026` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Consume Pack** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dark Mark consumption*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500815003` (ConfigTConsumePackElementParams) · combineType Cover, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute overdrive*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `499` (ConfigTBuffElementParams) · combineType Coexist, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark resonance overlimit damage — Dark resonance overlimit damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [450]*source.ATK[0]*4000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [450]*source.ATK[0]*4000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [450]*source.ATK[0]*4000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [450]*source.ATK[0]*4000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [450]*source.ATK[0]*4000/10000` |

  <details><summary>raw data</summary>

  element `498` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **FIRE_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Level 1 - Fire attribute damage reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `421` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID FIRE_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **WATER_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Level 1 - Water attribute damage reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `422` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID WATER_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **ICE_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Level 1 - Ice attribute damage reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `423` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID ICE_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **WIND_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Wind resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `424` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID WIND_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **WOOD_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Wood resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `425` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID WOOD_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **EARTH_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Earth resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `426` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID EARTH_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **ELEC_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Thunder resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `427` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID ELEC_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **LIGHT_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Light resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `428` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID LIGHT_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **DARK_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Dark attribute echo — Lv.1 - Dark resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `429` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID DARK_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **NORMAL_DEFENSE flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Non-attribute Echo — Lv.1 - Non-attribute resistance reduction decreased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [450]*-40` |

  <details><summary>raw data</summary>

  element `430` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID NORMAL_DEFENSE, calculateType Extra, snapshot True, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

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

### Shadow Slash — Skill

<img src="../img/skill/tex_icon_petskill_509003_9.png" width="48" alt="">

id `509003` · JP シャドウスラッシュ · internal 暗影斩 · element Dark

Slashes forward, dealing Dark DMG to enemies ahead.

> Slashes forward, dealing {0} of ATK as Dark DMG to enemies ahead.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.2% | 0% | 0% |
| 3 | 2026/10/27 0:00:00 |  |  |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.7% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Shadow Slash - Damage — 35% - Dark attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39.3% of current ATK[0] of self |
  | 2 | none | 47.2% of current ATK[0] of self |
  | 3 | none | 59% of current ATK[0] of self |
  | 4 | none | 70.8% of current ATK[0] of self |
  | 5 | none | 78.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701355` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5900\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7080\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#7870\|2#0\|3#0\|7#10000`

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

## Co-op Attack

### Fearclaw's Slashing — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50081503` · JP フィアークの斬撃 · internal 幽幽斩击 · element Dark, Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Pet Gloomy Scarecrow - Combined Attack Skill (Break) Projectile*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500815006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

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

### 地-解密技能 — slot 507

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Earth attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-地 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700104`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 幽幽稻草人-宠物大招瞬移 — helper (blink)

id `50081502` · element Dark, Earth

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Overflowing Edge — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101208` · JP 溢れる鋒芒 · internal 锋芒毕露

Increases this Kibo's DEF Penetration by 12%.

> Increases this Kibo's DEF Penetration by 12%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Blade — Self gains 20% Defense Penetration*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1200 |

  <details><summary>raw data</summary>

  element `510120801` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1200\|2#0`

  </details>

[other Kibo with this trait](../traits/Overflowing_Edge.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Focused I](../factors/Focused_I.md) (`532053`)
- Innate factor pool: [Focused II](../factors/Focused_II.md) (`532054`)
- Innate factor pool: [Focused III](../factors/Focused_III.md) (`532055`)
- Innate factor pool: [Fighting Spirit I](../factors/Fighting_Spirit_I.md) (`532041`)
- Innate factor pool: [Fighting Spirit II](../factors/Fighting_Spirit_II.md) (`532042`)
- Innate factor pool: [Fighting Spirit III](../factors/Fighting_Spirit_III.md) (`532043`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
