# Folrog

<img src="../img/kibo/500096.png" width="256" alt="Folrog">

JP フォローグ · id `500096` · element Dark · tier 3 · race Unique, Molt · role Support

> This Kibo likes to sit still in cool, dim places, shrouded in dark purple mist. It looks a little slow, but its poison leaves enemies so downcast they lose the will to fight.

[← index](../README.md) · [Kibo Arena version](../arena/Folrog.md)

## Evolution

| <img src="../img/kibo/500095.png" width="96" alt=""><br>[Drogeco](../kibo/Drogeco.md) | → Lv40, Breath of Resentment ×1 | <img src="../img/kibo/500096.png" width="96" alt=""><br>**Folrog** |
|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Element](../farm/README.md#element) | 30–45 |

Home talents: [Elemental Pioneer](../home-talents/Elemental_Pioneer.md) I–III, [Innate Element Crafter](../home-talents/Innate_Element_Crafter.md) I–III, [Dark Element Master](../home-talents/Dark_Element_Master.md) I–III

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

- **Sprout Valley** — 5 points

  <img src="../img/spawn/500096_100.jpg" width="480" alt="Sprout Valley">

- **Fleece City** — 1 point

  <img src="../img/spawn/500096_101.jpg" width="480" alt="Fleece City">

- **Lampblack Mine: Upper** — 1 point
- **TBD Lv. 3** — 1 point

## Special Skill

### Poison Orb Tongue — Special Skill

<img src="../img/skill/tex_icon_petskill_500096_01_9.png" width="48" alt="">

id `50009601` · JP 毒球の舌 · internal 雾球毒舌 · element Dark

Repeatedly attacks enemies ahead, dealing Dark DMG and increasing the Dark DMG they take.

> Repeatedly lashes enemies with its tongue, dealing up to {0} of ATK as Dark DMG. Also increases enemy Dark DMG Taken by {1} for 16s. The increase rises by {2} per 100 of this Kibo's base ATK, up to {3}.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 987% | 1.5% | 0.2% | 7.5% |
| 2 | 1184% | 1.5% | 0.3% | 9% |
| 3 | 1480% | 1.5% | 0.4% | 11.3% |
| 4 | 1776% | 1.5% | 0.5% | 13.5% |
| 5 | 1973% | 1.5% | 0.5% | 15% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - Mist Ball Poison Strike — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 98.7% of current ATK[0] of self |
  | 2 | none | 118.4% of current ATK[0] of self |
  | 3 | none | 148% of current ATK[0] of self |
  | 4 | none | 177.6% of current ATK[0] of self |
  | 5 | none | 197.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500096000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#9870\|2#0\|7#10000`

  Lv2: valueParam `1#11840\|2#0\|7#10000`

  Lv3: valueParam `1#14800\|2#0\|7#10000`

  Lv4: valueParam `1#17760\|2#0\|7#10000`

  Lv5: valueParam `1#19730\|2#0\|7#10000`

  </details>

- **DARK_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Mist Ball Frog-Dark element resistance reduction 2 — Dark element resistance reduced by [1.82%] for 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | max(-750, -150 − 23.08% of base ATK[4] of source) |
  | 2 | 16 s | max(-900, -150 − 28.85% of base ATK[4] of source) |
  | 3 | 16 s | max(-1130, -150 − 37.69% of base ATK[4] of source) |
  | 4 | 16 s | max(-1350, -150 − 46.15% of base ATK[4] of source) |
  | 5 | 16 s | max(-1500, -150 − 51.92% of base ATK[4] of source) |

  <details><summary>raw data</summary>

  element `500096006` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2085 `F_MAX(B,(source.ATK[4]*A)/10000+H)`

  Lv1: valueParam `1#-2308\|2#-750\|7#10000\|8#-150`

  Lv2: valueParam `1#-2885\|2#-900\|7#10000\|8#-150`

  Lv3: valueParam `1#-3769\|2#-1130\|7#10000\|8#-150`

  Lv4: valueParam `1#-4615\|2#-1350\|7#10000\|8#-150`

  Lv5: valueParam `1#-5192\|2#-1500\|7#10000\|8#-150`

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

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Skills

### Ghostfire Barrage — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509006_9.png" width="48" alt="">

id `509006` · JP 幽火連射 · internal 鬼火连射 · element Dark

Fires 6 Ghostfire Orbs at enemies, dealing Dark DMG and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals continuous Dark DMG to the target.

> Fires 6 slow-moving Ghostfire Orbs at enemies in succession, dealing up to {0} of ATK as Dark DMG on hit and inflicting "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals {1} of the inflicter's ATK as Dark DMG to the target every 1s for 6s. When it expires, deals {2} of the inflicter's ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21% | 3.5% | 10.5% |
| 2 | 25.2% | 4.2% | 12.6% |
| 3 | 31.2% | 5.2% | 15.7% |
| 4 | 37.8% | 6.3% | 18.9% |
| 5 | 42% | 7% | 21% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: block (阻挡)
  *Developer note (machine-translated): Curse - (Pet) Multi Ghostfire - apply buff — For 6s, deal damage every second, then deal high damage at the end*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

  <details><summary>raw data</summary>

  element `509002152` (ConfigTBuffElementParams) · combineType Block, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (Pet) Multi Ghostfire - trigger — Triggers once every 1s for 6s, dealing extra damage at the end*
  - then applies element `509002155`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Curse - (Pet) Multi Will-o'-Wisp - Damage Per-Tick Damage — Caster's 10% ATK*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

  <details><summary>raw data</summary>

  element `509002153` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber 1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (Pet) Multi Will-o'-Wisp - Damage Final Damage — Caster's 20% ATK*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10.5% of current ATK[0] of source |
  | 2 | none | 12.6% of current ATK[0] of source |
  | 3 | none | 15.7% of current ATK[0] of source |
  | 4 | none | 18.9% of current ATK[0] of source |
  | 5 | none | 21% of current ATK[0] of source |

  <details><summary>raw data</summary>

  element `509002154` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 110 `source.ATK[0]*A/10000`

  Lv1: valueParam `1#1050\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1260\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1890\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2100\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (Pet) Multi Will-o'-Wisp - Damage Per-Tick Damage — Caster's 10% ATK*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 3.5% of current ATK[0] of source |
  | 2 | none | 4.2% of current ATK[0] of source |
  | 3 | none | 5.2% of current ATK[0] of source |
  | 4 | none | 6.3% of current ATK[0] of source |
  | 5 | none | 7% of current ATK[0] of source |

  <details><summary>raw data</summary>

  element `509002155` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 110 `source.ATK[0]*A/10000`

  Lv1: valueParam `1#350\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#420\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#520\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#630\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#700\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Multi Will-o'-Wisp - Damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 3.5% of current ATK[0] of self |
  | 2 | none | 4.2% of current ATK[0] of self |
  | 3 | none | 5.2% of current ATK[0] of self |
  | 4 | none | 6.3% of current ATK[0] of self |
  | 5 | none | 7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `509002146` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#350\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#420\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#520\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#630\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#700\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Pet] Cabbird - Ultimate instant - Horizontal Slash — 14%*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `510002002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  Lv1: valueParam `1#17480\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#20980\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#26220\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#31470\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#34960\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600051` Fx

</details>

### Dark Bouncer — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509096_9.png" width="48" alt="">

id `509096` · JP ダークバウンサー · element Dark

Charges briefly and fires 1 Dark Bouncer forward, dealing Dark DMG to enemies hit.

> Charges briefly, then fires 1 Dark Bouncer ahead. It bounces after landing and deals {0} of ATK as Dark DMG each time it hits an enemy.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | % | 0% |
| 2 | 62.9% | % | 0% |
| 3 | 78.7% | % | 0% |
| 4 | 94.4% | % | 0% |
| 5 | 104.9% | % | 0% |

**Cooldown in battle:** 8 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon-Dark attribute bouncing bullet-Damage — 17%-Dark element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 52.4% of current ATK[0] of self |
  | 2 | none | 62.9% of current ATK[0] of self |
  | 3 | none | 78.7% of current ATK[0] of self |
  | 4 | none | 94.4% of current ATK[0] of self |
  | 5 | none | 104.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50909601` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5240\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6290\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7870\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9440\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10490\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

## Co-op Attack

### Folrog's Fierce Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50009604` · JP フォローグの猛撃 · internal 雾球猛砸 · element Dark

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Dark DMG and heavy damage to their Posture Gauge.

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

  element `500096002` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Charged Leap — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50009605_9.png" width="48" alt="">

id `50009605` · JP チャージジャンプ · internal 宠物合击技能 · element Dark

Charges up, then leaps high.

> Charges up, then leaps high.

**Cooldown in battle:** 12 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  duration: 1

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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

id `50009603`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Acidic Fluids — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101319` · JP 強酸の体液 · internal 强酸体液

Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

> Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Strong acid body fluid — When dealing damage, 30% chance to apply Corrosion to the target, reducing the target's toughness by 100% of your own toughness-break value per second, lasting 10s, stackable up to 5 layers.*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>7000,1,0)` = **29.99%** chance
  - then applies element `14004`: **Dot Damage** · re-apply: block (阻挡) — *Developer note (machine-translated): Dot damage generic curse*

  duration: 1

  <details><summary>raw data</summary>

  element `510131901` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Dot Damage** · re-apply: block (阻挡)
  *Developer note (machine-translated): Dot damage generic curse*

  duration: 1 · damage: 10 s

  <details><summary>raw data</summary>

  element `14004` (ConfigTDotDamageElementParams) · combineType Block, combineNumber 1, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **BREAK_VALUE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Reduce target's toughness by 100% of own toughness-break value per second*

  duration: 1 · amount: 10 s

  <details><summary>raw data</summary>

  element `510131902` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency 1, attributeID BREAK_VALUE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-10000\|2#0`

  </details>

[other Kibo with this trait](../traits/Acidic_Fluids.md)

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
