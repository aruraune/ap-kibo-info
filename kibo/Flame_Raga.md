# Flame Raga

<img src="../img/kibo/500814.png" width="256" alt="Flame Raga">

JP フレイムラーガ · id `500814` · element Fire Attribute, Earth · tier 5 · race Unique, Beast · role Burst

> It's as intense as a raging fire, as violent as a raging fire, and as dazzling as a raging fire! His entire body was covered in a black-red mane flowing like lava, his fangs sharp like a blazing blade, and in his eyes, the eternal fighting spirit burned eternally—this is Flame Raga. He is the supreme king who governs all Fireraga.

[← index](../README.md) · [Kibo Arena version](../arena/Flame_Raga.md)

## Evolution

| <img src="../img/kibo/500812.png" width="96" alt=""><br>[Chofuko](../kibo/Chofuko.md) | → Lv40 | <img src="../img/kibo/500813.png" width="96" alt=""><br>[Fireraga](../kibo/Fireraga.md) | → Lv60, Thunderous Crown ×1 | <img src="../img/kibo/500814.png" width="96" alt=""><br>**Flame Raga** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Kindling | 50–75 |

Home talents: Innate Refiner I–III, Reliable Light Eater I–III, Refining Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 1 point

  <img src="../img/spawn/500814_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Roiling Blaze — Special Skill

<img src="../img/skill/tex_icon_petskill_500814_01_1.png" width="48" alt="">

id `50081401` · JP 烈焔滾々 · internal 烈焰滚滚 · element Fire Attribute, Earth

Rolls into the enemy, dealing Fire DMG and increasing Break Efficiency against the enemy.

> Rolls into enemies and doubles back, dealing {0} of ATK as Fire DMG to enemies hit every 0.2s. Finishes by leaping up and slamming enemies for up to {1} of ATK as Fire DMG. Inflicts "Break Efficiency Taken Up (L)", increasing Break Efficiency Taken by {2} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 274.6% | 823.6% | 25% |
| 2 | 329.5% | 988.4% | 25% |
| 3 | 411.8% | 1235.6% | 25% |
| 4 | 494.2% | 1482.4% | 25% |
| 5 | 549.1% | 1647.2% | 25% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): [Final] Charge damage — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 274.6% of current ATK[0] of self |
  | 2 | none | 329.5% of current ATK[0] of self |
  | 3 | none | 411.8% of current ATK[0] of self |
  | 4 | none | 494.2% of current ATK[0] of self |
  | 5 | none | 549.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500814000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#27460\|2#0`

  Lv2: valueParam `1#32950\|2#0`

  Lv3: valueParam `1#41180\|2#0`

  Lv4: valueParam `1#49420\|2#0`

  Lv5: valueParam `1#54910\|2#0`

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

- **WDM_PHYSICAL flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Stance break efficiency increased by 3 — Stance break efficiency increased by [20%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 2500 |
  | 2 | 16 s | 2500 |
  | 3 | 16 s | 2500 |
  | 4 | 16 s | 2500 |
  | 5 | 16 s | 2500 |

  <details><summary>raw data</summary>

  element `540078` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WDM_PHYSICAL, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Jump smash damage — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 205.9% of current ATK[0] of self |
  | 2 | none | 247.1% of current ATK[0] of self |
  | 3 | none | 308.9% of current ATK[0] of self |
  | 4 | none | 370.6% of current ATK[0] of self |
  | 5 | none | 411.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500814001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20590\|2#0`

  Lv2: valueParam `1#24710\|2#0`

  Lv3: valueParam `1#30890\|2#0`

  Lv4: valueParam `1#37060\|2#0`

  Lv5: valueParam `1#41180\|2#0`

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

  element `500814007` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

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

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (very strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600019` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Skills

### Meteor Burst — Skill

<img src="../img/skill/tex_icon_PetSkillPool_501064_1.png" width="48" alt="">

id `501016` · JP メテオバースト · internal 陨石爆破 · element Fire Attribute

Rains meteors near enemies in succession. On landing, they roll forward, then explode, dealing Fire DMG and inflicting "Burn". "Burn": Deals Fire DMG to the target.

> Rains 5 meteors near the enemy in succession, dealing {0} of ATK as Fire DMG on landing. They roll forward, dealing {1} of ATK as Fire DMG per 1 hit. They explode after a delay, dealing {2} of ATK as Fire DMG. Enemies hit by a rolling meteor or explosion are afflicted with "Burn". "Burn": Deals {3} of ATK as Fire DMG every 1s for 16s.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 24.5% | 30.6% | 36.7% | 4% |
| 2 | 29.4% | 36.7% | 44.1% | 4% |
| 3 | 36.7% | 45.9% | 55.1% | 4% |
| 4 | 44.1% | 55.1% | 66.1% | 4% |
| 5 | 48.9% | 61.2% | 73.4% | 4% |

**Cooldown in battle:** 26 s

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
  *Developer note (machine-translated): [Final] Propelled meteor - Landing explosion damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 24.5% of current ATK[0] of self |
  | 2 | none | 29.4% of current ATK[0] of self |
  | 3 | none | 36.7% of current ATK[0] of self |
  | 4 | none | 44.1% of current ATK[0] of self |
  | 5 | none | 48.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50101607` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2450\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2940\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3670\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4410\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4890\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Rolling meteor - Collision damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 30.6% of current ATK[0] of self |
  | 2 | none | 36.7% of current ATK[0] of self |
  | 3 | none | 45.9% of current ATK[0] of self |
  | 4 | none | 55.1% of current ATK[0] of self |
  | 5 | none | 61.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50101606` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3060\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3670\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#4590\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#5510\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#6120\|2#0\|3#0\|7#10000`

  </details>

- **Dot Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dot damage generic burn*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 16 s | 4% of current ATK[0] of self |
  | 2 | 16 s | 4% of current ATK[0] of self |
  | 3 | 16 s | 4% of current ATK[0] of self |
  | 4 | 16 s | 4% of current ATK[0] of self |
  | 5 | 16 s | 4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `14002` (ConfigTDotDamageElementParams) · maxCount -1, combineType Cover, combineNumber 1, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Rolling meteor - Explosion damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 36.7% of current ATK[0] of self |
  | 2 | none | 44.1% of current ATK[0] of self |
  | 3 | none | 55.1% of current ATK[0] of self |
  | 4 | none | 66.1% of current ATK[0] of self |
  | 5 | none | 73.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50101605` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3670\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4410\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5510\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#6610\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#7340\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating turret high-toss main projectile — 70% - Fire attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.1% of current ATK[0] of self |
  | 2 | none | 7.1% of current ATK[0] of self |
  | 3 | none | 9.1% of current ATK[0] of self |
  | 4 | none | 11.2% of current ATK[0] of self |
  | 5 | none | 13.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50101601` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#510\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#710\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#910\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1120\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1320\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating turret high-toss projectile — 20% - Fire attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.1% of current ATK[0] of self |
  | 2 | none | 7.1% of current ATK[0] of self |
  | 3 | none | 9.1% of current ATK[0] of self |
  | 4 | none | 11.2% of current ATK[0] of self |
  | 5 | none | 13.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50101602` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#510\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#710\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#910\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1120\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1320\|2#0\|3#0\|7#10000`

  </details>

### Flame Pillar Jet — Skill

<img src="../img/skill/tex_icon_PetSkillPool_501021_1.png" width="48" alt="">

id `501021` · JP 火柱噴射 · internal 火柱喷射 · element Fire Attribute

Raises 1 Flame Pillar at the target location, dealing Fire DMG.

> Raises 1 Flame Pillar at the target location, dealing {0} of ATK as Fire DMG.

| Lv | {0} |
|---|---|
| 1 | 21.9% |
| 2 | 26.2% |
| 3 | 32.8% |
| 4 | 39.3% |
| 5 | 43.7% |

**Cooldown in battle:** 4 s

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
  *Developer note (machine-translated): [Final] Fire pillar center burst - Damage — 35% - Fire Attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.9% of current ATK[0] of self |
  | 2 | none | 26.2% of current ATK[0] of self |
  | 3 | none | 32.8% of current ATK[0] of self |
  | 4 | none | 39.3% of current ATK[0] of self |
  | 5 | none | 43.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50102105` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4370\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Flame Raga's charge — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_1.png" width="48" alt="">

id `50081403` · JP フレイムラーガの突進 · internal 炎鬃冲撞 · element Fire Attribute, Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies ahead, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauges.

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
  *Developer note (machine-translated): [Final] Combined attack damage + break — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500814005` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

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

### 炎鬃霸主-宠物大招瞬移 — helper (blink)

id `50081402`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Flammable Body — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101226` · JP 引火体質 · internal 引火体质

Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

> Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ignite — Special skill damage has a 30% chance to apply Burn.*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>9000,1,0)`
  - then applies element `14002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510122601` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  Lv1: valueParam `1#0\|2#0`

  </details>

- **Dot Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dot damage generic burn*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 16 s | 4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `14002` (ConfigTDotDamageElementParams) · maxCount -1, combineType Cover, combineNumber 1, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

[other Kibo with this trait](../traits/Flammable_Body.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Efficient I](../factors/Efficient_I.md) (`532056`)
- Innate factor pool: [Efficient II](../factors/Efficient_II.md) (`532057`)
- Innate factor pool: [Efficient III](../factors/Efficient_III.md) (`532058`)
- Innate factor pool: [Selfless I](../factors/Selfless_I.md) (`532065`)
- Innate factor pool: [Selfless II](../factors/Selfless_II.md) (`532066`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
