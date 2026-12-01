# Luruka

<img src="../img/char/108002.png" width="256" alt="Luruka">

JP ルルカ · id `108002` · element Water Attribute · rarity 4 · role Debuff, Buff, Healer

> Um... nice to meet you. I'm Luruka, from Charlulu Village. If there's anything I can do to help, please don't hesitate to ask!

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Tana](../kibo/Tana.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Ripple Dance — upgradable skill

<img src="../img/skill/tex_icon_skill_108002_00_6.png" width="48" alt="">

id `10800201` · JP さざなみの舞 · internal 普通攻击1

[Normal Attack] Performs a combo of up to 3 hits, dealing up to {0} of ATK as Water DMG to enemies. Holding Attack after the 3rd hit speeds up the next Charged Attack's charge. Hitting an enemy at charge stage 2 grants 1 Water Mark and inflicts "Aura of Flowing Water", reducing that enemy's DEF by {1} for 24s.  [Charged Attack] Deals Water DMG to enemies. Charges up to 3 stages and increases own Stagger RES by 1 level while charging and attacking. Stage 1: Deals up to {2} of ATK as Water DMG across 3 hits. Stage 2: Deals up to {3} of ATK as Water DMG across 4 hits. Stage 3: Deals up to {4} of ATK as Water DMG across 9 hits. When the 5th hit of stage 3 lands, gains 1 Water Mark and inflicts "Aura of Flowing Water" on the enemy. [Dash Attack] Deals {5} of ATK as Water DMG.  [Jump Attack] Deals {6} of ATK as Water DMG.

*Even gentle ripples swell into rough seas in the heat of the dance.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 1 bullet hit1~2 — Final bullet*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK[0] of self |
  | 2 | none | 11% of current ATK[0] of self |
  | 3 | none | 12% of current ATK[0] of self |
  | 4 | none | 13% of current ATK[0] of self |
  | 5 | none | 14% of current ATK[0] of self |
  | 6 | none | 15% of current ATK[0] of self |
  | 7 | none | 16% of current ATK[0] of self |
  | 8 | none | 17% of current ATK[0] of self |
  | 9 | none | 18% of current ATK[0] of self |
  | 10 | none | 19% of current ATK[0] of self |
  | 11 | none | 20% of current ATK[0] of self |
  | 12 | none | 21% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `108002002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1000\|7#10000`

  Lv2: valueParam `1#1100\|7#10000`

  Lv3: valueParam `1#1200\|7#10000`

  Lv4: valueParam `1#1300\|7#10000`

  Lv5: valueParam `1#1400\|7#10000`

  Lv6: valueParam `1#1500\|7#10000`

  Lv7: valueParam `1#1600\|7#10000`

  Lv8: valueParam `1#1700\|7#10000`

  Lv9: valueParam `1#1800\|7#10000`

  Lv10: valueParam `1#1900\|7#10000`

  Lv11: valueParam `1#2000\|7#10000`

  Lv12: valueParam `1#2100\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`108002263` Fx

</details>

### Hidden Spring — upgradable skill

<img src="../img/skill/tex_icon_skill_108002_04_6.png" width="48" alt="">

id `10800212` · JP 秘流の源 · internal 【技能】猫头鹰

[Star Echo Skill] Summons the "Aura of Wisdom" to ram enemies, dealing {0} of ATK as Water DMG. The summoned "Aura of Wisdom" lasts 10s. Hold Attack shortly after using a Star Echo Skill to perform a Follow-up Charged Attack that charges faster. Hitting an enemy at charge stage 2 grants 1 Water Mark and inflicts "Aura of Flowing Water" on the enemy. While "Aura of Wisdom" is on the field, increases party CRIT Rate by 10%. Adds 1% to the bonus for every 1600 base Max HP Luruka has, up to 20%, for 24s. Star Echo Skill stores up to 2 charges. Up to 2 "Aura of Wisdom" summons can be active at once. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Water DMG.

*The wings of wisdom stir up wave upon roaring wave.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All team crit rate 10%, 15s*

  | Lv | duration |
  |---|---|
  | 1 | 24 s |
  | 2 | 24 s |
  | 3 | 24 s |
  | 4 | 24 s |
  | 5 | 24 s |
  | 6 | 24 s |
  | 7 | 24 s |
  | 8 | 24 s |
  | 9 | 24 s |
  | 10 | 24 s |
  | 11 | 24 s |
  | 12 | 24 s |

  <details><summary>raw data</summary>

  element `108002157` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, frequency 1, elementType BuffElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit rate increased by 10% — Lasts 15s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |
  | 2 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |
  | 3 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |
  | 4 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |
  | 5 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |
  | 6 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |
  | 7 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |
  | 8 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |
  | 9 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |
  | 10 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |
  | 11 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |
  | 12 | -1 (as stored) | min(2000, 1000 + 6.25% of base Max HP[4] of source) |

  <details><summary>raw data</summary>

  element `108002158` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2063 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)`

  Lv1: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  Lv2: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  Lv3: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  Lv4: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  Lv5: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  Lv6: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  Lv7: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  Lv8: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  Lv9: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  Lv10: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  Lv11: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  Lv12: valueParam `1#625\|2#2000\|7#10000\|8#1000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All team crit rate 10%, 15s*

  | Lv | duration |
  |---|---|
  | 1 | 24 s |
  | 2 | 24 s |
  | 3 | 24 s |
  | 4 | 24 s |
  | 5 | 24 s |
  | 6 | 24 s |
  | 7 | 24 s |
  | 8 | 24 s |
  | 9 | 24 s |
  | 10 | 24 s |
  | 11 | 24 s |
  | 12 | 24 s |

  <details><summary>raw data</summary>

  element `108002304` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, frequency 1, elementType BuffElement

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All team crit damage increased 20% — Lasts 8s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 2000 |
  | 2 | 24 s | 2000 |
  | 3 | 24 s | 2000 |
  | 4 | 24 s | 2000 |
  | 5 | 24 s | 2000 |
  | 6 | 24 s | 2000 |
  | 7 | 24 s | 2000 |
  | 8 | 24 s | 2000 |
  | 9 | 24 s | 2000 |
  | 10 | 24 s | 2000 |
  | 11 | 24 s | 2000 |
  | 12 | 24 s | 2000 |

  <details><summary>raw data</summary>

  element `108002273` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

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
  | 6 | -1 (as stored) |
  | 7 | -1 (as stored) |
  | 8 | -1 (as stored) |
  | 9 | -1 (as stored) |
  | 10 | -1 (as stored) |
  | 11 | -1 (as stored) |
  | 12 | -1 (as stored) |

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
  | 6 | -0.001 s |
  | 7 | -0.001 s |
  | 8 | -0.001 s |
  | 9 | -0.001 s |
  | 10 | -0.001 s |
  | 11 | -0.001 s |
  | 12 | -0.001 s |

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
  | 6 | -0.001 s |
  | 7 | -0.001 s |
  | 8 | -0.001 s |
  | 9 | -0.001 s |
  | 10 | -0.001 s |
  | 11 | -0.001 s |
  | 12 | -0.001 s |

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Immune 108002292 element*

  | Lv | duration |
  |---|---|
  | 1 | 5 s |
  | 2 | 5 s |
  | 3 | 5 s |
  | 4 | 5 s |
  | 5 | 5 s |
  | 6 | 5 s |
  | 7 | 5 s |
  | 8 | 5 s |
  | 9 | 5 s |
  | 10 | 5 s |
  | 11 | 5 s |
  | 12 | 5 s |

  <details><summary>raw data</summary>

  element `108002293` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch custom battle skill*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |
  | 6 | -1 (as stored) |
  | 7 | -1 (as stored) |
  | 8 | -1 (as stored) |
  | 9 | -1 (as stored) |
  | 10 | -1 (as stored) |
  | 11 | -1 (as stored) |
  | 12 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `108002292` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

### Oath of All Spirits — upgradable skill

<img src="../img/skill/tex_icon_skill_108002_01_6.png" width="48" alt="">

id `10800213` · JP 万霊の誓約 · internal 【必杀】巨狼之护

[Star Apex Ultimate] Deals {0} of ATK as Water DMG to enemies. Can consume 1 Water Mark or Ice Mark to deal EX DMG of that element 1 time. Increases party CRIT Rate by {1} for 15s. Also summons "Aura of Courage" to fight for 20s, dealing Ice DMG. "Aura of Courage" has HP equal to 200% of Luruka's Max HP and shares her DEF, ATK, CRIT Rate, and CRIT DMG. It continuously Taunts enemies after entering the field. Descent: On entry, deals {2} of ATK as Ice DMG in a wide area ahead and gains 1 Ice Mark. Bite: Deals up to {3} of ATK as Ice DMG. Slash: Deals up to {4} of ATK as Ice DMG. Ice Pillar: Deals up to {5} of ATK as Ice DMG.

*An oath that endures through the ages, sworn to keep life going.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit1 — Damage base*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 150% of current ATK[0] of self |
  | 2 | none | 165% of current ATK[0] of self |
  | 3 | none | 180% of current ATK[0] of self |
  | 4 | none | 195% of current ATK[0] of self |
  | 5 | none | 210% of current ATK[0] of self |
  | 6 | none | 225% of current ATK[0] of self |
  | 7 | none | 240% of current ATK[0] of self |
  | 8 | none | 255% of current ATK[0] of self |
  | 9 | none | 270% of current ATK[0] of self |
  | 10 | none | 285% of current ATK[0] of self |
  | 11 | none | 300% of current ATK[0] of self |
  | 12 | none | 315% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `108002041` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#15000\|7#10000`

  Lv2: valueParam `1#16500\|7#10000`

  Lv3: valueParam `1#18000\|7#10000`

  Lv4: valueParam `1#19500\|7#10000`

  Lv5: valueParam `1#21000\|7#10000`

  Lv6: valueParam `1#22500\|7#10000`

  Lv7: valueParam `1#24000\|7#10000`

  Lv8: valueParam `1#25500\|7#10000`

  Lv9: valueParam `1#27000\|7#10000`

  Lv10: valueParam `1#28500\|7#10000`

  Lv11: valueParam `1#30000\|7#10000`

  Lv12: valueParam `1#31500\|7#10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Check tuning to add buff — Hydro damage*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |
  | 6 | none |
  | 7 | none |
  | 8 | none |
  | 9 | none |
  | 10 | none |
  | 11 | none |
  | 12 | none |

  <details><summary>raw data</summary>

  element `108002267` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Luluca, ultimate all-team crit rate 10%*

  | Lv | duration |
  |---|---|
  | 1 | 24 s |
  | 2 | 24 s |
  | 3 | 24 s |
  | 4 | 24 s |
  | 5 | 24 s |
  | 6 | 24 s |
  | 7 | 24 s |
  | 8 | 24 s |
  | 9 | 24 s |
  | 10 | 24 s |
  | 11 | 24 s |
  | 12 | 24 s |

  <details><summary>raw data</summary>

  element `108002270` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate consumes tuning, adds crit rate 10% — Final*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1000 |
  | 2 | -1 (as stored) | 1100 |
  | 3 | -1 (as stored) | 1200 |
  | 4 | -1 (as stored) | 1300 |
  | 5 | -1 (as stored) | 1400 |
  | 6 | -1 (as stored) | 1500 |
  | 7 | -1 (as stored) | 1600 |
  | 8 | -1 (as stored) | 1700 |
  | 9 | -1 (as stored) | 1800 |
  | 10 | -1 (as stored) | 1900 |
  | 11 | -1 (as stored) | 2000 |
  | 12 | -1 (as stored) | 2100 |

  <details><summary>raw data</summary>

  element `108002012` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|7#10000`

  Lv2: valueParam `1#1100\|7#10000`

  Lv3: valueParam `1#1200\|7#10000`

  Lv4: valueParam `1#1300\|7#10000`

  Lv5: valueParam `1#1400\|7#10000`

  Lv6: valueParam `1#1500\|7#10000`

  Lv7: valueParam `1#1600\|7#10000`

  Lv8: valueParam `1#1700\|7#10000`

  Lv9: valueParam `1#1800\|7#10000`

  Lv10: valueParam `1#1900\|7#10000`

  Lv11: valueParam `1#2000\|7#10000`

  Lv12: valueParam `1#2100\|7#10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume tuning — Hydro damage*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |
  | 6 | none |
  | 7 | none |
  | 8 | none |
  | 9 | none |
  | 10 | none |
  | 11 | none |
  | 12 | none |

  <details><summary>raw data</summary>

  element `108002268` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 4 trigger removed, heavy attack replaced*
  - condition 5 with param 10800242
  - then applies element `108002286`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Remove Tuning 4 heavy attack water pillar replacement*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |
  | 6 | -1 (as stored) |
  | 7 | -1 (as stored) |
  | 8 | -1 (as stored) |
  | 9 | -1 (as stored) |
  | 10 | -1 (as stored) |
  | 11 | -1 (as stored) |
  | 12 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `108002285` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Remove Tuning 4 heavy attack water pillar replacement*

  | Lv | duration |
  |---|---|
  | 1 | 0.2 s |
  | 2 | 0.2 s |
  | 3 | 0.2 s |
  | 4 | 0.2 s |
  | 5 | 0.2 s |
  | 6 | 0.2 s |
  | 7 | 0.2 s |
  | 8 | 0.2 s |
  | 9 | 0.2 s |
  | 10 | 0.2 s |
  | 11 | 0.2 s |
  | 12 | 0.2 s |

  <details><summary>raw data</summary>

  element `108002286` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Luluca Tuning 4: after casting ultimate, enter heavy attack for a period — 6s*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `108002284` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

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
  | 6 | -0.001 s |
  | 7 | -0.001 s |
  | 8 | -0.001 s |
  | 9 | -0.001 s |
  | 10 | -0.001 s |
  | 11 | -0.001 s |
  | 12 | -0.001 s |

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
  | 6 | -1 (as stored) | 30 |
  | 7 | -1 (as stored) | 30 |
  | 8 | -1 (as stored) | 30 |
  | 9 | -1 (as stored) | 30 |
  | 10 | -1 (as stored) | 30 |
  | 11 | -1 (as stored) | 30 |
  | 12 | -1 (as stored) | 30 |

  <details><summary>raw data</summary>

  element `352` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

<details><summary>visual-only effects (1)</summary>

`108002059` Fx

</details>

### Whispering Waves — upgradable skill

<img src="../img/skill/tex_icon_skill_108002_03_6.png" width="48" alt="">

id `10800222` · JP 幽浪の囁き · internal 猫头鹰祝福

[Starflash Switch] Triggers on leaving the field. Summons "Aura of Vitality" for 12s. Heals the party in range 1 time every 2s for 3% of Luruka's Max HP.  [Counter Attack] Deals {0} of ATK as Water DMG.  [Perfect Guard] Can guard against this attack and counter, dealing {1} of ATK as Water DMG.

*Every hidden stream has a source. Here, all things take root.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

<details><summary>visual-only effects (1)</summary>

`108002032` Fx

</details>

### Shaman's Prayer — passive

<img src="../img/skill/tex_icon_skill_108002_05_6.png" width="48" alt="">

id `10800261` · JP シャーマンの祈り · internal 星赐

Each time the party is healed by Luruka's Starflash Switch, increases CRIT DMG by 15%. Adds 1% to the buff for every 1000 base Max HP Luruka has, up to 30% additional CRIT DMG. Lasts 24s.

*May this prayer lend you all strength.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Luluca passive buff — buff*

  duration: 1

  <details><summary>raw data</summary>

  element `108002108` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, frequency 1, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group select Tuning 0 — Ultimate summons wolf*

  duration: 1

  <details><summary>raw data</summary>

  element `108002287` (ConfigTTrackGroupSelectElementParams) · maxCount 1, combineType Cover, combineNumber 1, elementType TrackGroupSelectElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_108002_06_6.png" width="48" alt="">

id `10800262` · JP パッシブスキル2 · internal 被动技能2

Each time party members are healed by Luruka's Starflash Switch, increases their CRIT DMG by 15% for 24s. The bonus rises by 1% per 1000 of Luruka's base Max HP, up to 15% additional CRIT DMG.
