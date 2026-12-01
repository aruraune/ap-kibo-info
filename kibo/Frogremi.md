# Frogremi

<img src="../img/kibo/500370.png" width="256" alt="Frogremi">

JP フログレーミ · id `500370` · element Wind, Lightning · tier 4 · race Unique, Molt · role Support

> Frogremi are brimming with confidence. They control the sound waves around them to create a powerful zone where no other sound can drown them out. That's how they make sure everyone knows they've arrived!

[← index](../README.md) · [Kibo Arena version](../arena/Frogremi.md)

## Evolution

| <img src="../img/kibo/500368.png" width="96" alt=""><br>[Notepole](../kibo/Notepole.md) | → Lv40 | <img src="../img/kibo/500369.png" width="96" alt=""><br>[Frogure](../kibo/Frogure.md) | → Lv60 | <img src="../img/kibo/500370.png" width="96" alt=""><br>**Frogremi** |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Handiwork](../farm/README.md#handiwork) | 25–40 |

Home talents: [Innate Spinner](../home-talents/Innate_Spinner.md) I–III, [Innate Miller](../home-talents/Innate_Miller.md) I–III, [Innate Tanner](../home-talents/Innate_Tanner.md) I–III, [Spinning Pioneer](../home-talents/Spinning_Pioneer.md) I–III, [Tanning Pioneer](../home-talents/Tanning_Pioneer.md) I–III, [Milling Pioneer](../home-talents/Milling_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302022.png" width="48" alt=""> | [Castoff Shell of Yore](../materials/Castoff_Shell_of_Yore.md) | 1 | 12 min | 5 |
| <img src="../img/material/302015.png" width="48" alt=""> | [Shifting Soft Shell](../materials/Shifting_Soft_Shell.md) | 1 | 12 min | 5 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 6 points

  <img src="../img/spawn/500370_101.jpg" width="480" alt="Fleece City">

- **Sprout Valley** — 1 point

  <img src="../img/spawn/500370_100.jpg" width="480" alt="Sprout Valley">

- **Skyward Ward Lv. 5** — 1 point

## Special Skill

### Tempest Register — Special Skill

<img src="../img/skill/tex_icon_petskill_500370_01_2.png" width="48" alt="">

id `50037001` · JP 暴風の音域 · internal 风暴音域 · element Wind

Continuously restores HP to all allies and restores Energy to Wind allies. Also grants all allies 1 Wind Mark.

> Plays music for 5s, restoring HP to all allies equal to {0} of this Kibo's Max HP every 1s and restoring {1} Energy to Wind allies. When the music ends, restores additional HP to all allies equal to {2} of this Kibo's Max HP. Also grants all allies 1 Wind Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 0.2% | 0.8% | 0.5% |
| 2 | 0.3% | 1% | 0.6% |
| 3 | 0.3% | 1.2% | 0.7% |
| 4 | 0.4% | 1.4% | 0.9% |
| 5 | 0.5% | 1.6% | 1% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive-Recovery — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.2% of current Max HP[0] of self |
  | 2 | none | 0.3% of current Max HP[0] of self |
  | 3 | none | 0.3% of current Max HP[0] of self |
  | 4 | none | 0.4% of current Max HP[0] of self |
  | 5 | none | 0.5% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500370017` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#20\|2#0\|7#10000`

  Lv2: valueParam `1#30\|2#0\|7#10000`

  Lv3: valueParam `1#30\|2#0\|7#10000`

  Lv4: valueParam `1#40\|2#0\|7#10000`

  Lv5: valueParam `1#50\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive-Recovery-Final — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0.5% of current Max HP[0] of self |
  | 2 | none | 0.6% of current Max HP[0] of self |
  | 3 | none | 0.7% of current Max HP[0] of self |
  | 4 | none | 0.9% of current Max HP[0] of self |
  | 5 | none | 1% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `500370018` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#50\|2#0\|7#10000`

  Lv2: valueParam `1#60\|2#0\|7#10000`

  Lv3: valueParam `1#70\|2#0\|7#10000`

  Lv4: valueParam `1#90\|2#0\|7#10000`

  Lv5: valueParam `1#100\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Exclusive 1-Energy gain*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 80% |
  | 2 | none | 10% |
  | 3 | none | 120% |
  | 4 | none | 140% |
  | 5 | none | 160% |

  <details><summary>raw data</summary>

  element `500370000` (ConfigTSpElementParams) · combineType Cover, combineNumber 1, elementType SpElement

  cooldown change (SetCoolDown): formula 3 `A/10000`

  Lv1: valueParam `1#8000\|2#0\|7#10000`

  Lv2: valueParam `1#1000\|2#0\|7#10000`

  Lv3: valueParam `1#12000\|2#0\|7#10000`

  Lv4: valueParam `1#14000\|2#0\|7#10000`

  Lv5: valueParam `1#16000\|2#0\|7#10000`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wind attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `750` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **SPGETUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wind attribute resonance — Energy recovery amplification*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `751` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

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

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Skills

### Whirlwind Barrage — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504032_2.png" width="48" alt="">

id `504032` · JP 旋風連射 · internal 旋风连射 · element Wind

Summons 3 tornadoes that circle around self, dealing Wind DMG to enemies.

> Summons 3 tornadoes that orbit enemies, dealing up to {0} of ATK as Wind DMG over 4.8s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 84.8% | 0% | 0% |
| 2 | 102.4% | 0% | 0% |
| 3 | 128% | 0% | 0% |
| 4 | 153.6% | 0% | 0% |
| 5 | 171.2% | 0% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wind Tornado - Persistent - Damage — 17%-Wind attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of current ATK[0] of self |
  | 2 | none | 17% of current ATK[0] of self |
  | 3 | none | 17% of current ATK[0] of self |
  | 4 | none | 17% of current ATK[0] of self |
  | 5 | none | 17% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701307` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Triple Tornado-Damage — 17%-Wind attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5.3% of current ATK[0] of self |
  | 2 | none | 6.4% of current ATK[0] of self |
  | 3 | none | 8% of current ATK[0] of self |
  | 4 | none | 9.6% of current ATK[0] of self |
  | 5 | none | 10.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50403201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#530\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#640\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#800\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#960\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1070\|2#0\|3#0\|7#10000`

  </details>

### Summon Lightning — Skill

<img src="../img/skill/tex_icon_petskill_507003_7.png" width="48" alt="">

id `507041` · JP 召雷 · internal 落雷 · element Lightning

Calls down lightning, dealing Lightning DMG to enemies in range.

> Calls down lightning at the target location, dealing up to {0} of ATK as Lightning DMG to enemies in the area.

| Lv | {0} |
|---|---|
| 1 | 21.8% |
| 2 | 26.2% |
| 3 | 32.8% |
| 4 | 39.4% |
| 5 | 43.8% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Falling Thunder - damage — 8%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10.9% of current ATK[0] of self |
  | 2 | none | 13.1% of current ATK[0] of self |
  | 3 | none | 16.4% of current ATK[0] of self |
  | 4 | none | 19.7% of current ATK[0] of self |
  | 5 | none | 21.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50704101` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1640\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2190\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Co-op Attack

### Frogremi's Leap — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50037003` · JP フログレーミの跳躍 · internal 音霸跃 · element Lightning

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
  *Developer note (machine-translated): [Final] Joint attack damage — Slash*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500370003` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Mounted Skill

### Peaceful Companion — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50037004_2.png" width="48" alt="">

id `50037005` · JP 穏やかな同行 · internal 音霸蛙-坐骑技能 · element Wind

Passive: Enemies in the field do not initiate attacks against you while you are mounted.

> Passive: Enemies in the field do not initiate attacks against you while you are mounted.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Stealth** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mount skill - Not affected by aggro in the field*

  duration: 1

  <details><summary>raw data</summary>

  element `500370014` (ConfigStealthElementParamas) · combineType Cover, elementType Stealth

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

### 雷-解密技能 — slot 507

id `507101` · element Lightning

*No in-game name or description: the game has no player text for this skill.*

Lightning Puzzle Skill

> Lightning Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡-沟通-雷 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700105`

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

id `50037002`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Performer — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101313` · JP 演奏家 · internal 演奏家

After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

> After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Performer — After using a special skill, all units on the field gain a small attack increase and a small defense decrease for 15s.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510131302`: **ATK +%** · re-apply: coexist (共存) — *Developer note (machine-translated): Allied units gain ATK increased by 10%*
  - then applies element `510131302`: **ATK +%** · re-apply: coexist (共存) — *Developer note (machine-translated): Allied units gain ATK increased by 10%*

  duration: 1

  <details><summary>raw data</summary>

  element `510131301` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Allied units gain ATK increased by 10%*

  duration: 1 · amount: 24 s

  <details><summary>raw data</summary>

  element `510131302` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Coexist, combineNumber 2, attributeID ATK, calculateType Percentage, checkType Away, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#200\|2#0`

  </details>

- `510131303`: no config asset
[other Kibo with this trait](../traits/Performer.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Cheerleader I](../factors/Cheerleader_I.md) (`532083`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Innate factor pool: [Cheerleader III](../factors/Cheerleader_III.md) (`532085`)
- Innate factor pool: [Cooperative I](../factors/Cooperative_I.md) (`532074`)
- Innate factor pool: [Cooperative II](../factors/Cooperative_II.md) (`532075`)
- Innate factor pool: [Cooperative III](../factors/Cooperative_III.md) (`532076`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
