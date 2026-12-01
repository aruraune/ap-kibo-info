# Nebulion

<img src="../img/kibo/500220.png" width="256" alt="Nebulion">

JP ネビュリオン · id `500220` · element Dark, Lightning · tier 9 · race Unique, Beast · role Support

Variant name: Variant Nebulion

> A rare Kibo whose movements are as mysterious as a ghost's. Its body bears intricate, beautiful patterns that never change. It is said to have a peculiar eye for beauty, preferring curves as smooth and edges as regular as possible.

[← index](../README.md) · [Kibo Arena version](../arena/Nebulion.md)

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Element](../farm/README.md#element) | 20–45 |
| [Mining](../farm/README.md#mining) | 20–45 |
| [Smithing](../farm/README.md#smithing) | 20–45 |

Home talents: [Mining Pioneer](../home-talents/Mining_Pioneer.md) I–III, [Elemental Pioneer](../home-talents/Elemental_Pioneer.md) I–III, [Innate Element Crafter](../home-talents/Innate_Element_Crafter.md) I–III, [Lightning Element Master](../home-talents/Lightning_Element_Master.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater_200304.md) I–III, [Mining Intuition](../home-talents/Mining_Intuition.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater_800803.md) I–III, [Forging Pioneer](../home-talents/Forging_Pioneer.md) I–III, [Dark Element Master](../home-talents/Dark_Element_Master.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302019.png" width="48" alt=""> | [Beast Spirit Horn](../materials/Beast_Spirit_Horn.md) | 1 | 12 min | 5 |
| <img src="../img/material/302012.png" width="48" alt=""> | [Soft Down](../materials/Soft_Down.md) | 1 | 12 min | 5 |

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Sprout Valley** — 1 point

  <img src="../img/spawn/500220_100.jpg" width="480" alt="Sprout Valley">

- **Sprout Valley - Medium** — 1 point

## Special Skill

### Nebula Burst — Special Skill

<img src="../img/skill/tex_icon_petskill_500220_01_9.png" width="48" alt="">

id `50022001` · JP ネビュラバースト · internal 星云连射 · element Dark

Attacks enemies repeatedly, dealing Dark DMG. Also increases Dark allies' ATK and inflicts "Dark Nebula" on enemies. "Dark Nebula": Increases the Dark DMG the target takes.

> Fires 10 missiles from the nebula, dealing {0} of ATK as Dark DMG per 1 missile. Then turns the nebula into a dark vortex and sends it forward, dealing up to {1} of ATK as Dark DMG and inflicting "Dark Nebula". The vortex then explodes for {2} of ATK as Dark DMG. Also increases Dark allies' ATK by {3} for 16s. The bonus rises by {4} per 100 of this Kibo's base ATK, up to {5}. "Dark Nebula": Increases the target's Dark DMG Taken by {6} per 1 stack (max 10 stacks, lasts 12s).

| Lv | {0} | {1} | {2} | {3} | {4} | {5} | {6} |
|---|---|---|---|---|---|---|---|
| 1 | 77.3% | 773.1% | 386.4% | 1.5% | 0.2% | 7.5% | 0.8% |
| 2 | 92.7% | 927% | 463.7% | 1.5% | 0.3% | 9% | 1% |
| 3 | 115.9% | 1159.2% | 579.6% | 1.5% | 0.4% | 11.3% | 1.2% |
| 4 | 139.1% | 1391.4% | 695.6% | 1.5% | 0.5% | 13.5% | 1.4% |
| 5 | 154.6% | 1545.3% | 772.9% | 1.5% | 0.5% | 15% | 1.6% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle Gamepad Vibration - Pet - break Startup — L3, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512003` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Nebula Barrage - team attack increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(7.5, 1.5 + 0.002308 × base ATK[4] of source)% |
  | 2 | 16 s | min(9, 1.5 + 0.002885 × base ATK[4] of source)% |
  | 3 | 16 s | min(11.3, 1.5 + 0.003769 × base ATK[4] of source)% |
  | 4 | 16 s | min(13.5, 1.5 + 0.004615 × base ATK[4] of source)% |
  | 5 | 16 s | min(15, 1.5 + 0.005192 × base ATK[4] of source)% |

  <details><summary>raw data</summary>

  element `500220029` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2075 `F_MIN(B,(source.ATK[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#2308\|2#750\|7#10000\|8#150`

  Lv2: valueParam `1#2885\|2#900\|7#10000\|8#150`

  Lv3: valueParam `1#3769\|2#1130\|7#10000\|8#150`

  Lv4: valueParam `1#4615\|2#1350\|7#10000\|8#150`

  Lv5: valueParam `1#5192\|2#1500\|7#10000\|8#150`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet Nebulion Nebula Barrage damage — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 77.3% of current ATK[0] of self |
  | 2 | none | 92.7% of current ATK[0] of self |
  | 3 | none | 115.9% of current ATK[0] of self |
  | 4 | none | 139.1% of current ATK[0] of self |
  | 5 | none | 154.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500220002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7730\|2#0\|7#10000`

  Lv2: valueParam `1#9270\|2#0\|7#10000`

  Lv3: valueParam `1#11590\|2#0\|7#10000`

  Lv4: valueParam `1#13910\|2#0\|7#10000`

  Lv5: valueParam `1#15460\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet Nebulion Nebula Barrage black hole collision continuous damage — 5%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 85.9% of current ATK[0] of self |
  | 2 | none | 103% of current ATK[0] of self |
  | 3 | none | 128.8% of current ATK[0] of self |
  | 4 | none | 154.6% of current ATK[0] of self |
  | 5 | none | 171.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500220006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8590\|2#0\|7#10000`

  Lv2: valueParam `1#10300\|2#0\|7#10000`

  Lv3: valueParam `1#12880\|2#0\|7#10000`

  Lv4: valueParam `1#15460\|2#0\|7#10000`

  Lv5: valueParam `1#17170\|2#0\|7#10000`

  </details>

- **DARK_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dark Resistance Reduction*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 12 s | -80 |
  | 2 | 12 s | -80 |
  | 3 | 12 s | -80 |
  | 4 | 12 s | -80 |
  | 5 | 12 s | -80 |

  <details><summary>raw data</summary>

  element `500220026` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 10, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet Nebulion Nebula Barrage black hole final explosion — 40%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 386.4% of current ATK[0] of self |
  | 2 | none | 463.7% of current ATK[0] of self |
  | 3 | none | 579.6% of current ATK[0] of self |
  | 4 | none | 695.6% of current ATK[0] of self |
  | 5 | none | 772.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500220004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#38640\|2#0\|7#10000`

  Lv2: valueParam `1#46370\|2#0\|7#10000`

  Lv3: valueParam `1#57960\|2#0\|7#10000`

  Lv4: valueParam `1#69560\|2#0\|7#10000`

  Lv5: valueParam `1#77290\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`500220007` Fx, `500220005` Fx

</details>

## Skills

### Darkness Laser — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509028_9.png" width="48" alt="">

id `509026` · JP 暗黒レーザー · internal 黑暗射线 · element Dark

Fires a Dark Laser ahead, dealing continuous Dark DMG.

> Fires a dark laser forward, dealing up to {0} of ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 85.2% | % | 0% |
| 2 | 102.4% | % | 0% |
| 3 | 128% | % | 0% |
| 4 | 153.2% | % | 0% |
| 5 | 170.4% | % | 0% |

**Cooldown in battle:** 30 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - dark-attribute floating cannon laser bullet - damage — 2130% - dark attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.3% of current ATK[0] of self |
  | 2 | none | 25.6% of current ATK[0] of self |
  | 3 | none | 32% of current ATK[0] of self |
  | 4 | none | 38.3% of current ATK[0] of self |
  | 5 | none | 42.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50902601` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2130\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3200\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3830\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4260\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

### Dark Star Collapse — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509023_9.png" width="48" alt="">

id `509023` · JP 暗星の崩壊 · internal 坍缩暗星 · element Dark

Fires 4 dark stars at enemies, dealing Dark DMG. Every 3 uses of this skill, summons a shadow gate overhead. It releases a barrage of dark stars followed by 1 giant dark star, dealing Dark DMG. Every 6 uses of this skill, also fires 1 charged dark star. It explodes and scatters several dark stars, dealing Dark DMG to enemies.

> Fires 4 dark stars at enemies, dealing {0} of ATK as Dark DMG per 1 star. Every 3 uses of this skill, summons a shadow gate overhead. It releases a barrage of dark stars followed by 1 giant dark star, dealing up to {1} of ATK as Dark DMG to enemies. Every 6 uses of this skill, also fires 1 charged dark star. It explodes within a short time after impact, dealing up to {2} of ATK as Dark DMG. The blast scatters several dark stars that deal up to {3} of ATK as Dark DMG to enemies.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 17% | 102.1% | 93.8% | 42.5% |
| 2 | 20.4% | 122.5% | 112.4% | 51% |
| 3 | 25.6% | 153.5% | 140.8% | 64% |
| 4 | 30.7% | 183.8% | 168.6% | 76.5% |
| 5 | 34.1% | 204.2% | 187.4% | 85% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Gathering Stars - What Trigger on Hit*
  - condition 2 with param 509002304
  - then applies element `509002303`: **Trigger** · re-apply: block (阻挡) — *Developer note (machine-translated): [Final] Gathering Stars - Trigger - Shadow Gate*

  | Lv | duration |
  |---|---|
  | 1 | 0.5 s |
  | 2 | 0.5 s |
  | 3 | 0.5 s |
  | 4 | 0.5 s |
  | 5 | 0.5 s |

  <details><summary>raw data</summary>

  element `509002308` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, exitBattleClear True, elementType TriggerElement

  </details>

- **Trigger** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Gathering Stars - Trigger - Shadow Gate*
  - condition 5 with param 509023
  - then applies element `509002302`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): [Final] Gathering Stars - Clear Trigger - Shadow Gate*
  - then applies element `509002301`: **Switch Skill Index** · re-apply: block (阻挡) — *Developer note (machine-translated): [Final] Gathering Stars - Switch Sub-skill - Shadow Gate*

  | Lv | duration |
  |---|---|
  | 1 | 1000 s |
  | 2 | 1000 s |
  | 3 | 1000 s |
  | 4 | 1000 s |
  | 5 | 1000 s |

  <details><summary>raw data</summary>

  element `509002303` (ConfigTTriggerElementParams) · combineType Block, combineNumber 1, exitBattleClear True, elementType TriggerElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Gathering Stars - Clear Trigger - Shadow Gate*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `509002302` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Gathering Stars - Switch Sub-skill - Shadow Gate*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `509002301` (ConfigTSwitchSkillIndexElementParams) · combineType Block, combineNumber 1, elementType SwitchSkillIndexElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Dark Attribute Floating Cannon Cluster Stars Converge Bullet - Damage — 17%-Dark element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17% of current ATK[0] of self |
  | 2 | none | 20.4% of current ATK[0] of self |
  | 3 | none | 25.6% of current ATK[0] of self |
  | 4 | none | 30.7% of current ATK[0] of self |
  | 5 | none | 34.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50902503` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1700\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2040\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3410\|2#0\|3#0\|7#10000`

  </details>

- **Switch Skill Index** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Gathering Stars - Switch Sub-skill - Basic*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `509002307` (ConfigTSwitchSkillIndexElementParams) · combineType Block, combineNumber 1, exitBattleClear True, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Gathering Stars - Trigger - Charging Dark Star*
  - condition 5 with param 509023
  - then applies element `509002305`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): [Final] Gathering Stars - Clear Trigger - Charging Dark Star*
  - then applies element `509002306`: **Switch Skill Index** · re-apply: block (阻挡) — *Developer note (machine-translated): [Final] Gathering Stars - Switch Sub-skill - Charging Dark Star*

  | Lv | duration |
  |---|---|
  | 1 | 1000 s |
  | 2 | 1000 s |
  | 3 | 1000 s |
  | 4 | 1000 s |
  | 5 | 1000 s |

  <details><summary>raw data</summary>

  element `509002304` (ConfigTTriggerElementParams) · combineType Block, combineNumber 1, exitBattleClear True, elementType TriggerElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Gathering Stars - Clear Trigger - Charging Dark Star*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `509002305` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Gathering Stars - Switch Sub-skill - Charging Dark Star*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `509002306` (ConfigTSwitchSkillIndexElementParams) · combineType Block, combineNumber 1, exitBattleClear True, elementType SwitchSkillIndexElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Gathering Stars - Clear Switch Sub-skill*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `509002310` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Dark Attribute Floating Cannon Cluster Stars Converge Bullet - Third Derivation - Small Bullet Damage — 17%-Dark element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8.5% of current ATK[0] of self |
  | 2 | none | 10.2% of current ATK[0] of self |
  | 3 | none | 12.8% of current ATK[0] of self |
  | 4 | none | 15.3% of current ATK[0] of self |
  | 5 | none | 17% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `509002311` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#850\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1020\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1530\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1700\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dark Attribute Floating Cannon Cluster Stars Converge Small Derivation Large Bullet Damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 34.1% of current ATK[0] of self |
  | 2 | none | 40.9% of current ATK[0] of self |
  | 3 | none | 51.1% of current ATK[0] of self |
  | 4 | none | 61.4% of current ATK[0] of self |
  | 5 | none | 68.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50902506` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3410\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4090\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#6140\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#6820\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Stars Converge - Summon Barrage Bullet 1 - Flight - Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25.6% of current ATK[0] of self |
  | 2 | none | 30.7% of current ATK[0] of self |
  | 3 | none | 38.4% of current ATK[0] of self |
  | 4 | none | 46% of current ATK[0] of self |
  | 5 | none | 51.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `509002314` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3840\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4600\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5110\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Dark Star Convergence - Barrage Bullet - Damage — 17%-Dark element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8.5% of current ATK[0] of self |
  | 2 | none | 10.2% of current ATK[0] of self |
  | 3 | none | 12.8% of current ATK[0] of self |
  | 4 | none | 15.3% of current ATK[0] of self |
  | 5 | none | 17% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `509002315` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#850\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1020\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1530\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1700\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Dark Star Convergence - Air Burst Damage — 25% - Dark Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25.6% of current ATK[0] of self |
  | 2 | none | 30.7% of current ATK[0] of self |
  | 3 | none | 38.4% of current ATK[0] of self |
  | 4 | none | 46% of current ATK[0] of self |
  | 5 | none | 51.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `509002316` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#3070\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3840\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#4600\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#5110\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Stars Converge - Roller Bullet 1 - Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8.5% of current ATK[0] of self |
  | 2 | none | 10.2% of current ATK[0] of self |
  | 3 | none | 12.8% of current ATK[0] of self |
  | 4 | none | 15.3% of current ATK[0] of self |
  | 5 | none | 17% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `509002312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#850\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1020\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1530\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1700\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Stars Converge - Roller Bullet 2 - Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 12.8% of current ATK[0] of self |
  | 2 | none | 15.3% of current ATK[0] of self |
  | 3 | none | 19.2% of current ATK[0] of self |
  | 4 | none | 23% of current ATK[0] of self |
  | 5 | none | 25.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `509002313` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1280\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1530\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1920\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2300\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2560\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`600017` Fx, `600014` Fx

</details>

## Co-op Attack

### Nebulion's Crushing Claws — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50022004` · JP ネビュリオンの砕爪 · internal 星云碎爪 · element Dark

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
  *Developer note (machine-translated): [Final] Pet Nebulion Combined Strike Skill (Break) Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500220000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

id `50022003`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Chaos Nebula — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101604` · JP カオスネビュラ · internal 混沌星云

After using a Kibo Special Skill, has a 20% chance to inflict a random effect from "Poison", "Laceration", "Freeze", and "Paralysis".

> After using a Kibo Special Skill, has a 20% chance to inflict a random effect from "Poison", "Laceration", "Freeze", and "Paralysis".

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Chaos Nebula — After casting a special skill, there is a 20% chance to randomly apply 1 of the following effects: Poison, Burn, Bleed, Freeze, Paralysis.*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>8000,1,0)` = **19.99%** chance
  - then applies element `510160402`: **Conditional Selection** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Select Element*

  duration: 1

  <details><summary>raw data</summary>

  element `510160401` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  Lv1: valueParam `1#0\|2#0`

  </details>

- **Conditional Selection** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Select Element*

  duration: 1

  <details><summary>raw data</summary>

  element `510160402` (ConfigTConditionalSelectionElementParams) · maxCount -1, combineType Cover, elementType ConditionalSelectionElement

  </details>

[other Kibo with this trait](../traits/Chaos_Nebula.md)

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
- Innate factor pool: [Pull of Starlight](../factors/Pull_of_Starlight.md) (`536001`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Cheerful I](../factors/Cheerful_I.md) (`533037`)
- Recommended: [Cheerful II](../factors/Cheerful_II.md) (`533038`)
- Recommended: [Cheerful III](../factors/Cheerful_III.md) (`533039`)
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
