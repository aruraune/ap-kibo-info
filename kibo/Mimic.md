# Mimic

<img src="../img/kibo/500602.png" width="256" alt="Mimic">

JP ミミック · id `500602` · element Dark · tier 3 · race Fantasy, Elemental · role Support

> Mimic is a cunning but timid Kibo that lives by possessing treasure chests. It prowls around places where chests appear, diligently scavenging whatever explorers drop along the way. What people dismiss as worthless "Junk" is all part of a treasured collection to Mimic. From time to time, it takes out a piece to admire or play with and lets out a satisfied, eerie laugh.

[← index](../README.md) · [Kibo Arena version](../arena/Mimic.md)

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
| <img src="../img/material/302023.png" width="48" alt=""> | [Elemental Sand](../materials/Elemental_Sand.md) | 1 | 12 min | 5 |
| <img src="../img/material/302026.png" width="48" alt=""> | [Elemental Lump](../materials/Elemental_Lump.md) | 1 | 12 min | 5 |

## Special Skill

### Gloomy Mist — Special Skill

<img src="../img/skill/tex_icon_petskill_500602_01_9.png" width="48" alt="">

id `50060201` · JP 仄暗い霧 · internal 幽幽雾气 · element Dark

Breathes mist that deals continuous Dark DMG to enemies and increases their Dark DMG Taken. Also inflicts "Poison". "Poison": Deals Non-elemental DMG that ignores DEF every 1s.

> Breathes out a mist for 5s. Every 0.5s, it deals {0} of ATK as Dark DMG to enemies inside and increases the Dark DMG they take by {1}, plus {2} for every 100 base ATK this Kibo has, up to {3}. Also inflicts "Poison". Enemies that remain in the mist for more than 3s take 1 additional hit of {4} of ATK as Dark DMG. "Poison": Deals Non-elemental DMG equal to {5} of the inflicting Kibo's ATK every 1s, ignoring DEF. Lasts 30s, max 9 stacks.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} |
|---|---|---|---|---|---|---|
| 1 | 76.2% | 1.5% | 0.2% | 7.5% | 148% | 0.4% |
| 2 | 91.5% | 1.5% | 0.3% | 9% | 177.6% | 0.4% |
| 3 | 114.3% | 1.5% | 0.4% | 11.3% | 222% | 0.4% |
| 4 | 137.2% | 1.5% | 0.5% | 13.5% | 266.4% | 0.4% |
| 5 | 152.5% | 1.5% | 0.5% | 15% | 296% | 0.4% |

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
  *Developer note (machine-translated): Mist - Damage — 5%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 76.2% of current ATK[0] of self |
  | 2 | none | 91.5% of current ATK[0] of self |
  | 3 | none | 114.3% of current ATK[0] of self |
  | 4 | none | 137.2% of current ATK[0] of self |
  | 5 | none | 152.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500602006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#7620\|2#0\|7#10000`

  Lv2: valueParam `1#9150\|2#0\|7#10000`

  Lv3: valueParam `1#11430\|2#0\|7#10000`

  Lv4: valueParam `1#13720\|2#0\|7#10000`

  Lv5: valueParam `1#15250\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Mist - stack trigger — 5 - stun*
  - condition 2 with param 500602011
  - then applies element `500602019`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Mist - Burst Damage — 35%*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602013` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - Burst Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 148% of current ATK[0] of self |
  | 2 | none | 177.6% of current ATK[0] of self |
  | 3 | none | 222% of current ATK[0] of self |
  | 4 | none | 266.4% of current ATK[0] of self |
  | 5 | none | 296% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500602019` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14800\|2#0\|7#10000`

  Lv2: valueParam `1#17760\|2#0\|7#10000`

  Lv3: valueParam `1#22200\|2#0\|7#10000`

  Lv4: valueParam `1#26640\|2#0\|7#10000`

  Lv5: valueParam `1#29600\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Mist - stack trigger — 4-5 stacks*
  - condition 2 with param 500602010
  - then applies element `500602011`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Mist - 5-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602014` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 5-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.6 s |
  | 2 | 0.6 s |
  | 3 | 0.6 s |
  | 4 | 0.6 s |
  | 5 | 0.6 s |

  <details><summary>raw data</summary>

  element `500602011` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 4-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.6 s |
  | 2 | 0.6 s |
  | 3 | 0.6 s |
  | 4 | 0.6 s |
  | 5 | 0.6 s |

  <details><summary>raw data</summary>

  element `500602010` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 3-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.6 s |
  | 2 | 0.6 s |
  | 3 | 0.6 s |
  | 4 | 0.6 s |
  | 5 | 0.6 s |

  <details><summary>raw data</summary>

  element `500602009` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 2-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.6 s |
  | 2 | 0.6 s |
  | 3 | 0.6 s |
  | 4 | 0.6 s |
  | 5 | 0.6 s |

  <details><summary>raw data</summary>

  element `500602008` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 1-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.6 s |
  | 2 | 0.6 s |
  | 3 | 0.6 s |
  | 4 | 0.6 s |
  | 5 | 0.6 s |

  <details><summary>raw data</summary>

  element `500602007` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Mist - stack trigger — 3-4 stacks*
  - condition 2 with param 500602009
  - then applies element `500602010`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Mist - 4-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602015` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Mist - stack trigger — 2-3 stacks*
  - condition 2 with param 500602008
  - then applies element `500602009`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Mist - 3-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602016` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Mist - stack trigger — 1-2 stacks*
  - condition 2 with param 500602007
  - then applies element `500602008`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Mist - 2-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602017` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Mist - stack trigger — 0-1 stacks*
  - condition 2 with param 500602036
  - then applies element `500602007`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Mist - 1-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602004` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **DARK_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Mimic Mist - Dark Resist Down*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | max(-750, -150 − 23.08% of base ATK[4] of source) |
  | 2 | 10 s | max(-900, -150 − 28.85% of base ATK[4] of source) |
  | 3 | 10 s | max(-1130, -150 − 37.69% of base ATK[4] of source) |
  | 4 | 10 s | max(-1350, -150 − 46.15% of base ATK[4] of source) |
  | 5 | 10 s | max(-1500, -150 − 51.92% of base ATK[4] of source) |

  <details><summary>raw data</summary>

  element `500602018` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2085 `F_MAX(B,(source.ATK[4]*A)/10000+H)`

  Lv1: valueParam `1#-2308\|2#-750\|7#10000\|8#-150`

  Lv2: valueParam `1#-2885\|2#-900\|7#10000\|8#-150`

  Lv3: valueParam `1#-3769\|2#-1130\|7#10000\|8#-150`

  Lv4: valueParam `1#-4615\|2#-1350\|7#10000\|8#-150`

  Lv5: valueParam `1#-5192\|2#-1500\|7#10000\|8#-150`

  </details>

- **Dot Damage** · re-apply: stack (叠加)
  *Developer note (machine-translated): Gloomy Mist - Poison*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | 30 s | `target.ELEMENT_LAYERS[500602035]*source.ATK[0]*40/10000` |
  | 2 | 30 s | `target.ELEMENT_LAYERS[500602035]*source.ATK[0]*40/10000` |
  | 3 | 30 s | `target.ELEMENT_LAYERS[500602035]*source.ATK[0]*40/10000` |
  | 4 | 30 s | `target.ELEMENT_LAYERS[500602035]*source.ATK[0]*40/10000` |
  | 5 | 30 s | `target.ELEMENT_LAYERS[500602035]*source.ATK[0]*40/10000` |

  <details><summary>raw data</summary>

  element `500602035` (ConfigTDotDamageElementParams) · combineType Overlying, combineNumber 9, snapshot True, elementType DotDamageElement

  damage: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  Lv1: valueParam `1#40\|2#0\|7#10000\|8#500602035\|9#40`

  Lv2: valueParam `1#40\|2#0\|7#10000\|8#500602035\|9#40`

  Lv3: valueParam `1#40\|2#0\|7#10000\|8#500602035\|9#40`

  Lv4: valueParam `1#40\|2#0\|7#10000\|8#500602035\|9#40`

  Lv5: valueParam `1#40\|2#0\|7#10000\|8#500602035\|9#40`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mist - 0-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.6 s |
  | 2 | 0.6 s |
  | 3 | 0.6 s |
  | 4 | 0.6 s |
  | 5 | 0.6 s |

  <details><summary>raw data</summary>

  element `500602036` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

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

### Mimic's Ambush — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50060203` · JP ミミックの突襲 · internal 宝箱突袭 · element Dark

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Dark DMG and heavy damage to its Posture Gauge.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 251.1% | 65% |
| 2 | 351.6% | % |
| 3 | 452% | % |
| 4 | 552.5% | % |
| 5 | 652.9% | % |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Combo Skill Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500602003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

id `50060202`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Reverse Conversion — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101314` · JP 逆変換 · internal 逆向转化

Taking damage over time increases this Kibo's ATK by 10% for 15s.

> Taking damage over time increases this Kibo's ATK by 10% for 15s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mysterious Space trigger*
  - condition 8 with param 312
  - then applies element `510131401`: **ATK +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Mystic Space — When gaining a Debuff, Attack increases by 20% for 15s.*

  duration: 1

  <details><summary>raw data</summary>

  element `510131402` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mystic Space — When gaining a Debuff, Attack increases by 20% for 15s.*

  duration: 1 · amount: 15 s

  <details><summary>raw data</summary>

  element `510131401` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0`

  </details>

[other Kibo with this trait](../traits/Reverse_Conversion.md)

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
