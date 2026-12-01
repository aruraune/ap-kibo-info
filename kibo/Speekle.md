# Speekle

<img src="../img/kibo/500367.png" width="256" alt="Speekle">

JP スピークル · id `500367` · element Light · tier 3 · race Fantasy, Spirit · role Healing

> Most Speekle live deep in dense forests. They are often thought to be a kind of fairy that lives in harmony with the trees. It is said that anyone accepted by a Speekle has a pure heart and may join the forest fairies and dance with them.

[← index](../README.md) · [Kibo Arena version](../arena/Speekle.md)

## Evolution

| <img src="../img/kibo/500365.png" width="96" alt=""><br>[Picarin](../kibo/Picarin.md) | → Lv30 | <img src="../img/kibo/500366.png" width="96" alt=""><br>[Fiar](../kibo/Fiar.md) | → Lv60 | <img src="../img/kibo/500367.png" width="96" alt=""><br>**Speekle** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Farming | 25–40 |

Home talents: Farming Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 11 points

  <img src="../img/spawn/500367_101.jpg" width="480" alt="Fleece City">

- **Sprout Valley** — 2 points

  <img src="../img/spawn/500367_100.jpg" width="480" alt="Sprout Valley">

- **TBD Lv. 4** — 1 point
- **TBD Lv. 5** — 1 point

## Special Skill

### Speekle's Dance — Special Skill

<img src="../img/skill/tex_icon_petskill_500367_01_8.png" width="48" alt="">

id `50036703` · JP スピークルの舞 · internal 晶萤之舞 · element Light

Shields and heals all allies, and grants them 1 Light Mark.

> Grants all allies a shield equal to {0} of this Kibo's Max HP for 10s. Then dances for 4s, healing all allies for {1} of this Kibo's Max HP every 1s. When the dance ends, heals an additional {2} of this Kibo's Max HP. Grants all allies 1 Light Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 5% | 0.3% | 0.5% |
| 2 | 5% | 0.3% | 0.6% |
| 3 | 5% | 0.4% | 0.7% |
| 4 | 5% | 0.5% | 0.9% |
| 5 | 5% | 0.6% | 1% |

**Cooldown in battle:** 24 s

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

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Light Attribute Resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `950` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Recovery — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.3% of current Max HP[0] of self |
  | 2 | none | 0.3% of current Max HP[0] of self |
  | 3 | none | 0.4% of current Max HP[0] of self |
  | 4 | none | 0.5% of current Max HP[0] of self |
  | 5 | none | 0.6% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500367001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#30\|2#0\|7#10000`

  Lv2: valueParam `1#30\|2#0\|7#10000`

  Lv3: valueParam `1#40\|2#0\|7#10000`

  Lv4: valueParam `1#50\|2#0\|7#10000`

  Lv5: valueParam `1#60\|2#0\|7#10000`

  </details>

- **Shield** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Exclusive - shield*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 5% of current Max HP[0] of self |
  | 2 | 10 s | 5% of current Max HP[0] of self |
  | 3 | 10 s | 5% of current Max HP[0] of self |
  | 4 | 10 s | 5% of current Max HP[0] of self |
  | 5 | 10 s | 5% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500367006` (ConfigTShieldElementParams) · combineType Cover, elementType ShieldElement

  shield: formula 104 `(self.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#500\|2#10000\|7#10000`

  Lv2: valueParam `1#500\|2#10000\|7#10000`

  Lv3: valueParam `1#500\|2#10000\|7#10000`

  Lv4: valueParam `1#500\|2#10000\|7#10000`

  Lv5: valueParam `1#500\|2#10000\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 1 - Final Recovery — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.5% of current Max HP[0] of self |
  | 2 | none | 0.6% of current Max HP[0] of self |
  | 3 | none | 0.7% of current Max HP[0] of self |
  | 4 | none | 0.9% of current Max HP[0] of self |
  | 5 | none | 1% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500367002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#50\|2#0\|7#10000`

  Lv2: valueParam `1#60\|2#0\|7#10000`

  Lv3: valueParam `1#70\|2#0\|7#10000`

  Lv4: valueParam `1#90\|2#0\|7#10000`

  Lv5: valueParam `1#100\|2#0\|7#10000`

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

### Light Orb Barrage — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508022_8.png" width="48" alt="">

id `508022` · JP 光体連射 · internal 光体连射 · element Light

Fires 3 bursts of light at enemies, dealing Light DMG.

> Gathers light and fires 3 masses of light at enemies, dealing up to {0} of ATK as Light DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.5% | 0% | 0% |
| 2 | 63% | 0% | 0% |
| 3 | 78.6% | 0% | 0% |
| 4 | 94.5% | 0% | 0% |
| 5 | 105% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] - Pet damage - Light Missile*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17.5% of current ATK[0] of self |
  | 2 | none | 21% of current ATK[0] of self |
  | 3 | none | 26.2% of current ATK[0] of self |
  | 4 | none | 31.5% of current ATK[0] of self |
  | 5 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50802201` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1750\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3500\|2#0\|3#0\|7#10000`

  </details>

### Celestial Light Rain — Skill

<img src="../img/skill/tex_icon_PetSkillPool_508053_8.png" width="48" alt="">

id `508053` · JP 天輝の光雨 · internal 天辉光雨 · element Light

Rains down a dense barrage of beams, dealing Light DMG.

> Gathers light and rains down a dense cluster of beams above the target location, dealing up to {0} of ATK as Light DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 84.6% | 0% | 0% |
| 2 | 102.6% | 0% | 0% |
| 3 | 127.8% | 0% | 0% |
| 4 | 153% | 0% | 0% |
| 5 | 171% | 0% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Light attribute] - freeze frame - 2f — [Final]*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `308051002` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Light Attribute] - Screen shake - Medium*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `30806302` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final Version] - Piercing Laser - laser hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.7% of current ATK[0] of self |
  | 2 | none | 5.7% of current ATK[0] of self |
  | 3 | none | 7.1% of current ATK[0] of self |
  | 4 | none | 8.5% of current ATK[0] of self |
  | 5 | none | 9.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50805301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#470\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#710\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#850\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#950\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Speekle's Attack — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_8.png" width="48" alt="">

id `50036701` · JP スピークルの攻撃 · internal 晶萤击 · element Light

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Light DMG and heavy damage to their Posture Gauge.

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

  element `500367000` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Hit flash white — Character universal Lv1*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `1000` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## World / fixed-slot skills

### 光-解密技能 — world skill: Attack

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

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-光 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700108`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-光 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700208`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-光 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700308`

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

id `50036702`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Healing Glimmer — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101403` · JP 癒しの微光 · internal 治愈微光

After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

> After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Spreading Nectar — After casting a special skill, restore HP to the whole team equal to 20% of own ATK.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510140302`
  - then applies element `510140302`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510140301` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Restore HP to all allies equal to 20% of own Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 27% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `510140302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2700\|2#0`

  </details>

[other Kibo with this trait](../traits/Healing_Glimmer.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Full of Energy](../factors/Full_of_Energy.md) (`533803`)
- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Caring I](../factors/Caring_I.md) (`532086`)
- Innate factor pool: [Caring II](../factors/Caring_II.md) (`532087`)
- Innate factor pool: [Caring III](../factors/Caring_III.md) (`532088`)
- Innate factor pool: [Altruistic I](../factors/Altruistic_I.md) (`532101`)
- Innate factor pool: [Altruistic II](../factors/Altruistic_II.md) (`532102`)
- Innate factor pool: [Altruistic III](../factors/Altruistic_III.md) (`532103`)
- Recommended: [Sincere I](../factors/Sincere_I.md) (`533019`)
- Recommended: [Sincere II](../factors/Sincere_II.md) (`533020`)
- Recommended: [Sincere III](../factors/Sincere_III.md) (`533021`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
