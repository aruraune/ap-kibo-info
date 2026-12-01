# Wingriff

<img src="../img/kibo/500056.png" width="256" alt="Wingriff">

JP ウィングリフ · id `500056` · element Wind, Light · tier 6 · race Unique, Beast · role Attack

> Wingriffs have rich, beautiful wings, and can fly high for long periods and long distances with their powerful wings. Their personality is gentle, faithful, and elegant. As a fellow Kibo companion, Wingriff is highly popular among knights.

[← index](../README.md) · [Kibo Arena version](../arena/Wingriff.md)

## Evolution

| <img src="../img/kibo/500054.png" width="96" alt=""><br>[Griffa](../kibo/Griffa.md) | → Lv40 | <img src="../img/kibo/500055.png" width="96" alt=""><br>[Griffon](../kibo/Griffon.md) | → Lv60 | <img src="../img/kibo/500056.png" width="96" alt=""><br>**Wingriff** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Tending | 50–75 |

Home talents: Hunting Pioneer I–III, Hatching Boost I–III, Hunting Intuition I–III

## Special Skill

### Gale's Sacred Feather — Special Skill

<img src="../img/skill/tex_icon_petskill_500054_01_2.png" width="48" alt="">

id `50005601` · JP 疾風の聖羽 · internal 疾风圣羽 · element Wind

Attacks enemies for Wind DMG and increases this Kibo's and partner CRIT Rate. After a short time, the feathers explode, dealing additional Wind DMG.

> Fires 9 feathers forward. Each 1 feather deals {0} of ATK as Wind DMG and remains on the field. After a brief delay, releases energy and grants "CRIT Rate Up (L)" to self and partner, increasing CRIT Rate by {1} for 16s. At the same time, the feathers explode, dealing up to {2} of ATK as Wind DMG per 1 feather.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 377.8% | 5% | 252% |
| 2 | 453.4% | 5% | 302.4% |
| 3 | 566.7% | 5% | 377.7% |
| 4 | 680.1% | 5% | 453.3% |
| 5 | 755.6% | 5% | 503.7% |

**Cooldown in battle:** 24 s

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Wingriff - Holy Light enhancement*

  | Lv | duration |
  |---|---|
  | 1 | 30 s |
  | 2 | 30 s |
  | 3 | 30 s |
  | 4 | 30 s |
  | 5 | 30 s |

  <details><summary>raw data</summary>

  element `500056002` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit rate up 3 — Crit rate up [5%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 500 |
  | 2 | 16 s | 500 |
  | 3 | 16 s | 500 |
  | 4 | 16 s | 500 |
  | 5 | 16 s | 500 |

  <details><summary>raw data</summary>

  element `540013` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 11 `A`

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
  *Developer note (machine-translated): [Final] Wing Attack - bullet damage — Wind attribute damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 377.8% of current ATK[0] of self |
  | 2 | none | 453.4% of current ATK[0] of self |
  | 3 | none | 566.7% of current ATK[0] of self |
  | 4 | none | 680.1% of current ATK[0] of self |
  | 5 | none | 755.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500056000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#37780\|2#0\|7#10000`

  Lv2: valueParam `1#45340\|2#0\|7#10000`

  Lv3: valueParam `1#56670\|2#0\|7#10000`

  Lv4: valueParam `1#68010\|2#0\|7#10000`

  Lv5: valueParam `1#75560\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wing Attack - Storm damage — Wind attribute damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 84% of current ATK[0] of self |
  | 2 | none | 100.8% of current ATK[0] of self |
  | 3 | none | 125.9% of current ATK[0] of self |
  | 4 | none | 151.1% of current ATK[0] of self |
  | 5 | none | 167.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500056001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8400\|2#0\|7#10000`

  Lv2: valueParam `1#10080\|2#0\|7#10000`

  Lv3: valueParam `1#12590\|2#0\|7#10000`

  Lv4: valueParam `1#15110\|2#0\|7#10000`

  Lv5: valueParam `1#16790\|2#0\|7#10000`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Wingriff L3 - Crit Rate Boost (30s) — Crit rate increased by [4.58%], lasting 30s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 30 s | 400 |
  | 2 | 30 s | 480 |
  | 3 | 30 s | 600 |
  | 4 | 30 s | 720 |
  | 5 | 30 s | 800 |

  <details><summary>raw data</summary>

  element `500056014` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 11 `A`

  Lv1: valueParam `1#400\|2#0\|7#10000`

  Lv2: valueParam `1#480\|2#0\|7#10000`

  Lv3: valueParam `1#600\|2#0\|7#10000`

  Lv4: valueParam `1#720\|2#0\|7#10000`

  Lv5: valueParam `1#800\|2#0\|7#10000`

  </details>

## Skills

### Whirlwind Array — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504033_2.png" width="48" alt="">

id `504033` · JP 旋風陣列 · internal 旋风阵列 · element Wind

Summons 4 orbiting tornadoes that merge into a large tornado at the end, dealing Wind DMG to enemies.

> Summons 4 tornadoes that circle the enemy. Each tornado deals up to {0} of ATK as Wind DMG every 1s, lasting 1s. They then merge into a large tornado that deals up to {1} of ATK as Wind DMG every 1s, lasting 3.2s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 12.2% | 73.6% | 0% |
| 2 | 14.7% | 88% | 0% |
| 3 | 18.4% | 110.4% | 0% |
| 4 | 22% | 132% | 0% |
| 5 | 24.5% | 147.2% | 0% |

**Cooldown in battle:** 26 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Eye of the Wind God - large tornado damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 9.2% of current ATK[0] of self |
  | 2 | none | 11% of current ATK[0] of self |
  | 3 | none | 13.8% of current ATK[0] of self |
  | 4 | none | 16.5% of current ATK[0] of self |
  | 5 | none | 18.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50403302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#920\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1380\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1650\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1840\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Eye of the Wind God - small tornado damage — 5% Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 12.2% of current ATK[0] of self |
  | 2 | none | 14.7% of current ATK[0] of self |
  | 3 | none | 18.4% of current ATK[0] of self |
  | 4 | none | 22% of current ATK[0] of self |
  | 5 | none | 24.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50403301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1220\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1470\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1840\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2200\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2450\|2#0\|3#0\|7#10000`

  </details>

### Moving Wind Blade — Skill

<img src="../img/skill/tex_icon_petskill_504014_2.png" width="48" alt="">

id `504071` · JP 移動風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Fires 1 Wind Blade forward, dealing {0} of ATK as Wind DMG to enemies in its path.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wind Blade - damage — 35% - Wind attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.9% of current ATK[0] of self |
  | 2 | none | 26.2% of current ATK[0] of self |
  | 3 | none | 32.8% of current ATK[0] of self |
  | 4 | none | 39.3% of current ATK[0] of self |
  | 5 | none | 43.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50407101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2190\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4370\|2#0\|3#0\|7#10000`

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

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wind Drill freeze frame (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `50408102` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

## Co-op Attack

### Windwing Assault — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_2.png" width="48" alt="">

id `50005603` · JP 風翼の猛撃 · internal 风翼猛击 · element Wind

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Wind DMG and heavy damage to its Posture Gauge.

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
  *Developer note (machine-translated): [Final] Wingriff Break — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500056003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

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

## Mounted Skill

### Thousand-Feather Gale — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50005604_2.png" width="48" alt="">

id `50005605` · JP 千羽の風襲 · internal 千羽风袭 · element Wind

Fires a barrage of feathers forward, dealing {0} of ATK as Wind DMG per 1 feather.

> Fires a barrage of feathers forward, dealing {0} of ATK as Wind DMG per 1 feather.

| Lv | {0} |
|---|---|
| 1 | 81.5% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Consume 1 stack of Wind Attunement to trigger Overlimit intensity increase Large — Wind*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500056004` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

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
  *Developer note (machine-translated): [Mount] Wing Attack - Bullet Damage — Wind attribute damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 32.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500056011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3260\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Mount] Wing Attack - Storm Damage — Wind attribute damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 48.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500056010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4890\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wing Attack - bullet damage — Wind attribute damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500056000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **WIND_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wind element resistance decreased 2 — Wind resistance decreased by [9.0%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -900 |

  <details><summary>raw data</summary>

  element `540057` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WIND_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wing Attack - Storm damage — Wind attribute damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500056001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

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

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700103`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-风 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700203`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-风 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700303`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 光-解密技能 — slot 507

id `508101` · element Light

*No in-game name or description: the game has no player text for this skill.*

Light Puzzle Skill

> Light Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light Attribute Decryption — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-光 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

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

id `50005602`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Lord of the Skies — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101617` · JP 天空の領主 · internal 天空领主

When using a Kibo Special Skill, increases this Kibo's DEF Penetration by 18% for 16s.

> When using a Kibo Special Skill, increases this Kibo's DEF Penetration by 18% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sky Lord — When using a skill, increase own defense penetration by 30%, lasting 16s*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510161701` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- `510161704`: no config asset
[other Kibo with this trait](../traits/Lord_of_the_Skies.md)

### Wind Pressure — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101322` · JP 風圧 · internal 风压

After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

> After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wind Pressure — After using a skill, self and partner gain small Wind attribute damage increase.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510132202`
  - then applies element `510132202`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510132201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **WIND_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Self and partner gain minor Wind damage increase for 8s;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 900 |

  <details><summary>raw data</summary>

  element `510132202` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#900\|2#0`

  </details>

[other Kibo with this trait](../traits/Wind_Pressure.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Free Spirit](../factors/Free_Spirit.md) (`536017`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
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
