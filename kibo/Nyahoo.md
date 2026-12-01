# Nyahoo

<img src="../img/kibo/500354.png" width="256" alt="Nyahoo">

JP ニャアホ · id `500354` · element Dark · tier 4 · race Unique, Feather · role Burst

> A sharp-witted nocturnal Kibo. It may look utterly defenseless, but its wits let it hold its own against many powerful predators. Sometimes it even steals their prey.

[← index](../README.md) · [Kibo Arena version](../arena/Nyahoo.md)

## Evolution

| <img src="../img/kibo/500354.png" width="96" alt=""><br>**Nyahoo** | → Lv30 | <img src="../img/kibo/500355.png" width="96" alt=""><br>[Owlnighter](../kibo/Owlnighter.md) |
|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Farming](../farm/README.md#farming) | 25–40 |

Home talents: [Farming Pioneer](../home-talents/Farming_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302020.png" width="48" alt=""> | [Sharp Beak](../materials/Sharp_Beak.md) | 1 | 18 min | 3.33 |
| <img src="../img/material/302013.png" width="48" alt=""> | [Speckled Flight Feather](../materials/Speckled_Flight_Feather.md) | 1 | 18 min | 3.33 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 9 points (only after a step of *The Promised Wishing Star*: 2)

  <img src="../img/spawn/500354_100.jpg" width="480" alt="Sprout Valley">

- **Fleece City** — 5 points

  <img src="../img/spawn/500354_101.jpg" width="480" alt="Fleece City">


## Special Skill

### Knockdown — Special Skill

<img src="../img/skill/tex_icon_petskill_500355_01_9.png" width="48" alt="">

id `50035401` · JP 叩き落とし · internal 下压 · element Dark

Attacks enemies for Dark DMG and increases their Dark DMG Taken.

> Leaps at the enemy and slams down 3 times, dealing {0} of ATK as Dark DMG per 1 slam. Increases the Dark DMG enemies take by {1}, plus {2} for every 100 base EX Power this Kibo has, up to {3}, for 16s.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 438.5% | 1.5% | 0.4% | 7.5% |
| 2 | 526.2% | 1.5% | 0.5% | 9% |
| 3 | 657.7% | 1.5% | 0.7% | 11.3% |
| 4 | 789.2% | 1.5% | 0.8% | 13.5% |
| 5 | 876.9% | 1.5% | 0.9% | 15% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): [Final] Nyahoo Little Dusk Owl Dusk Owl Slam Second Hit Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 438.5% of current ATK[0] of self |
  | 2 | none | 526.2% of current ATK[0] of self |
  | 3 | none | 657.7% of current ATK[0] of self |
  | 4 | none | 789.2% of current ATK[0] of self |
  | 5 | none | 876.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500354002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#43850\|2#0\|7#10000`

  Lv2: valueParam `1#52620\|2#0\|7#10000`

  Lv3: valueParam `1#65770\|2#0\|7#10000`

  Lv4: valueParam `1#78920\|2#0\|7#10000`

  Lv5: valueParam `1#87690\|2#0\|7#10000`

  </details>

- **DARK_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dark Element Resistance Down 1 — Dark Element Resistance Down [20% of Overlimit Intensity + 10%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | max(-750, -150 − 40% of base MASTERY[4] of source) |
  | 2 | 16 s | max(-900, -150 − 50% of base MASTERY[4] of source) |
  | 3 | 16 s | max(-1130, -150 − 65.33% of base MASTERY[4] of source) |
  | 4 | 16 s | max(-1350, -150 − 80% of base MASTERY[4] of source) |
  | 5 | 16 s | max(-1500, -150 − 90% of base MASTERY[4] of source) |

  <details><summary>raw data</summary>

  element `500354003` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2081 `F_MAX(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#-4000\|2#-750\|7#10000\|8#-150`

  Lv2: valueParam `1#-5000\|2#-900\|7#10000\|8#-150`

  Lv3: valueParam `1#-6533\|2#-1130\|7#10000\|8#-150`

  Lv4: valueParam `1#-8000\|2#-1350\|7#10000\|8#-150`

  Lv5: valueParam `1#-9000\|2#-1500\|7#10000\|8#-150`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Nyahoo Dive - Stage 1 Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK[0] of self |
  | 2 | none | 10% of current ATK[0] of self |
  | 3 | none | 10% of current ATK[0] of self |
  | 4 | none | 10% of current ATK[0] of self |
  | 5 | none | 10% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500354001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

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

## Co-op Attack

### Nyahoo's Hunting Claws — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50035404` · JP ニャアホの狩爪 · internal 暮鸮猎爪 · element Dark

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
  *Developer note (machine-translated): [Final] Nyahoo Combo Skill (Break) Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500354000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

id `50035403`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Rending Claws — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101204` · JP 引き裂きの爪 · internal 撕裂之爪

When this Kibo's attack hits an enemy, has a 20% chance to deal additional Non-elemental DMG equal to 46% of ATK.

> When this Kibo's attack hits an enemy, has a 20% chance to deal additional Non-elemental DMG equal to 46% of ATK.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Rending Claw — 20% chance on hit to deal additional 10% ATK non-elemental damage*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>8000,1,0)` = **19.99%** chance
  - then applies element `510120402`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): 20% chance to deal additional 10% ATK non-elemental damage*

  duration: 1

  <details><summary>raw data</summary>

  element `510120401` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 20% chance to deal additional 10% ATK non-elemental damage*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `510120402` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4600\|2#0`

  </details>

[other Kibo with this trait](../traits/Rending_Claws.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Steady I](../factors/Steady_I.md) (`532062`)
- Innate factor pool: [Steady II](../factors/Steady_II.md) (`532063`)
- Innate factor pool: [Steady III](../factors/Steady_III.md) (`532064`)
- Innate factor pool: [Proactive I](../factors/Proactive_I.md) (`532059`)
- Innate factor pool: [Proactive II](../factors/Proactive_II.md) (`532060`)
- Innate factor pool: [Proactive III](../factors/Proactive_III.md) (`532061`)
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
