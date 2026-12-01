# Cobaltag

<img src="../img/kibo/500715.png" width="256" alt="Cobaltag">

JP コボルターグ · id `500715` · element Ice, Earth · tier 4 · race Unique, Beast · role Support

> The Cobaltag has a calm personality and no longer bumps into various places like in his youth, staying in specific veins for long. Like an experienced 'field supervisor,' he commands the group of sapits and sapirus to divide tasks. Signals are conveyed through low rumbling sounds and the high, clear sound of thorns rubbing together. Furthermore, his spinning rock skills are mastered, capable of forging small tunnels almost entirely with his own power.

[← index](../README.md) · [Kibo Arena version](../arena/Cobaltag.md)

## Evolution

| <img src="../img/kibo/500713.png" width="96" alt=""><br>[Sapitz](../kibo/Sapitz.md) | → Lv40 | <img src="../img/kibo/500714.png" width="96" alt=""><br>[Sapphiras](../kibo/Sapphiras.md) | → Lv60 | <img src="../img/kibo/500715.png" width="96" alt=""><br>**Cobaltag** |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Mining](../farm/README.md#mining) | 45–65 |

Home talents: [Mining Pioneer](../home-talents/Mining_Pioneer.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater_200304.md) I–III, [Mining Intuition](../home-talents/Mining_Intuition.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302019.png" width="48" alt=""> | [Beast Spirit Horn](../materials/Beast_Spirit_Horn.md) | 1 | 12 min | 5 |
| <img src="../img/material/302012.png" width="48" alt=""> | [Soft Down](../materials/Soft_Down.md) | 1 | 12 min | 5 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 2 points

  <img src="../img/spawn/500715_101.jpg" width="480" alt="Fleece City">

- **Bittercold Wall Lv. 5** — 1 point
- **Tutorial - Symphoria SR** — 1 point
- **Tutorial - Tushan Xiaoyu SSR** — 1 point

## Special Skill

### Cobaltag rotation — Special Skill

<img src="../img/skill/tex_icon_petskill_500715_01_5.png" width="48" alt="">

id `50071501` · JP コボルターグの回旋 · internal 蓝晶旋转 · element Ice

Attacks enemies for Ice DMG and inflicts "Blue Crystal". "Blue Crystal": Reduces the target's ATK.

> Spins forward, attacking and releasing icicles. Deals up to {0} of ATK as Ice DMG to enemies hit. At the farthest point, unleashes a burst that deals {1} of ATK as Ice DMG. The icicles stay on the ground for 5s and deal {2} of ATK as Ice DMG per 1 icicle on hit, inflicting "Blue Crystal". "Blue Crystal": Reduces the target's ATK by {3}, plus {4} for every 100 base ATK of the inflicting Kibo, up to {5}, for 16s.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} |
|---|---|---|---|---|---|---|
| 1 | 424.8% | 121.3% | 133.5% | 1.5% | 0.2% | 7.5% |
| 2 | 509.6% | 145.6% | 160.2% | 1.5% | 0.3% | 9% |
| 3 | 637.2% | 182% | 200.2% | 1.5% | 0.4% | 11.3% |
| 4 | 764.4% | 218.4% | 240.2% | 1.5% | 0.5% | 13.5% |
| 5 | 849.2% | 242.7% | 266.9% | 1.5% | 0.5% | 15% |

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

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Blue Crystal Spike Charge-Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 106.2% of current ATK[0] of self |
  | 2 | none | 127.4% of current ATK[0] of self |
  | 3 | none | 159.3% of current ATK[0] of self |
  | 4 | none | 191.1% of current ATK[0] of self |
  | 5 | none | 212.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500715000` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#10620\|2#0`

  Lv2: valueParam `1#12740\|2#0`

  Lv3: valueParam `1#15930\|2#0`

  Lv4: valueParam `1#19110\|2#0`

  Lv5: valueParam `1#21230\|2#0`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Blue Crystal Spike Charge-Explosion Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 121.3% of current ATK[0] of self |
  | 2 | none | 145.6% of current ATK[0] of self |
  | 3 | none | 182% of current ATK[0] of self |
  | 4 | none | 218.4% of current ATK[0] of self |
  | 5 | none | 242.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500715020` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12130\|2#0`

  Lv2: valueParam `1#14560\|2#0`

  Lv3: valueParam `1#18200\|2#0`

  Lv4: valueParam `1#21840\|2#0`

  Lv5: valueParam `1#24270\|2#0`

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
  *Developer note (machine-translated): [Final] Spike Launch-Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 133.5% of current ATK[0] of self |
  | 2 | none | 160.2% of current ATK[0] of self |
  | 3 | none | 200.2% of current ATK[0] of self |
  | 4 | none | 240.2% of current ATK[0] of self |
  | 5 | none | 266.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500715001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13350\|2#0`

  Lv2: valueParam `1#16020\|2#0`

  Lv3: valueParam `1#20020\|2#0`

  Lv4: valueParam `1#24020\|2#0`

  Lv5: valueParam `1#26690\|2#0`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Reduce target ATK debuff*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | max(-7.5, -1.5 − 0.002308 × base ATK[4] of source)% |
  | 2 | 16 s | max(-9, -1.5 − 0.002885 × base ATK[4] of source)% |
  | 3 | 16 s | max(-11.3, -1.5 − 0.003769 × base ATK[4] of source)% |
  | 4 | 16 s | max(-13.5, -1.5 − 0.004615 × base ATK[4] of source)% |
  | 5 | 16 s | max(-15, -1.5 − 0.005192 × base ATK[4] of source)% |

  <details><summary>raw data</summary>

  element `500715021` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2091 `F_MAX(B,(source.ATK[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#-2308\|2#-750\|7#10000\|8#-150`

  Lv2: valueParam `1#-2885\|2#-900\|7#10000\|8#-150`

  Lv3: valueParam `1#-3769\|2#-1130\|7#10000\|8#-150`

  Lv4: valueParam `1#-4615\|2#-1350\|7#10000\|8#-150`

  Lv5: valueParam `1#-5192\|2#-1500\|7#10000\|8#-150`

  </details>

<details><summary>visual-only effects (2)</summary>

`600014` Fx, `600024` FreezeFrame

</details>

## Skills

### Ice Pillar Trap — Skill

<img src="../img/skill/tex_icon_petskill_503003_5.png" width="48" alt="">

id `503081` · JP 氷柱トラップ · internal 冰刺陷阱 · element Ice

Suspends several small icicles around the enemy. They linger briefly and deal Ice DMG on hit.

> Suspends 3 small icicles around enemies. They linger briefly and deal {0} of ATK as Ice DMG per 1 icicle that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 26.2% | 0% | 0% |
| 2 | 31.5% | 0% | 0% |
| 3 | 39.3% | 0% | 0% |
| 4 | 47.2% | 0% | 0% |
| 5 | 52.4% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Spike Trap-Damage — 12%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 26.2% of current ATK[0] of self |
  | 2 | none | 31.5% of current ATK[0] of self |
  | 3 | none | 39.3% of current ATK[0] of self |
  | 4 | none | 47.2% of current ATK[0] of self |
  | 5 | none | 52.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50308101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5240\|2#0\|3#0\|7#10000`

  </details>

### Bouncing Snowball — Skill

<img src="../img/skill/tex_icon_PetSkillPool_503033_5.png" width="48" alt="">

id `503033` · JP 雪玉跳飛 · internal 雪球弹射 · element Ice

Throws 1 Giant Snowball at the enemy. It bounces on the ground up to 3 times before disappearing, scattering small snowballs on each bounce. Both sizes of snowball deal Ice DMG on hit.

> Throws 1 Giant Snowball at the enemy. It bounces up to 3 times before disappearing, releasing 8 small snowballs on each bounce. The Giant Snowball deals up to {0} of ATK as Ice DMG on hit. Small snowballs deal {1} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 42.6% | 6.1% | 0% |
| 2 | 51.1% | 7.3% | 0% |
| 3 | 63.9% | 9.1% | 0% |
| 4 | 76.7% | 11% | 0% |
| 5 | 85.2% | 12.2% | 0% |

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Bursting Snowball-Large Snowball Direct Hit — 70%-Ice Attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 42.6% of current ATK[0] of self |
  | 2 | none | 51.1% of current ATK[0] of self |
  | 3 | none | 63.9% of current ATK[0] of self |
  | 4 | none | 76.7% of current ATK[0] of self |
  | 5 | none | 85.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50303301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4260\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#6390\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7670\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#8520\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Bursting Snowball-Scattered Small Snowball Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 6.1% of current ATK[0] of self |
  | 2 | none | 7.3% of current ATK[0] of self |
  | 3 | none | 9.1% of current ATK[0] of self |
  | 4 | none | 11% of current ATK[0] of self |
  | 5 | none | 12.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50303302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#610\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#910\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1100\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1220\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Winter's Spear Ice Lance hit explosion damage — 70% - Ice element - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 70% of current ATK[0] of self |
  | 2 | none | 70% of current ATK[0] of self |
  | 3 | none | 70% of current ATK[0] of self |
  | 4 | none | 70% of current ATK[0] of self |
  | 5 | none | 70% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `30300201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Trigger on detecting Freeze ailment accumulation stacks*
  - condition 7 with param 50300001
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[50300001]>9,10000,0)`
  - then applies element `50300003`: **Buff** · re-apply: mutually exclusive (互斥) — *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze buff - 3s - has floating text — Encapsulate buff icon, Freeze ailment cleanse, Freeze control effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `50300002` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: mutually exclusive (互斥)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze buff - 3s - has floating text — Encapsulate buff icon, Freeze ailment cleanse, Freeze control effect*

  | Lv | duration |
  |---|---|
  | 1 | 3 s |
  | 2 | 3 s |
  | 3 | 3 s |
  | 4 | 3 s |
  | 5 | 3 s |

  <details><summary>raw data</summary>

  element `50300003` (ConfigTBuffElementParams) · maxCount -1, combineType MutuallyExclusive, combineNumber 1, elementType BuffElement

  </details>

- **Control** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze effect - 3s (has floating text)*

  | Lv | duration |
  |---|---|
  | 1 | 3 s |
  | 2 | 3 s |
  | 3 | 3 s |
  | 4 | 3 s |
  | 5 | 3 s |

  <details><summary>raw data</summary>

  element `50300012` (ConfigTControlElementParams) · combineType Block, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Cleanse all + immunity to Freeze ailment accumulation*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |

  <details><summary>raw data</summary>

  element `50300004` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Freeze ailment accumulation*

  | Lv | duration |
  |---|---|
  | 1 | 10 s |
  | 2 | 10 s |
  | 3 | 10 s |
  | 4 | 10 s |
  | 5 | 10 s |

  <details><summary>raw data</summary>

  element `50300001` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 10, elementType BuffElement

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Ice Attribute Generic - Inject 4 stacks of Freeze ailment accumulation*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `50300008` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Co-op Attack

### Cobaltag's Charge — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_5.png" width="48" alt="">

id `50071503` · JP コボルターグの突撃 · internal 蓝晶突击 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Ice DMG and heavy damage to their Posture Gauge.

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
  *Developer note (machine-translated): [Final] Kibo Cobaltag Spike Combo Skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500715019` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

  </details>

## World / fixed-slot skills

### 冰-解密技能 — world skill: Attack

id `503101` · element Ice

*No in-game name or description: the game has no player text for this skill.*

Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ice attribute puzzle — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-冰 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700106`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ice attribute puzzle — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-开心-冰 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700206`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-冰 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700306`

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

  duration: 1 · damage: none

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

### 蓝晶刺—瞬移 — helper (blink)

id `50071502`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Charge Crystal — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101304` · JP チャージ結晶 · internal 蓄能结晶

Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

> Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charging Crystal — Each time a Kibo skill is used, increase Overlimit Intensity by 2.5%, up to a maximum of 25%.*
  - condition 11 with param 13
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510130402`: **MASTERY +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Increases ultra-limit crit strength by 2.5%, up to a maximum of 25%*
  - then applies element `510130402`: **MASTERY +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Increases ultra-limit crit strength by 2.5%, up to a maximum of 25%*

  duration: 1

  <details><summary>raw data</summary>

  element `510130401` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **MASTERY +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Increases ultra-limit crit strength by 2.5%, up to a maximum of 25%*

  duration: 1 · amount: 30 s

  <details><summary>raw data</summary>

  element `510130402` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#130\|2#0`

  </details>

[other Kibo with this trait](../traits/Charge_Crystal.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
