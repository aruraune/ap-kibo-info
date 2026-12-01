# Reidos

<img src="../img/kibo/500751.png" width="256" alt="Reidos">

JP レイドス · id `500751` · element Wood Attribute · tier 4 · race Unique, Beast · role Support

> "Reidos" is exceptionally rare among the deer. Plants sprout and flowers bloom wherever it steps. The deer often follow in its tracks, as if it were the guardian spirit of the forest. Reidos was the first visitor to Metsa's Garden of Evergreen. Curious about the Forest Elf who had come to the woods, it brought her branches in its mouth while she wondered how to care for the plants scattered across the land... Metsa never set out to tame Reidos. Even so, it always chooses to walk beside her, more like a guardian bestowed by the land and its wilds than an ordinary companion.

[← index](../README.md) · [Kibo Arena version](../arena/Reidos.md)

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Farming](../farm/README.md#farming) | 40–40 |

Home talents: [Farming Pioneer](../home-talents/Farming_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302019.png" width="48" alt=""> | [Beast Spirit Horn](../materials/Beast_Spirit_Horn.md) | 1 | 12 min | 5 |
| <img src="../img/material/302012.png" width="48" alt=""> | [Soft Down](../materials/Soft_Down.md) | 1 | 12 min | 5 |

## How to obtain

- Bond reward from **Metsa** — Claim at Bond Level 6 (a preset individual)

## Special Skill

### Forest Guardian's Blessing — Special Skill

<img src="../img/skill/tex_icon_petskill_500751_01_4.png" width="48" alt="">

id `50075101` · JP 森の守護者の祝福 · internal 森境祝福 · element Wood Attribute

Immediately removes damage-over-time effects from all allies and increases their Wood DMG. Also grants all allies 1 Wood Mark.

> Immediately removes damage-over-time effects from all allies and increases their Wood DMG by {0}, plus {1} for every 100 base EX Power this Kibo has, up to {2}, for 16s. Grants all allies 1 Wood Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 1.5% | 0.4% | 7.5% |
| 2 | 1.5% | 0.5% | 9% |
| 3 | 1.5% | 0.7% | 11.3% |
| 4 | 1.5% | 0.8% | 13.5% |
| 5 | 1.5% | 0.9% | 15% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood-attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `550` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **MASTERY_INC flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood ball sustained overlimit crit increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20 |
  | 2 | -1 (as stored) | 20 |
  | 3 | -1 (as stored) | 20 |
  | 4 | -1 (as stored) | 20 |
  | 5 | -1 (as stored) | 20 |

  <details><summary>raw data</summary>

  element `554` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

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
  *Developer note (machine-translated): [Final] Latia consolidated buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `500751001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Latia - unaffected by Duskwing's bleed status — Control immunity*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `500751009` (ConfigTImmuneElementParams) · combineType Cover, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] bleed trigger — Trigger used specifically for bleed*
  - then applies element `400070135`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): [Final] Bleed damage*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `400070134` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Bleed damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2% of current Max HP[0] of target |
  | 2 | none | 2% of current Max HP[0] of target |
  | 3 | none | 2% of current Max HP[0] of target |
  | 4 | none | 2% of current Max HP[0] of target |
  | 5 | none | 2% of current Max HP[0] of target |

  <details><summary>raw data</summary>

  element `400070135` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  </details>

- **WOOD_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Latia - wood-type damage increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(750, 150 + 40% of base MASTERY[4] of source) |
  | 2 | 16 s | min(900, 150 + 50% of base MASTERY[4] of source) |
  | 3 | 16 s | min(1130, 150 + 65.33% of base MASTERY[4] of source) |
  | 4 | 16 s | min(1350, 150 + 80% of base MASTERY[4] of source) |
  | 5 | 16 s | min(1500, 150 + 90% of base MASTERY[4] of source) |

  <details><summary>raw data</summary>

  element `500751006` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 999, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#4000\|2#750\|7#10000\|8#150`

  Lv2: valueParam `1#5000\|2#900\|7#10000\|8#150`

  Lv3: valueParam `1#6533\|2#1130\|7#10000\|8#150`

  Lv4: valueParam `1#8000\|2#1350\|7#10000\|8#150`

  Lv5: valueParam `1#9000\|2#1500\|7#10000\|8#150`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Latia - unaffected by abnormal status — Control immunity*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `500751005` (ConfigTImmuneElementParams) · combineType Cover, combineNumber 1, elementType ImmuneElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Kibo Forestdeer combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK[0] of self |
  | 2 | none | 10% of current ATK[0] of self |
  | 3 | none | 10% of current ATK[0] of self |
  | 4 | none | 10% of current ATK[0] of self |
  | 5 | none | 10% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500751000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

## Skills

### Ring of Thorns — Skill

<img src="../img/skill/tex_icon_PetSkillPool_505083_4.png" width="48" alt="">

id `505083` · JP 茨の包囲 · internal 荆棘围猎 · element Wood Attribute

Fires 3 homing thorns that explode on hit and raise spikes from the ground, dealing Wood DMG and inflicting "Laceration". "Laceration": Deals continuous Non-elemental DMG to the target.

> Fires 3 homing thorns that track the target from different directions. They explode on hit and thrust up Rock Pillars, dealing {0} of ATK as Wood DMG to enemies and inflicting "Laceration" for 30s. "Laceration": Per 1 stack, the target takes {1} of the inflicter's ATK as Non-elemental DMG every second.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 28.4% | 2% | 0% |
| 2 | 34.1% | 2% | 0% |
| 3 | 42.6% | 2% | 0% |
| 4 | 51.1% | 2% | 0% |
| 5 | 56.8% | 2% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Multi-root Pierce-Damage — 35% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 28.4% of current ATK[0] of self |
  | 2 | none | 34.1% of current ATK[0] of self |
  | 3 | none | 42.6% of current ATK[0] of self |
  | 4 | none | 51.1% of current ATK[0] of self |
  | 5 | none | 56.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50508301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2840\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3410\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#4260\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5680\|2#0\|3#0\|7#10000`

  </details>

- **Dot Damage** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dot Damage Universal Bleed*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 2 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 3 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 4 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |
  | 5 | 30 s | `target.ELEMENT_LAYERS[14003]*source.ATK[0]*200/10000` |

  <details><summary>raw data</summary>

  element `14003` (ConfigTDotDamageElementParams) · maxCount -1, combineType Overlying, combineNumber 3, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`600014` Fx, `500764021` Fx

</details>

### Rapid-Fire Energy Shot — Skill

<img src="../img/skill/tex_icon_PetSkillPool_505135_4.png" width="48" alt="">

id `505135` · JP 連射エネルギー弾 · internal 连射能量弹 · element Wood Attribute

Fires 6 enhanced Energy Shots in succession. They slowly home in on enemies and deal Wood DMG.

> Fires 6 enhanced energy shots in succession. They slowly home in on enemies, dealing {0} of ATK as Wood DMG per 1 shot.

| Lv | {0} |
|---|---|
| 1 | 8.7% |
| 2 | 10.5% |
| 3 | 13.1% |
| 4 | 15.7% |
| 5 | 17.5% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Rapid-fire energy orb - damage — 20% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8.7% of current ATK[0] of source |
  | 2 | none | 10.5% of current ATK[0] of source |
  | 3 | none | 13.1% of current ATK[0] of source |
  | 4 | none | 15.7% of current ATK[0] of source |
  | 5 | none | 17.5% of current ATK[0] of source |

  <details><summary>raw data</summary>

  element `50513501` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 4 `source.ATK[0]*A/10000`

  Lv1: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1750\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Co-op Attack

### Reidos's Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_4.png" width="48" alt="">

id `50075104` · JP レイドスの一撃 · internal 莱朵斯之击 · element Wood Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Wood DMG and heavy damage to their Posture Gauge.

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
  *Developer note (machine-translated): [Final] Kibo Forestdeer combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500751000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 木-解密技能 — world skill: Attack

id `505101` · element Wood Attribute

*No in-game name or description: the game has no player text for this skill.*

Wood Puzzle Skill

> Wood Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Wood attribute puzzle — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-木 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700107`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-木 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700207`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-木 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700307`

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

id `50075103`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Luxurious Fur — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101111` · JP 豪奢な毛皮 · internal 华贵皮毛

Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

> Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Luxurious Fur — Unaffected by abnormal status; after casting a special skill, whole team's crit damage and overlimit crit increased by 15%, lasting 15s*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510111102`: **CRI_DMG flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Crit Damage increased by 15%*
  - then applies element `510111103`: **MASTERY_INC flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): 🇰Overlimit crit increased by 15%*
  - then applies element `510111102`: **CRI_DMG flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Crit Damage increased by 15%*
  - then applies element `510111103`: **MASTERY_INC flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): 🇰Overlimit crit increased by 15%*

  duration: 1

  <details><summary>raw data</summary>

  element `510111101` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit Damage increased by 15%*

  duration: 1 · amount: 15 s

  <details><summary>raw data</summary>

  element `510111102` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#650\|2#0`

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 🇰Overlimit crit increased by 15%*

  duration: 1 · amount: 15 s

  <details><summary>raw data</summary>

  element `510111103` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#650\|2#0`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unaffected by abnormal status — Control immunity*

  duration: 1

  <details><summary>raw data</summary>

  element `510111104` (ConfigTImmuneElementParams) · maxCount -1, combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

[other Kibo with this trait](../traits/Luxurious_Fur.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Cheerleader II](../factors/Cheerleader_II.md) (`532084`)
- Recommended: [Healthy I](../factors/Healthy_I.md) (`533058`)
- Recommended: [Healthy II](../factors/Healthy_II.md) (`533059`)
- Recommended: [Healthy III](../factors/Healthy_III.md) (`533060`)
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
