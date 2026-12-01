# Wrathmask

<img src="../img/kibo/500320.png" width="256" alt="Wrathmask">

JP 憤怨坊 · id `500320` · element Dark, Fire Attribute · tier 5 · race Fantasy, Spirit · role Attack

> Will-o'-the-Wisps are always drifting around Wrathmask. It does as it pleases on a whim and loudly berates anyone who crosses it. Its voice is a din, as though many sounds were clamoring at once. Just hearing it is enough to know it's there, even from far away.

[← index](../README.md) · [Kibo Arena version](../arena/Wrathmask.md)

## Evolution

| <img src="../img/kibo/500319.png" width="96" alt=""><br>[Grinmask](../kibo/Grinmask.md) | → Lv40 | <img src="../img/kibo/500320.png" width="96" alt=""><br>**Wrathmask** | → Lv60 | <img src="../img/kibo/500321.png" width="96" alt=""><br>[Hellmask](../kibo/Hellmask.md) |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Smithing | 10–70 |
| Element | 10–70 |

Home talents: Reliable Light Eater I–III, Forging Pioneer I–III, Elemental Pioneer I–III, Innate Element Crafter I–III, Dark Element Master I–III, Fire Element Expert I–III

## How to obtain

- Wild: see [Where it spawns](#where-it-spawns)

## Where it spawns

*Wild encounter points in the map data, per map (some appear only during story steps or events).*

- **Tutorial - Lan Xiangzi SR** — 1 point

## Special Skill

### Hellfire Burst — Special Skill

<img src="../img/skill/tex_icon_petskill_500321_01_9.png" width="48" alt="">

id `50032001` · JP 獄炎爆発 · internal 狱火爆发 · element Dark

Attacks nearby enemies, dealing Dark DMG and increasing Dark Break Efficiency against them.

> Releases a burst of power around itself, dealing up to {0} of ATK as Dark DMG to enemies. Inflicts "Dark Break Efficiency Up (L)" on enemies hit, increasing Dark Break Efficiency against them by {1} for 16s.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 1464.1% | 18.8% |
| 2 | 1757.1% | 18.8% |
| 3 | 2196.5% | 18.8% |
| 4 | 2635.8% | 18.8% |
| 5 | 2928.5% | 18.8% |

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
  *Developer note (machine-translated): [Final] Wrathmask Fire Ring First Burst - Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 292.9% of current ATK[0] of self |
  | 2 | none | 351.4% of current ATK[0] of self |
  | 3 | none | 439.3% of current ATK[0] of self |
  | 4 | none | 527.1% of current ATK[0] of self |
  | 5 | none | 585.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500320004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#29290\|2#0`

  Lv2: valueParam `1#35140\|2#0`

  Lv3: valueParam `1#43930\|2#0`

  Lv4: valueParam `1#52710\|2#0`

  Lv5: valueParam `1#58570\|2#0`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600025` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Grinmask Buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `500320006` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

  </details>

- **WDM_DARK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Dark Attribute Stance Break Efficiency increased by 2 [15%]*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1880 |
  | 2 | 16 s | 1880 |
  | 3 | 16 s | 1880 |
  | 4 | 16 s | 1880 |
  | 5 | 16 s | 1880 |

  <details><summary>raw data</summary>

  element `500320007` (ConfigTChangePropertyElementParams) · maxCount 9999, combineType Cover, combineNumber 1, attributeID WDM_DARK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1880\|2#0`

  Lv2: valueParam `1#1880\|2#0`

  Lv3: valueParam `1#1880\|2#0`

  Lv4: valueParam `1#1880\|2#0`

  Lv5: valueParam `1#1880\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wrathmask Fire Ring - Damage Over Time — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 97.6% of current ATK[0] of self |
  | 2 | none | 117.1% of current ATK[0] of self |
  | 3 | none | 146.4% of current ATK[0] of self |
  | 4 | none | 175.7% of current ATK[0] of self |
  | 5 | none | 195.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500320002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#9760\|2#0`

  Lv2: valueParam `1#11710\|2#0`

  Lv3: valueParam `1#14640\|2#0`

  Lv4: valueParam `1#17570\|2#0`

  Lv5: valueParam `1#19520\|2#0`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (short)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600024` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600013` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wrathmask Fire Ring - Damage 2 Knockback — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 219.6% of current ATK[0] of self |
  | 2 | none | 263.6% of current ATK[0] of self |
  | 3 | none | 329.5% of current ATK[0] of self |
  | 4 | none | 395.4% of current ATK[0] of self |
  | 5 | none | 439.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500320001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#21960\|2#0`

  Lv2: valueParam `1#26360\|2#0`

  Lv3: valueParam `1#32950\|2#0`

  Lv4: valueParam `1#39540\|2#0`

  Lv5: valueParam `1#43930\|2#0`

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

## Skills

### Charged Dark Star — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509021_9.png" width="48" alt="">

id `509021` · JP チャージ暗星 · internal 蓄能暗星 · element Dark

Fires 3 Dark Stars at enemies, dealing Dark DMG. Every 4 uses of this skill, fires 1 additional Charged Dark Star. It explodes and scatters several Dark Stars, dealing Dark DMG to enemies.

> Fires 3 Dark Stars at enemies, dealing {0} of ATK as Dark DMG per 1 star. Every 4 uses of this skill, fires 1 additional Charged Dark Star. It explodes shortly after hitting an enemy, dealing {1} of ATK as Dark DMG. Also scatters several Dark Stars, dealing up to {2} of ATK as Dark DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 13.1% | 13.1% | 39.5% |
| 2 | 15.7% | 15.7% | 47% |
| 3 | 19.7% | 19.7% | 59% |
| 4 | 23.6% | 23.6% | 71% |
| 5 | 26.2% | 26.2% | 78.5% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Comet - Trigger - Count Switch*
  - condition 5 with param 509021
  - then applies element `509002139`
  - then applies element `509002138`

  | Lv | duration |
  |---|---|
  | 1 | 1000 s |
  | 2 | 1000 s |
  | 3 | 1000 s |
  | 4 | 1000 s |
  | 5 | 1000 s |

  <details><summary>raw data</summary>

  element `509002137` (ConfigTTriggerElementParams) · combineType Block, combineNumber 1, exitBattleClear True, elementType TriggerElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Comet - Clear Trigger - Dark Star*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `509002139` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Comet - Switch Sub-skill - Dark Star*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `509002138` (ConfigTSwitchSkillIndexElementParams) · combineType Block, combineNumber 1, exitBattleClear True, elementType SwitchSkillIndexElement

  </details>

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
  *Developer note (machine-translated): [Final] Floating Cannon - Dark Attribute Floating Cannon Comet Bullet - Damage — 17%-Dark element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 13.1% of current ATK[0] of self |
  | 2 | none | 15.7% of current ATK[0] of self |
  | 3 | none | 19.7% of current ATK[0] of self |
  | 4 | none | 23.6% of current ATK[0] of self |
  | 5 | none | 26.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50902102` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2620\|2#0\|3#0\|7#10000`

  </details>

- **Switch Skill Index** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Final] Comet - Switch Sub-skill - Basic*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `509002140` (ConfigTSwitchSkillIndexElementParams) · combineType Block, combineNumber 1, exitBattleClear True, elementType SwitchSkillIndexElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dark Star - Clear Switch Sub-skill*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `509002141` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber 1, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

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
  *Developer note (machine-translated): [Final] Floating Cannon - Dark Attribute Floating Cannon Comet Big Bullet - First Hit Damage — 25% - Dark Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 13.1% of current ATK[0] of self |
  | 2 | none | 15.7% of current ATK[0] of self |
  | 3 | none | 19.7% of current ATK[0] of self |
  | 4 | none | 23.6% of current ATK[0] of self |
  | 5 | none | 26.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50902103` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1570\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2360\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2620\|2#0\|3#0\|7#10000`

  </details>

- `509002142`: no config asset
- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon - Comet - Barrage Bullet - Damage — 17%-Dark element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.9% of current ATK[0] of self |
  | 2 | none | 9.4% of current ATK[0] of self |
  | 3 | none | 11.8% of current ATK[0] of self |
  | 4 | none | 14.2% of current ATK[0] of self |
  | 5 | none | 15.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `509002143` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#790\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#940\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1180\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1420\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1570\|2#0\|3#0\|7#10000`

  </details>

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

## Co-op Attack

### Wrathmask's Claws — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50032003` · JP 憤怨坊の爪 · internal 嗔怨爪 · element Dark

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
  *Developer note (machine-translated): [Final] Wrathmask Combo — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500320003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0`

  Lv2: valueParam `1#35160\|2#0`

  Lv3: valueParam `1#45200\|2#0`

  Lv4: valueParam `1#55250\|2#0`

  Lv5: valueParam `1#65290\|2#0`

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

### 火-解密技能 — slot 507

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Fire attribute puzzle — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500045004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡-沟通-火 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700101`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 嗔怨坊—瞬移 — helper (blink)

id `50032002`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Darkflame Erosion — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101609` · JP 闇炎の侵蝕 · internal 暗焰侵蚀

Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

> Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Darkflame Erosion — Attacks gradually increase own attack and reduce enemy dark/fire resistance*
  - then applies element `510160902`
  - then applies element `510160903`
  - then applies element `510160904`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510160901` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Attack increased by 1%, stacks 10 times*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 0.5% |

  <details><summary>raw data</summary>

  element `510160902` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#50\|2#0`

  </details>

- **DARK_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dark resistance reduced by 1%, stacks 10 times*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -40 |

  <details><summary>raw data</summary>

  element `510160903` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-40\|2#0`

  </details>

- **FIRE_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire resistance reduced by 1%, stacks 10 times*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -40 |

  <details><summary>raw data</summary>

  element `510160904` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-40\|2#0`

  </details>

[other Kibo with this trait](../traits/Darkflame_Erosion.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
