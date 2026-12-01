# Jadeion

<img src="../img/kibo/500871.png" width="256" alt="Jadeion">

JP ジェイディオン · id `500871` · element Ice · tier 8 · race Unique, Scale · role Support

> Jadeion lives in the deepest waters of icy seas and excels at ranged attacks and spellwork. It loves to explore the unknown and takes an interest in artifacts that have sunk into the deep. Wild Jadeion rarely come ashore.

[← index](../README.md) · [Kibo Arena version](../arena/Jadeion.md)

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Watering](../farm/README.md#watering) | 10–70 |
| [Element](../farm/README.md#element) | 10–70 |

Home talents: [Ice Element Expert](../home-talents/Ice_Element_Expert.md) I–III, [Elemental Pioneer](../home-talents/Elemental_Pioneer.md) I–III, [Innate Element Crafter](../home-talents/Innate_Element_Crafter.md) I–III, [Watering Pioneer](../home-talents/Watering_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302021.png" width="48" alt=""> | [Gleaming Scale Film](../materials/Gleaming_Scale_Film.md) | 1 | 12 min | 5 |
| <img src="../img/material/302014.png" width="48" alt=""> | [Ghostlight Scale](../materials/Ghostlight_Scale.md) | 1 | 12 min | 5 |

## Special Skill

### Frost Blossom Flurry — Special Skill

<img src="../img/skill/tex_icon_petskill_500871_01_5.png" width="48" alt="">

id `50087101` · JP 氷華乱舞 · internal 冰华乱舞 · element Ice

Rains ice pillars ahead, dealing Ice DMG to enemies in range and deploying an array of ice crystals. The crystals continuously fire beams of ice and explode, dealing further Ice DMG. Grants all allies 1 Ice Mark.

> Rains Ice Pillars ahead, dealing {0} of ATK as Ice DMG to enemies in the area. Then creates an array of 10 Ice Crystals. The crystals fire up to 13 icy beams in succession, dealing {1} of ATK as Ice DMG to enemies in a line. Afterward, detonates the ice trails left on the ground, dealing {2} of ATK as Ice DMG to enemies in a wide area. Grants all allies 1 Ice Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 285% | 131.6% | 855.1% |
| 2 | 342% | 157.9% | 1026.1% |
| 3 | 427.6% | 197.3% | 1282.7% |
| 4 | 513.1% | 236.8% | 1539.2% |
| 5 | 570.1% | 263.1% | 1710.2% |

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

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ice attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `350` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **PERPIERCING flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ice attribute resonance physical defense percentage penetration*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 30 |
  | 2 | -1 (as stored) | 30 |
  | 3 | -1 (as stored) | 30 |
  | 4 | -1 (as stored) | 30 |
  | 5 | -1 (as stored) | 30 |

  <details><summary>raw data</summary>

  element `352` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Rhombus Matrix - Opening ice spear AoE damage — X% - Ice attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 285% of current ATK[0] of self |
  | 2 | none | 342% of current ATK[0] of self |
  | 3 | none | 427.6% of current ATK[0] of self |
  | 4 | none | 513.1% of current ATK[0] of self |
  | 5 | none | 570.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500871009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#28500\|7#10000`

  Lv2: valueParam `1#34200\|7#10000`

  Lv3: valueParam `1#42760\|7#10000`

  Lv4: valueParam `1#51310\|7#10000`

  Lv5: valueParam `1#57010\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Rhombus Matrix - Ice laser damage — X% - Ice attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 131.6% of current ATK[0] of self |
  | 2 | none | 157.9% of current ATK[0] of self |
  | 3 | none | 197.3% of current ATK[0] of self |
  | 4 | none | 236.8% of current ATK[0] of self |
  | 5 | none | 263.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500871001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#13160\|7#10000`

  Lv2: valueParam `1#15790\|7#10000`

  Lv3: valueParam `1#19730\|7#10000`

  Lv4: valueParam `1#23680\|7#10000`

  Lv5: valueParam `1#26310\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Rhombus Matrix - Ground ice trail explosion AoE damage — X% - Ice attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 855.1% of current ATK[0] of self |
  | 2 | none | 1026.1% of current ATK[0] of self |
  | 3 | none | 1282.7% of current ATK[0] of self |
  | 4 | none | 1539.2% of current ATK[0] of self |
  | 5 | none | 1710.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500871010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#85510\|7#10000`

  Lv2: valueParam `1#102610\|7#10000`

  Lv3: valueParam `1#128270\|7#10000`

  Lv4: valueParam `1#153920\|7#10000`

  Lv5: valueParam `1#171020\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Super Ice Laser - drone laser damage — 15% - Ice attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15% of current ATK[0] of self |
  | 2 | none | 15% of current ATK[0] of self |
  | 3 | none | 15% of current ATK[0] of self |
  | 4 | none | 15% of current ATK[0] of self |
  | 5 | none | 15% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500871004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **ICE_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Deprecated] Ice Rhombus Matrix - Ice resistance down — Ice resistance decreased [5% + Overlimit Intensity/100*2%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | max(-1500, -500 − 2% of base MASTERY[4] of source) |
  | 2 | 16 s | max(-1500, -500 − 2% of base MASTERY[4] of source) |
  | 3 | 16 s | max(-1500, -500 − 2% of base MASTERY[4] of source) |
  | 4 | 16 s | max(-1500, -500 − 2% of base MASTERY[4] of source) |
  | 5 | 16 s | max(-1500, -500 − 2% of base MASTERY[4] of source) |

  <details><summary>raw data</summary>

  element `500871002` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2081 `F_MAX(B,(source.MASTERY[4]*A)/10000+H)`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Deprecated] Ice Rhombus Matrix - Freeze for 2s*

  | Lv | duration |
  |---|---|
  | 1 | 2 s |
  | 2 | 2 s |
  | 3 | 2 s |
  | 4 | 2 s |
  | 5 | 2 s |

  <details><summary>raw data</summary>

  element `500871003` (ConfigTControlElementParams) · combineType Cover, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Skills

### 3x Ice Pillar — Skill

<img src="../img/skill/tex_icon_petskill_503004_5.png" width="48" alt="">

id `503011` · JP 3連氷柱 · internal 冰锥 · element Ice

Fires multiple Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 ice pillars at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.1% | 0% | 0% |
| 3 | 32.7% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.8% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Spike - Damage — 35% - Ice attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50302401` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

### Freeze Laser — Skill

<img src="../img/skill/tex_icon_PetSkillPool_503073_5.png" width="48" alt="">

id `503073` · JP 凍結レーザー · internal 冰冻光线 · element Ice

Fires a continuous, long beam at enemies, dealing Ice DMG on hit.

> Fires a continuous long beam at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 127.8% | 0% | 0% |
| 2 | 153.6% | 0% | 0% |
| 3 | 192% | 0% | 0% |
| 4 | 229.8% | 0% | 0% |
| 5 | 255.6% | 0% | 0% |

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Laser - Damage — 35%-ice attribute-physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.3% of current ATK[0] of self |
  | 2 | none | 25.6% of current ATK[0] of self |
  | 3 | none | 32% of current ATK[0] of self |
  | 4 | none | 38.3% of current ATK[0] of self |
  | 5 | none | 42.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50307301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2130\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3200\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3830\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4260\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`30307302` Fx

</details>

## Co-op Attack

### Polar Breath — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_5.png" width="48" alt="">

id `50087103` · JP 極地の吐息 · internal 极地吐息 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Fires an icy beam at the target, dealing {0} of ATK as Ice DMG and heavy damage to the enemy's Posture Gauge.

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

  element `500871000` (ConfigTDamageElementParams) · combineType Cover, combineNumber 1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|7#10000`

  Lv2: valueParam `1#35160\|7#10000`

  Lv3: valueParam `1#45200\|7#10000`

  Lv4: valueParam `1#55250\|7#10000`

  Lv5: valueParam `1#65290\|7#10000`

  </details>

## World / fixed-slot skills

### 50002207 — slot 401

id `50002207`

*No in-game name or description: the game has no player text for this skill.*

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

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50087102`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Might of the Frost King — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101643` · JP 極寒の王威 · internal 极寒王威

When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

> When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Glacier Curse - Trigger*
  - condition 8 with param 310
  - condition 8 with param 309
  - condition 8 with param 311
  - then applies element `520201028`: **ICE_DEFENSE flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Glacier Curse - Ice element resistance down — Ice resistance decreased [5% + Overlimit Intensity/100*2%], lasting 16s*
  - then applies element `520201031`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note: 冰河诅咒-冰冻触发*

  duration: 1

  <details><summary>raw data</summary>

  element `520201027` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ICE_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Glacier Curse - Ice element resistance down — Ice resistance decreased [5% + Overlimit Intensity/100*2%], lasting 16s*

  duration: 1 · amount: 16 s

  <details><summary>raw data</summary>

  element `520201028` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#-1467\|2#-270\|7#10000\|8#-50`

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Glacier Curse - Freeze for 2s*

  duration: 1

  <details><summary>raw data</summary>

  element `520201029` (ConfigTControlElementParams) · combineType Cover, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

[other Kibo with this trait](../traits/Might_of_the_Frost_King.md)

### Dragon Bloodline — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101201` · JP 竜族の血脈 · internal 龙族血脉

Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

> Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dragon Bloodline — Attack and HP increased by 20%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510120101` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#470\|2#0`

  </details>

- **MAXHP +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dragon Bloodline — Attack and HP increased by 20%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510120102` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#470\|2#0`

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dragon Bloodline — Defense increased by 20%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510120103` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#470\|2#0`

  </details>

[other Kibo with this trait](../traits/Dragon_Bloodline.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Superconductor](../factors/Superconductor.md) (`536031`)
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
