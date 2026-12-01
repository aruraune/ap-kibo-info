# Big Chalky & Inky

<img src="../img/kibo/500750.png" width="256" alt="Big Chalky & Inky">

JP 大白大黒 · id `500750` · element Dark · tier 4 · race Fantasy, Spirit · role Support

> Big Chalky & Inky are unusually strong for Inky & Chalky, much larger and more powerful than most. Their faces aren't especially frightening, though, so even a sudden appearance rarely startles anyone. Big Chalky & Inky don't take kindly to being mistaken for someone else. It's especially upsetting when Lan Xiangzi does it, and then they refuse to return to the coffin for a long while.

[← index](../README.md) · [Kibo Arena version](../arena/Big_Chalky__Inky.md)

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Handiwork](../farm/README.md#handiwork) | 30–30 |
| [Element](../farm/README.md#element) | 30–30 |

Home talents: [Innate Spinner](../home-talents/Innate_Spinner.md) I–III, [Innate Miller](../home-talents/Innate_Miller.md) I–III, [Innate Tanner](../home-talents/Innate_Tanner.md) I–III, [Innate Element Crafter](../home-talents/Innate_Element_Crafter.md) I–III, [Elemental Pioneer](../home-talents/Elemental_Pioneer.md) I–III, [Spinning Pioneer](../home-talents/Spinning_Pioneer.md) I–III, [Tanning Pioneer](../home-talents/Tanning_Pioneer.md) I–III, [Milling Pioneer](../home-talents/Milling_Pioneer.md) I–III, [Dark Element Master](../home-talents/Dark_Element_Master.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302024.png" width="48" alt=""> | [Condensed Crystal Core](../materials/Condensed_Crystal_Core.md) | 1 | 18 min | 3.33 |
| <img src="../img/material/302025.png" width="48" alt=""> | [Runic Disc](../materials/Runic_Disc.md) | 1 | 18 min | 3.33 |

## How to obtain

- Bond reward from **Lan Xiangzi** — Claim at Bond Level 6 (a preset individual)

## Special Skill

### Devour Evil Spirits — Special Skill

<img src="../img/skill/tex_icon_petskill_500750_01_9.png" width="48" alt="">

id `50075001` · JP 悪霊摂取 · internal 恶灵摄取 · element Dark

Deals Dark DMG to enemies multiple times and reduces their ATK.

> Draws evil spirits out of enemies, dealing {0} of ATK as Dark DMG 5 times. Also inflicts "ATK Down (S)", reducing enemy ATK by {1} for 16s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 219.6% | 2.5% |
| 2 | 263.6% | 2.5% |
| 3 | 329.5% | 2.5% |
| 4 | 395.4% | 2.5% |
| 5 | 439.3% | 2.5% |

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

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Big Chalky & Inky damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 219.6% of current ATK[0] of self |
  | 2 | none | 263.6% of current ATK[0] of self |
  | 3 | none | 329.5% of current ATK[0] of self |
  | 4 | none | 395.4% of current ATK[0] of self |
  | 5 | none | 439.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500750000` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#21960\|2#0\|7#10000`

  Lv2: valueParam `1#26360\|2#0\|7#10000`

  Lv3: valueParam `1#32950\|2#0\|7#10000`

  Lv4: valueParam `1#39540\|2#0\|7#10000`

  Lv5: valueParam `1#43930\|2#0\|7#10000`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Physical ATK down 1 — Physical ATK down by [2.50%] for 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -2.5% |
  | 2 | 16 s | -2.5% |
  | 3 | 16 s | -2.5% |
  | 4 | 16 s | -2.5% |
  | 5 | 16 s | -2.5% |

  <details><summary>raw data</summary>

  element `540042` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

## Skills

### Shadow Barrage — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509001_9.png" width="48" alt="">

id `509001` · JP 暗影連射 · internal 暗影连射 · element Dark

Fires 3 small shadow orbs at enemies, dealing Dark DMG.

> Fires 3 small shadow orbs at enemies, dealing {0} of ATK as Dark DMG on hit per 1 orb.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 7.3% | 0% | 0% |
| 2 | 8.7% | 0% | 0% |
| 3 | 10.9% | 0% | 0% |
| 4 | 13.1% | 0% | 0% |
| 5 | 14.6% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dark Soul Shadow - Damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701353` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

### Ghostfire Orb — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509017_9.png" width="48" alt="">

id `509017` · JP 幽火の玉 · internal 鬼火 · element Dark

Fires 2 Ghostfire Orbs at the enemy, dealing Dark DMG and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals continuous Dark DMG to the target.

> Fires 2 slow-moving Ghostfire Orbs at enemies, dealing {0} of ATK as Dark DMG on hit and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals {1} of the inflicter's ATK as Dark DMG to the target every 1s for 6s. When it expires, deals {2} of the inflicter's ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 4.4% | 2.2% | 4.4% |
| 2 | 5.2% | 2.6% | 5.2% |
| 3 | 6.6% | 3.3% | 6.6% |
| 4 | 7.8% | 3.9% | 7.9% |
| 5 | 8.8% | 4.4% | 8.7% |

**Cooldown in battle:** 3 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Will-o'-Wisp - damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2.2% of current ATK[0] of self |
  | 2 | none | 2.6% of current ATK[0] of self |
  | 3 | none | 3.3% of current ATK[0] of self |
  | 4 | none | 3.9% of current ATK[0] of self |
  | 5 | none | 4.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `509002144` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#220\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#260\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#330\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#390\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#440\|2#0\|3#0\|7#10000`

  </details>

- **Buff** · re-apply: block (阻挡)
  *Developer note (machine-translated): Curse - (Pet) Will-o'-Wisp - attach buff — For 6s, deal damage every second, then deal high damage at the end*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

  <details><summary>raw data</summary>

  element `509002148` (ConfigTBuffElementParams) · combineType Block, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (Pet) Will-o'-Wisp - trigger — Triggers once every 1s for 6s, dealing extra damage at the end*
  - then applies element `509002151`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Curse - (pet) Will-o'-Wisp - damage per-tick damage — Caster's 10% ATK*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

  <details><summary>raw data</summary>

  element `509002149` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber 1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (pet) Will-o'-Wisp - damage final damage — Caster's 20% ATK*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 4.4% of current ATK[0] of source |
  | 2 | none | 5.2% of current ATK[0] of source |
  | 3 | none | 6.6% of current ATK[0] of source |
  | 4 | none | 7.9% of current ATK[0] of source |
  | 5 | none | 8.7% of current ATK[0] of source |

  <details><summary>raw data</summary>

  element `509002150` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 110 `source.ATK[0]*A/10000`

  Lv1: valueParam `1#440\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#520\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#660\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#790\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#870\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (pet) Will-o'-Wisp - damage per-tick damage — Caster's 10% ATK*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2.2% of current ATK[0] of source |
  | 2 | none | 2.6% of current ATK[0] of source |
  | 3 | none | 3.3% of current ATK[0] of source |
  | 4 | none | 3.9% of current ATK[0] of source |
  | 5 | none | 4.4% of current ATK[0] of source |

  <details><summary>raw data</summary>

  element `509002151` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 110 `source.ATK[0]*A/10000`

  Lv1: valueParam `1#220\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#260\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#330\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#390\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#440\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600051` Fx

</details>

## Co-op Attack

### Sweeping Blows — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50075003` · JP 大開大合 · internal 大开大合 · element Dark

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 251.1% | 0% |
| 2 | 351.6% | 0% |
| 3 | 452% | 0% |
| 4 | 552.5% | 0% |
| 5 | 652.9% | 0% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Big Chalky & Inky combo attack — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500750002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 暗-解密技能 — world skill: Attack

id `509101` · element Dark

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-暗 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700109`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-暗 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700209`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-暗 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700309`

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

id `50075002` · element Dark

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Gloom Aura — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101312` · JP 幽闇のオーラ · internal 幽暗氛围

After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

> After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dark Matter — After using a special skill, self and partner gain minor Dark damage boost.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510131202`: **DARK_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Self and partner gain 10% Dark damage boost for 15s.*
  - then applies element `510131202`: **DARK_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Self and partner gain 10% Dark damage boost for 15s.*

  duration: 1

  <details><summary>raw data</summary>

  element `510131201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **DARK_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Self and partner gain 10% Dark damage boost for 15s.*

  duration: 1 · amount: 15 s

  <details><summary>raw data</summary>

  element `510131202` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DARK_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Gloom_Aura.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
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
