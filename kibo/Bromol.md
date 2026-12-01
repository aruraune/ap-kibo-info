# Bromol

<img src="../img/kibo/500137.png" width="256" alt="Bromol">

JP ブローモル · id `500137` · element Earth · tier 4 · race Unique, Beast · role Burst

> Bromol's movements are relatively quick among the same-sized Kibo. Once in combat mode, he fires rapid charges repeatedly in quick succession to break down defenses and closes before the opponent regains their position. It also has excellent loading capacity, reducing the burden on companions by taking on luggage. However, in unexpected situations, it prioritizes protecting companions over carrying luggage.

[← index](../README.md) · [Kibo Arena version](../arena/Bromol.md)

## Evolution

| <img src="../img/kibo/500135.png" width="96" alt=""><br>[Bron](../kibo/Bron.md) | → Lv60 | <img src="../img/kibo/500137.png" width="96" alt=""><br>**Bromol** |
|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Logging | 40–60 |

Home talents: Logging Pioneer I–III, Reliable Light Eater I–III, Logging Intuition I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 6 points

  <img src="../img/spawn/500137_100.jpg" width="480" alt="Sprout Valley">

- **Evergreen Ward Lv. 4** — 1 point
- **Rockwall Shield Lv. 3** — 1 point
- **Rockwall Shield Lv. 4** — 1 point
- **Rockwall Shield Lv. 5** — 1 point

## Special Skill

### Armored Charge — Special Skill

<img src="../img/skill/tex_icon_petskill_500137_01_3.png" width="48" alt="">

id `50013701` · JP 装甲の突撃 · internal 护甲冲锋 · element Earth

Increases this Kibo's Break Efficiency and attacks enemies, dealing Earth DMG. On hit, grants all allies 1 Earth Mark and can attack again.

> Lets out a short roar to gain "Break Efficiency Up (L)", increasing own Break Efficiency by {0} for 16s. Then rams enemies for up to {1} of ATK as Earth DMG. On hit, grants all allies 1 Earth Mark and rams again, dealing up to {2} of ATK as Earth DMG to enemies ahead.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 25% | 232.1% | 541.4% |
| 2 | 25% | 278.5% | 649.7% |
| 3 | 25% | 347.9% | 811.9% |
| 4 | 25% | 417.6% | 974.4% |
| 5 | 25% | 464% | 1082.7% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): break efficiency increased by 3 — break efficiency increased by [50.0%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 2500 |
  | 2 | 16 s | 2500 |
  | 3 | 16 s | 2500 |
  | 4 | 16 s | 2500 |
  | 5 | 16 s | 2500 |

  <details><summary>raw data</summary>

  element `540071` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Trigger second-stage skill*
  - condition 5 with param 50013701

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `500137002` (ConfigTTriggerElementParams) · maxCount 9999, combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): 1-hit collision damage — Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 77.3% of current ATK[0] of self |
  | 2 | none | 92.8% of current ATK[0] of self |
  | 3 | none | 116% of current ATK[0] of self |
  | 4 | none | 139.2% of current ATK[0] of self |
  | 5 | none | 154.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500137001` (ConfigTDamageElementParams) · maxCount 9999, combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7730\|2#0\|7#10000`

  Lv2: valueParam `1#9280\|2#0\|7#10000`

  Lv3: valueParam `1#11600\|2#0\|7#10000`

  Lv4: valueParam `1#13920\|2#0\|7#10000`

  Lv5: valueParam `1#15470\|2#0\|7#10000`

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
  *Developer note (machine-translated): 1-hit ram damage — Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 51.6% of current ATK[0] of self |
  | 2 | none | 61.9% of current ATK[0] of self |
  | 3 | none | 77.3% of current ATK[0] of self |
  | 4 | none | 92.8% of current ATK[0] of self |
  | 5 | none | 103.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500137005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5160\|2#0\|7#10000`

  Lv2: valueParam `1#6190\|2#0\|7#10000`

  Lv3: valueParam `1#7730\|2#0\|7#10000`

  Lv4: valueParam `1#9280\|2#0\|7#10000`

  Lv5: valueParam `1#10310\|2#0\|7#10000`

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
  *Developer note (machine-translated): 2-hit collision damage — Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 51.6% of current ATK[0] of self |
  | 2 | none | 61.9% of current ATK[0] of self |
  | 3 | none | 77.3% of current ATK[0] of self |
  | 4 | none | 92.8% of current ATK[0] of self |
  | 5 | none | 103.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500137009` (ConfigTDamageElementParams) · maxCount 9999, combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5160\|2#0\|7#10000`

  Lv2: valueParam `1#6190\|2#0\|7#10000`

  Lv3: valueParam `1#7730\|2#0\|7#10000`

  Lv4: valueParam `1#9280\|2#0\|7#10000`

  Lv5: valueParam `1#10310\|2#0\|7#10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): 2-hit ram damage — Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 154.7% of current ATK[0] of self |
  | 2 | none | 185.6% of current ATK[0] of self |
  | 3 | none | 232% of current ATK[0] of self |
  | 4 | none | 278.4% of current ATK[0] of self |
  | 5 | none | 309.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500137010` (ConfigTDamageElementParams) · maxCount 9999, combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#15470\|2#0\|7#10000`

  Lv2: valueParam `1#18560\|2#0\|7#10000`

  Lv3: valueParam `1#23200\|2#0\|7#10000`

  Lv4: valueParam `1#27840\|2#0\|7#10000`

  Lv5: valueParam `1#30930\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): 2-hit ram damage - multi-hit hit3 — Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 77.3% of current ATK[0] of self |
  | 2 | none | 92.8% of current ATK[0] of self |
  | 3 | none | 116% of current ATK[0] of self |
  | 4 | none | 139.2% of current ATK[0] of self |
  | 5 | none | 154.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500137013` (ConfigTDamageElementParams) · maxCount 9999, combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7730\|2#0\|7#10000`

  Lv2: valueParam `1#9280\|2#0\|7#10000`

  Lv3: valueParam `1#11600\|2#0\|7#10000`

  Lv4: valueParam `1#13920\|2#0\|7#10000`

  Lv5: valueParam `1#15470\|2#0\|7#10000`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Earth Attribute Resonance - Main Body*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `650` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Earth break efficiency increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 60 |
  | 2 | -1 (as stored) | 60 |
  | 3 | -1 (as stored) | 60 |
  | 4 | -1 (as stored) | 60 |
  | 5 | -1 (as stored) | 60 |

  <details><summary>raw data</summary>

  element `654` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Shield** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Shield — Shield equal to 5% Max HP*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 0 s | 1.6% of current Max HP[0] of target |
  | 2 | 0 s | 1.9% of current Max HP[0] of target |
  | 3 | 0 s | 2.2% of current Max HP[0] of target |
  | 4 | 0 s | 2.4% of current Max HP[0] of target |
  | 5 | 0 s | 2.7% of current Max HP[0] of target |

  <details><summary>raw data</summary>

  element `500137000` (ConfigTShieldElementParams) · combineType Cover, combineNumber -1, elementType ShieldElement

  shield: formula 108 `(target.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#160\|2#0\|7#10000`

  Lv2: valueParam `1#190\|2#0\|7#10000`

  Lv3: valueParam `1#220\|2#0\|7#10000`

  Lv4: valueParam `1#240\|2#0\|7#10000`

  Lv5: valueParam `1#270\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): 1-hit ram damage - multi-hit hit1 — Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 51.6% of current ATK[0] of self |
  | 2 | none | 61.9% of current ATK[0] of self |
  | 3 | none | 77.3% of current ATK[0] of self |
  | 4 | none | 92.8% of current ATK[0] of self |
  | 5 | none | 103.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500137006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5160\|2#0\|7#10000`

  Lv2: valueParam `1#6190\|2#0\|7#10000`

  Lv3: valueParam `1#7730\|2#0\|7#10000`

  Lv4: valueParam `1#9280\|2#0\|7#10000`

  Lv5: valueParam `1#10310\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): 1-hit ram damage - multi-hit hit2 — Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 77.3% of current ATK[0] of self |
  | 2 | none | 92.8% of current ATK[0] of self |
  | 3 | none | 116% of current ATK[0] of self |
  | 4 | none | 139.2% of current ATK[0] of self |
  | 5 | none | 154.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500137007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7730\|2#0\|7#10000`

  Lv2: valueParam `1#9280\|2#0\|7#10000`

  Lv3: valueParam `1#11600\|2#0\|7#10000`

  Lv4: valueParam `1#13920\|2#0\|7#10000`

  Lv5: valueParam `1#15470\|2#0\|7#10000`

  </details>

- **WDM_TAG_HEAVYATTACK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Stance break efficiency increased — 40%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 35% |
  | 2 | 10 s | 42% |
  | 3 | 10 s | 52.5% |
  | 4 | 10 s | 63% |
  | 5 | 10 s | 70% |

  <details><summary>raw data</summary>

  element `500137038` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#3500\|2#0\|7#10000`

  Lv2: valueParam `1#4200\|2#0\|7#10000`

  Lv3: valueParam `1#5250\|2#0\|7#10000`

  Lv4: valueParam `1#6300\|2#0\|7#10000`

  Lv5: valueParam `1#7000\|2#0\|7#10000`

  </details>

## Skills

### Earthsplit Spike — Skill

<img src="../img/skill/tex_icon_petskill_506006_3.png" width="48" alt="">

id `506006` · JP 地裂の岩突 · internal 裂地岩突 · element Earth

Raises rocks from the ground, dealing Earth DMG to enemies in a rectangular area ahead.

> Shakes the ground to raise rocks, dealing {0} of ATK as Earth DMG to enemies in a rectangular area ahead.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 174.8% | 0% | 0% |
| 2 | 209.8% | 0% | 0% |
| 3 | 262.2% | 0% | 0% |
| 4 | 314.7% | 0% | 0% |
| 5 | 349.6% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Earthsplit Rockburst - damage — 35% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 174.8% of current ATK[0] of self |
  | 2 | none | 209.8% of current ATK[0] of self |
  | 3 | none | 262.2% of current ATK[0] of self |
  | 4 | none | 314.7% of current ATK[0] of self |
  | 5 | none | 349.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701362` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#17480\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#20980\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#26220\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#31470\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#34960\|2#0\|3#0\|7#10000`

  </details>

### Lock Roll — Skill

<img src="../img/skill/tex_icon_petskill_506004_3.png" width="48" alt="">

id `506004` · JP ロックロール · internal 岩石滚撞 · element Earth

Rolls forward and rams enemies, dealing Earth DMG in the area.

> Rolls forward and rams enemies, dealing {0} of ATK as Earth DMG to enemies ahead.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.2% | 0% | 0% |
| 3 | 59% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.7% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Rock Roll - Damage — 35% - Earth Attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39.3% of current ATK[0] of self |
  | 2 | none | 47.2% of current ATK[0] of self |
  | 3 | none | 59% of current ATK[0] of self |
  | 4 | none | 70.8% of current ATK[0] of self |
  | 5 | none | 78.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701360` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

### Bromol's body hit — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_3.png" width="48" alt="">

id `50013703` · JP ブローモルの体当たり · internal 磐甲撞击 · element Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Earth DMG and heavy damage to their Posture Gauge.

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
  *Developer note (machine-translated): Kibo Boulderbeast combo skill (break) damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500137004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Universal Combo screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600011` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## World / fixed-slot skills

### 地-解密技能 — world skill: Attack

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

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-地 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700104`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-地 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700204`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-地 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700304`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 磐甲兽—瞬移 — helper (blink)

id `50013702`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Bedrock Armor — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101309` · JP 磐岩の装甲 · internal 磐岩护甲

Increases Earth allies' ATK by 30% of this Kibo's base DEF.

> Increases Earth allies' ATK by 30% of this Kibo's base DEF.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510130902` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 5101309*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 30% of base DEF[4] of self |

  <details><summary>raw data</summary>

  element `510130901` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 22 `(self.DEF[4]*A)/10000`

  Lv1: valueParam `1#3000\|2#0`

  </details>

[other Kibo with this trait](../traits/Bedrock_Armor.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Steady I](../factors/Steady_I.md) (`532062`)
- Innate factor pool: [Steady II](../factors/Steady_II.md) (`532063`)
- Innate factor pool: [Steady III](../factors/Steady_III.md) (`532064`)
- Innate factor pool: [Proactive I](../factors/Proactive_I.md) (`532059`)
- Innate factor pool: [Proactive II](../factors/Proactive_II.md) (`532060`)
- Innate factor pool: [Proactive III](../factors/Proactive_III.md) (`532061`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Valiant I](../factors/Valiant_I.md) (`533052`)
- Recommended: [Valiant II](../factors/Valiant_II.md) (`533053`)
- Recommended: [Valiant III](../factors/Valiant_III.md) (`533054`)
- Recommended: [Indomitable I](../factors/Indomitable_I_533055.md) (`533055`)
- Recommended: [Indomitable II](../factors/Indomitable_II_533056.md) (`533056`)
- Recommended: [Indomitable III](../factors/Indomitable_III_533057.md) (`533057`)
- Recommended: [Stubborn I](../factors/Stubborn_I.md) (`533091`)
- Recommended: [Stubborn II](../factors/Stubborn_II.md) (`533092`)
- Recommended: [Stubborn III](../factors/Stubborn_III.md) (`533093`)
- Recommended: [Belligerent I](../factors/Belligerent_I.md) (`533094`)
- Recommended: [Belligerent II](../factors/Belligerent_II.md) (`533095`)
- Recommended: [Belligerent III](../factors/Belligerent_III.md) (`533096`)
