# Snowbow

<img src="../img/kibo/500079.png" width="256" alt="Snowbow">

JP スノボウ · id `500079` · element Ice · tier 6 · race Fantasy, Spirit · role Burst

> Snowbow is an excellent jumper and very sensitive to sound. Ever wary, it bolts at any noise that spells danger. Its fur matches its surroundings, making it adept at camouflage.

[← index](../README.md) · [Kibo Arena version](../arena/Snowbow.md)

## Evolution

| <img src="../img/kibo/500079.png" width="96" alt=""><br>**Snowbow** | → Lv40 | <img src="../img/kibo/500080.png" width="96" alt=""><br>[Snowmy](../kibo/Snowmy.md) | → Lv60 | <img src="../img/kibo/500081.png" width="96" alt=""><br>[Sharbit](../kibo/Sharbit.md) |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Element | 10–70 |

Home talents: Ice Element Expert I–III, Elemental Pioneer I–III, Innate Element Crafter I–III

## Special Skill

### Words of Snow — Special Skill

<img src="../img/skill/tex_icon_petskill_500081_01_5.png" width="48" alt="">

id `50007903` · JP 雪の言葉 · internal 雪言 · element Ice

Increases Ice allies' Break Efficiency, then repeatedly deals Ice DMG to enemies. Also grants all allies 1 Ice Mark.

> Grants Ice allies "Break Efficiency Up (S)", increasing Break Efficiency by {0} for 16s. Then rains 4 Ice Spears down on enemies, dealing {1} of ATK as Ice DMG per 1 hit. Also grants all allies 1 Ice Mark.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 12.5% | 75.8% |
| 2 | 12.5% | 90.9% |
| 3 | 12.5% | 113.6% |
| 4 | 12.5% | 136.4% |
| 5 | 12.5% | 151.5% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): Exclusive 2 - Cast screen shake — Y-8 frames*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `500079003` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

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

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Break efficiency up 1 — Break efficiency up by [25.0%] for 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1250 |
  | 2 | 16 s | 1250 |
  | 3 | 16 s | 1250 |
  | 4 | 16 s | 1250 |
  | 5 | 16 s | 1250 |

  <details><summary>raw data</summary>

  element `540070` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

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
  *Developer note (machine-translated): Exclusive 2 - damage — High knock-up*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 75.8% of current ATK[0] of self |
  | 2 | none | 90.9% of current ATK[0] of self |
  | 3 | none | 113.6% of current ATK[0] of self |
  | 4 | none | 136.4% of current ATK[0] of self |
  | 5 | none | 151.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500079001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7580\|2#0\|7#10000`

  Lv2: valueParam `1#9090\|2#0\|7#10000`

  Lv3: valueParam `1#11360\|2#0\|7#10000`

  Lv4: valueParam `1#13640\|2#0\|7#10000`

  Lv5: valueParam `1#15150\|2#0\|7#10000`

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

- **ICE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive 2 - ice resistance down — 20*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 20 s | 3500 |
  | 2 | 20 s | 4200 |
  | 3 | 20 s | 5250 |
  | 4 | 20 s | 6300 |
  | 5 | 20 s | 7000 |

  <details><summary>raw data</summary>

  element `500079002` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, frequency 1, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3500\|2#0\|7#10000`

  Lv2: valueParam `1#4200\|2#0\|7#10000`

  Lv3: valueParam `1#5250\|2#0\|7#10000`

  Lv4: valueParam `1#6300\|2#0\|7#10000`

  Lv5: valueParam `1#7000\|2#0\|7#10000`

  </details>

## Skills

### Ice Crystal — Skill

<img src="../img/skill/tex_icon_petskill_503009_5.png" width="48" alt="">

id `503121` · JP 氷晶 · internal 冰晶弹 · element Ice

Rapidly fires multiple small Ice Pillars, dealing Ice DMG on hit.

> Rapidly fires 3 small Ice Pillars, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.1% | 0% | 0% |
| 3 | 32.7% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.8% | 0% | 0% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Cone Floating Cannon L1 - damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50312101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

### Ice Pillar Beam — Skill

<img src="../img/skill/tex_icon_PetSkillPool_503073_5.png" width="48" alt="">

id `503131` · JP 氷柱光線 · internal 冰锥光束 · element Ice

Summons 1 small Ice Pillar nearby. It fires 1 small beam at enemies, then disappears.

> Summons 1 small Ice Pillar nearby. It fires a beam at enemies that deals up to {0} of ATK as Ice DMG across 2 hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.5% | 0% | 0% |
| 2 | 63% | 0% | 0% |
| 3 | 78.6% | 0% | 0% |
| 4 | 94.5% | 0% | 0% |
| 5 | 105% | 0% | 0% |

**Cooldown in battle:** 6 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Cone Floating Cannon L2 - Small Ice Cone - Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7% of current ATK[0] of self |
  | 2 | none | 7% of current ATK[0] of self |
  | 3 | none | 7% of current ATK[0] of self |
  | 4 | none | 7% of current ATK[0] of self |
  | 5 | none | 7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50312202` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Winter Spear Strike - damage — 70% - Ice element - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 70% of current ATK[0] of self |
  | 2 | none | 70% of current ATK[0] of self |
  | 3 | none | 70% of current ATK[0] of self |
  | 4 | none | 70% of current ATK[0] of self |
  | 5 | none | 70% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701374` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Winter Spear Strike - defense reduction buff - buff element — All elements under a buff element are removed when the buff element is removed.*

  | Lv | duration |
  |---|---|
  | 1 | 10 s |
  | 2 | 10 s |
  | 3 | 10 s |
  | 4 | 10 s |
  | 5 | 10 s |

  <details><summary>raw data</summary>

  element `50701375` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Winter Spear Strike - physical defense decrease — Physical defense decrease*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -3% |
  | 2 | 10 s | -3% |
  | 3 | 10 s | -3% |
  | 4 | 10 s | -3% |
  | 5 | 10 s | -3% |

  <details><summary>raw data</summary>

  element `50701376` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, frequency 1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **MDEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Winter Spear Strike - magic defense decrease — Magic defense decrease*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -3% |
  | 2 | 10 s | -3% |
  | 3 | 10 s | -3% |
  | 4 | 10 s | -3% |
  | 5 | 10 s | -3% |

  <details><summary>raw data</summary>

  element `50701377` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, frequency 1, attributeID MDEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Ice Floating Cannon - Laser type - L1*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 17.5% of current ATK[0] of self |
  | 2 | none | 21% of current ATK[0] of self |
  | 3 | none | 26.2% of current ATK[0] of self |
  | 4 | none | 31.5% of current ATK[0] of self |
  | 5 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50313101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1750\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2100\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2620\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3150\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3500\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Super Ice Laser - drone laser damage — 15% - Ice attribute*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15% of current ATK[0] of self |
  | 2 | none | 15% of current ATK[0] of self |
  | 3 | none | 15% of current ATK[0] of self |
  | 4 | none | 15% of current ATK[0] of self |
  | 5 | none | 15% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50307402` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

## Co-op Attack

### Snowbow's Thrust — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_5.png" width="48" alt="">

id `50007904` · JP スノボウの刺撃 · internal 雪球刺击 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Raises Ice Pillars to attack enemies, dealing {0} of ATK as Ice DMG and heavy damage to their Posture Gauges.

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

  element `500079004` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 冰-解密技能 — world skill: Attack

id `503101` · element Ice

*No in-game name or description: the game has no player text for this skill.*

Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ice attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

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

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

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

id `50007901`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Clever and Cute — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101514` · JP 利発でかわいい · internal 机灵可爱

When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

> When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): On entry, ATK increased by 30% for 5s.*
  - then applies element `510151401`
  - then applies element `510151402`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510151403` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Phantom — On entry, ATK increased by 30% for 5s.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 14% |

  <details><summary>raw data</summary>

  element `510151401` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Phantom — On entry, toughness break increased by 30% for 5s.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1400 |

  <details><summary>raw data</summary>

  element `510151402` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Clever_and_Cute.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Unrivaled Strength](../factors/Unrivaled_Strength.md) (`536027`)
- Recommended: [Valiant I](../factors/Valiant_I.md) (`533052`)
- Recommended: [Valiant II](../factors/Valiant_II.md) (`533053`)
- Recommended: [Valiant III](../factors/Valiant_III.md) (`533054`)
- Recommended: [Indomitable I](../factors/Indomitable_I_533055.md) (`533055`)
- Recommended: [Indomitable II](../factors/Indomitable_II_533056.md) (`533056`)
- Recommended: [Indomitable III](../factors/Indomitable_III_533057.md) (`533057`)
- Recommended: [Stubborn I](../factors/Stubborn_I.md) (`533091`)
- Recommended: [Stubborn II](../factors/Stubborn_II.md) (`533092`)
- Recommended: [Stubborn III](../factors/Stubborn_III.md) (`533093`)
- Recommended: [Belligerent I](../factors/Belligerent_I.md) (`533094`)
- Recommended: [Belligerent II](../factors/Belligerent_II.md) (`533095`)
- Recommended: [Belligerent III](../factors/Belligerent_III.md) (`533096`)
