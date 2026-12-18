# Goldleaf Oni

<img src="../img/kibo/500639.png" width="256" alt="Goldleaf Oni">

JP 薄金鬼 · id `500639` · element Dark, Fire · tier 5 · race Fantasy, Spirit · role Support

> Unlike a common Hellmask, a Goldleaf Oni's true body dwells inside splendid armor decorated with gold leaf. The armor is said to have belonged to a senior retainer of House Minamoto. Loyal to the end, the retainer never shied away from speaking out when their lord was wrong. After the retainer's death, later generations reverently enshrined the armor and came to see it as a symbol of "righteousness" and the highest honor.

[← index](../README.md) · [Kibo Arena version](../arena/Goldleaf_Oni.md)

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Smithing](../farm/README.md#smithing) | 40–40 |
| [Element](../farm/README.md#element) | 20–20 |

Home talents: [Elemental Pioneer](../home-talents/Elemental_Pioneer.md) I–III, [Innate Element Crafter](../home-talents/Innate_Element_Crafter.md) I–III, [Dark Element Master](../home-talents/Dark_Element_Master.md) I–III, [Fire Element Master](../home-talents/Fire_Element_Master.md) I–III, [Forging Pioneer](../home-talents/Forging_Pioneer.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater_800803.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302024.png" width="48" alt=""> | [Condensed Crystal Core](../materials/Condensed_Crystal_Core.md) | 1 | 12 min | 5 |
| <img src="../img/material/302025.png" width="48" alt=""> | [Runic Disc](../materials/Runic_Disc.md) | 1 | 12 min | 5 |

## How to obtain

- Bond reward from **Minamoto Chiyo** — Claim at Bond Level 6 (a preset individual)

## Special Skill

### Hellfire Slash Combo — Special Skill

<img src="../img/skill/tex_icon_petskill_500639_01_9.png" width="48" alt="">

id `50063901` · JP 獄炎連斬 · internal 狱火连斩 · element Dark

Slashes enemies for Dark DMG, inflicts "Bind", and increases their DMG Taken. "Bind": The target cannot move.

> Releases a burst of power around itself and slashes enemies, dealing up to {0} of ATK as Dark DMG and inflicting "Bind" for 5s. Then unleashes a wave of energy from its blade, dealing up to {1} of ATK as Dark DMG to enemies. Inflicts "DMG Taken Up (L)" on enemies hit, increasing their DMG Taken by {2} for 16s. "Bind": The target cannot move.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 397.5% | 485.6% | 4% |
| 2 | 476.6% | 582.7% | 4% |
| 3 | 595.9% | 728.4% | 4% |
| 4 | 714.9% | 874% | 4% |
| 5 | 794.5% | 971.1% | 4% |

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate cast-Heavy — L5, 0.5s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `512002` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Goldleaf Oni exclusive: Bind — Briefly bind*

  duration: 5 s (all levels)

  <details><summary>raw data</summary>

  element `500639001` (ConfigTControlElementParams) · combineType Cover, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Goldleaf Oni: Fire Ring damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 58.9% of current ATK[0] of self |
  | 2 | none | 70.6% of current ATK[0] of self |
  | 3 | none | 88.3% of current ATK[0] of self |
  | 4 | none | 105.9% of current ATK[0] of self |
  | 5 | none | 117.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500639002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5890\|2#0\|7#10000`

  Lv2: valueParam `1#7060\|2#0\|7#10000`

  Lv3: valueParam `1#8830\|2#0\|7#10000`

  Lv4: valueParam `1#10590\|2#0\|7#10000`

  Lv5: valueParam `1#11770\|2#0\|7#10000`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Damage Taken increased by 2 — Damage Taken increased by [4.0%], lasts 16s*

  duration: 16 s · amount: -400 (all levels)

  <details><summary>raw data</summary>

  element `540069` (ConfigTChangePropertyElementParams) · time 16000, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Goldleaf Oni: Slash damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 110.4% of current ATK[0] of self |
  | 2 | none | 132.4% of current ATK[0] of self |
  | 3 | none | 165.5% of current ATK[0] of self |
  | 4 | none | 198.6% of current ATK[0] of self |
  | 5 | none | 220.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500639003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#11040\|2#0\|7#10000`

  Lv2: valueParam `1#13240\|2#0\|7#10000`

  Lv3: valueParam `1#16550\|2#0\|7#10000`

  Lv4: valueParam `1#19860\|2#0\|7#10000`

  Lv5: valueParam `1#22070\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Goldleaf Oni: Final finishing slash damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 176.6% of current ATK[0] of self |
  | 2 | none | 211.9% of current ATK[0] of self |
  | 3 | none | 264.9% of current ATK[0] of self |
  | 4 | none | 317.8% of current ATK[0] of self |
  | 5 | none | 353.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500639007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#17660\|2#0\|7#10000`

  Lv2: valueParam `1#21190\|2#0\|7#10000`

  Lv3: valueParam `1#26490\|2#0\|7#10000`

  Lv4: valueParam `1#31780\|2#0\|7#10000`

  Lv5: valueParam `1#35310\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Goldleaf Oni: Final finishing slash additional multi-hit — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 103% of current ATK[0] of self |
  | 2 | none | 123.6% of current ATK[0] of self |
  | 3 | none | 154.5% of current ATK[0] of self |
  | 4 | none | 185.4% of current ATK[0] of self |
  | 5 | none | 206% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500639008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#10300\|2#0\|7#10000`

  Lv2: valueParam `1#12360\|2#0\|7#10000`

  Lv3: valueParam `1#15450\|2#0\|7#10000`

  Lv4: valueParam `1#18540\|2#0\|7#10000`

  Lv5: valueParam `1#20600\|2#0\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invincible during pet ultimate*

  duration: -1 (as stored) (all levels)

  <details><summary>raw data</summary>

  element `600041` (ConfigTBuffElementParams) · time -1, combineType Cover, frequency 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to damage*

  duration: -0.001 s (all levels)

  <details><summary>raw data</summary>

  element `600042` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to control and knock-up*

  duration: -0.001 s (all levels)

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Goldleaf Oni: Sword aura applies Vulnerability · Large*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 800 |
  | 2 | 16 s | -1000 |
  | 3 | 16 s | -1000 |
  | 4 | 16 s | -1000 |
  | 5 | 16 s | -1000 |

  <details><summary>raw data</summary>

  element `500639005` (ConfigTChangePropertyElementParams) · time 16000, combineType Cover, combineNumber 1, frequency -1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#800\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`600024` FreezeFrame, `500639006` FreezeFrame

</details>

## Skills

### Shadow Slash — Skill

<img src="../img/skill/tex_icon_petskill_509003_9.png" width="48" alt="">

id `509003` · JP シャドウスラッシュ · internal 暗影斩 · element Dark

Slashes forward, dealing Dark DMG to enemies ahead.

> Slashes forward, dealing {0} of ATK as Dark DMG to enemies ahead.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.2% | 0% | 0% |
| 3 | 59% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.7% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Shadow Slash - Damage — 35% - Dark attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 39.3% of current ATK[0] of self |
  | 2 | none | 47.2% of current ATK[0] of self |
  | 3 | none | 59% of current ATK[0] of self |
  | 4 | none | 70.8% of current ATK[0] of self |
  | 5 | none | 78.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701355` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#3930\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#4720\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#5900\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#7080\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#7870\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600014` Fx

</details>

### Ghostfire Explosion — Skill

<img src="../img/skill/tex_icon_PetSkillPool_509019_9.png" width="48" alt="">

id `509019` · JP 幽火爆発 · internal 鬼火爆裂 · element Dark

Detonates dark ghostfire around itself, dealing Dark DMG to enemies. Then fires a barrage of ghostfire orbs for Dark DMG and inflicts "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals continuous Dark DMG to the target.

> Detonates dark Ghostfire around itself, dealing {0} of ATK as Dark DMG to enemies in the area. Then fires a barrage of Ghostfire Orbs at enemies. On hit, they deal {1} of ATK as Dark DMG per 1 orb and inflict "Will-o'-the-Wisp". "Will-o'-the-Wisp": Deals {2} of the inflicter's ATK as Dark DMG to the target every 1s for 6s. When it expires, deals {3} of the inflicter's ATK as Dark DMG.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 8.5% | 3.6% | 3.6% | 12.8% |
| 2 | 10.2% | 4.3% | 4.3% | 15.3% |
| 3 | 12.8% | 5.3% | 5.3% | 19.2% |
| 4 | 15.3% | 6.4% | 6.4% | 23% |
| 5 | 17% | 7.1% | 7.1% | 25.6% |

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Night Parade of One Hundred Demons - Explosion damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 8.5% of current ATK[0] of self |
  | 2 | none | 10.2% of current ATK[0] of self |
  | 3 | none | 12.8% of current ATK[0] of self |
  | 4 | none | 15.3% of current ATK[0] of self |
  | 5 | none | 17% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `509001901` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#850\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1020\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1280\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1530\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1700\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Night Parade of One Hundred Demons - Bullet damage — 35% - Dark attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 3.6% of current ATK[0] of self |
  | 2 | none | 4.3% of current ATK[0] of self |
  | 3 | none | 5.3% of current ATK[0] of self |
  | 4 | none | 6.4% of current ATK[0] of self |
  | 5 | none | 7.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50901902` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#360\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#430\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#530\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#640\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#710\|2#0\|3#0\|7#10000`

  </details>

- **Buff** · re-apply: block (阻挡)
  *Developer note (machine-translated): Curse - (Pet) Night Parade of a Hundred Demons - attach buff — For 6s, deal damage every second, then deal high damage at the end*

  duration: 6 s (all levels)

  <details><summary>raw data</summary>

  element `509002156` (ConfigTBuffElementParams) · time 6000, combineType Block, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (Pet) Night Parade of a Hundred Demons - trigger — Triggers once every 1s for 6s, dealing extra damage at the end*
  - then applies element `509002159`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Curse - (pet) Night Parade of One Hundred Demons - Damage per-tick damage — Caster's 10% ATK*

  duration: 6 s (all levels)

  <details><summary>raw data</summary>

  element `509002157` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber 1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (pet) Night Parade of One Hundred Demons - Damage finishing damage — Caster's 20% ATK*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 12.8% of current ATK[0] of source |
  | 2 | none | 15.3% of current ATK[0] of source |
  | 3 | none | 19.2% of current ATK[0] of source |
  | 4 | none | 23% of current ATK[0] of source |
  | 5 | none | 25.6% of current ATK[0] of source |

  <details><summary>raw data</summary>

  element `509002158` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 110 `source.ATK[0]*A/10000`

  Lv1: valueParam `1#1280\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1530\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1920\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2300\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2560\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (pet) Night Parade of One Hundred Demons - Damage per-tick damage — Caster's 10% ATK*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 3.6% of current ATK[0] of source |
  | 2 | none | 4.3% of current ATK[0] of source |
  | 3 | none | 5.3% of current ATK[0] of source |
  | 4 | none | 6.4% of current ATK[0] of source |
  | 5 | none | 7.1% of current ATK[0] of source |

  <details><summary>raw data</summary>

  element `509002159` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 110 `source.ATK[0]*A/10000`

  Lv1: valueParam `1#360\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#430\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#530\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#640\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#710\|2#0\|3#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600051` Fx

</details>

## Co-op Attack

### Goldleaf Oni's Claws — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50063904` · JP 薄金鬼の爪 · internal 薄金爪 · element Dark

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
  *Developer note (machine-translated): [Final] Pet Goldleaf Oni combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500639000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

### 火-解密技能 — slot 507

id `501101` · element Fire

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Fire attribute puzzle — 35%*

  duration: none · damage: 35% of current ATK[0] of self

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

### 宠物大招瞬移 — helper (blink)

id `50063903`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Mind's Eye — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101316` · JP 心眼 · internal 心眼

Increases this Kibo's CRIT DMG by 22%.

> Increases this Kibo's CRIT DMG by 22%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mind's Eye — Critical damage increased by 20%*

  duration: -1 (as stored) · amount: 2200

  <details><summary>raw data</summary>

  element `510131601` (ConfigTChangePropertyElementParams) · maxCount -1, time -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2200\|2#0`

  </details>

[other Kibo with this trait](../traits/Minds_Eye.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Upbeat III](../factors/Upbeat_III.md) (`532082`)
- Recommended: [Solitary I](../factors/Solitary_I.md) (`533022`)
- Recommended: [Solitary II](../factors/Solitary_II.md) (`533023`)
- Recommended: [Solitary III](../factors/Solitary_III.md) (`533024`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Competitive I](../factors/Competitive_I.md) (`533010`)
- Recommended: [Competitive II](../factors/Competitive_II.md) (`533011`)
- Recommended: [Competitive III](../factors/Competitive_III.md) (`533012`)
- Recommended: [Formidable I](../factors/Formidable_I.md) (`533034`)
- Recommended: [Formidable II](../factors/Formidable_II.md) (`533035`)
- Recommended: [Formidable III](../factors/Formidable_III.md) (`533036`)
- Recommended: [Good-natured I](../factors/Good-natured_I.md) (`533082`)
- Recommended: [Good-natured II](../factors/Good-natured_II.md) (`533083`)
- Recommended: [Good-natured III](../factors/Good-natured_III.md) (`533084`)
- Recommended: [Vigorous I](../factors/Vigorous_I.md) (`533085`)
- Recommended: [Vigorous II](../factors/Vigorous_II.md) (`533086`)
- Recommended: [Vigorous III](../factors/Vigorous_III.md) (`533087`)
