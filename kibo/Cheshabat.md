# Cheshabat

<img src="../img/kibo/500181.png" width="256" alt="Cheshabat">

JP チェシャバット · id `500181` · element Dark · tier 4 · race Fantasy, Spirit · role Support

> A Kibo that lives in dimly lit places. Cheshabat can stay aloft for a long time and move without a sound. When one notices another Kibo approaching, it first tries to scare it away. If that fails, it gets angry. The smile vanishes from its face, and it resorts to rougher measures, including attacking outright.

[← index](../README.md) · [Kibo Arena version](../arena/Cheshabat.md)

## Evolution

| <img src="../img/kibo/500179.png" width="96" alt=""><br>[Cheeky](../kibo/Cheeky.md) | → Lv40 | <img src="../img/kibo/500180.png" width="96" alt=""><br>[Titterbat](../kibo/Titterbat.md) | → Lv60 | <img src="../img/kibo/500181.png" width="96" alt=""><br>**Cheshabat** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Handiwork | 50–70 |
| Smithing | 50–70 |

Home talents: Innate Spinner I–III, Innate Miller I–III, Innate Tanner I–III, Spinning Pioneer I–III, Tanning Pioneer I–III, Milling Pioneer I–III, Reliable Light Eater I–III, Forging Pioneer I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Fleece City** — 3 points

  <img src="../img/spawn/500181_101.jpg" width="480" alt="Fleece City">

- **Sprout Valley** — 2 points

  <img src="../img/spawn/500181_100.jpg" width="480" alt="Sprout Valley">

- **Charlulu Village** — 1 point

  <img src="../img/spawn/500181_200.jpg" width="480" alt="Charlulu Village">

- **TBD Lv. 2** — 1 point
- **TBD Lv. 3** — 1 point

## Special Skill

### Tremor Sound Wave — Special Skill

<img src="../img/skill/tex_icon_petskill_500181_01_9.png" width="48" alt="">

id `50018101` · JP 激震の音波 · internal 汹涌音波 · element Dark

Releases a sound wave that deals Dark DMG to enemies and increases Dark allies' ATK. Also grants all allies 1 Dark Mark.

> Releases a sound wave that deals up to {0} of ATK as Dark DMG to enemies ahead. Increases Dark allies' ATK by {1}, plus {2} for every 100 base ATK this Kibo has, up to {3}, for 16s. Grants all allies 1 Dark Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 147.3% | 0.9% | 0.1% | 4.5% |
| 2 | 177.2% | 0.9% | 0.2% | 5.4% |
| 3 | 221.3% | 0.9% | 0.2% | 6.8% |
| 4 | 265.4% | 0.9% | 0.3% | 8.1% |
| 5 | 294.6% | 0.9% | 0.3% | 9% |

**Cooldown in battle:** 18 s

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
  *Developer note (machine-translated): [Final] Exclusive 1 Surging Sound Wave finisher first hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25.8% of current ATK[0] of self |
  | 2 | none | 31% of current ATK[0] of self |
  | 3 | none | 38.7% of current ATK[0] of self |
  | 4 | none | 46.4% of current ATK[0] of self |
  | 5 | none | 51.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500181006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2580\|2#0\|7#10000`

  Lv2: valueParam `1#3100\|2#0\|7#10000`

  Lv3: valueParam `1#3870\|2#0\|7#10000`

  Lv4: valueParam `1#4640\|2#0\|7#10000`

  Lv5: valueParam `1#5160\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Freeze frame*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500181003` (ConfigTFreezeFrameElementParams) · combineType Cover, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 Surging Sound Wave finisher*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25.8% of current ATK[0] of self |
  | 2 | none | 31% of current ATK[0] of self |
  | 3 | none | 38.7% of current ATK[0] of self |
  | 4 | none | 46.4% of current ATK[0] of self |
  | 5 | none | 51.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500181002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2580\|2#0\|7#10000`

  Lv2: valueParam `1#3100\|2#0\|7#10000`

  Lv3: valueParam `1#3870\|2#0\|7#10000`

  Lv4: valueParam `1#4640\|2#0\|7#10000`

  Lv5: valueParam `1#5160\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (long duration)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600016` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

  element `500181004` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 Surging Sound Wave continuous attack L*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 6.3% of current ATK[0] of self |
  | 2 | none | 7.6% of current ATK[0] of self |
  | 3 | none | 9.5% of current ATK[0] of self |
  | 4 | none | 11.4% of current ATK[0] of self |
  | 5 | none | 12.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500181001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#630\|2#0\|7#10000`

  Lv2: valueParam `1#760\|2#0\|7#10000`

  Lv3: valueParam `1#950\|2#0\|7#10000`

  Lv4: valueParam `1#1140\|2#0\|7#10000`

  Lv5: valueParam `1#1260\|2#0\|7#10000`

  </details>

- **DARK_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dark element resistance down 2 — Dark element resistance down [9.00%], lasts 16 seconds*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -900 |
  | 2 | 16 s | -900 |
  | 3 | 16 s | -900 |
  | 4 | 16 s | -900 |
  | 5 | 16 s | -900 |

  <details><summary>raw data</summary>

  element `540067` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DARK_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 Surging Sound Wave continuous attack R*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 6.3% of current ATK[0] of self |
  | 2 | none | 7.6% of current ATK[0] of self |
  | 3 | none | 9.5% of current ATK[0] of self |
  | 4 | none | 11.4% of current ATK[0] of self |
  | 5 | none | 12.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500181005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#630\|2#0\|7#10000`

  Lv2: valueParam `1#760\|2#0\|7#10000`

  Lv3: valueParam `1#950\|2#0\|7#10000`

  Lv4: valueParam `1#1140\|2#0\|7#10000`

  Lv5: valueParam `1#1260\|2#0\|7#10000`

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

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dark attribute attack boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | min(4.5, 0.9 + 0.001385 × base ATK[4] of source)% |
  | 2 | 16 s | min(5.4, 0.9 + 0.001731 × base ATK[4] of source)% |
  | 3 | 16 s | min(6.8, 0.9 + 0.002269 × base ATK[4] of source)% |
  | 4 | 16 s | min(8.1, 0.9 + 0.002769 × base ATK[4] of source)% |
  | 5 | 16 s | min(9, 0.9 + 0.003115 × base ATK[4] of source)% |

  <details><summary>raw data</summary>

  element `500181014` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 2075 `F_MIN(B,(source.ATK[4]*A)/10000+H)/10000`

  Lv1: valueParam `1#1385\|2#450\|7#10000\|8#90`

  Lv2: valueParam `1#1731\|2#540\|7#10000\|8#90`

  Lv3: valueParam `1#2269\|2#680\|7#10000\|8#90`

  Lv4: valueParam `1#2769\|2#810\|7#10000\|8#90`

  Lv5: valueParam `1#3115\|2#900\|7#10000\|8#90`

  </details>

## Skills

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

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (very weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600051` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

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
  - then applies element `509002151`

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

### Shadow Blast — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509005_9.png" width="48" alt="">

id `509005` · JP 暗影爆破 · internal 暗影爆破 · element Dark

Fires 1 large shadow ball at enemies, dealing Dark DMG. Then creates a shadow vortex that draws in nearby enemies and deals Dark DMG.

> Fires 1 large shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit. Also creates a shadow vortex that pulls nearby enemies in, then explodes and deals {1} of ATK as Dark DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 34.1% | 51.1% | 0% |
| 2 | 40.9% | 61.4% | 0% |
| 3 | 51.1% | 76.7% | 0% |
| 4 | 61.4% | 92% | 0% |
| 5 | 68.2% | 102.3% | 0% |

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Giant Dark Orb attraction*

  | Lv | duration |
  |---|---|
  | 1 | 0.22 s |
  | 2 | 0.22 s |
  | 3 | 0.22 s |
  | 4 | 0.22 s |
  | 5 | 0.22 s |

  <details><summary>raw data</summary>

  element `50900801` (ConfigTDisplacementElementParams) · maxCount -1, combineType Cover, elementType DisplacementElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Giant Dark Orb - pull knockback — 5%-dark attribute-magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 51.1% of current ATK[0] of self |
  | 2 | none | 61.4% of current ATK[0] of self |
  | 3 | none | 76.7% of current ATK[0] of self |
  | 4 | none | 92% of current ATK[0] of self |
  | 5 | none | 102.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50900804` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#6140\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#7670\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#9200\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#10230\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (extremely strong and extremely long)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600021` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Giant Dark Orb explosion - knockback — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 34.1% of current ATK[0] of self |
  | 2 | none | 40.9% of current ATK[0] of self |
  | 3 | none | 51.1% of current ATK[0] of self |
  | 4 | none | 61.4% of current ATK[0] of self |
  | 5 | none | 68.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50900803` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3410\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4090\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5110\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#6140\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#6820\|2#0\|3#0\|7#10000`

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

## Co-op Attack

### Cheshabat's Shadow — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50018104` · JP チェシャバットの影 · internal 笑面蝠影 · element Dark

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

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet combo attack freeze frame*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600010` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Universal Combo screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600011` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet Smiling Bat combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500181000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## Mounted Skill

### Eerie Sound Wave — Mounted Skill

<img src="../img/skill/tex_icon_MountSkill_50018106_9.png" width="48" alt="">

id `50018106` · JP 幽鳴の音波 · internal 幽鸣声波 · element Dark

Sweeps the area ahead with sound waves, dealing up to {0} of ATK as Dark DMG to enemies.

> Sweeps the area ahead with sound waves, dealing up to {0} of ATK as Dark DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 305.4% |

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Controller Vibration - Pet - Ultimate Cast - Light — L1, 0.15s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512004` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack\|freeze frame\|2f — Freeze frame*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `101003054` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Mount mining skill*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 305.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500181013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#30540\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate\|hit1 screen shake\|Z-axis — Screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `107003069` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 4 freeze frame — 5 frames*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `101004015` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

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

id `50018103`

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
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>7000,1,0)`
  - then applies element `14004`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510131901` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Dot Damage** · re-apply: block (阻挡)
  *Developer note (machine-translated): Dot damage generic curse*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 10 s | 4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `14004` (ConfigTDotDamageElementParams) · combineType Block, combineNumber 1, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **BREAK_VALUE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Reduce target's toughness by 100% of own toughness-break value per second*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -10000 |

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
