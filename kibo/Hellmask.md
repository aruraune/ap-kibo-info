# Hellmask

<img src="../img/kibo/500321.png" width="256" alt="Hellmask">

JP 獄鬼面 · id `500321` · element Dark, Fire Attribute · tier 5 · race Fantasy, Spirit · role Burst

> Hellmask is cantankerous and hates being approached. It attacks intruders in its territory without hesitation. Its huge, eerie frame is imposing and full of explosive power. Some of its Will-o'-the-Wisps have turned into arms, and the chains entwined around it seem to bind a part of its raging emotions.

[← index](../README.md) · [Kibo Arena version](../arena/Hellmask.md)

## Evolution

| <img src="../img/kibo/500319.png" width="96" alt=""><br>[Grinmask](../kibo/Grinmask.md) | → Lv40 | <img src="../img/kibo/500320.png" width="96" alt=""><br>[Wrathmask](../kibo/Wrathmask.md) | → Lv60 | <img src="../img/kibo/500321.png" width="96" alt=""><br>**Hellmask** |
|---|---|---|---|---|

## Farm jobs

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| Smithing | 10–70 |
| Element | 10–70 |

Home talents: Reliable Light Eater I–III, Forging Pioneer I–III, Elemental Pioneer I–III, Innate Element Crafter I–III, Dark Element Master I–III, Fire Element Expert I–III

## Special Skill

### Hellfire Flash — Special Skill

<img src="../img/skill/tex_icon_petskill_500321_01_9.png" width="48" alt="">

id `50032101` · JP 獄炎一閃 · internal 狱火一闪 · element Dark

Attacks nearby enemies, dealing Dark DMG and increasing Dark Break Efficiency against them.

> Releases a burst of energy around self and slashes enemies for up to {0} of ATK as Dark DMG. Then detonates nearby flames for up to {1} of ATK as Dark DMG. Inflicts "Dark Break Efficiency Up (M)" on enemies hit, increasing Dark Break Efficiency Taken by {2} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 732% | 1098.1% | 25% |
| 2 | 878.4% | 1317.7% | 25% |
| 3 | 1098% | 1647.1% | 25% |
| 4 | 1317.8% | 1976.9% | 25% |
| 5 | 1464.2% | 2196.5% | 25% |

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
  *Developer note (machine-translated): [Final] Hellmask Fire Ring damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 122% of current ATK[0] of self |
  | 2 | none | 146.4% of current ATK[0] of self |
  | 3 | none | 183% of current ATK[0] of self |
  | 4 | none | 219.6% of current ATK[0] of self |
  | 5 | none | 244% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12200\|2#0`

  Lv2: valueParam `1#14640\|2#0`

  Lv3: valueParam `1#18300\|2#0`

  Lv4: valueParam `1#21960\|2#0`

  Lv5: valueParam `1#24400\|2#0`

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

  element `500321009` (ConfigTBuffElementParams) · maxCount 9999, combineType Cover, combineNumber -1, frequency -1, elementType BuffElement

  </details>

- **WDM_DARK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Dark stance break efficiency increased by 3 [20%]*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 2500 |
  | 2 | 16 s | 2500 |
  | 3 | 16 s | 2500 |
  | 4 | 16 s | 2500 |
  | 5 | 16 s | 2500 |

  <details><summary>raw data</summary>

  element `500321010` (ConfigTChangePropertyElementParams) · maxCount 9999, combineType Cover, combineNumber 1, attributeID WDM_DARK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2500\|2#0`

  Lv2: valueParam `1#2500\|2#0`

  Lv3: valueParam `1#2500\|2#0`

  Lv4: valueParam `1#2500\|2#0`

  Lv5: valueParam `1#2500\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Hellmask slash damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 183% of current ATK[0] of self |
  | 2 | none | 219.6% of current ATK[0] of self |
  | 3 | none | 274.5% of current ATK[0] of self |
  | 4 | none | 329.5% of current ATK[0] of self |
  | 5 | none | 366.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#18300\|2#0`

  Lv2: valueParam `1#21960\|2#0`

  Lv3: valueParam `1#27450\|2#0`

  Lv4: valueParam `1#32950\|2#0`

  Lv5: valueParam `1#36610\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Hellmask final finishing slash damage — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 183% of current ATK[0] of self |
  | 2 | none | 219.6% of current ATK[0] of self |
  | 3 | none | 274.5% of current ATK[0] of self |
  | 4 | none | 329.5% of current ATK[0] of self |
  | 5 | none | 366.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#18300\|2#0`

  Lv2: valueParam `1#21960\|2#0`

  Lv3: valueParam `1#27450\|2#0`

  Lv4: valueParam `1#32950\|2#0`

  Lv5: valueParam `1#36610\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Hellmask final finishing slash additional multi-hit — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 183% of current ATK[0] of self |
  | 2 | none | 219.6% of current ATK[0] of self |
  | 3 | none | 274.5% of current ATK[0] of self |
  | 4 | none | 329.5% of current ATK[0] of self |
  | 5 | none | 366.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#18300\|2#0`

  Lv2: valueParam `1#21960\|2#0`

  Lv3: valueParam `1#27450\|2#0`

  Lv4: valueParam `1#32950\|2#0`

  Lv5: valueParam `1#36610\|2#0`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Hellmask final finishing slash additional multi-hit launch — 70%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 366.1% of current ATK[0] of self |
  | 2 | none | 439.3% of current ATK[0] of self |
  | 3 | none | 549.1% of current ATK[0] of self |
  | 4 | none | 658.9% of current ATK[0] of self |
  | 5 | none | 732.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#36610\|2#0`

  Lv2: valueParam `1#43930\|2#0`

  Lv3: valueParam `1#54910\|2#0`

  Lv4: valueParam `1#65890\|2#0`

  Lv5: valueParam `1#73210\|2#0`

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

- **Buff** · re-apply: block (阻挡)
  *Developer note (machine-translated): Curse - (Pet) Night Parade of a Hundred Demons - attach buff — For 6s, deal damage every second, then deal high damage at the end*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

  <details><summary>raw data</summary>

  element `509002156` (ConfigTBuffElementParams) · combineType Block, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Curse - (Pet) Night Parade of a Hundred Demons - trigger — Triggers once every 1s for 6s, dealing extra damage at the end*
  - then applies element `509002159`

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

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

## Co-op Attack

### The Claw of the Hellmask — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_9.png" width="48" alt="">

id `50032103` · JP 獄鬼面の爪 · internal 狱鬼爪 · element Dark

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
  *Developer note (machine-translated): [Final] Kibo Hellmask combo skill (break) damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500321006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

### 宠物大招瞬移 — helper (blink)

id `50032102`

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

### Ghost Blade — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101616` · JP 幽剣 · internal 幽剑

Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

> Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Spectral Sword — For each mark, own crit damage increases by 10%*
  - condition 8 with param 2
  - then applies element `510161602`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510161601` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Spectral Sword — For each mark, own crit damage increases by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(2200, 22000% of ELEMENT_LAYERS[150] of sourceplayer + 22000% of ELEMENT_LAYERS[250] of sourceplayer + 22000% of ELEMENT_LAYERS[350] of sourceplayer + 22000% of ELEMENT_LAYERS[450] of sourceplayer + 22000% of ELEMENT_LAYERS[550] of sourceplayer + 22000% of ELEMENT_LAYERS[650] of sourceplayer + 22000% of ELEMENT_LAYERS[750] of sourceplayer + 22000% of ELEMENT_LAYERS[850] of sourceplayer + 22000% of ELEMENT_LAYERS[950] of sourceplayer) |

  <details><summary>raw data</summary>

  element `510161602` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 110012 `F_MIN(N,(sourceplayer.ELEMENT_LAYERS[150]+sourceplayer.ELEMENT_LAYERS[250]+sourceplayer.ELEMENT_LAYERS[350]+sourceplayer.ELEMENT_LAYERS[450]+sourceplayer.ELEMENT_LAYERS[550]+sourceplayer.ELEMENT_LAYERS[650]+sourceplayer.ELEMENT_LAYERS[750]+sourceplayer.ELEMENT_LAYERS[850]+sourceplayer.ELEMENT_LAYERS[950]))*A`

  Lv1: valueParam `1#220`

  </details>

[other Kibo with this trait](../traits/Ghost_Blade.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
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
