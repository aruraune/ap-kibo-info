# Morwyn

<img src="../img/char/109001.png" width="256" alt="Morwyn">

JP モーレン · id `109001` · element Lightning · rarity 4 · role Attacker, Mark EX, Normal Attack

> The Averian throne, heir to House Halkon, and player of the sword's soul: I am Morwyn Halkon, and I greet you on behalf of my house. Let us walk together until the day the end comes.

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Azaley](../kibo/Azaley.md) · Bond Kibo: [Azaley](../kibo/Azaley.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Halkon Sword Dance — upgradable skill

<img src="../img/skill/tex_icon_skill_109001_00_7.png" width="48" alt="">

id `10900101` · JP ハクオン剣舞 · internal 末音 - 普通攻击

[Normal Attack] Performs up to 5 consecutive hits, dealing up to {0} of ATK as Lightning DMG and up to {1} of ATK as Wind DMG. While "Glimmer" is active, the 4th hit can consume 1 Lightning Mark to deal EX DMG 1 time. Gains 1 Lightning Mark when the 5th hit lands.  [Charged Attack] Deals {2} of ATK as Lightning DMG. While holding a Lightning Mark, restores 1 Star Apex Charge per 1 hit.  [Dash Attack] Deals {3} of ATK as Lightning DMG.  [Jump Attack] Deals {4} of ATK as Lightning DMG.

*I swear it in the name of Halkon.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic attack 1 \| Lightning \| Left — Hit on left \| hit shake*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 14% of current ATK[0] of self |
  | 2 | none | 15.4% of current ATK[0] of self |
  | 3 | none | 16.8% of current ATK[0] of self |
  | 4 | none | 18.2% of current ATK[0] of self |
  | 5 | none | 19.6% of current ATK[0] of self |
  | 6 | none | 21% of current ATK[0] of self |
  | 7 | none | 22.4% of current ATK[0] of self |
  | 8 | none | 23.8% of current ATK[0] of self |
  | 9 | none | 25.2% of current ATK[0] of self |
  | 10 | none | 26.6% of current ATK[0] of self |
  | 11 | none | 28% of current ATK[0] of self |
  | 12 | none | 29.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109001081` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1400\|7#10000`

  Lv2: valueParam `1#1540\|7#10000`

  Lv3: valueParam `1#1680\|7#10000`

  Lv4: valueParam `1#1820\|7#10000`

  Lv5: valueParam `1#1960\|7#10000`

  Lv6: valueParam `1#2100\|7#10000`

  Lv7: valueParam `1#2240\|7#10000`

  Lv8: valueParam `1#2380\|7#10000`

  Lv9: valueParam `1#2520\|7#10000`

  Lv10: valueParam `1#2660\|7#10000`

  Lv11: valueParam `1#2800\|7#10000`

  Lv12: valueParam `1#2940\|7#10000`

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
  *Developer note (machine-translated): Basic attack 1 \| Wind \| Right — Attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 14% of current ATK[0] of self |
  | 2 | none | 15.4% of current ATK[0] of self |
  | 3 | none | 16.8% of current ATK[0] of self |
  | 4 | none | 18.2% of current ATK[0] of self |
  | 5 | none | 19.6% of current ATK[0] of self |
  | 6 | none | 21% of current ATK[0] of self |
  | 7 | none | 22.4% of current ATK[0] of self |
  | 8 | none | 23.8% of current ATK[0] of self |
  | 9 | none | 25.2% of current ATK[0] of self |
  | 10 | none | 26.6% of current ATK[0] of self |
  | 11 | none | 28% of current ATK[0] of self |
  | 12 | none | 29.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109001306` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1400\|7#10000`

  Lv2: valueParam `1#1540\|7#10000`

  Lv3: valueParam `1#1680\|7#10000`

  Lv4: valueParam `1#1820\|7#10000`

  Lv5: valueParam `1#1960\|7#10000`

  Lv6: valueParam `1#2100\|7#10000`

  Lv7: valueParam `1#2240\|7#10000`

  Lv8: valueParam `1#2380\|7#10000`

  Lv9: valueParam `1#2520\|7#10000`

  Lv10: valueParam `1#2660\|7#10000`

  Lv11: valueParam `1#2800\|7#10000`

  Lv12: valueParam `1#2940\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Extreme counter hit1~3 — 2nd hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK[0] of self |
  | 2 | none | 10% of current ATK[0] of self |
  | 3 | none | 10% of current ATK[0] of self |
  | 4 | none | 10% of current ATK[0] of self |
  | 5 | none | 10% of current ATK[0] of self |
  | 6 | none | 10% of current ATK[0] of self |
  | 7 | none | 10% of current ATK[0] of self |
  | 8 | none | 10% of current ATK[0] of self |
  | 9 | none | 10% of current ATK[0] of self |
  | 10 | none | 10% of current ATK[0] of self |
  | 11 | none | 10% of current ATK[0] of self |
  | 12 | none | 10% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109001251` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crystal buff — Crystal buff*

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

  element `109001270` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **InterruptionLevel flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive: stagger resistance increased by 1 level*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 10 |
  | 2 | -1 (as stored) | 10 |
  | 3 | -1 (as stored) | 10 |
  | 4 | -1 (as stored) | 10 |
  | 5 | -1 (as stored) | 10 |
  | 6 | -1 (as stored) | 10 |
  | 7 | -1 (as stored) | 10 |
  | 8 | -1 (as stored) | 10 |
  | 9 | -1 (as stored) | 10 |
  | 10 | -1 (as stored) | 10 |
  | 11 | -1 (as stored) | 10 |
  | 12 | -1 (as stored) | 10 |

  <details><summary>raw data</summary>

  element `109001365` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID InterruptionLevel, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **MASTERY +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): 6-string: overlimit intensity increased by 3 stacks*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 10% |
  | 2 | 8 s | 10% |
  | 3 | 8 s | 10% |
  | 4 | 8 s | 10% |
  | 5 | 8 s | 10% |
  | 6 | 8 s | 10% |
  | 7 | 8 s | 10% |
  | 8 | 8 s | 10% |
  | 9 | 8 s | 10% |
  | 10 | 8 s | 10% |
  | 11 | 8 s | 10% |
  | 12 | 8 s | 10% |

  <details><summary>raw data</summary>

  element `109001372` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

<details><summary>visual-only effects (4)</summary>

`109001138` Fx, `109001307` FreezeFrame, `109001252` FreezeFrame, `109001253` Fx

</details>

### Surging Thunder — upgradable skill

<img src="../img/skill/tex_icon_skill_109001_03_7.png" width="48" alt="">

id `10900112` · JP 躍動せし雷轟 · internal 末音 - 技能

[Star Echo Skill] Can store up to 2 charges. Deals {0} of ATK as Lightning DMG to enemies. Press the attack button again during the skill to follow up for {1} of ATK as Lightning DMG. Also gains "Glimmer" for 8s. On hit, can consume 1 Lightning Mark to deal EX DMG 1 time. After the follow-up, can transition into the 4th Normal Attack hit. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {2} of ATK as Lightning DMG.

*The blade holds the breath of thunder.*

**Cooldown in battle:** 15 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill 3 attack — Attack 1st hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 36% of current ATK[0] of self |
  | 2 | none | 39.6% of current ATK[0] of self |
  | 3 | none | 43.2% of current ATK[0] of self |
  | 4 | none | 46.8% of current ATK[0] of self |
  | 5 | none | 50.4% of current ATK[0] of self |
  | 6 | none | 54% of current ATK[0] of self |
  | 7 | none | 57.6% of current ATK[0] of self |
  | 8 | none | 61.2% of current ATK[0] of self |
  | 9 | none | 64.8% of current ATK[0] of self |
  | 10 | none | 68.4% of current ATK[0] of self |
  | 11 | none | 72% of current ATK[0] of self |
  | 12 | none | 75.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109001033` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3600\|7#10000`

  Lv2: valueParam `1#3960\|7#10000`

  Lv3: valueParam `1#4320\|7#10000`

  Lv4: valueParam `1#4680\|7#10000`

  Lv5: valueParam `1#5040\|7#10000`

  Lv6: valueParam `1#5400\|7#10000`

  Lv7: valueParam `1#5760\|7#10000`

  Lv8: valueParam `1#6120\|7#10000`

  Lv9: valueParam `1#6480\|7#10000`

  Lv10: valueParam `1#6840\|7#10000`

  Lv11: valueParam `1#7200\|7#10000`

  Lv12: valueParam `1#7560\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill 3 attack — Attack 1st hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 36% of current ATK[0] of self |
  | 2 | none | 39.6% of current ATK[0] of self |
  | 3 | none | 43.2% of current ATK[0] of self |
  | 4 | none | 46.8% of current ATK[0] of self |
  | 5 | none | 50.4% of current ATK[0] of self |
  | 6 | none | 54% of current ATK[0] of self |
  | 7 | none | 57.6% of current ATK[0] of self |
  | 8 | none | 61.2% of current ATK[0] of self |
  | 9 | none | 64.8% of current ATK[0] of self |
  | 10 | none | 68.4% of current ATK[0] of self |
  | 11 | none | 72% of current ATK[0] of self |
  | 12 | none | 75.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109001121` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3600\|7#10000`

  Lv2: valueParam `1#3960\|7#10000`

  Lv3: valueParam `1#4320\|7#10000`

  Lv4: valueParam `1#4680\|7#10000`

  Lv5: valueParam `1#5040\|7#10000`

  Lv6: valueParam `1#5400\|7#10000`

  Lv7: valueParam `1#5760\|7#10000`

  Lv8: valueParam `1#6120\|7#10000`

  Lv9: valueParam `1#6480\|7#10000`

  Lv10: valueParam `1#6840\|7#10000`

  Lv11: valueParam `1#7200\|7#10000`

  Lv12: valueParam `1#7560\|7#10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill: Lightning Echo 60 stacks, 1~3 attack hit — Attack 1st hit*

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

  element `109001346` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Skill: Lightning Echo 60 stacks, final 1 hit*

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

  element `109001348` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (2)</summary>

`109001257` Fx, `109001259` FreezeFrame

</details>

### Grand Sword Dance — upgradable skill

<img src="../img/skill/tex_icon_skill_109001_01_7.png" width="48" alt="">

id `10900113` · JP 華麗なる剣舞楽章 · internal 末音 - 大招

[Star Apex Ultimate] Deals {0} of ATK as Lightning DMG to enemies over multiple hits. Can consume up to 2 Lightning Mark and up to 2 Wind Mark. Consumes all Marks of 1 element per 1 activation and deals EX DMG of that element. Can trigger up to 2 times. Using a Star Apex Ultimate immediately resets Star Echo Skill cooldown.

*A graceful dance and dazzling swordplay carry a crisp chill.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate - Combo - Small Damage — Damage base*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 54% of current ATK[0] of self |
  | 2 | none | 59.4% of current ATK[0] of self |
  | 3 | none | 64.8% of current ATK[0] of self |
  | 4 | none | 70.2% of current ATK[0] of self |
  | 5 | none | 75.6% of current ATK[0] of self |
  | 6 | none | 81% of current ATK[0] of self |
  | 7 | none | 86.4% of current ATK[0] of self |
  | 8 | none | 91.8% of current ATK[0] of self |
  | 9 | none | 97.2% of current ATK[0] of self |
  | 10 | none | 102.6% of current ATK[0] of self |
  | 11 | none | 108% of current ATK[0] of self |
  | 12 | none | 113.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109001133` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5400\|7#10000`

  Lv2: valueParam `1#5940\|7#10000`

  Lv3: valueParam `1#6480\|7#10000`

  Lv4: valueParam `1#7020\|7#10000`

  Lv5: valueParam `1#7560\|7#10000`

  Lv6: valueParam `1#8100\|7#10000`

  Lv7: valueParam `1#8640\|7#10000`

  Lv8: valueParam `1#9180\|7#10000`

  Lv9: valueParam `1#9720\|7#10000`

  Lv10: valueParam `1#10260\|7#10000`

  Lv11: valueParam `1#10800\|7#10000`

  Lv12: valueParam `1#11340\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate - Large Damage — Damage base*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 90% of current ATK[0] of self |
  | 2 | none | 99% of current ATK[0] of self |
  | 3 | none | 108% of current ATK[0] of self |
  | 4 | none | 117% of current ATK[0] of self |
  | 5 | none | 126% of current ATK[0] of self |
  | 6 | none | 135% of current ATK[0] of self |
  | 7 | none | 144% of current ATK[0] of self |
  | 8 | none | 153% of current ATK[0] of self |
  | 9 | none | 162% of current ATK[0] of self |
  | 10 | none | 171% of current ATK[0] of self |
  | 11 | none | 180% of current ATK[0] of self |
  | 12 | none | 189% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109001173` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#9000\|7#10000`

  Lv2: valueParam `1#9900\|7#10000`

  Lv3: valueParam `1#10800\|7#10000`

  Lv4: valueParam `1#11700\|7#10000`

  Lv5: valueParam `1#12600\|7#10000`

  Lv6: valueParam `1#13500\|7#10000`

  Lv7: valueParam `1#14400\|7#10000`

  Lv8: valueParam `1#15300\|7#10000`

  Lv9: valueParam `1#16200\|7#10000`

  Lv10: valueParam `1#17100\|7#10000`

  Lv11: valueParam `1#18000\|7#10000`

  Lv12: valueParam `1#18900\|7#10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume up to 2 stacks of Lightning Resonance*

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

  element `109001360` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: coexist (共存)
  *Developer note (machine-translated): Lightning-attribute overdrive*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |
  | 6 | 0.1 s |
  | 7 | 0.1 s |
  | 8 | 0.1 s |
  | 9 | 0.1 s |
  | 10 | 0.1 s |
  | 11 | 0.1 s |
  | 12 | 0.1 s |

  <details><summary>raw data</summary>

  element `299` (ConfigTBuffElementParams) · combineType Coexist, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Lightning-attribute overdrive damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 6 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 7 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 8 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 9 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 10 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 11 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |
  | 12 | none | `source.CONSUME_PACK_ELEMENT_COUNT [250]*source.ATK[0]*4000/10000` |

  <details><summary>raw data</summary>

  element `296` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Lightning-attribute overdrive*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |
  | 6 | 0.1 s |
  | 7 | 0.1 s |
  | 8 | 0.1 s |
  | 9 | 0.1 s |
  | 10 | 0.1 s |
  | 11 | 0.1 s |
  | 12 | 0.1 s |

  <details><summary>raw data</summary>

  element `294` (ConfigTTriggerElementParams) · combineType Coexist, elementType TriggerElement

  </details>

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lightning-attribute overdrive defense percentage penetration*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 2 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 3 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 4 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 5 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 6 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 7 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 8 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 9 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 10 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 11 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |
  | 12 | 15 s | `source.CONSUME_PACK_ELEMENT_COUNT [250]*30` |

  <details><summary>raw data</summary>

  element `293` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 107207 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume up to 2 stacks of Wind Resonance*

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

  element `109001361` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: coexist (共存)
  *Developer note (machine-translated): Anemo overdrive — 1*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |
  | 6 | 0.1 s |
  | 7 | 0.1 s |
  | 8 | 0.1 s |
  | 9 | 0.1 s |
  | 10 | 0.1 s |
  | 11 | 0.1 s |
  | 12 | 0.1 s |

  <details><summary>raw data</summary>

  element `799` (ConfigTBuffElementParams) · combineType Coexist, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Anemo overdrive damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |
  | 6 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |
  | 7 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |
  | 8 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |
  | 9 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |
  | 10 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |
  | 11 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |
  | 12 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*source.ATK[0]*4000/10000` |

  <details><summary>raw data</summary>

  element `796` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Anemo overdrive energy recovery trigger*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |
  | 6 | 0.1 s |
  | 7 | 0.1 s |
  | 8 | 0.1 s |
  | 9 | 0.1 s |
  | 10 | 0.1 s |
  | 11 | 0.1 s |
  | 12 | 0.1 s |

  <details><summary>raw data</summary>

  element `794` (ConfigTTriggerElementParams) · combineType Coexist, elementType TriggerElement

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): Anemo overdrive energy recovery*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |
  | 6 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |
  | 7 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |
  | 8 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |
  | 9 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |
  | 10 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |
  | 11 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |
  | 12 | none | `source.CONSUME_PACK_ELEMENT_COUNT [750]*3000/10000` |

  <details><summary>raw data</summary>

  element `793` (ConfigTSpElementParams) · combineType Coexist, elementType SpElement

  cooldown change (SetCoolDown): formula 107203 `source.CONSUME_PACK_ELEMENT_COUNT [M]*I/10000`

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): Reduce CD — Reduce CD*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | -2000% |
  | 2 | none | -2000% |
  | 3 | none | -2000% |
  | 4 | none | -2000% |
  | 5 | none | -2000% |
  | 6 | none | -2000% |
  | 7 | none | -2000% |
  | 8 | none | -2000% |
  | 9 | none | -2000% |
  | 10 | none | -2000% |
  | 11 | none | -2000% |
  | 12 | none | -2000% |

  <details><summary>raw data</summary>

  element `109001171` (ConfigTSpElementParams) · combineType Coexist, combineNumber -1, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - impact short — L2, about 1.5s*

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

  element `510005` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 6th String: Clear enhancement effects after using Ultimate — It doesn't matter if 0th String is placed in the Ultimate*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |
  | 2 | 0.1 s |
  | 3 | 0.1 s |
  | 4 | 0.1 s |
  | 5 | 0.1 s |
  | 6 | 0.1 s |
  | 7 | 0.1 s |
  | 8 | 0.1 s |
  | 9 | 0.1 s |
  | 10 | 0.1 s |
  | 11 | 0.1 s |
  | 12 | 0.1 s |

  <details><summary>raw data</summary>

  element `109001375` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **MASTERY +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): 6-string: overlimit intensity increased by 3 stacks*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 10% |
  | 2 | 8 s | 10% |
  | 3 | 8 s | 10% |
  | 4 | 8 s | 10% |
  | 5 | 8 s | 10% |
  | 6 | 8 s | 10% |
  | 7 | 8 s | 10% |
  | 8 | 8 s | 10% |
  | 9 | 8 s | 10% |
  | 10 | 8 s | 10% |
  | 11 | 8 s | 10% |
  | 12 | 8 s | 10% |

  <details><summary>raw data</summary>

  element `109001372` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

<details><summary>visual-only effects (3)</summary>

`109001163` Fx, `109001331` FreezeFrame, `109001176` Fx

</details>

### Gale Spin — upgradable skill

<img src="../img/skill/tex_icon_skill_109001_07_7.png" width="48" alt="">

id `10900121` · JP 烈風旋 · internal 入场技能

[Starflash Switch] Triggers on entering the field. Deals {0} of ATK as Lightning DMG. After using a Starflash Switch, using a Normal Attack triggers a follow-up, dealing {1} of ATK as Lightning DMG and granting "Glimmer" for 8s. On hit, can consume 1 Lightning Mark to deal EX DMG 1 time. After the follow-up, can transition into the 4th Normal Attack hit.  [Counter Attack] Deals {2} of ATK as Lightning DMG and grants "Glimmer" for 8s.  [Perfect Parry] Can guard against this attack and counter, dealing {3} of ATK as Lightning DMG. While "Glimmer" is active, can consume 1 Lightning Mark on hit to deal EX DMG 1 time.

*Rise like a storm.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry 1~3 hit — Attack 1st hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 45% of current ATK[0] of self |
  | 2 | none | 49.5% of current ATK[0] of self |
  | 3 | none | 54% of current ATK[0] of self |
  | 4 | none | 58.5% of current ATK[0] of self |
  | 5 | none | 63% of current ATK[0] of self |
  | 6 | none | 67.5% of current ATK[0] of self |
  | 7 | none | 72% of current ATK[0] of self |
  | 8 | none | 76.5% of current ATK[0] of self |
  | 9 | none | 81% of current ATK[0] of self |
  | 10 | none | 85.5% of current ATK[0] of self |
  | 11 | none | 90% of current ATK[0] of self |
  | 12 | none | 94.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109001349` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4500\|7#10000`

  Lv2: valueParam `1#4950\|7#10000`

  Lv3: valueParam `1#5400\|7#10000`

  Lv4: valueParam `1#5850\|7#10000`

  Lv5: valueParam `1#6300\|7#10000`

  Lv6: valueParam `1#6750\|7#10000`

  Lv7: valueParam `1#7200\|7#10000`

  Lv8: valueParam `1#7650\|7#10000`

  Lv9: valueParam `1#8100\|7#10000`

  Lv10: valueParam `1#8550\|7#10000`

  Lv11: valueParam `1#9000\|7#10000`

  Lv12: valueParam `1#9450\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry hit 4 — Attack 1st hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 45% of current ATK[0] of self |
  | 2 | none | 49.5% of current ATK[0] of self |
  | 3 | none | 54% of current ATK[0] of self |
  | 4 | none | 58.5% of current ATK[0] of self |
  | 5 | none | 63% of current ATK[0] of self |
  | 6 | none | 67.5% of current ATK[0] of self |
  | 7 | none | 72% of current ATK[0] of self |
  | 8 | none | 76.5% of current ATK[0] of self |
  | 9 | none | 81% of current ATK[0] of self |
  | 10 | none | 85.5% of current ATK[0] of self |
  | 11 | none | 90% of current ATK[0] of self |
  | 12 | none | 94.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109001350` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4500\|7#10000`

  Lv2: valueParam `1#4950\|7#10000`

  Lv3: valueParam `1#5400\|7#10000`

  Lv4: valueParam `1#5850\|7#10000`

  Lv5: valueParam `1#6300\|7#10000`

  Lv6: valueParam `1#6750\|7#10000`

  Lv7: valueParam `1#7200\|7#10000`

  Lv8: valueParam `1#7650\|7#10000`

  Lv9: valueParam `1#8100\|7#10000`

  Lv10: valueParam `1#8550\|7#10000`

  Lv11: valueParam `1#9000\|7#10000`

  Lv12: valueParam `1#9450\|7#10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry, Tuning sufficient 1~3 hit — Attack 1st hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 45% of current ATK[0] of self |
  | 2 | none | 49.5% of current ATK[0] of self |
  | 3 | none | 54% of current ATK[0] of self |
  | 4 | none | 58.5% of current ATK[0] of self |
  | 5 | none | 63% of current ATK[0] of self |
  | 6 | none | 67.5% of current ATK[0] of self |
  | 7 | none | 72% of current ATK[0] of self |
  | 8 | none | 76.5% of current ATK[0] of self |
  | 9 | none | 81% of current ATK[0] of self |
  | 10 | none | 85.5% of current ATK[0] of self |
  | 11 | none | 90% of current ATK[0] of self |
  | 12 | none | 94.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109001356` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4500\|7#10000`

  Lv2: valueParam `1#4950\|7#10000`

  Lv3: valueParam `1#5400\|7#10000`

  Lv4: valueParam `1#5850\|7#10000`

  Lv5: valueParam `1#6300\|7#10000`

  Lv6: valueParam `1#6750\|7#10000`

  Lv7: valueParam `1#7200\|7#10000`

  Lv8: valueParam `1#7650\|7#10000`

  Lv9: valueParam `1#8100\|7#10000`

  Lv10: valueParam `1#8550\|7#10000`

  Lv11: valueParam `1#9000\|7#10000`

  Lv12: valueParam `1#9450\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry, Tuning sufficient hit 4 — Attack 1st hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 45% of current ATK[0] of self |
  | 2 | none | 49.5% of current ATK[0] of self |
  | 3 | none | 54% of current ATK[0] of self |
  | 4 | none | 58.5% of current ATK[0] of self |
  | 5 | none | 63% of current ATK[0] of self |
  | 6 | none | 67.5% of current ATK[0] of self |
  | 7 | none | 72% of current ATK[0] of self |
  | 8 | none | 76.5% of current ATK[0] of self |
  | 9 | none | 81% of current ATK[0] of self |
  | 10 | none | 85.5% of current ATK[0] of self |
  | 11 | none | 90% of current ATK[0] of self |
  | 12 | none | 94.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `109001358` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4500\|7#10000`

  Lv2: valueParam `1#4950\|7#10000`

  Lv3: valueParam `1#5400\|7#10000`

  Lv4: valueParam `1#5850\|7#10000`

  Lv5: valueParam `1#6300\|7#10000`

  Lv6: valueParam `1#6750\|7#10000`

  Lv7: valueParam `1#7200\|7#10000`

  Lv8: valueParam `1#7650\|7#10000`

  Lv9: valueParam `1#8100\|7#10000`

  Lv10: valueParam `1#8550\|7#10000`

  Lv11: valueParam `1#9000\|7#10000`

  Lv12: valueParam `1#9450\|7#10000`

  </details>

### Glory of House Halkon — passive

<img src="../img/skill/tex_icon_skill_109001_05_7.png" width="48" alt="">

id `10900161` · JP ハクオンの栄光 · internal 星赐

Increases own final EX DMG by 20%. While "Glimmer" is active, increases own Stagger RES by 1 level.

*Push past your limits! This sword will cut through every restraint!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): New Passive: Overdrive damage increased*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `109001316` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_109001_06_7.png" width="48" alt="">

id `10900162` · JP パッシブスキル2 · internal 被动技能2
