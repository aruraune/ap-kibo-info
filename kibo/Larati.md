# Larati

<img src="../img/kibo/500819.png" width="256" alt="Larati">

JP ララティ · id `500819` · element Lightning · tier 3 · race Fantasy, Spirit · role Support

> Larati usually gather in groups at night and keep track of one another by the light their bodies give off. When startled, they release a weak electric shock that makes enemies flinch. They're drawn to shiny things, from light reflected off water or raindrops to travelers' metal tools. Curiosity drives them close enough to touch. Usually the "kickback from the shock" sends them flying, leaving them flustered and crackling in quick bursts.

[← index](../README.md) · [Kibo Arena version](../arena/Larati.md)

## Evolution

| <img src="../img/kibo/500819.png" width="96" alt=""><br>**Larati** | → Lv60 | <img src="../img/kibo/500820.png" width="96" alt=""><br>[Larappo](../kibo/Larappo.md) |
|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Watering](../farm/README.md#watering) | 35–55 |
| [Element](../farm/README.md#element) | 35–55 |

Home talents: [Lightning Element Master](../home-talents/Lightning_Element_Master.md) I–III, [Elemental Pioneer](../home-talents/Elemental_Pioneer.md) I–III, [Innate Element Crafter](../home-talents/Innate_Element_Crafter.md) I–III, [Watering Pioneer](../home-talents/Watering_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302024.png" width="48" alt=""> | [Condensed Crystal Core](../materials/Condensed_Crystal_Core.md) | 1 | 18 min | 3.33 |
| <img src="../img/material/302025.png" width="48" alt=""> | [Runic Disc](../materials/Runic_Disc.md) | 1 | 18 min | 3.33 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 9 points

  <img src="../img/spawn/500819_100.jpg" width="480" alt="Sprout Valley">


## Special Skill

### Larati's Seed — Special Skill

<img src="../img/skill/tex_icon_petskill_500820_01_7.png" width="48" alt="">

id `50081901` · JP ララティの種 · internal 噼啪种子 · element Lightning

Deals continuous Lightning DMG to enemies and increases their Lightning DMG Taken.

> Fires a Larati seed that sticks to the enemy, dealing {0} of ATK as Lightning DMG 1 time every 5s, up to 4 times. Increases the Lightning DMG enemies take by {1}, plus {2} for every 100 base ATK this Kibo has, up to {3}, for 16s.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 363.4% | 1.5% | 0.2% | 7.5% |
| 2 | 436.1% | 1.5% | 0.3% | 9% |
| 3 | 545.1% | 1.5% | 0.4% | 11.3% |
| 4 | 654.1% | 1.5% | 0.5% | 13.5% |
| 5 | 726.8% | 1.5% | 0.5% | 15% |

**Cooldown in battle:** 30 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Exclusive - trigger element*
  - then applies element `600017`: **Fx** · re-apply: coexist (共存) — *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*
  - then applies element `500819001`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Final] Exclusive - Intermittent Lightning Strike damage — 15%*

  | Lv | duration |
  |---|---|
  | 1 | 15.5 s |
  | 2 | 15.5 s |
  | 3 | 15.5 s |
  | 4 | 15.5 s |
  | 5 | 15.5 s |

  <details><summary>raw data</summary>

  element `500819000` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Exclusive - Intermittent Lightning Strike damage — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 363.4% of current ATK[0] of self |
  | 2 | none | 436.1% of current ATK[0] of self |
  | 3 | none | 545.1% of current ATK[0] of self |
  | 4 | none | 654.1% of current ATK[0] of self |
  | 5 | none | 726.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500819001` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#36340\|2#0`

  Lv2: valueParam `1#43610\|2#0`

  Lv3: valueParam `1#54510\|2#0`

  Lv4: valueParam `1#65410\|2#0`

  Lv5: valueParam `1#72680\|2#0`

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

  element `500819003` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2085 `F_MAX(B,(source.ATK[4]*A)/10000+H)`

  Lv1: valueParam `1#-2308\|2#-750\|7#10000\|8#-150`

  Lv2: valueParam `1#-2885\|2#-900\|7#10000\|8#-150`

  Lv3: valueParam `1#-3769\|2#-1130\|7#10000\|8#-150`

  Lv4: valueParam `1#-4615\|2#-1350\|7#10000\|8#-150`

  Lv5: valueParam `1#-5192\|2#-1500\|7#10000\|8#-150`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Skills

### Lightning Orb Ring — Skill

<img src="../img/skill/tex_icon_petskill_507018_7.png" width="48" alt="">

id `507082` · JP 雷球輪射 · internal 雷球轮射 · element Lightning

Launches small Thunder Balls in quick succession over 2 volleys, dealing Lightning DMG to enemies. After every 5 uses of this skill, the next 1 use fires 1 large Thunder Ball and several small Thunder Balls at once, dealing Lightning DMG to enemies.

> Fires 8 small Lightning Orbs in 2 volleys, dealing {0} of ATK as Lightning DMG per 1 orb. After every 5 uses of this skill, the next 1 use fires 1 large Lightning Orb and 12 small ones at once. The large orb deals {1} of ATK as Lightning DMG to enemies it hits every 0.1s. The small orbs deal {2} of ATK as Lightning DMG per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5.8% | 5.8% | 5.8% |
| 2 | 7% | 7% | 7% |
| 3 | 8.7% | 8.7% | 8.7% |
| 4 | 10.5% | 10.5% | 10.5% |
| 5 | 11.7% | 11.7% | 11.7% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Floating Cannon - Electric Rapid Fire - Count Trigger*
  - condition 5 with param 507082
  - then applies element `50708202`: **Switch Skill Index** · re-apply: coexist (共存) — *Developer note (machine-translated): [Final] Floating Cannon - Electric Rapid Fire - Switch Sub-skill*
  - then applies element `50708203`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): [Final] Floating Cannon - Electric Rapid Fire - Clear Trigger*

  | Lv | duration |
  |---|---|
  | 1 | 1000 s |
  | 2 | 1000 s |
  | 3 | 1000 s |
  | 4 | 1000 s |
  | 5 | 1000 s |

  <details><summary>raw data</summary>

  element `50708201` (ConfigTTriggerElementParams) · combineType Block, combineNumber 1, exitBattleClear True, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Electric Rapid Fire - Switch Sub-skill*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `50708202` (ConfigTSwitchSkillIndexElementParams) · combineType Coexist, combineNumber 1, exitBattleClear True, elementType SwitchSkillIndexElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Electric Rapid Fire - Clear Trigger*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `50708203` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Drone - Electric Rapid Fire - Small Bullet Damage — 7%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.8% of current ATK[0] of self |
  | 2 | none | 7% of current ATK[0] of self |
  | 3 | none | 8.7% of current ATK[0] of self |
  | 4 | none | 10.5% of current ATK[0] of self |
  | 5 | none | 11.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50708205` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#580\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#700\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1170\|2#0\|3#0\|7#10000`

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Electric Rapid Fire - Clear Skill Switch*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `50708204` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Co-op Attack

### Larati's Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50081904` · JP ララティの打撃 · internal 噼啪打击 · element Lightning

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

  element `500819002` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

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

id `50081903`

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
  - then applies element `510151602`: **CRI_DMG flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All Electric-attribute allies' Crit DMG increased by 15%*
  - then applies element `510151602`: **CRI_DMG flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All Electric-attribute allies' Crit DMG increased by 15%*

  duration: 1

  <details><summary>raw data</summary>

  element `510151603` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All Electric-attribute allies' Crit DMG increased by 15%*

  duration: 1 · amount: 16 s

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
