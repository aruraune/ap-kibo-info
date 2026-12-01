# Shalle

<img src="../img/char/109002.png" width="256" alt="Shalle">

JP シャル · id `109002` · element Water Attribute · rarity 4 · role Assassin, Charged Attack

> I made it in time...! My name is Shalle. Please let me accompany you from now on. I promise I'll be of use to you.

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Royle](../kibo/Royle.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Water Piercer — upgradable skill

<img src="../img/skill/tex_icon_skill_109002_00_6.png" width="48" alt="">

id `10900201` · JP 流水穿 · internal 夏儿 - 普通攻击

[Normal Attack] Performs a combo of up to 6 hits, dealing up to {0} of ATK as Water DMG to enemies. The 6th hit grants "Valor" for 8s. On hit, gains 1 Water Mark. While "Valor" is active, increases own Stagger RES.  [Charged Attack] Builds up power and lunges, dealing {1} of ATK as Light DMG to enemies. When the lunge ends, deals additional {2} of ATK as Light DMG. Charging to full while "Valor" is active changes the attack to Charged Attack Form 2, throwing the spear to deal {3} of ATK as Light DMG and removing "Valor". With 2 Water Mark or 2 Light Mark within 8s of using a Star Echo Skill or Star Apex Ultimate, spear throw DMG increases by {4}. Using a Normal Attack afterward starts from the 5th hit. Switching the active character does not interrupt this skill.  [Dash Attack] Deals {5} of ATK as Water DMG.  [Jump Attack] Deals {6} of ATK as Light DMG.

*A strong will can pierce even stone.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic ATK 1 \| 1st hit damage — Hit on left \| hit shake*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15% of current ATK[0] of self |
  | 2 | none | 16.5% of current ATK[0] of self |
  | 3 | none | 18% of current ATK[0] of self |
  | 4 | none | 19.5% of current ATK[0] of self |
  | 5 | none | 21% of current ATK[0] of self |
  | 6 | none | 22.5% of current ATK[0] of self |
  | 7 | none | 24% of current ATK[0] of self |
  | 8 | none | 25.5% of current ATK[0] of self |
  | 9 | none | 27% of current ATK[0] of self |
  | 10 | none | 28.5% of current ATK[0] of self |
  | 11 | none | 30% of current ATK[0] of self |
  | 12 | none | 31.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109002002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1500\|7#10000`

  Lv2: valueParam `1#1650\|7#10000`

  Lv3: valueParam `1#1800\|7#10000`

  Lv4: valueParam `1#1950\|7#10000`

  Lv5: valueParam `1#2100\|7#10000`

  Lv6: valueParam `1#2250\|7#10000`

  Lv7: valueParam `1#2400\|7#10000`

  Lv8: valueParam `1#2550\|7#10000`

  Lv9: valueParam `1#2700\|7#10000`

  Lv10: valueParam `1#2850\|7#10000`

  Lv11: valueParam `1#3000\|7#10000`

  Lv12: valueParam `1#3150\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 1 hit2~4 — Hit on left \| hit shake*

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

  element `109002221` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (2)</summary>

`109002218` FreezeFrame, `109002104` Fx

</details>

### Spinning Light — upgradable skill

<img src="../img/skill/tex_icon_skill_109002_03_6.png" width="48" alt="">

id `10900212` · JP 旋光 · internal 夏儿 - 技能

[Star Echo Skill] Deals {0} of ATK as Light DMG to enemies and pulls them in. Gains "Valor" for 8s. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Light DMG.

*Light can be anything but gentle. When it points at an enemy like a spear, no one can bear to look into its glare.*

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Minor skill: gather enemies, displacement — Implements push, pull, and area push/pull centered on a target*

  | Lv | duration |
  |---|---|
  | 1 | 0.085 s |
  | 2 | 0.085 s |
  | 3 | 0.085 s |
  | 4 | 0.085 s |
  | 5 | 0.085 s |
  | 6 | 0.085 s |
  | 7 | 0.085 s |
  | 8 | 0.085 s |
  | 9 | 0.085 s |
  | 10 | 0.085 s |
  | 11 | 0.085 s |
  | 12 | 0.085 s |

  <details><summary>raw data</summary>

  element `109002348` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill hit1~6 — Attack 1st hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40% of current ATK[0] of self |
  | 2 | none | 44% of current ATK[0] of self |
  | 3 | none | 48% of current ATK[0] of self |
  | 4 | none | 52% of current ATK[0] of self |
  | 5 | none | 56% of current ATK[0] of self |
  | 6 | none | 60% of current ATK[0] of self |
  | 7 | none | 64% of current ATK[0] of self |
  | 8 | none | 68% of current ATK[0] of self |
  | 9 | none | 72% of current ATK[0] of self |
  | 10 | none | 76% of current ATK[0] of self |
  | 11 | none | 80% of current ATK[0] of self |
  | 12 | none | 84% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109002045` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4000\|7#10000`

  Lv2: valueParam `1#4400\|7#10000`

  Lv3: valueParam `1#4800\|7#10000`

  Lv4: valueParam `1#5200\|7#10000`

  Lv5: valueParam `1#5600\|7#10000`

  Lv6: valueParam `1#6000\|7#10000`

  Lv7: valueParam `1#6400\|7#10000`

  Lv8: valueParam `1#6800\|7#10000`

  Lv9: valueParam `1#7200\|7#10000`

  Lv10: valueParam `1#7600\|7#10000`

  Lv11: valueParam `1#8000\|7#10000`

  Lv12: valueParam `1#8400\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - light hit — L2, about 0.1s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |
  | 6 | 1 s |
  | 7 | 1 s |
  | 8 | 1 s |
  | 9 | 1 s |
  | 10 | 1 s |
  | 11 | 1 s |
  | 12 | 1 s |

  <details><summary>raw data</summary>

  element `510008` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill hit7 — Attack 1st hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 60% of current ATK[0] of self |
  | 2 | none | 66% of current ATK[0] of self |
  | 3 | none | 72% of current ATK[0] of self |
  | 4 | none | 78% of current ATK[0] of self |
  | 5 | none | 84% of current ATK[0] of self |
  | 6 | none | 90% of current ATK[0] of self |
  | 7 | none | 96% of current ATK[0] of self |
  | 8 | none | 102% of current ATK[0] of self |
  | 9 | none | 108% of current ATK[0] of self |
  | 10 | none | 114% of current ATK[0] of self |
  | 11 | none | 120% of current ATK[0] of self |
  | 12 | none | 126% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109002116` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6000\|7#10000`

  Lv2: valueParam `1#6600\|7#10000`

  Lv3: valueParam `1#7200\|7#10000`

  Lv4: valueParam `1#7800\|7#10000`

  Lv5: valueParam `1#8400\|7#10000`

  Lv6: valueParam `1#9000\|7#10000`

  Lv7: valueParam `1#9600\|7#10000`

  Lv8: valueParam `1#10200\|7#10000`

  Lv9: valueParam `1#10800\|7#10000`

  Lv10: valueParam `1#11400\|7#10000`

  Lv11: valueParam `1#12000\|7#10000`

  Lv12: valueParam `1#12600\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - medium hit — L3, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |
  | 6 | 1 s |
  | 7 | 1 s |
  | 8 | 1 s |
  | 9 | 1 s |
  | 10 | 1 s |
  | 11 | 1 s |
  | 12 | 1 s |

  <details><summary>raw data</summary>

  element `510009` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill hit8~11 — Attack 1st hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40% of current ATK[0] of self |
  | 2 | none | 44% of current ATK[0] of self |
  | 3 | none | 48% of current ATK[0] of self |
  | 4 | none | 52% of current ATK[0] of self |
  | 5 | none | 56% of current ATK[0] of self |
  | 6 | none | 60% of current ATK[0] of self |
  | 7 | none | 64% of current ATK[0] of self |
  | 8 | none | 68% of current ATK[0] of self |
  | 9 | none | 72% of current ATK[0] of self |
  | 10 | none | 76% of current ATK[0] of self |
  | 11 | none | 80% of current ATK[0] of self |
  | 12 | none | 84% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109002155` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4000\|7#10000`

  Lv2: valueParam `1#4400\|7#10000`

  Lv3: valueParam `1#4800\|7#10000`

  Lv4: valueParam `1#5200\|7#10000`

  Lv5: valueParam `1#5600\|7#10000`

  Lv6: valueParam `1#6000\|7#10000`

  Lv7: valueParam `1#6400\|7#10000`

  Lv8: valueParam `1#6800\|7#10000`

  Lv9: valueParam `1#7200\|7#10000`

  Lv10: valueParam `1#7600\|7#10000`

  Lv11: valueParam `1#8000\|7#10000`

  Lv12: valueParam `1#8400\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive 1: minor skill hits increase ATK by 15% — Passive effect 1: buff marker*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |
  | 6 | 16 s |
  | 7 | 16 s |
  | 8 | 16 s |
  | 9 | 16 s |
  | 10 | 16 s |
  | 11 | 16 s |
  | 12 | 16 s |

  <details><summary>raw data</summary>

  element `109002181` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Increase physical ATK by 20% — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20% |
  | 2 | -1 (as stored) | 20% |
  | 3 | -1 (as stored) | 20% |
  | 4 | -1 (as stored) | 20% |
  | 5 | -1 (as stored) | 20% |
  | 6 | -1 (as stored) | 20% |
  | 7 | -1 (as stored) | 20% |
  | 8 | -1 (as stored) | 20% |
  | 9 | -1 (as stored) | 20% |
  | 10 | -1 (as stored) | 20% |
  | 11 | -1 (as stored) | 20% |
  | 12 | -1 (as stored) | 20% |

  <details><summary>raw data</summary>

  element `109002182` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff: super armor, 8s — Minor skill buff: gain super armor enhancement, 8s*

  | Lv | duration |
  |---|---|
  | 1 | 8 s |
  | 2 | 8 s |
  | 3 | 8 s |
  | 4 | 8 s |
  | 5 | 8 s |
  | 6 | 8 s |
  | 7 | 8 s |
  | 8 | 8 s |
  | 9 | 8 s |
  | 10 | 8 s |
  | 11 | 8 s |
  | 12 | 8 s |

  <details><summary>raw data</summary>

  element `109002157` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **InterruptionLevel flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Minor skill cast: assign 40 stagger resistance — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 98 |
  | 2 | 8 s | 98 |
  | 3 | 8 s | 98 |
  | 4 | 8 s | 98 |
  | 5 | 8 s | 98 |
  | 6 | 8 s | 98 |
  | 7 | 8 s | 98 |
  | 8 | 8 s | 98 |
  | 9 | 8 s | 98 |
  | 10 | 8 s | 98 |
  | 11 | 8 s | 98 |
  | 12 | 8 s | 98 |

  <details><summary>raw data</summary>

  element `109002379` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID InterruptionLevel, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Xia'er Tuning 2 — when gaining a super armor buff, self gains Light element damage amplification*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 1000 |
  | 2 | 15 s | 1000 |
  | 3 | 15 s | 1000 |
  | 4 | 15 s | 1000 |
  | 5 | 15 s | 1000 |
  | 6 | 15 s | 1000 |
  | 7 | 15 s | 1000 |
  | 8 | 15 s | 1000 |
  | 9 | 15 s | 1000 |
  | 10 | 15 s | 1000 |
  | 11 | 15 s | 1000 |
  | 12 | 15 s | 1000 |

  <details><summary>raw data</summary>

  element `109002437` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff: heavy attack 2 damage increased after E skill or ultimate*

  | Lv | duration |
  |---|---|
  | 1 | 8 s |
  | 2 | 8 s |
  | 3 | 8 s |
  | 4 | 8 s |
  | 5 | 8 s |
  | 6 | 8 s |
  | 7 | 8 s |
  | 8 | 8 s |
  | 9 | 8 s |
  | 10 | 8 s |
  | 11 | 8 s |
  | 12 | 8 s |

  <details><summary>raw data</summary>

  element `109002438` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

<details><summary>visual-only effects (4)</summary>

`109002127` FreezeFrame, `109002306` Fx, `109002215` FreezeFrame, `109002307` Fx

</details>

### Spear of Eternity — upgradable skill

<img src="../img/skill/tex_icon_skill_109002_01_6.png" width="48" alt="">

id `10900213` · JP 永世の槍 · internal 夏儿 - 大招

[Star Apex Ultimate] Deals total {0} of ATK as Light DMG to enemies. On hit, gains 1 Light Mark and grants self "Valor" for 8s.

*Light is hope, and the Pegasus Knight is its guardian. Gather the world's light and claim everlasting glory.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff: super armor, 8s — Minor skill buff: gain super armor enhancement, 8s*

  | Lv | duration |
  |---|---|
  | 1 | 8 s |
  | 2 | 8 s |
  | 3 | 8 s |
  | 4 | 8 s |
  | 5 | 8 s |
  | 6 | 8 s |
  | 7 | 8 s |
  | 8 | 8 s |
  | 9 | 8 s |
  | 10 | 8 s |
  | 11 | 8 s |
  | 12 | 8 s |

  <details><summary>raw data</summary>

  element `109002157` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **InterruptionLevel flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Minor skill cast: assign 40 stagger resistance — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 98 |
  | 2 | 8 s | 98 |
  | 3 | 8 s | 98 |
  | 4 | 8 s | 98 |
  | 5 | 8 s | 98 |
  | 6 | 8 s | 98 |
  | 7 | 8 s | 98 |
  | 8 | 8 s | 98 |
  | 9 | 8 s | 98 |
  | 10 | 8 s | 98 |
  | 11 | 8 s | 98 |
  | 12 | 8 s | 98 |

  <details><summary>raw data</summary>

  element `109002379` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID InterruptionLevel, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Xia'er Tuning 2 — when gaining a super armor buff, self gains Light element damage amplification*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 1000 |
  | 2 | 15 s | 1000 |
  | 3 | 15 s | 1000 |
  | 4 | 15 s | 1000 |
  | 5 | 15 s | 1000 |
  | 6 | 15 s | 1000 |
  | 7 | 15 s | 1000 |
  | 8 | 15 s | 1000 |
  | 9 | 15 s | 1000 |
  | 10 | 15 s | 1000 |
  | 11 | 15 s | 1000 |
  | 12 | 15 s | 1000 |

  <details><summary>raw data</summary>

  element `109002437` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff: heavy attack 2 damage increased after E skill or ultimate*

  | Lv | duration |
  |---|---|
  | 1 | 8 s |
  | 2 | 8 s |
  | 3 | 8 s |
  | 4 | 8 s |
  | 5 | 8 s |
  | 6 | 8 s |
  | 7 | 8 s |
  | 8 | 8 s |
  | 9 | 8 s |
  | 10 | 8 s |
  | 11 | 8 s |
  | 12 | 8 s |

  <details><summary>raw data</summary>

  element `109002438` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate skill hit1~4 — Damage base*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | current ATK[0] of self |
  | 2 | none | 110% of current ATK[0] of self |
  | 3 | none | 120% of current ATK[0] of self |
  | 4 | none | 130% of current ATK[0] of self |
  | 5 | none | 140% of current ATK[0] of self |
  | 6 | none | 150% of current ATK[0] of self |
  | 7 | none | 160% of current ATK[0] of self |
  | 8 | none | 170% of current ATK[0] of self |
  | 9 | none | 180% of current ATK[0] of self |
  | 10 | none | 190% of current ATK[0] of self |
  | 11 | none | 200% of current ATK[0] of self |
  | 12 | none | 210% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109002151` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#10000\|7#10000`

  Lv2: valueParam `1#11000\|7#10000`

  Lv3: valueParam `1#12000\|7#10000`

  Lv4: valueParam `1#13000\|7#10000`

  Lv5: valueParam `1#14000\|7#10000`

  Lv6: valueParam `1#15000\|7#10000`

  Lv7: valueParam `1#16000\|7#10000`

  Lv8: valueParam `1#17000\|7#10000`

  Lv9: valueParam `1#18000\|7#10000`

  Lv10: valueParam `1#19000\|7#10000`

  Lv11: valueParam `1#20000\|7#10000`

  Lv12: valueParam `1#21000\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - fire shot — L2, about 0.2s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |
  | 6 | 1 s |
  | 7 | 1 s |
  | 8 | 1 s |
  | 9 | 1 s |
  | 10 | 1 s |
  | 11 | 1 s |
  | 12 | 1 s |

  <details><summary>raw data</summary>

  element `510003` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Light Attribute Resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |
  | 6 | 1 s |
  | 7 | 1 s |
  | 8 | 1 s |
  | 9 | 1 s |
  | 10 | 1 s |
  | 11 | 1 s |
  | 12 | 1 s |

  <details><summary>raw data</summary>

  element `950` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate skill hit5/7~11 — Damage base*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 140% of current ATK[0] of self |
  | 2 | none | 154% of current ATK[0] of self |
  | 3 | none | 168% of current ATK[0] of self |
  | 4 | none | 182% of current ATK[0] of self |
  | 5 | none | 196% of current ATK[0] of self |
  | 6 | none | 210% of current ATK[0] of self |
  | 7 | none | 224% of current ATK[0] of self |
  | 8 | none | 238% of current ATK[0] of self |
  | 9 | none | 252% of current ATK[0] of self |
  | 10 | none | 266% of current ATK[0] of self |
  | 11 | none | 280% of current ATK[0] of self |
  | 12 | none | 294% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109002056` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14000\|7#10000`

  Lv2: valueParam `1#15400\|7#10000`

  Lv3: valueParam `1#16800\|7#10000`

  Lv4: valueParam `1#18200\|7#10000`

  Lv5: valueParam `1#19600\|7#10000`

  Lv6: valueParam `1#21000\|7#10000`

  Lv7: valueParam `1#22400\|7#10000`

  Lv8: valueParam `1#23800\|7#10000`

  Lv9: valueParam `1#25200\|7#10000`

  Lv10: valueParam `1#26600\|7#10000`

  Lv11: valueParam `1#28000\|7#10000`

  Lv12: valueParam `1#29400\|7#10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate: gather enemies, displacement 2 — Implements push, pull, and area push/pull centered on a target*

  | Lv | duration |
  |---|---|
  | 1 | 0.12 s |
  | 2 | 0.12 s |
  | 3 | 0.12 s |
  | 4 | 0.12 s |
  | 5 | 0.12 s |
  | 6 | 0.12 s |
  | 7 | 0.12 s |
  | 8 | 0.12 s |
  | 9 | 0.12 s |
  | 10 | 0.12 s |
  | 11 | 0.12 s |
  | 12 | 0.12 s |

  <details><summary>raw data</summary>

  element `109002347` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate skill hit6 — Damage base*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 300% of current ATK[0] of self |
  | 2 | none | 330% of current ATK[0] of self |
  | 3 | none | 360% of current ATK[0] of self |
  | 4 | none | 390% of current ATK[0] of self |
  | 5 | none | 420% of current ATK[0] of self |
  | 6 | none | 450% of current ATK[0] of self |
  | 7 | none | 480% of current ATK[0] of self |
  | 8 | none | 510% of current ATK[0] of self |
  | 9 | none | 540% of current ATK[0] of self |
  | 10 | none | 570% of current ATK[0] of self |
  | 11 | none | 600% of current ATK[0] of self |
  | 12 | none | 630% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109002371` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#30000\|7#10000`

  Lv2: valueParam `1#33000\|7#10000`

  Lv3: valueParam `1#36000\|7#10000`

  Lv4: valueParam `1#39000\|7#10000`

  Lv5: valueParam `1#42000\|7#10000`

  Lv6: valueParam `1#45000\|7#10000`

  Lv7: valueParam `1#48000\|7#10000`

  Lv8: valueParam `1#51000\|7#10000`

  Lv9: valueParam `1#54000\|7#10000`

  Lv10: valueParam `1#57000\|7#10000`

  Lv11: valueParam `1#60000\|7#10000`

  Lv12: valueParam `1#63000\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - heavy hit — L5, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |
  | 6 | 1 s |
  | 7 | 1 s |
  | 8 | 1 s |
  | 9 | 1 s |
  | 10 | 1 s |
  | 11 | 1 s |
  | 12 | 1 s |

  <details><summary>raw data</summary>

  element `510010` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger - ultimate consumes 3 stacks of Resonance — Refund 1 stack of Light*
  - condition 8 with param 46
  - condition 11 with param 4
  - then applies element `950`: **Stack** · re-apply: stack (叠加) — *Developer note (machine-translated): Light Attribute Resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | 3 s |
  | 2 | 3 s |
  | 3 | 3 s |
  | 4 | 3 s |
  | 5 | 3 s |
  | 6 | 3 s |
  | 7 | 3 s |
  | 8 | 3 s |
  | 9 | 3 s |
  | 10 | 3 s |
  | 11 | 3 s |
  | 12 | 3 s |

  <details><summary>raw data</summary>

  element `109002388` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

<details><summary>visual-only effects (4)</summary>

`109002346` Fx, `109002149` FreezeFrame, `109002115` Fx, `109002055` FreezeFrame

</details>

### Wave Step — upgradable skill

<img src="../img/skill/tex_icon_skill_109002_07_6.png" width="48" alt="">

id `10900221` · JP 踏波 · internal 入场技能

[Starflash Switch] Triggers on entering the field. Charges up, then rushes forward and throws a spear, dealing {0} of ATK as Light DMG to enemies. Press the attack button within a short time to perform the 5th Normal Attack hit directly.  [Counter Attack] Deals {1} of ATK as Water DMG.  [Perfect Guard] Can guard against this attack and counter, dealing {2} of ATK as Water DMG.

*Where Pegasus goes, light follows.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry skill hit1 — Unenhanced*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 50% of current ATK[0] of self |
  | 2 | none | 55% of current ATK[0] of self |
  | 3 | none | 60% of current ATK[0] of self |
  | 4 | none | 65% of current ATK[0] of self |
  | 5 | none | 70% of current ATK[0] of self |
  | 6 | none | 75% of current ATK[0] of self |
  | 7 | none | 80% of current ATK[0] of self |
  | 8 | none | 85% of current ATK[0] of self |
  | 9 | none | 90% of current ATK[0] of self |
  | 10 | none | 95% of current ATK[0] of self |
  | 11 | none | current ATK[0] of self |
  | 12 | none | 105% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109002366` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5000\|7#10000`

  Lv2: valueParam `1#5500\|7#10000`

  Lv3: valueParam `1#6000\|7#10000`

  Lv4: valueParam `1#6500\|7#10000`

  Lv5: valueParam `1#7000\|7#10000`

  Lv6: valueParam `1#7500\|7#10000`

  Lv7: valueParam `1#8000\|7#10000`

  Lv8: valueParam `1#8500\|7#10000`

  Lv9: valueParam `1#9000\|7#10000`

  Lv10: valueParam `1#9500\|7#10000`

  Lv11: valueParam `1#10000\|7#10000`

  Lv12: valueParam `1#10500\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry skill hit2/4~6 — Unenhanced*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self |
  | 2 | none | 38.5% of current ATK[0] of self |
  | 3 | none | 42% of current ATK[0] of self |
  | 4 | none | 45.5% of current ATK[0] of self |
  | 5 | none | 49% of current ATK[0] of self |
  | 6 | none | 52.5% of current ATK[0] of self |
  | 7 | none | 56% of current ATK[0] of self |
  | 8 | none | 59.5% of current ATK[0] of self |
  | 9 | none | 63% of current ATK[0] of self |
  | 10 | none | 66.5% of current ATK[0] of self |
  | 11 | none | 70% of current ATK[0] of self |
  | 12 | none | 73.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109002363` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3500\|7#10000`

  Lv2: valueParam `1#3850\|7#10000`

  Lv3: valueParam `1#4200\|7#10000`

  Lv4: valueParam `1#4550\|7#10000`

  Lv5: valueParam `1#4900\|7#10000`

  Lv6: valueParam `1#5250\|7#10000`

  Lv7: valueParam `1#5600\|7#10000`

  Lv8: valueParam `1#5950\|7#10000`

  Lv9: valueParam `1#6300\|7#10000`

  Lv10: valueParam `1#6650\|7#10000`

  Lv11: valueParam `1#7000\|7#10000`

  Lv12: valueParam `1#7350\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry skill hit 3 — Large damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 70% of current ATK[0] of self |
  | 2 | none | 77% of current ATK[0] of self |
  | 3 | none | 84% of current ATK[0] of self |
  | 4 | none | 91% of current ATK[0] of self |
  | 5 | none | 98% of current ATK[0] of self |
  | 6 | none | 105% of current ATK[0] of self |
  | 7 | none | 112% of current ATK[0] of self |
  | 8 | none | 119% of current ATK[0] of self |
  | 9 | none | 126% of current ATK[0] of self |
  | 10 | none | 133% of current ATK[0] of self |
  | 11 | none | 140% of current ATK[0] of self |
  | 12 | none | 147% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109002373` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7000\|7#10000`

  Lv2: valueParam `1#7700\|7#10000`

  Lv3: valueParam `1#8400\|7#10000`

  Lv4: valueParam `1#9100\|7#10000`

  Lv5: valueParam `1#9800\|7#10000`

  Lv6: valueParam `1#10500\|7#10000`

  Lv7: valueParam `1#11200\|7#10000`

  Lv8: valueParam `1#11900\|7#10000`

  Lv9: valueParam `1#12600\|7#10000`

  Lv10: valueParam `1#13300\|7#10000`

  Lv11: valueParam `1#14000\|7#10000`

  Lv12: valueParam `1#14700\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - fire shot — L2, about 0.2s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |
  | 6 | 1 s |
  | 7 | 1 s |
  | 8 | 1 s |
  | 9 | 1 s |
  | 10 | 1 s |
  | 11 | 1 s |
  | 12 | 1 s |

  <details><summary>raw data</summary>

  element `510003` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - medium hit — L3, 0.5s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |
  | 6 | 1 s |
  | 7 | 1 s |
  | 8 | 1 s |
  | 9 | 1 s |
  | 10 | 1 s |
  | 11 | 1 s |
  | 12 | 1 s |

  <details><summary>raw data</summary>

  element `510009` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

<details><summary>visual-only effects (4)</summary>

`109002304` Fx, `109002368` FreezeFrame, `109002369` FreezeFrame, `109002093` Fx

</details>

### Pegasus Knight — passive

<img src="../img/skill/tex_icon_skill_109002_05_6.png" width="48" alt="">

id `10900261` · JP ペガサスナイト · internal 星赐

When the final hit of a Star Echo Skill lands, increases own ATK by 20% for 16s.

*The final blow. Gather light at the spear's tip and break through every obstacle.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive 1 attack buff marker — Heavy attack final hit detection*

  duration: 1

  <details><summary>raw data</summary>

  element `109002180` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_109002_06_6.png" width="48" alt="">

id `10900262` · JP パッシブスキル2 · internal 被动技能2

When the final hit of a Star Echo Skill lands, increases own ATK by 20% for 16s.
