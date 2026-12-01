# Tangtang

<img src="../img/kibo/500748.png" width="256" alt="Tangtang">

JP 糖啾 · id `500748` · element Fire Attribute · tier 2 · race Unique, Feather · role Attack

> Sugarbirds usually travel in flocks, but Tangtang has such a poor sense of direction that it can't keep up and often gets left behind. This doesn't seem to bother it at all. It sips flower nectar at its leisure, then flops down in the grass for a sound sleep once it's full. It's remarkably unflappable. Curiosity about other species outweighs its caution. And, very fortunately, it has never come across real danger or a natural predator.

[← index](../README.md) · [Kibo Arena version](../arena/Tangtang.md)

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Kindling](../farm/README.md#kindling) | 30–30 |

Home talents: [Innate Refiner](../home-talents/Innate_Refiner.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater_300303.md) I–III, [Refining Pioneer](../home-talents/Refining_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302020.png" width="48" alt=""> | [Sharp Beak](../materials/Sharp_Beak.md) | 1 | 12 min | 5 |
| <img src="../img/material/302013.png" width="48" alt=""> | [Speckled Flight Feather](../materials/Speckled_Flight_Feather.md) | 1 | 12 min | 5 |

## How to obtain

- Bond reward from **Pengpeng** — Claim at Bond Level 6 (a preset individual)

## Special Skill

### Call for Allies — Special Skill

<img src="../img/skill/tex_icon_petskill_500748_01_1.png" width="48" alt="">

id `50074801` · JP 仲間を呼ぶ · internal 呼朋引伴 · element Fire Attribute

Deals Fire DMG to enemies, increases the Fire DMG they take, and gains "Candied Hawthorn". "Candied Hawthorn": Whenever the bearer uses a Kibo Special Skill, deals Fire DMG to enemies.

> Calls its companions to ram enemies 5 times, dealing {0} of ATK as Fire DMG per 1 hit. Inflicts "Fire DMG Taken Up (S)", increasing enemy Fire DMG Taken by {1} for 16s. Then clusters together with 3 companions and gains "Candied Hawthorn". "Candied Hawthorn": Each use of a Kibo Special Skill calls 1 companion to ram enemies for {2} of ATK as Fire DMG (max 4 triggers).

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 93% | 4.5% | 174.4% | 174.4% |
| 2 | 111.6% | 4.5% | 209.3% | 209.3% |
| 3 | 139.5% | 4.5% | 261.6% | 261.6% |
| 4 | 167.5% | 4.5% | 314% | 314% |
| 5 | 186.1% | 4.5% | 348.9% | 348.9% |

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Exclusive ver2 - Trigger switch to four-bird phase*
  - then applies element `500748003`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Exclusive ver2 four sugar bird buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748007` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 four sugar bird buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748003` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 bullet launch 1*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748018` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sugar bird minion 1 display buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748008` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sugar bird minion 2 display buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748009` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sugar bird minion 3 display buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748010` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Sugarcheep exclusive summon damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 93% of current ATK[0] of self |
  | 2 | none | 111.6% of current ATK[0] of self |
  | 3 | none | 139.5% of current ATK[0] of self |
  | 4 | none | 167.5% of current ATK[0] of self |
  | 5 | none | 186.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500748023` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#9300\|2#0\|7#10000`

  Lv2: valueParam `1#11160\|2#0\|7#10000`

  Lv3: valueParam `1#13950\|2#0\|7#10000`

  Lv4: valueParam `1#16750\|2#0\|7#10000`

  Lv5: valueParam `1#18610\|2#0\|7#10000`

  </details>

- **FIRE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fire resistance down 1 — Fire element resistance reduced [4.5%], lasts 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -450 |
  | 2 | 16 s | -450 |
  | 3 | 16 s | -450 |
  | 4 | 16 s | -450 |
  | 5 | 16 s | -450 |

  <details><summary>raw data</summary>

  element `540050` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sugarcheep fire damage bonus increase 2 — To pet*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 10000 |
  | 2 | 16 s | 432 |
  | 3 | 16 s | 432 |
  | 4 | 16 s | 432 |
  | 5 | 16 s | 432 |

  <details><summary>raw data</summary>

  element `500748001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#10000\|2#0\|7#10000`

  </details>

## Skills

### Fireball Barrage — Skill

<img src="../img/skill/tex_icon_petskill_501014_1.png" width="48" alt="">

id `50074811` · JP ファイアボール連射 · internal 呼唤同伴状态 · element Fire Attribute

Launches 2 small Fireballs into the air and sends them toward enemies, dealing Fire DMG.

> Launches 2 small Fireballs into the air and sends them at enemies, dealing {0} of ATK as Fire DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 10.9% | 0% | 0% |
| 2 | 13.1% | 0% | 0% |
| 3 | 16.4% | 0% | 0% |
| 4 | 19.7% | 0% | 0% |
| 5 | 21.9% | 0% | 0% |

**Cooldown in battle:** 1 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Floating Cannon Small Fireball - Damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10.9% of current ATK[0] of self |
  | 2 | none | 13.1% of current ATK[0] of self |
  | 3 | none | 16.4% of current ATK[0] of self |
  | 4 | none | 19.7% of current ATK[0] of self |
  | 5 | none | 21.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50105101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1640\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1970\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2190\|2#0\|3#0\|7#10000`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 clear all buffs*

  | Lv | duration |
  |---|---|
  | 1 | 0.5 s |
  | 2 | 0.5 s |
  | 3 | 0.5 s |
  | 4 | 0.5 s |
  | 5 | 0.5 s |

  <details><summary>raw data</summary>

  element `500748013` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 four sugar bird buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748003` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 bullet launch 1*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748018` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sugar bird minion 1 display buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748008` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sugar bird minion 2 display buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748009` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sugar bird minion 3 display buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748010` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 three sugar bird buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748004` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 bullet launch 2*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748019` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 two sugar bird buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748005` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 bullet launch 3*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748020` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 three birds to two birds*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `500748014` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 one sugar bird buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748006` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 bullet launch 4*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748021` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 two birds to one bird*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `500748015` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Stealth** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 sugar bird main body hidden element*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500748011` (ConfigStealthElementParamas) · combineType Cover, elementType Stealth

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 one bird to zero birds*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |

  <details><summary>raw data</summary>

  element `500748016` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Sugarcheep flight damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 174.4% of current ATK[0] of self |
  | 2 | none | 209.3% of current ATK[0] of self |
  | 3 | none | 261.6% of current ATK[0] of self |
  | 4 | none | 314% of current ATK[0] of self |
  | 5 | none | 348.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500748022` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#17440\|2#0\|7#10000`

  Lv2: valueParam `1#20930\|2#0\|7#10000`

  Lv3: valueParam `1#26160\|2#0\|7#10000`

  Lv4: valueParam `1#31400\|2#0\|7#10000`

  Lv5: valueParam `1#34890\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Co-op Attack

### Honey Power — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_1.png" width="48" alt="">

id `50074804` · JP ハチミツの力 · internal 蜜糖之力 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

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
  *Developer note (machine-translated): Pet Ignest combo skill (break) damage — Single trigger, deals [type] damage to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500748000` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

## World / fixed-slot skills

### 火-解密技能 — world skill: Attack

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Fire attribute puzzle — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-火 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700101`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-火 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700201`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-火 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700301`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 糖啾啾-宠物大招瞬移 — helper (blink)

id `50074803`

*No in-game name or description: the game has no player text for this skill.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 clear all buffs*

  duration: 1

  <details><summary>raw data</summary>

  element `500748013` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 four sugar bird buff*

  duration: 1

  <details><summary>raw data</summary>

  element `500748003` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 bullet launch 1*

  duration: 1

  <details><summary>raw data</summary>

  element `500748018` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sugar bird minion 1 display buff*

  duration: 1

  <details><summary>raw data</summary>

  element `500748008` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sugar bird minion 2 display buff*

  duration: 1

  <details><summary>raw data</summary>

  element `500748009` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sugar bird minion 3 display buff*

  duration: 1

  <details><summary>raw data</summary>

  element `500748010` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 three sugar bird buff*

  duration: 1

  <details><summary>raw data</summary>

  element `500748004` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 bullet launch 2*

  duration: 1

  <details><summary>raw data</summary>

  element `500748019` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 two sugar bird buff*

  duration: 1

  <details><summary>raw data</summary>

  element `500748005` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 bullet launch 3*

  duration: 1

  <details><summary>raw data</summary>

  element `500748020` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 three birds to two birds*

  duration: 1

  <details><summary>raw data</summary>

  element `500748014` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 one sugar bird buff*

  duration: 1

  <details><summary>raw data</summary>

  element `500748006` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 bullet launch 4*

  duration: 1

  <details><summary>raw data</summary>

  element `500748021` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 two birds to one bird*

  duration: 1

  <details><summary>raw data</summary>

  element `500748015` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Stealth** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive ver2 sugar bird main body hidden element*

  duration: 1

  <details><summary>raw data</summary>

  element `500748011` (ConfigStealthElementParamas) · combineType Cover, elementType Stealth

  </details>

## Traits (fixed for this Kibo)

### Clever and Cute — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101514` · JP 利発でかわいい · internal 机灵可爱

When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

> When taking the field, increases this Kibo's ATK and Break Efficiency by 14% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): On entry, ATK increased by 30% for 5s.*
  - then applies element `510151401`: **ATK +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Phantom — On entry, ATK increased by 30% for 5s.*
  - then applies element `510151402`: **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Phantom — On entry, toughness break increased by 30% for 5s.*

  duration: 1

  <details><summary>raw data</summary>

  element `510151403` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Phantom — On entry, ATK increased by 30% for 5s.*

  duration: 1 · amount: 16 s

  <details><summary>raw data</summary>

  element `510151401` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1400\|2#0`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Phantom — On entry, toughness break increased by 30% for 5s.*

  duration: 1 · amount: 16 s

  <details><summary>raw data</summary>

  element `510151402` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

[other Kibo with this trait](../traits/Clever_and_Cute.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Fierce II](../factors/Fierce_II.md) (`532051`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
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
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
