# Mitty

<img src="../img/char/108003.png" width="256" alt="Mitty">

JP ミィティ · id `108003` · element Lightning · rarity 3 · role Apply Mark, Charged Attack

> Hmph. Take a good look at what a future Wingfolk warrior can do!  And don't get the wrong idea, okay? I'm just giving you a little help to repay you for protecting the valley!

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Flammy](../kibo/Flammy.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Sky-Splitting Arrow — upgradable skill

<img src="../img/skill/tex_icon_skill_108003_00_7.png" width="48" alt="">

id `10800301` · JP 破空の矢 · internal 米蒂_普通攻击

[Normal Attack] Performs a combo of up to 3 hits, firing 2, 3, and 4 arrows in succession and dealing up to {0} of ATK as Lightning DMG to enemies.  [Charged Attack] Deals Lightning DMG to enemies. Charges up to 3 stages. Stage 1: Deals {1} of ATK as Lightning DMG. Stage 2: Deals {2} of ATK as Lightning DMG and creates a weak Lightning Orb on hit for 2s. The orb discharges 6 times, dealing {3} of ATK as Lightning DMG to enemies in the area per 1 discharge. Stage 3: Deals {4} of ATK as Lightning DMG and inflicts 1 stack of "Pursuit" on enemies hit. Each 1 stack increases Lightning DMG Taken by 6% for 24s, up to 3 stacks. On hit, also creates a Lightning Orb for 2s. The orb discharges up to 12 times, dealing {5} of ATK as Lightning DMG to enemies in the area per 1 discharge. Using a stage 3 Charged Attack with "Stored Charge" grants 1 Lightning Mark and fires 2 extra arrows in a line. On hit, the arrows also inflict 1 stack of "Pursuit" on enemies and create a Lightning Orb. A fully charged attack removes "Stored Charge".  [Dash Attack] Deals {6} of ATK as Lightning DMG.  [Jump Attack] Deals {7} of ATK as Lightning DMG.

*After all that practice, drawing the bow and loosing an arrow have become second nature.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic attack 1 hit1~2*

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

  element `108003002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

### Swiftwind Arrow — upgradable skill

<img src="../img/skill/tex_icon_skill_108003_03_7.png" width="48" alt="">

id `10800312` · JP 迅風の矢 · internal 滑翔

[Star Echo Skill] Deals {0} of ATK as Lightning DMG to enemies and gains 1 Lightning Mark. Gains "Stored Charge" for 24s. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Lightning DMG.

*The lightning-clad arrows fell in a flash, tearing through the haze like a gale.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill first 3 hits*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 32.4% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 30% of current ATK[0] of self if True |
  | 2 | none | 35.64% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 33% of current ATK[0] of self if True |
  | 3 | none | 38.88% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 36% of current ATK[0] of self if True |
  | 4 | none | 42.12% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 39% of current ATK[0] of self if True |
  | 5 | none | 45.36% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 42% of current ATK[0] of self if True |
  | 6 | none | 48.6% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 45% of current ATK[0] of self if True |
  | 7 | none | 51.84% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 48% of current ATK[0] of self if True |
  | 8 | none | 55.08% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 51% of current ATK[0] of self if True |
  | 9 | none | 58.32% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 54% of current ATK[0] of self if True |
  | 10 | none | 61.56% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 57% of current ATK[0] of self if True |
  | 11 | none | 64.8% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 60% of current ATK[0] of self if True |
  | 12 | none | 68.04% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 63% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `108003155` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3000\|7#10000\|17#800`

  Lv2: valueParam `1#3300\|7#10000\|17#800`

  Lv3: valueParam `1#3600\|7#10000\|17#800`

  Lv4: valueParam `1#3900\|7#10000\|17#800`

  Lv5: valueParam `1#4200\|7#10000\|17#800`

  Lv6: valueParam `1#4500\|7#10000\|17#800`

  Lv7: valueParam `1#4800\|7#10000\|17#800`

  Lv8: valueParam `1#5100\|7#10000\|17#800`

  Lv9: valueParam `1#5400\|7#10000\|17#800`

  Lv10: valueParam `1#5700\|7#10000\|17#800`

  Lv11: valueParam `1#6000\|7#10000\|17#800`

  Lv12: valueParam `1#6300\|7#10000\|17#800`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - knockdown — L2, about 0.3s*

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

  element `510006` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill hit4~6 — Long-range knockback*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 16.2% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 15% of current ATK[0] of self if True |
  | 2 | none | 17.82% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 16.5% of current ATK[0] of self if True |
  | 3 | none | 19.44% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 18% of current ATK[0] of self if True |
  | 4 | none | 21.06% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 19.5% of current ATK[0] of self if True |
  | 5 | none | 22.68% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 21% of current ATK[0] of self if True |
  | 6 | none | 24.3% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 22.5% of current ATK[0] of self if True |
  | 7 | none | 25.92% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 24% of current ATK[0] of self if True |
  | 8 | none | 27.54% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 25.5% of current ATK[0] of self if True |
  | 9 | none | 29.16% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 27% of current ATK[0] of self if True |
  | 10 | none | 30.78% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 28.5% of current ATK[0] of self if True |
  | 11 | none | 32.4% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 30% of current ATK[0] of self if True |
  | 12 | none | 34.02% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 31.5% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `108003133` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1500\|7#10000\|17#800`

  Lv2: valueParam `1#1650\|7#10000\|17#800`

  Lv3: valueParam `1#1800\|7#10000\|17#800`

  Lv4: valueParam `1#1950\|7#10000\|17#800`

  Lv5: valueParam `1#2100\|7#10000\|17#800`

  Lv6: valueParam `1#2250\|7#10000\|17#800`

  Lv7: valueParam `1#2400\|7#10000\|17#800`

  Lv8: valueParam `1#2550\|7#10000\|17#800`

  Lv9: valueParam `1#2700\|7#10000\|17#800`

  Lv10: valueParam `1#2850\|7#10000\|17#800`

  Lv11: valueParam `1#3000\|7#10000\|17#800`

  Lv12: valueParam `1#3150\|7#10000\|17#800`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill hit6~11 — Circular area*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 16.2% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 15% of current ATK[0] of self if True |
  | 2 | none | 17.82% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 16.5% of current ATK[0] of self if True |
  | 3 | none | 19.44% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 18% of current ATK[0] of self if True |
  | 4 | none | 21.06% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 19.5% of current ATK[0] of self if True |
  | 5 | none | 22.68% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 21% of current ATK[0] of self if True |
  | 6 | none | 24.3% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 22.5% of current ATK[0] of self if True |
  | 7 | none | 25.92% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 24% of current ATK[0] of self if True |
  | 8 | none | 27.54% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 25.5% of current ATK[0] of self if True |
  | 9 | none | 29.16% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 27% of current ATK[0] of self if True |
  | 10 | none | 30.78% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 28.5% of current ATK[0] of self if True |
  | 11 | none | 32.4% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 30% of current ATK[0] of self if True |
  | 12 | none | 34.02% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 31.5% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `108003134` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1500\|7#10000\|17#800`

  Lv2: valueParam `1#1650\|7#10000\|17#800`

  Lv3: valueParam `1#1800\|7#10000\|17#800`

  Lv4: valueParam `1#1950\|7#10000\|17#800`

  Lv5: valueParam `1#2100\|7#10000\|17#800`

  Lv6: valueParam `1#2250\|7#10000\|17#800`

  Lv7: valueParam `1#2400\|7#10000\|17#800`

  Lv8: valueParam `1#2550\|7#10000\|17#800`

  Lv9: valueParam `1#2700\|7#10000\|17#800`

  Lv10: valueParam `1#2850\|7#10000\|17#800`

  Lv11: valueParam `1#3000\|7#10000\|17#800`

  Lv12: valueParam `1#3150\|7#10000\|17#800`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): buff marker\|Heavy attack 3 lightning orb - Tuning 0 — buff marker\|Heavy attack 3 lightning orb*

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

  element `108003118` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Orbit group selection - Tuning 0 full charge split bullet*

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

  element `108003168` (ConfigTTrackGroupSelectElementParams) · combineType Cover, combineNumber 1, elementType TrackGroupSelectElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): buff marker\|Heavy attack 3 lightning orb - Tuning 1 — buff marker\|Heavy attack 3 lightning orb*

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

  element `108003170` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Orbit group selection - Tuning 1 full charge split bullet*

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

  element `108003169` (ConfigTTrackGroupSelectElementParams) · combineType Cover, elementType TrackGroupSelectElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive: automatically recovers energy every second*
  - then applies element `108003164`: **Sp** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Energy*

  | Lv | duration |
  |---|---|
  | 1 | 10 s |
  | 2 | 10 s |
  | 3 | 10 s |
  | 4 | 10 s |
  | 5 | 10 s |
  | 6 | 10 s |
  | 7 | 10 s |
  | 8 | 10 s |
  | 9 | 10 s |
  | 10 | 10 s |
  | 11 | 10 s |
  | 12 | 10 s |

  <details><summary>raw data</summary>

  element `108003163` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 100% |
  | 2 | none | 100% |
  | 3 | none | 100% |
  | 4 | none | 100% |
  | 5 | none | 100% |
  | 6 | none | 100% |
  | 7 | none | 100% |
  | 8 | none | 100% |
  | 9 | none | 100% |
  | 10 | none | 100% |
  | 11 | none | 100% |
  | 12 | none | 100% |

  <details><summary>raw data</summary>

  element `108003164` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive 1: main control +10% ATK*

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

  element `108003143` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType BuffElement

  </details>

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Passive 1: main control gains ATK — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 10% |
  | 2 | -1 (as stored) | 10% |
  | 3 | -1 (as stored) | 10% |
  | 4 | -1 (as stored) | 10% |
  | 5 | -1 (as stored) | 10% |
  | 6 | -1 (as stored) | 10% |
  | 7 | -1 (as stored) | 10% |
  | 8 | -1 (as stored) | 10% |
  | 9 | -1 (as stored) | 10% |
  | 10 | -1 (as stored) | 10% |
  | 11 | -1 (as stored) | 10% |
  | 12 | -1 (as stored) | 10% |

  <details><summary>raw data</summary>

  element `108003144` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, frequency -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance — Self*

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

  element `250` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit DMG increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |
  | 6 | -1 (as stored) | 40 |
  | 7 | -1 (as stored) | 40 |
  | 8 | -1 (as stored) | 40 |
  | 9 | -1 (as stored) | 40 |
  | 10 | -1 (as stored) | 40 |
  | 11 | -1 (as stored) | 40 |
  | 12 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `253` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit Rate increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20 |
  | 2 | -1 (as stored) | 20 |
  | 3 | -1 (as stored) | 20 |
  | 4 | -1 (as stored) | 20 |
  | 5 | -1 (as stored) | 20 |
  | 6 | -1 (as stored) | 20 |
  | 7 | -1 (as stored) | 20 |
  | 8 | -1 (as stored) | 20 |
  | 9 | -1 (as stored) | 20 |
  | 10 | -1 (as stored) | 20 |
  | 11 | -1 (as stored) | 20 |
  | 12 | -1 (as stored) | 20 |

  <details><summary>raw data</summary>

  element `252` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

<details><summary>visual-only effects (3)</summary>

`108003115` Fx, `108003157` FreezeFrame, `108003158` Fx

</details>

### Heavy Lightning Strike — upgradable skill

<img src="../img/skill/tex_icon_skill_108003_01_7.png" width="48" alt="">

id `10800313` · JP 雷電の強撃 · internal 闪电链

[Star Apex Ultimate] Calls down lightning over a wide area, dealing {0} of ATK as Lightning DMG over multiple hits. Also fires a lightning arrow that bounces between enemies up to 18 times, dealing {1} of ATK as Lightning DMG per 1 bounce. On hit, gains 3 Lightning Mark. After using a Star Apex Ultimate, deals 20% more Lightning DMG for 24s. The effect carries over when switching the active character. Also gains "Stored Charge" for 24s.

*Now I cut the fear out of my heart. I will stand my ground, on my honor as a Wingfolk warrior!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate lightning damage bonus — Takes effect on main control*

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

  element `108003200` (ConfigTBuffElementParams) · maxCount -1, combineType Cover, combineNumber 1, frequency -1, elementType BuffElement

  </details>

- **ELEC_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate - attribute change - lightning damage increase — 20%, 24s*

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

  element `108003199` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): buff marker\|Heavy attack 3 lightning orb - Tuning 0 — buff marker\|Heavy attack 3 lightning orb*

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

  element `108003118` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Orbit group selection - Tuning 0 full charge split bullet*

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

  element `108003168` (ConfigTTrackGroupSelectElementParams) · combineType Cover, combineNumber 1, elementType TrackGroupSelectElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): buff marker\|Heavy attack 3 lightning orb - Tuning 1 — buff marker\|Heavy attack 3 lightning orb*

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

  element `108003170` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Orbit group selection - Tuning 1 full charge split bullet*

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

  element `108003169` (ConfigTTrackGroupSelectElementParams) · combineType Cover, elementType TrackGroupSelectElement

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
  *Developer note (machine-translated): Tuning 4 - charge speed boost after ultimate - check — Grants charge speed boost when the Tuning 4 mark is present after casting the ultimate*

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

  element `108003189` (ConfigTBuffElementParams) · maxCount -1, combineType Cover, combineNumber 1, frequency 1, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group selection - Tuning 4 - charge speed boost after ultimate*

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

  element `108003188` (ConfigTTrackGroupSelectElementParams) · combineType Cover, combineNumber 1, elementType TrackGroupSelectElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit1~4 — Direct damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 85% of current ATK[0] of self |
  | 2 | none | 93.5% of current ATK[0] of self |
  | 3 | none | 102% of current ATK[0] of self |
  | 4 | none | 110.5% of current ATK[0] of self |
  | 5 | none | 119% of current ATK[0] of self |
  | 6 | none | 127.5% of current ATK[0] of self |
  | 7 | none | 136% of current ATK[0] of self |
  | 8 | none | 144.5% of current ATK[0] of self |
  | 9 | none | 153% of current ATK[0] of self |
  | 10 | none | 161.5% of current ATK[0] of self |
  | 11 | none | 170% of current ATK[0] of self |
  | 12 | none | 178.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `108003136` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8500\|7#10000`

  Lv2: valueParam `1#9350\|7#10000`

  Lv3: valueParam `1#10200\|7#10000`

  Lv4: valueParam `1#11050\|7#10000`

  Lv5: valueParam `1#11900\|7#10000`

  Lv6: valueParam `1#12750\|7#10000`

  Lv7: valueParam `1#13600\|7#10000`

  Lv8: valueParam `1#14450\|7#10000`

  Lv9: valueParam `1#15300\|7#10000`

  Lv10: valueParam `1#16150\|7#10000`

  Lv11: valueParam `1#17000\|7#10000`

  Lv12: valueParam `1#17850\|7#10000`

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

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance — Self*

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

  element `250` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit DMG increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |
  | 6 | -1 (as stored) | 40 |
  | 7 | -1 (as stored) | 40 |
  | 8 | -1 (as stored) | 40 |
  | 9 | -1 (as stored) | 40 |
  | 10 | -1 (as stored) | 40 |
  | 11 | -1 (as stored) | 40 |
  | 12 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `253` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit Rate increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20 |
  | 2 | -1 (as stored) | 20 |
  | 3 | -1 (as stored) | 20 |
  | 4 | -1 (as stored) | 20 |
  | 5 | -1 (as stored) | 20 |
  | 6 | -1 (as stored) | 20 |
  | 7 | -1 (as stored) | 20 |
  | 8 | -1 (as stored) | 20 |
  | 9 | -1 (as stored) | 20 |
  | 10 | -1 (as stored) | 20 |
  | 11 | -1 (as stored) | 20 |
  | 12 | -1 (as stored) | 20 |

  <details><summary>raw data</summary>

  element `252` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate lightning chain bullet hit — Ultimate lightning chain bullet hit*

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

  element `108003137` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (1)</summary>

`108003093` Fx

</details>

### Lightningcaller Arrow — upgradable skill

<img src="../img/skill/tex_icon_skill_108003_04_7.png" width="48" alt="">

id `10800322` · JP 招雷の矢 · internal 留场技

[Starflash Switch] Triggers when leaving the field. Attacks up to 11 times, dealing {0} of ATK as Lightning DMG per 1 hit. Gains 1 Lightning Mark.  [Counter Attack] Deals {1} of ATK as Lightning DMG to enemies in a line.  [Perfect Guard] Guard against an attack and counter. After a successful Guard, fires 1 arrow and creates a Lightning Orb for 2s, dealing total {2} of ATK as Lightning DMG.

*Soaring on unwavering conviction, so swift that even lightning falls behind.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance — Self*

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

  element `250` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit DMG increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40 |
  | 2 | -1 (as stored) | 40 |
  | 3 | -1 (as stored) | 40 |
  | 4 | -1 (as stored) | 40 |
  | 5 | -1 (as stored) | 40 |
  | 6 | -1 (as stored) | 40 |
  | 7 | -1 (as stored) | 40 |
  | 8 | -1 (as stored) | 40 |
  | 9 | -1 (as stored) | 40 |
  | 10 | -1 (as stored) | 40 |
  | 11 | -1 (as stored) | 40 |
  | 12 | -1 (as stored) | 40 |

  <details><summary>raw data</summary>

  element `253` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit Rate increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20 |
  | 2 | -1 (as stored) | 20 |
  | 3 | -1 (as stored) | 20 |
  | 4 | -1 (as stored) | 20 |
  | 5 | -1 (as stored) | 20 |
  | 6 | -1 (as stored) | 20 |
  | 7 | -1 (as stored) | 20 |
  | 8 | -1 (as stored) | 20 |
  | 9 | -1 (as stored) | 20 |
  | 10 | -1 (as stored) | 20 |
  | 11 | -1 (as stored) | 20 |
  | 12 | -1 (as stored) | 20 |

  <details><summary>raw data</summary>

  element `252` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Field skill hit1~11 — Field skill hit1~11*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5% of current ATK[0] of self |
  | 2 | none | 5.5% of current ATK[0] of self |
  | 3 | none | 6% of current ATK[0] of self |
  | 4 | none | 6.5% of current ATK[0] of self |
  | 5 | none | 7% of current ATK[0] of self |
  | 6 | none | 7.5% of current ATK[0] of self |
  | 7 | none | 8% of current ATK[0] of self |
  | 8 | none | 8.5% of current ATK[0] of self |
  | 9 | none | 9% of current ATK[0] of self |
  | 10 | none | 9.5% of current ATK[0] of self |
  | 11 | none | 10% of current ATK[0] of self |
  | 12 | none | 10.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `108003140` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#500\|7#10000`

  Lv2: valueParam `1#550\|7#10000`

  Lv3: valueParam `1#600\|7#10000`

  Lv4: valueParam `1#650\|7#10000`

  Lv5: valueParam `1#700\|7#10000`

  Lv6: valueParam `1#750\|7#10000`

  Lv7: valueParam `1#800\|7#10000`

  Lv8: valueParam `1#850\|7#10000`

  Lv9: valueParam `1#900\|7#10000`

  Lv10: valueParam `1#950\|7#10000`

  Lv11: valueParam `1#1000\|7#10000`

  Lv12: valueParam `1#1050\|7#10000`

  </details>

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 2 - field skill vulnerability — Enemies take 8% increased lightning damage within 24s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | -1500 |
  | 2 | 24 s | -1500 |
  | 3 | 24 s | -1500 |
  | 4 | 24 s | -1500 |
  | 5 | 24 s | -1500 |
  | 6 | 24 s | -1500 |
  | 7 | 24 s | -1500 |
  | 8 | 24 s | -1500 |
  | 9 | 24 s | -1500 |
  | 10 | 24 s | -1500 |
  | 11 | 24 s | -1500 |
  | 12 | 24 s | -1500 |

  <details><summary>raw data</summary>

  element `108003171` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Stealth** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Story battle NPC generic invisibility*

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

  element `400075110` (ConfigStealthElementParamas) · combineType Cover, combineNumber 1, elementType Stealth

  </details>

### Skycleaving Wings — passive

<img src="../img/skill/tex_icon_skill_108003_05_7.png" width="48" alt="">

id `10800361` · JP 破穹の翼 · internal 星赐

After using a Star Echo Skill, restores 1 Star Apex Charge to the party every 1s for 10s. Increases own ATK by 10% for 24s. The effect carries over when switching the active character.

*Thunder's our signal to attack. Let's go!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive skill 1 mark buff — Passive skill 1 mark buff*

  duration: 1

  <details><summary>raw data</summary>

  element `108003141` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group selection - Tuning 0 mark — Activate Tuning 0 full charge buff*

  duration: 1

  <details><summary>raw data</summary>

  element `108003166` (ConfigTTrackGroupSelectElementParams) · combineType Cover, combineNumber 1, elementType TrackGroupSelectElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_108003_06_7.png" width="48" alt="">

id `10800362` · JP パッシブスキル2 · internal 被动技能2

After using a Star Echo Skill, restores 1 Star Apex Charge to the party every 1s for 10s. Increases own ATK by 10% for 24s. The effect carries over when switching the active character.
