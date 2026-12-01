# Scarleck

<img src="../img/kibo/500158.png" width="256" alt="Scarleck">

JP スカーレック · id `500158` · element Fire Attribute · tier 3 · race Unique, Feather · role Attack

Variant name: Variant Scarleck

> Scarleck have beautiful feathers like dancing flames, with mysterious patterns on their tails. Their sheer size with wings outspread is enough to intimidate some enemies. With just two beats of their powerful wings, they harness the air currents and their own strength to unleash burst after burst of flame.

[← index](../README.md) · [Kibo Arena version](../arena/Scarleck.md)

## Evolution

| <img src="../img/kibo/500156.png" width="96" alt=""><br>[Peachy](../kibo/Peachy.md) | → Lv20 | <img src="../img/kibo/500157.png" width="96" alt=""><br>[Melppo](../kibo/Melppo.md) | → Lv40 | <img src="../img/kibo/500158.png" width="96" alt=""><br>**Scarleck** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Kindling | 35–50 |

Home talents: Innate Refiner I–III, Reliable Light Eater I–III, Refining Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 5 points

  <img src="../img/spawn/500158_100.jpg" width="480" alt="Sprout Valley">

- **Azure Thunder Boon Lv. 1** — 1 point
- **Azure Thunder Boon Lv. 2** — 1 point
- **Azure Thunder Boon Lv. 3** — 1 point
- **Blazing Ward Lv. 1** — 1 point
- **Blazing Ward Lv. 2** — 1 point
- **TBD 1 Lv. 2** — 1 point
- **TBD 1 Lv. 3** — 1 point
- **Tutorial - Katalua SR** — 1 point
- **Sprout Valley - Low** — 1 point

## Special Skill

### Tornado of Crimson Blaze — Special Skill

<img src="../img/skill/tex_icon_petskill_500158_02_1.png" width="48" alt="">

id `50015802` · JP 紅蓮の竜巻 · internal 烈火龙卷 · element Fire Attribute

Attacks enemies for Fire DMG and grants all allies 1 Fire Mark.

> Launches a Fire Tornado and attacks enemies ahead alongside it, dealing up to {0} of ATK as Fire DMG. Also grants all allies 1 Fire Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 1628.9% | 7.1% | 3.2% |
| 2 | 1954.7% | 9.9% | 3.2% |
| 3 | 2442.9% | 12.8% | 3.2% |
| 4 | 2932% | 15.6% | 3.2% |
| 5 | 3257.8% | 18.4% | 3.2% |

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

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (long duration)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600016` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Melppo - Exclusive 2 - Blazing Tornado Charge Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 814.4% of current ATK[0] of self |
  | 2 | none | 977.3% of current ATK[0] of self |
  | 3 | none | 1221.6% of current ATK[0] of self |
  | 4 | none | 1465.9% of current ATK[0] of self |
  | 5 | none | 1628.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500158007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#81440\|2#0\|7#10000`

  Lv2: valueParam `1#97730\|2#0\|7#10000`

  Lv3: valueParam `1#122160\|2#0\|7#10000`

  Lv4: valueParam `1#146590\|2#0\|7#10000`

  Lv5: valueParam `1#162880\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Generic freeze\|4F — 4-frame freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `101005014` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attack buff 2 — Attack increased by [5.00%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 5% |
  | 2 | 16 s | 5% |
  | 3 | 16 s | 5% |
  | 4 | 16 s | 5% |
  | 5 | 16 s | 5% |

  <details><summary>raw data</summary>

  element `540005` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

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
  *Developer note (machine-translated): Scarleck - Exclusive 2 - Blazing Tornado Tornado Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 90.5% of current ATK[0] of self |
  | 2 | none | 108.6% of current ATK[0] of self |
  | 3 | none | 135.7% of current ATK[0] of self |
  | 4 | none | 162.9% of current ATK[0] of self |
  | 5 | none | 181% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500158008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#9050\|2#0\|7#10000`

  Lv2: valueParam `1#10860\|2#0\|7#10000`

  Lv3: valueParam `1#13570\|2#0\|7#10000`

  Lv4: valueParam `1#16290\|2#0\|7#10000`

  Lv5: valueParam `1#18100\|2#0\|7#10000`

  </details>

## Skills

### Homing Fireball — Skill

<img src="../img/skill/tex_icon_petskill_501001_1.png" width="48" alt="">

id `501004` · JP 追尾する火球 · internal 追踪火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing up to {0} of ATK as Fire DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.1% | 0% | 0% |
| 3 | 32.7% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.8% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): [Final] Small Fireball Triple - damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50100403` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Scatter - damage — 17%-Fire attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 19.4% of current ATK[0] of self |
  | 2 | none | 23.3% of current ATK[0] of self |
  | 3 | none | 29.1% of current ATK[0] of self |
  | 4 | none | 35% of current ATK[0] of self |
  | 5 | none | 38.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701315` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1940\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2330\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2910\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3500\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3880\|2#0\|3#0\|7#10000`

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn buff*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

  <details><summary>raw data</summary>

  element `51000117` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 3, elementType BuffElement

  </details>

- **Trigger** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn - Damage Trigger — Triggers every 0.5s*
  - then applies element `51000108`

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

  <details><summary>raw data</summary>

  element `51000109` (ConfigTTriggerElementParams) · combineType Overlying, combineNumber 3, exitBattleClear True, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn Damage — 10% - Fire element*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK[0] of self |
  | 2 | none | 10% of current ATK[0] of self |
  | 3 | none | 10% of current ATK[0] of self |
  | 4 | none | 10% of current ATK[0] of self |
  | 5 | none | 10% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `51000108` (ConfigTDamageElementParams) · combineType Coexist, combineNumber 1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

### Scattering Fireball — Skill

<img src="../img/skill/tex_icon_petskill_501016_1.png" width="48" alt="">

id `501005` · JP 飛散する火球 · internal 飞溅火球 · element Fire Attribute

Fires 1 large Fireball from above at the target location. On impact, it scatters 3 small Fireballs backward, dealing Fire DMG.

> Fires 1 large Fireball from the air at the target location, dealing {0} of ATK as Fire DMG. On impact it explodes, dealing {1} of ATK as Fire DMG and scattering 3 small Fireballs behind it. Per 1 Fireball, deals {2} of ATK as Fire DMG, then explodes on impact for {3} of ATK as Fire DMG.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 10.5% | 13.1% | 13.1% | 15.7% |
| 2 | 12.6% | 15.7% | 15.7% | 18.9% |
| 3 | 15.7% | 19.7% | 19.7% | 23.6% |
| 4 | 18.9% | 23.6% | 23.6% | 28.3% |
| 5 | 21% | 26.2% | 26.2% | 31.5% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Split Great Fireball - Collision Damage — 25%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10.5% of current ATK[0] of self |
  | 2 | none | 12.6% of current ATK[0] of self |
  | 3 | none | 15.7% of current ATK[0] of self |
  | 4 | none | 18.9% of current ATK[0] of self |
  | 5 | none | 21% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50100503` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1260\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1890\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2100\|2#0\|3#0\|7#10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Split Great Fireball - Explosion Damage — 25%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 13.1% of current ATK[0] of self |
  | 2 | none | 15.7% of current ATK[0] of self |
  | 3 | none | 19.7% of current ATK[0] of self |
  | 4 | none | 23.6% of current ATK[0] of self |
  | 5 | none | 26.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50100501` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2620\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Split Great Fireball - Split Fireball Collision Damage — 25%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 13.1% of current ATK[0] of self |
  | 2 | none | 15.7% of current ATK[0] of self |
  | 3 | none | 19.7% of current ATK[0] of self |
  | 4 | none | 23.6% of current ATK[0] of self |
  | 5 | none | 26.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50100504` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2620\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Split Great Fireball - Small Fireball Explosion Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15.7% of current ATK[0] of self |
  | 2 | none | 18.9% of current ATK[0] of self |
  | 3 | none | 23.6% of current ATK[0] of self |
  | 4 | none | 28.3% of current ATK[0] of self |
  | 5 | none | 31.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50100502` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1890\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2830\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3150\|2#0\|3#0\|7#10000`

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

  element `310467004` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Barrage - Damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |
  | 2 | none | 42% of current ATK[0] of self |
  | 3 | none | 52.4% of current ATK[0] of self |
  | 4 | none | 62.9% of current ATK[0] of self |
  | 5 | none | 69.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701316` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#3500\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4200\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#6990\|2#0\|3#0\|7#10000`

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

### Scarleck's fierce shooting — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_1.png" width="48" alt="">

id `50015804` · JP スカーレックの激射 · internal 火烈激射 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Unleashes a blaze, dealing {0} of ATK as Fire DMG and heavy damage to enemy Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet Combo Skill Damage + Break Bar — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500158006` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Blazing Torrent — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50015805_1.png" width="48" alt="">

id `50015805` · JP 烈焔の奔流 · internal 宠物坐骑技能 · element Fire Attribute

Cloaks itself in flames, increasing this Kibo's Movement Speed by 5% for 12s. While active, deals {0} of ATK as Fire DMG to enemies on hit.

> Cloaks itself in flames, increasing this Kibo's Movement Speed by 5% for 12s. While active, deals {0} of ATK as Fire DMG to enemies on hit.

| Lv | {0} |
|---|---|
| 1 | 488.6% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Mount] - Blaze - main BUFF*

  | Lv | duration |
  |---|---|
  | 1 | 12 s |

  <details><summary>raw data</summary>

  element `500158016` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **SPEED_RATIO flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Mount] - Speed Up*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `500158017` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Mount] - Collision*

  | Lv | duration |
  |---|---|
  | 1 | 999.999 s |

  <details><summary>raw data</summary>

  element `500158018` (ConfigTAreaElementParams) · maxCount -1, combineType Cover, elementType Area

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] - Damage - Cast Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 146.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500158020` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14660\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600025` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] - Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 22.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500158019` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2280\|2#0\|7#10000`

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

### 宠物大招瞬移 — helper (blink)

id `50015803`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Hawk Eyes — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101220` · JP 鷹の眼 · internal 鹰眼

Increases this Kibo's CRIT Rate by 5.5% and Break Efficiency by 13%.

> Increases this Kibo's CRIT Rate by 5.5% and Break Efficiency by 13%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Eagle Eye — Own crit rate increased by 25%, toughness break efficiency increased by 25%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 550 |

  <details><summary>raw data</summary>

  element `510122001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#550\|2#0`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Eagle Eye — Own crit rate increased by 25%, toughness break efficiency increased by 25%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1300 |

  <details><summary>raw data</summary>

  element `510122002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1300\|2#0`

  </details>

[other Kibo with this trait](../traits/Hawk_Eyes.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
