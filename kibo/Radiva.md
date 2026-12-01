# Radiva

<img src="../img/kibo/500168.png" width="256" alt="Radiva">

JP ラディーバ · id `500168` · element Lightning · tier 5 · race Unique, Beast · role Support

> Radiva are calm and carry themselves with maturity. It may be natural pride that keeps them independent even after befriending intelligent beings, but at heart they're deeply loyal and dependable. Their command of lightning is all but perfect. Powerful attacks and lightning-quick movement let them deal tremendous damage, making them an intimidating presence on the battlefield.

[← index](../README.md) · [Kibo Arena version](../arena/Radiva.md)

## Evolution

| <img src="../img/kibo/500167.png" width="96" alt=""><br>[Rafau](../kibo/Rafau.md) | → Lv40 | <img src="../img/kibo/500168.png" width="96" alt=""><br>**Radiva** |
|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Element | 10–70 |
| Mining | 10–70 |

Home talents: Mining Pioneer I–III, Lightning Element Master I–III, Elemental Pioneer I–III, Innate Element Crafter I–III, Mining Intuition I–III, Reliable Light Eater I–III

## Special Skill

### Flash of Thunder — Special Skill

<img src="../img/skill/tex_icon_petskill_500168_01_7.png" width="48" alt="">

id `50016801` · JP 雷霆の閃撃 · internal 雷霆闪击 · element Lightning

Attacks enemies, dealing Lightning DMG and increasing their DMG Taken. Also grants all allies 1 Lightning Mark.

> Transforms into lightning and charges forward 3 times, dealing {0} of ATK as Lightning DMG per 1 charge to enemies. Also unleashes lightning forward, dealing up to {1} of ATK as Lightning DMG. Inflicts "DMG Taken Up (L)" on enemies, increasing their DMG Taken by {2} for 16s. Grants all allies 1 Lightning Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 115.1% | 805.9% | 4% |
| 2 | 138.1% | 966.9% | 4% |
| 3 | 172.7% | 1208.7% | 4% |
| 4 | 207.2% | 1450.3% | 4% |
| 5 | 230.2% | 1611.5% | 4% |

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

- **Special** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Untargetable State*

  | Lv | duration |
  |---|---|
  | 1 | 0.52 s |
  | 2 | 0.52 s |
  | 3 | 0.52 s |
  | 4 | 0.52 s |
  | 5 | 0.52 s |

  <details><summary>raw data</summary>

  element `500168004` (ConfigTSpecialElementParams) · combineType Cover, elementType SpecialElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `250` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit DMG increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `253` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit Rate increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20 |
  | 2 | -1 (as stored) | 20 |
  | 3 | -1 (as stored) | 20 |
  | 4 | -1 (as stored) | 20 |
  | 5 | -1 (as stored) | 20 |

  <details><summary>raw data</summary>

  element `252` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive — Radiva dash — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 115.1% of current ATK[0] of self |
  | 2 | none | 138.1% of current ATK[0] of self |
  | 3 | none | 172.7% of current ATK[0] of self |
  | 4 | none | 207.2% of current ATK[0] of self |
  | 5 | none | 230.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500168003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#11510\|2#0\|7#10000`

  Lv2: valueParam `1#13810\|2#0\|7#10000`

  Lv3: valueParam `1#17270\|2#0\|7#10000`

  Lv4: valueParam `1#20720\|2#0\|7#10000`

  Lv5: valueParam `1#23020\|2#0\|7#10000`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Damage Taken increased by 2 — Damage Taken increased by [4.0%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -400 |
  | 2 | 16 s | -400 |
  | 3 | 16 s | -400 |
  | 4 | 16 s | -400 |
  | 5 | 16 s | -400 |

  <details><summary>raw data</summary>

  element `540069` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive - Radiva Thunder Beast first lightning strike — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 230.2% of current ATK[0] of self |
  | 2 | none | 276.3% of current ATK[0] of self |
  | 3 | none | 345.3% of current ATK[0] of self |
  | 4 | none | 414.4% of current ATK[0] of self |
  | 5 | none | 460.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500168000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#23020\|2#0\|7#10000`

  Lv2: valueParam `1#27630\|2#0\|7#10000`

  Lv3: valueParam `1#34530\|2#0\|7#10000`

  Lv4: valueParam `1#41440\|2#0\|7#10000`

  Lv5: valueParam `1#46040\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive — Radiva multi-hit — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 191.9% of current ATK[0] of self |
  | 2 | none | 230.2% of current ATK[0] of self |
  | 3 | none | 287.8% of current ATK[0] of self |
  | 4 | none | 345.3% of current ATK[0] of self |
  | 5 | none | 383.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500168001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#19190\|2#0\|7#10000`

  Lv2: valueParam `1#23020\|2#0\|7#10000`

  Lv3: valueParam `1#28780\|2#0\|7#10000`

  Lv4: valueParam `1#34530\|2#0\|7#10000`

  Lv5: valueParam `1#38370\|2#0\|7#10000`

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

## Skills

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

### Thunderstorm — Skill

<img src="../img/skill/tex_icon_petskill_507014_7.png" width="48" alt="">

id `507043` · JP サンダーストーム · internal 雷电风暴 · element Lightning

Calls down 2 consecutive lightning strikes nearby, dealing Lightning DMG to enemies in the area per 1 strike.

> Calls down a total of 10 lightning bolts in 2 waves around self. Each 1 bolt deals up to {0} of ATK as Lightning DMG to enemies in range.

| Lv | {0} |
|---|---|
| 1 | 85.2% |
| 2 | 102.2% |
| 3 | 127.8% |
| 4 | 153.4% |
| 5 | 170.4% |

**Cooldown in battle:** 17 s · starts on cooldown for 8 s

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
  *Developer note (machine-translated): [Final] Thunderstorm - damage — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 42.6% of current ATK[0] of self |
  | 2 | none | 51.1% of current ATK[0] of self |
  | 3 | none | 63.9% of current ATK[0] of self |
  | 4 | none | 76.7% of current ATK[0] of self |
  | 5 | none | 85.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50704301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4260\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#6390\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7670\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#8520\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Radiva's Charge — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_7.png" width="48" alt="">

id `50016803` · JP ラディーバの突撃 · internal 宠物合击技能 · element Lightning

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Calls down lightning on the enemy's location, dealing {0} of ATK as Lightning DMG and heavy damage to the enemy's Posture Gauge.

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
  *Developer note (machine-translated): [Final] Exclusive — Radiva (break) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500168002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Piercing Lightning — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50016804_7.png" width="48" alt="">

id `50016805` · JP 雷光貫通 · internal 宠物坐骑技能 · element Lightning

Rushes forward, dealing up to {0} of ATK as Lightning DMG to enemies and inflicting "Lightning DMG Taken Up (L)", increasing the Lightning DMG they take by {1} for 16s.

> Rushes forward, dealing up to {0} of ATK as Lightning DMG to enemies and inflicting "Lightning DMG Taken Up (L)", increasing the Lightning DMG they take by {1} for 16s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 651.6% | 9% |

**Cooldown in battle:** 16 s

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
  *Developer note (machine-translated): [Final] Exclusive — Mount Radiva dash — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 217.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500168010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#21720\|2#0\|7#10000`

  </details>

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lightning Element Resistance Down 2 — Lightning Element Resistance Down [9.0%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -900 |

  <details><summary>raw data</summary>

  element `540063` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Special** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Untargetable State*

  | Lv | duration |
  |---|---|
  | 1 | 0.52 s |

  <details><summary>raw data</summary>

  element `500168004` (ConfigTSpecialElementParams) · combineType Cover, elementType SpecialElement

  </details>

- **Stealth** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Radiva - Mount Stealth*

  | Lv | duration |
  |---|---|
  | 1 | 0.52 s |

  <details><summary>raw data</summary>

  element `500168009` (ConfigStealthElementParamas) · combineType Cover, combineNumber 1, elementType Stealth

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

### 霆羽冲击 — helper (blink)

id `50016802`

*No in-game name or description: the game has no player text for this skill.*

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Calls down lightning on the enemy's location, dealing {0} of ATK as Lightning DMG and heavy damage to the enemy's Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 0 |

### Flash of Thunder — helper (blink)

<img src="../img/skill/tex_icon_petskill_500168_01_7.png" width="48" alt="">

id `50016801` · JP 雷霆の閃撃 · internal 雷霆闪击 · element Lightning

Attacks enemies, dealing Lightning DMG and increasing their DMG Taken. Also grants all allies 1 Lightning Mark.

> Transforms into lightning and charges forward 3 times, dealing {0} of ATK as Lightning DMG per 1 charge to enemies. Also unleashes lightning forward, dealing up to {1} of ATK as Lightning DMG. Inflicts "DMG Taken Up (L)" on enemies, increasing their DMG Taken by {2} for 16s. Grants all allies 1 Lightning Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 115.1% | 805.9% | 4% |
| 2 | 138.1% | 966.9% | 4% |
| 3 | 172.7% | 1208.7% | 4% |
| 4 | 207.2% | 1450.3% | 4% |
| 5 | 230.2% | 1611.5% | 4% |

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

- **Special** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Untargetable State*

  | Lv | duration |
  |---|---|
  | 1 | 0.52 s |
  | 2 | 0.52 s |
  | 3 | 0.52 s |
  | 4 | 0.52 s |
  | 5 | 0.52 s |

  <details><summary>raw data</summary>

  element `500168004` (ConfigTSpecialElementParams) · combineType Cover, elementType SpecialElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `250` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit DMG increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `253` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit Rate increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20 |
  | 2 | -1 (as stored) | 20 |
  | 3 | -1 (as stored) | 20 |
  | 4 | -1 (as stored) | 20 |
  | 5 | -1 (as stored) | 20 |

  <details><summary>raw data</summary>

  element `252` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive — Radiva dash — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 115.1% of current ATK[0] of self |
  | 2 | none | 138.1% of current ATK[0] of self |
  | 3 | none | 172.7% of current ATK[0] of self |
  | 4 | none | 207.2% of current ATK[0] of self |
  | 5 | none | 230.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500168003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#11510\|2#0\|7#10000`

  Lv2: valueParam `1#13810\|2#0\|7#10000`

  Lv3: valueParam `1#17270\|2#0\|7#10000`

  Lv4: valueParam `1#20720\|2#0\|7#10000`

  Lv5: valueParam `1#23020\|2#0\|7#10000`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Damage Taken increased by 2 — Damage Taken increased by [4.0%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -400 |
  | 2 | 16 s | -400 |
  | 3 | 16 s | -400 |
  | 4 | 16 s | -400 |
  | 5 | 16 s | -400 |

  <details><summary>raw data</summary>

  element `540069` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive - Radiva Thunder Beast first lightning strike — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 230.2% of current ATK[0] of self |
  | 2 | none | 276.3% of current ATK[0] of self |
  | 3 | none | 345.3% of current ATK[0] of self |
  | 4 | none | 414.4% of current ATK[0] of self |
  | 5 | none | 460.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500168000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#23020\|2#0\|7#10000`

  Lv2: valueParam `1#27630\|2#0\|7#10000`

  Lv3: valueParam `1#34530\|2#0\|7#10000`

  Lv4: valueParam `1#41440\|2#0\|7#10000`

  Lv5: valueParam `1#46040\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive — Radiva multi-hit — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 191.9% of current ATK[0] of self |
  | 2 | none | 230.2% of current ATK[0] of self |
  | 3 | none | 287.8% of current ATK[0] of self |
  | 4 | none | 345.3% of current ATK[0] of self |
  | 5 | none | 383.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500168001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#19190\|2#0\|7#10000`

  Lv2: valueParam `1#23020\|2#0\|7#10000`

  Lv3: valueParam `1#28780\|2#0\|7#10000`

  Lv4: valueParam `1#34530\|2#0\|7#10000`

  Lv5: valueParam `1#38370\|2#0\|7#10000`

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

## Traits (fixed for this Kibo)

### Elemental Affinity — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101103` · JP 元素親和 · internal 元素亲和

Reduces this Kibo's All Elemental DMG taken by 7% and increases this Kibo's All Elemental DMG dealt by 7%.

> Reduces this Kibo's All Elemental DMG taken by 7% and increases this Kibo's All Elemental DMG dealt by 7%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **NORMAL_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage amplification +15% - none*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110301` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID NORMAL_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage amplification +15% - fire*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110302` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **WIND_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage amplification +15% - wind*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110303` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **EARTH_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage amplification +15% - earth*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110304` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID EARTH_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **WOOD_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage amplification +15% - wood*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110305` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **ICE_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage amplification +15% - ice*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110306` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ICE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **WATER_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage amplification +15% - water*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110307` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **ELEC_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage amplification +15% - lightning*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110308` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage amplification +15% - light*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110309` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **DARK_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage reduction +15% - dark*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110310` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DARK_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **NORMAL_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage reduction +15% - none*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110311` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID NORMAL_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **FIRE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage reduction +15% - fire*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110312` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **WIND_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage reduction +15% - wind*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110313` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **EARTH_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage reduction +15% - earth*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110314` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID EARTH_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **WOOD_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage reduction +15% - wood*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110315` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WOOD_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **ICE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage reduction +15% - ice*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110316` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **WATER_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage reduction +15% - water*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110317` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WATER_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage reduction +15% - lightning*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110318` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **LIGHT_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage reduction +15% - light*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110319` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

- **DARK_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Viviparous species — All-team Kibo all-attribute damage reduction +15% - dark*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 700 |

  <details><summary>raw data</summary>

  element `510110320` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

[other Kibo with this trait](../traits/Elemental_Affinity.md)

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
