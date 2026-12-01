# Larappo

<img src="../img/kibo/500820.png" width="256" alt="Larappo">

JP ララッポ · id `500820` · element Lightning · tier 3 · race Fantasy, Spirit · role Support

> Larappo is Larati's mature form. Soft down charged with Lightning covers its whole body, giving a faint tingle when touched. It looks like a tiny thundercloud drifting through the air. Larappo can change its size by absorbing moisture and lightning from the air. Moisture makes it swell into a ball, slowing its flight but making it steadier. When it discharges electricity, it shrinks slightly and speeds up, darting across the night sky like a flash of lightning.

[← index](../README.md) · [Kibo Arena version](../arena/Larappo.md)

## Evolution

| <img src="../img/kibo/500819.png" width="96" alt=""><br>[Larati](../kibo/Larati.md) | → Lv60 | <img src="../img/kibo/500820.png" width="96" alt=""><br>**Larappo** |
|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Watering | 35–55 |
| Element | 35–55 |

Home talents: Lightning Element Master I–III, Elemental Pioneer I–III, Innate Element Crafter I–III, Watering Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 5 points

  <img src="../img/spawn/500820_100.jpg" width="480" alt="Sprout Valley">


## Special Skill

### Larappo's Seed — Special Skill

<img src="../img/skill/tex_icon_petskill_500820_01_7.png" width="48" alt="">

id `50082001` · JP ララッポの種 · internal 雷云种子 · element Lightning

Deals continuous Lightning DMG to enemies and increases their Lightning DMG Taken.

> Fires Larappo's seeds, which stick to enemies and deal {0} of ATK as Lightning DMG 1 time every 4s (max 5 triggers). Increases enemy Lightning DMG Taken by {1} for 16s. The increase rises by {2} per 100 of this Kibo's base ATK, up to {3}.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 387.6% | 1.5% | 0.2% | 7.5% |
| 2 | 465.1% | 1.5% | 0.3% | 9% |
| 3 | 581.4% | 1.5% | 0.4% | 11.3% |
| 4 | 697.7% | 1.5% | 0.5% | 13.5% |
| 5 | 775.2% | 1.5% | 0.5% | 15% |

**Cooldown in battle:** 30 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Exclusive - trigger element*
  - then applies element `500820001`
  - then applies element `600014`

  | Lv | duration |
  |---|---|
  | 1 | 16.5 s |
  | 2 | 16.5 s |
  | 3 | 16.5 s |
  | 4 | 16.5 s |
  | 5 | 16.5 s |

  <details><summary>raw data</summary>

  element `500820000` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Exclusive - Intermittent Lightning Strike damage — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 387.6% of current ATK[0] of self |
  | 2 | none | 465.1% of current ATK[0] of self |
  | 3 | none | 581.4% of current ATK[0] of self |
  | 4 | none | 697.7% of current ATK[0] of self |
  | 5 | none | 775.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500820001` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#38760\|2#0`

  Lv2: valueParam `1#46510\|2#0`

  Lv3: valueParam `1#58140\|2#0`

  Lv4: valueParam `1#69770\|2#0`

  Lv5: valueParam `1#77520\|2#0`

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

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Reduce Lightning Resistance*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | max(-750, -150 − 23.08% of base ATK[4] of source) |
  | 2 | 16 s | max(-900, -150 − 28.85% of base ATK[4] of source) |
  | 3 | 16 s | max(-1130, -150 − 37.69% of base ATK[4] of source) |
  | 4 | 16 s | max(-1350, -150 − 46.15% of base ATK[4] of source) |
  | 5 | 16 s | max(-1500, -150 − 51.92% of base ATK[4] of source) |

  <details><summary>raw data</summary>

  element `500820008` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2085 `F_MAX(B,(source.ATK[4]*A)/10000+H)`

  Lv1: valueParam `1#-2308\|2#-750\|7#10000\|8#-150`

  Lv2: valueParam `1#-2885\|2#-900\|7#10000\|8#-150`

  Lv3: valueParam `1#-3769\|2#-1130\|7#10000\|8#-150`

  Lv4: valueParam `1#-4615\|2#-1350\|7#10000\|8#-150`

  Lv5: valueParam `1#-5192\|2#-1500\|7#10000\|8#-150`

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

### 3x Lightning Bolt — Skill

<img src="../img/skill/tex_icon_PetSkillPool_507042_7.png" width="48" alt="">

id `507042` · JP 3連落雷 · internal 滚滚落雷 · element Lightning

Calls down 3 lightning bolts in succession ahead, dealing Lightning DMG to enemies in range per 1 bolt.

> Calls down 3 lightning bolts in succession ahead, dealing up to {0} of ATK as Lightning DMG to enemies in range per 1 bolt.

| Lv | {0} |
|---|---|
| 1 | 52.4% |
| 2 | 63% |
| 3 | 78.6% |
| 4 | 94.4% |
| 5 | 104.8% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): [Final] Rolling Thunder - damage — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 26.2% of current ATK[0] of self |
  | 2 | none | 31.5% of current ATK[0] of self |
  | 3 | none | 39.3% of current ATK[0] of self |
  | 4 | none | 47.2% of current ATK[0] of self |
  | 5 | none | 52.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50704201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5240\|2#0\|3#0\|7#10000`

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

### Electric Lightning Spear — Skill

<img src="../img/skill/tex_icon_PetSkillPool_507052_7.png" width="48" alt="">

id `507052` · JP 射電の雷槍 · internal 射电雷矛 · element Lightning

Throws 1 lightning spear at enemies. It deals Lightning DMG on hit and sticks in the ground. It then continuously releases Chain Lightning, dealing Lightning DMG to enemies in range and inflicting "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks, interrupting the target's action.

> Throws 1 lightning spear at enemies. It deals up to {0} of ATK as Lightning DMG on hit and sticks in the ground. For 6s, releases Chain Lightning every 1s. Each 1 pulse deals {1} of ATK as Lightning DMG to enemies in range and inflicts 1 stack of "Shock". "Paralysis": Triggers when "Shock" reaches 10 stacks. Interrupts the target's action every 3s for 9s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 10.4% | 6.9% |
| 2 | 12.6% | 8.4% |
| 3 | 15.8% | 10.5% |
| 4 | 18.8% | 12.6% |
| 5 | 21% | 14.1% |

**Cooldown in battle:** 14 s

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

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Binding Beacon - Downward Thrust damage — 5%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.2% of current ATK[0] of self |
  | 2 | none | 6.3% of current ATK[0] of self |
  | 3 | none | 7.9% of current ATK[0] of self |
  | 4 | none | 9.4% of current ATK[0] of self |
  | 5 | none | 10.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50705201` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#520\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#630\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#790\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#940\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1050\|2#0\|3#0\|7#10000`

  </details>

- **Link** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Binding javelin - chain*

  | Lv | duration |
  |---|---|
  | 1 | 0.5 s |
  | 2 | 0.5 s |
  | 3 | 0.5 s |
  | 4 | 0.5 s |
  | 5 | 0.5 s |

  <details><summary>raw data</summary>

  element `50705202` (ConfigTLinkElementParams) · combineType Coexist, elementType LinkElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Binding Beacon - Chain Lightning damage — 2%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2.3% of current ATK[0] of self |
  | 2 | none | 2.8% of current ATK[0] of self |
  | 3 | none | 3.5% of current ATK[0] of self |
  | 4 | none | 4.2% of current ATK[0] of self |
  | 5 | none | 4.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50705204` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#230\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#280\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#350\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#420\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#470\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Larappo's Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50082004` · JP ララッポの打撃 · internal 雷云打击 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Lightning DMG and heavy damage to their Posture Gauge.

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
  *Developer note (machine-translated): [Final] Co-op skill damage + break gauge depletion*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500820002` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

  </details>

## Mounted Skill

### Roaring Thunderbolt — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50082007_7.png" width="48" alt="">

id `50082007` · JP 落雷轟撃 · internal 落雷轰击 · element Lightning

Calls down lightning, dealing {0} of ATK as Lightning DMG to enemies.

> Calls down lightning, dealing {0} of ATK as Lightning DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 203.6% |

**Cooldown in battle:** 5 s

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
  *Developer note (machine-translated): [Final] Thunder Slash - damage — 35% - Lightning Attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 203.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500820005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#20360\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Generic freeze\|4F — 4-frame freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500820006` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500820007` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## World / fixed-slot skills

### 雷-解密技能 — world skill: Attack

id `507101` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-雷 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700105`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-雷 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700205`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-雷 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700305`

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

id `50082003`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Charge-Storing Core — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101516` · JP 蓄電する芯 · internal 蓄变电芯

After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

> After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): After casting a special skill, all Electric-attribute allies in the team gain +15% crit damage for 16s;*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510151602`
  - then applies element `510151602`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510151603` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All Electric-attribute allies' Crit DMG increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 2200 |

  <details><summary>raw data</summary>

  element `510151602` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2200\|2#0`

  </details>

[other Kibo with this trait](../traits/Charge-Storing_Core.md)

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
- Innate factor pool: [Upbeat III](../factors/Upbeat_III.md) (`532082`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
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
