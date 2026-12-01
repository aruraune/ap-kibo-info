# Inky & Chalky

<img src="../img/kibo/500557.png" width="256" alt="Inky & Chalky">

JP 小黒小白 · id `500557` · element Dark · tier 4 · race Fantasy, Spirit · role Support

> Inky & Chalky are a special pair of Kibo born in the shadows of Jinghua Cape. They can't move too far apart, but they can play together for more than half a day without ever getting bored. They're quick learners and endlessly curious about passersby. People tend to flee in fright when they notice they're being watched, which at least has taught the pair a wide range of expressions. For a long time, they thought "It's a ghost!" was their name, because that's what people shouted as they ran away.

[← index](../README.md) · [Kibo Arena version](../arena/Inky__Chalky.md)

## Evolution

| <img src="../img/kibo/500557.png" width="96" alt=""><br>**Inky & Chalky** | → Lv60 | <img src="../img/kibo/500558.png" width="96" alt=""><br>[Inkchalk Haunt](../kibo/Inkchalk_Haunt.md) |
|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Handiwork](../farm/README.md#handiwork) | 40–60 |
| [Element](../farm/README.md#element) | 40–60 |

Home talents: [Innate Spinner](../home-talents/Innate_Spinner.md) I–III, [Innate Miller](../home-talents/Innate_Miller.md) I–III, [Innate Tanner](../home-talents/Innate_Tanner.md) I–III, [Innate Element Crafter](../home-talents/Innate_Element_Crafter.md) I–III, [Elemental Pioneer](../home-talents/Elemental_Pioneer.md) I–III, [Spinning Pioneer](../home-talents/Spinning_Pioneer.md) I–III, [Tanning Pioneer](../home-talents/Tanning_Pioneer.md) I–III, [Milling Pioneer](../home-talents/Milling_Pioneer.md) I–III, [Dark Element Master](../home-talents/Dark_Element_Master.md) I–III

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

- **Fleece City** — 6 points

  <img src="../img/spawn/500557_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Evil Spirit Absorption — Special Skill

<img src="../img/skill/tex_icon_petskill_500558_01_9.png" width="48" alt="">

id `50055701` · JP 悪霊吸収 · internal 恶灵吸取 · element Dark

Hits enemies multiple times for Dark DMG and increases all allies' CRIT DMG. Also grants all allies 1 Dark Mark.

> Draws evil spirits out of enemies, dealing {0} of ATK as Dark DMG 5 times. Also increases all allies' CRIT DMG by {1} for 12s. The bonus rises by {2} per 10% of this Kibo's base CRIT Rate, up to {3}. Grants all allies 1 Dark Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 10.9% | 1.5% | 0.9% | 7.5% |
| 2 | 13.1% | 1.5% | 1.1% | 9% |
| 3 | 16.3% | 1.5% | 1.4% | 11.3% |
| 4 | 19.6% | 1.5% | 1.7% | 13.5% |
| 5 | 21.8% | 1.5% | 1.9% | 15% |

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

- **CRI_DMG +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Inky & Chalky - Crit damage increase — Value based on own crit rate, lasts 12s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 12 s | min(7.5, 1.5 + 0.000857 × base Crit Rate[4] of source)% |
  | 2 | 12 s | min(9, 1.5 + 0.001071 × base Crit Rate[4] of source)% |
  | 3 | 12 s | min(11.3, 1.5 + 0.0014 × base Crit Rate[4] of source)% |
  | 4 | 12 s | min(13.5, 1.5 + 0.001714 × base Crit Rate[4] of source)% |
  | 5 | 12 s | min(15, 1.5 + 0.001929 × base Crit Rate[4] of source)% |

  <details><summary>raw data</summary>

  element `500557008` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID CRI_DMG, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2074 `F_MIN(B,(source.CRI[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#857\|2#750\|7#10000\|8#150`

  Lv2: valueParam `1#1071\|2#900\|7#10000\|8#150`

  Lv3: valueParam `1#1400\|2#1130\|7#10000\|8#150`

  Lv4: valueParam `1#1714\|2#1350\|7#10000\|8#150`

  Lv5: valueParam `1#1929\|2#1500\|7#10000\|8#150`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dark attribute resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `450` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **None flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): All-attribute damage bonus*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 200 |
  | 2 | -1 (as stored) | 200 |
  | 3 | -1 (as stored) | 200 |
  | 4 | -1 (as stored) | 200 |
  | 5 | -1 (as stored) | 200 |

  <details><summary>raw data</summary>

  element `452` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Big Chalky & Inky damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10.9% of current ATK[0] of self |
  | 2 | none | 13.1% of current ATK[0] of self |
  | 3 | none | 16.3% of current ATK[0] of self |
  | 4 | none | 19.6% of current ATK[0] of self |
  | 5 | none | 21.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500557000` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1090\|2#0\|7#10000`

  Lv2: valueParam `1#1310\|2#0\|7#10000`

  Lv3: valueParam `1#1630\|2#0\|7#10000`

  Lv4: valueParam `1#1960\|2#0\|7#10000`

  Lv5: valueParam `1#2180\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Inky & Chalky self recovery*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK[0] of self |
  | 2 | none | 20% of current ATK[0] of self |
  | 3 | none | 20% of current ATK[0] of self |
  | 4 | none | 20% of current ATK[0] of self |
  | 5 | none | 20% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500557001` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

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

### Power of Inky & Chalky — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50055703` · JP 小黒小白の力 · internal 黑白之力 · element Dark

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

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
  *Developer note (machine-translated): [Final] Big Chalky & Inky combo attack — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500557002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

id `50055702` · element Dark

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Ghostfire — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101317` · JP 幽火 · internal 幽火

Increases all allies' CRIT Rate by 9.5%.

> Increases all allies' CRIT Rate by 9.5%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ghostfire — Whole team crit rate +10%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `510131701` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#950\|2#0`

  </details>

[other Kibo with this trait](../traits/Ghostfire.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Innate factor pool: [Unhurried I](../factors/Unhurried_I.md) (`532077`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Innate factor pool: [Unhurried III](../factors/Unhurried_III.md) (`532079`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
