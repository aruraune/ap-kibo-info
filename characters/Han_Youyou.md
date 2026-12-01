# Han Youyou

<img src="../img/char/101003.png" width="256" alt="Han Youyou">

JP 寒悠悠 · id `101003` · element Fire Attribute · rarity 3 · role Debuff, Buff, Apply Mark

> Hey, hey! I am none other than Han Youyou... Wait, wait! I shouldn't be talking so loud! Could you check behind me? Somebody might be following me!

[← characters](README.md) · [index](../README.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Kitewheel Shadow — upgradable skill

<img src="../img/skill/tex_icon_skill_101003_00_1.png" width="48" alt="">

id `10100301` · JP 鳶回影 · internal 寒悠悠_普通攻击

[Normal Attack] Performs a combo of up to 5 hits, dealing up to {0} of ATK as Fire DMG to enemies.  [Charged Attack] Charges and attacks in 2 stages. Stage 1 deals {1} of ATK as Fire DMG 4 times. Stage 2 deals {2} of ATK as Fire DMG 6 times. The first use of stage 2 after a Star Echo Skill grants 1 Fire Mark. When either stage of the Charged Attack hits an enemy afflicted with "Blaze", it triggers an explosion that deals {3} of ATK as Fire DMG 5 times. Each explosion grants 1 stack of "Searing Flame" and increases party EX Power by 8% for 24s. Max 2 stacks.  [Dash Attack] Deals {4} of ATK as Fire DMG.  [Jump Attack] Deals {5} of ATK as Fire DMG.

*Heat for the powder, a soul for the engine!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 1 bullet hit1 — Bullet damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 18% of current ATK[0] of self |
  | 2 | none | 19.8% of current ATK[0] of self |
  | 3 | none | 21.6% of current ATK[0] of self |
  | 4 | none | 23.4% of current ATK[0] of self |
  | 5 | none | 25.2% of current ATK[0] of self |
  | 6 | none | 27% of current ATK[0] of self |
  | 7 | none | 28.8% of current ATK[0] of self |
  | 8 | none | 30.6% of current ATK[0] of self |
  | 9 | none | 32.4% of current ATK[0] of self |
  | 10 | none | 34.2% of current ATK[0] of self |
  | 11 | none | 36% of current ATK[0] of self |
  | 12 | none | 37.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101003087` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1800\|7#10000`

  Lv2: valueParam `1#1980\|7#10000`

  Lv3: valueParam `1#2160\|7#10000`

  Lv4: valueParam `1#2340\|7#10000`

  Lv5: valueParam `1#2520\|7#10000`

  Lv6: valueParam `1#2700\|7#10000`

  Lv7: valueParam `1#2880\|7#10000`

  Lv8: valueParam `1#3060\|7#10000`

  Lv9: valueParam `1#3240\|7#10000`

  Lv10: valueParam `1#3420\|7#10000`

  Lv11: valueParam `1#3600\|7#10000`

  Lv12: valueParam `1#3780\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`101003025` Fx

</details>

### Blossom-Lit Night — upgradable skill

<img src="../img/skill/tex_icon_skill_101003_03_1.png" width="48" alt="">

id `10100312` · JP 花照る夜 · internal 寒悠悠_Skill3 技能

[Star Echo Skill] Leaps into the air and throws fireworks, with movement possible during the skill. Deals {0} of ATK as Fire DMG. The next time Han Youyou uses the 2nd hit of a Charged Attack, gains 1 Fire Mark. When the fireworks hit an enemy, inflicts "Blaze" for 10s. Also gains 1 Fire Mark. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Fire DMG.

*Can't follow with your eyes? Don't worry, you'll catch up soon!*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heavy attack two-fire mark*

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

  element `101003238` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill hit1~3 — Hanyouyou skill hit battle collision*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 16.2% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 15% of current ATK[0] of self if True |
  | 2 | none | 17.82% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 16.5% of current ATK[0] of self if True |
  | 3 | none | 19.44% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 18% of current ATK[0] of self if True |
  | 4 | none | 21.06% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 19.5% of current ATK[0] of self if True |
  | 5 | none | 22.68% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 21% of current ATK[0] of self if True |
  | 6 | none | 24.3% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 22.5% of current ATK[0] of self if True |
  | 7 | none | 25.92% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 24% of current ATK[0] of self if True |
  | 8 | none | 27.54% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 25.5% of current ATK[0] of self if True |
  | 9 | none | 29.16% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 27% of current ATK[0] of self if True |
  | 10 | none | 30.78% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 28.5% of current ATK[0] of self if True |
  | 11 | none | 32.4% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 30% of current ATK[0] of self if True |
  | 12 | none | 34.02% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 31.5% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `101003033` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1500\|7#10000\|18#800`

  Lv2: valueParam `1#1650\|7#10000\|18#800`

  Lv3: valueParam `1#1800\|7#10000\|18#800`

  Lv4: valueParam `1#1950\|7#10000\|18#800`

  Lv5: valueParam `1#2100\|7#10000\|18#800`

  Lv6: valueParam `1#2250\|7#10000\|18#800`

  Lv7: valueParam `1#2400\|7#10000\|18#800`

  Lv8: valueParam `1#2550\|7#10000\|18#800`

  Lv9: valueParam `1#2700\|7#10000\|18#800`

  Lv10: valueParam `1#2850\|7#10000\|18#800`

  Lv11: valueParam `1#3000\|7#10000\|18#800`

  Lv12: valueParam `1#3150\|7#10000\|18#800`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Firework debuff (mark) — Lasts 8s*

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

  element `101003079` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, frequency 1, exitBattleClear True, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 1 resistance-reduction mark — When the Tuning 1 mark is present, apply this mark to the enemy; duration follows the firework mark*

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

  element `101003213` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, frequency 1, exitBattleClear True, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill hit4~7 — Hanyouyou skill hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 16.2% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 15% of current ATK[0] of self if True |
  | 2 | none | 17.82% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 16.5% of current ATK[0] of self if True |
  | 3 | none | 19.44% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 18% of current ATK[0] of self if True |
  | 4 | none | 21.06% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 19.5% of current ATK[0] of self if True |
  | 5 | none | 22.68% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 21% of current ATK[0] of self if True |
  | 6 | none | 24.3% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 22.5% of current ATK[0] of self if True |
  | 7 | none | 25.92% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 24% of current ATK[0] of self if True |
  | 8 | none | 27.54% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 25.5% of current ATK[0] of self if True |
  | 9 | none | 29.16% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 27% of current ATK[0] of self if True |
  | 10 | none | 30.78% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 28.5% of current ATK[0] of self if True |
  | 11 | none | 32.4% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 30% of current ATK[0] of self if True |
  | 12 | none | 34.02% of current ATK[0] of self if source__HERO_GRADE__x >= 2 / 31.5% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `101003108` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1500\|7#10000\|18#800`

  Lv2: valueParam `1#1650\|7#10000\|18#800`

  Lv3: valueParam `1#1800\|7#10000\|18#800`

  Lv4: valueParam `1#1950\|7#10000\|18#800`

  Lv5: valueParam `1#2100\|7#10000\|18#800`

  Lv6: valueParam `1#2250\|7#10000\|18#800`

  Lv7: valueParam `1#2400\|7#10000\|18#800`

  Lv8: valueParam `1#2550\|7#10000\|18#800`

  Lv9: valueParam `1#2700\|7#10000\|18#800`

  Lv10: valueParam `1#2850\|7#10000\|18#800`

  Lv11: valueParam `1#3000\|7#10000\|18#800`

  Lv12: valueParam `1#3150\|7#10000\|18#800`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Attribute Resonance — Self*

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

  element `150` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Resonance ATK boost ATK boost — ATK boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 0.5% |
  | 2 | -1 (as stored) | 0.5% |
  | 3 | -1 (as stored) | 0.5% |
  | 4 | -1 (as stored) | 0.5% |
  | 5 | -1 (as stored) | 0.5% |
  | 6 | -1 (as stored) | 0.5% |
  | 7 | -1 (as stored) | 0.5% |
  | 8 | -1 (as stored) | 0.5% |
  | 9 | -1 (as stored) | 0.5% |
  | 10 | -1 (as stored) | 0.5% |
  | 11 | -1 (as stored) | 0.5% |
  | 12 | -1 (as stored) | 0.5% |

  <details><summary>raw data</summary>

  element `151` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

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

<details><summary>visual-only effects (1)</summary>

`101003073` Fx

</details>

### Shower of Stars — upgradable skill

<img src="../img/skill/tex_icon_skill_101003_01_1.png" width="48" alt="">

id `10100313` · JP 沐星雨 · internal 寒悠悠_Skill1 必杀技

[Star Apex Ultimate] Deals {0} of ATK as Fire DMG to enemies 7 times and gains 2 stacks of "Searing Flame". On hit, gains up to 3 Fire Marks. After using a Star Apex Ultimate, increases party EX Power by 24% for 15s.

*"Kindle fire into trees and gather silver into blossoms. Blow them free and stars fall like rain." Just mind the burns, okay?*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): Ultimate hit1~6 — Ultimate firework explosion*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 44% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 40% of current ATK[0] of self if True |
  | 2 | none | 48.4% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 44% of current ATK[0] of self if True |
  | 3 | none | 52.8% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 48% of current ATK[0] of self if True |
  | 4 | none | 57.2% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 52% of current ATK[0] of self if True |
  | 5 | none | 61.6% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 56% of current ATK[0] of self if True |
  | 6 | none | 66% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 60% of current ATK[0] of self if True |
  | 7 | none | 70.4% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 64% of current ATK[0] of self if True |
  | 8 | none | 74.8% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 68% of current ATK[0] of self if True |
  | 9 | none | 79.2% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 72% of current ATK[0] of self if True |
  | 10 | none | 83.6% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 76% of current ATK[0] of self if True |
  | 11 | none | 88% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 80% of current ATK[0] of self if True |
  | 12 | none | 92.4% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 84% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `101003118` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4000\|7#10000\|19#1000`

  Lv2: valueParam `1#4400\|7#10000\|19#1000`

  Lv3: valueParam `1#4800\|7#10000\|19#1000`

  Lv4: valueParam `1#5200\|7#10000\|19#1000`

  Lv5: valueParam `1#5600\|7#10000\|19#1000`

  Lv6: valueParam `1#6000\|7#10000\|19#1000`

  Lv7: valueParam `1#6400\|7#10000\|19#1000`

  Lv8: valueParam `1#6800\|7#10000\|19#1000`

  Lv9: valueParam `1#7200\|7#10000\|19#1000`

  Lv10: valueParam `1#7600\|7#10000\|19#1000`

  Lv11: valueParam `1#8000\|7#10000\|19#1000`

  Lv12: valueParam `1#8400\|7#10000\|19#1000`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Attribute Resonance — Self*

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

  element `150` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Resonance ATK boost ATK boost — ATK boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 0.5% |
  | 2 | -1 (as stored) | 0.5% |
  | 3 | -1 (as stored) | 0.5% |
  | 4 | -1 (as stored) | 0.5% |
  | 5 | -1 (as stored) | 0.5% |
  | 6 | -1 (as stored) | 0.5% |
  | 7 | -1 (as stored) | 0.5% |
  | 8 | -1 (as stored) | 0.5% |
  | 9 | -1 (as stored) | 0.5% |
  | 10 | -1 (as stored) | 0.5% |
  | 11 | -1 (as stored) | 0.5% |
  | 12 | -1 (as stored) | 0.5% |

  <details><summary>raw data</summary>

  element `151` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit7 left final explosion — Ultimate firework explosion*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 165% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 150% of current ATK[0] of self if True |
  | 2 | none | 181.5% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 165% of current ATK[0] of self if True |
  | 3 | none | 198% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 180% of current ATK[0] of self if True |
  | 4 | none | 214.5% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 195% of current ATK[0] of self if True |
  | 5 | none | 231% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 210% of current ATK[0] of self if True |
  | 6 | none | 247.5% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 225% of current ATK[0] of self if True |
  | 7 | none | 264% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 240% of current ATK[0] of self if True |
  | 8 | none | 280.5% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 255% of current ATK[0] of self if True |
  | 9 | none | 297% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 270% of current ATK[0] of self if True |
  | 10 | none | 313.5% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 285% of current ATK[0] of self if True |
  | 11 | none | 330% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 300% of current ATK[0] of self if True |
  | 12 | none | 346.5% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 315% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `101003122` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#15000\|7#10000\|19#1000`

  Lv2: valueParam `1#16500\|7#10000\|19#1000`

  Lv3: valueParam `1#18000\|7#10000\|19#1000`

  Lv4: valueParam `1#19500\|7#10000\|19#1000`

  Lv5: valueParam `1#21000\|7#10000\|19#1000`

  Lv6: valueParam `1#22500\|7#10000\|19#1000`

  Lv7: valueParam `1#24000\|7#10000\|19#1000`

  Lv8: valueParam `1#25500\|7#10000\|19#1000`

  Lv9: valueParam `1#27000\|7#10000\|19#1000`

  Lv10: valueParam `1#28500\|7#10000\|19#1000`

  Lv11: valueParam `1#30000\|7#10000\|19#1000`

  Lv12: valueParam `1#31500\|7#10000\|19#1000`

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mastery bonus injection inject 2 stacks — Inject 2 stacks*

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

  element `101003204` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **MASTERY +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Blazing] 8% tuning intensity — Max 2 stacks*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 8% |
  | 2 | 24 s | 8% |
  | 3 | 24 s | 8% |
  | 4 | 24 s | 8% |
  | 5 | 24 s | 8% |
  | 6 | 24 s | 8% |
  | 7 | 24 s | 8% |
  | 8 | 24 s | 8% |
  | 9 | 24 s | 8% |
  | 10 | 24 s | 8% |
  | 11 | 24 s | 8% |
  | 12 | 24 s | 8% |

  <details><summary>raw data</summary>

  element `101003205` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 2, frequency -1, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff: whole team tuning intensity +24% — Lasts 15s*

  | Lv | duration |
  |---|---|
  | 1 | 15 s |
  | 2 | 15 s |
  | 3 | 15 s |
  | 4 | 15 s |
  | 5 | 15 s |
  | 6 | 15 s |
  | 7 | 15 s |
  | 8 | 15 s |
  | 9 | 15 s |
  | 10 | 15 s |
  | 11 | 15 s |
  | 12 | 15 s |

  <details><summary>raw data</summary>

  element `101003206` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, frequency 1, elementType BuffElement

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute change: main controlled character tuning intensity +24% — 15s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 24% |
  | 2 | 15 s | 24% |
  | 3 | 15 s | 24% |
  | 4 | 15 s | 24% |
  | 5 | 15 s | 24% |
  | 6 | 15 s | 24% |
  | 7 | 15 s | 24% |
  | 8 | 15 s | 24% |
  | 9 | 15 s | 24% |
  | 10 | 15 s | 24% |
  | 11 | 15 s | 24% |
  | 12 | 15 s | 24% |

  <details><summary>raw data</summary>

  element `101003207` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, frequency -1, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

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

<details><summary>visual-only effects (1)</summary>

`101003083` Fx

</details>

### Windbinding Smoke — upgradable skill

<img src="../img/skill/tex_icon_skill_101003_04_1.png" width="48" alt="">

id `10100322` · JP 風縛の煙 · internal 留场技

[Starflash Switch] Triggers on leaving the field. Pulls in enemies, dealing {0} of ATK as Wood DMG. On hit, gains 1 Fire Mark.  [Counter Attack] Deals {1} of ATK as Fire DMG.  [Perfect Guard] Can guard against this attack and counter, dealing {2} of ATK as Fire DMG. After a Perfect Guard, gains 1 stack of "Searing Flame" and increases party EX Power by 8% (max 2 stacks, lasts 24s).

*Want to see more? Then stay right there!*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Stay-field skill \| hit 1~4 stages — Stay-field skill damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25% of current ATK[0] of self |
  | 2 | none | 27.5% of current ATK[0] of self |
  | 3 | none | 30% of current ATK[0] of self |
  | 4 | none | 32.5% of current ATK[0] of self |
  | 5 | none | 35% of current ATK[0] of self |
  | 6 | none | 37.5% of current ATK[0] of self |
  | 7 | none | 40% of current ATK[0] of self |
  | 8 | none | 42.5% of current ATK[0] of self |
  | 9 | none | 45% of current ATK[0] of self |
  | 10 | none | 47.5% of current ATK[0] of self |
  | 11 | none | 50% of current ATK[0] of self |
  | 12 | none | 52.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101003071` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2500\|7#10000`

  Lv2: valueParam `1#2750\|7#10000`

  Lv3: valueParam `1#3000\|7#10000`

  Lv4: valueParam `1#3250\|7#10000`

  Lv5: valueParam `1#3500\|7#10000`

  Lv6: valueParam `1#3750\|7#10000`

  Lv7: valueParam `1#4000\|7#10000`

  Lv8: valueParam `1#4250\|7#10000`

  Lv9: valueParam `1#4500\|7#10000`

  Lv10: valueParam `1#4750\|7#10000`

  Lv11: valueParam `1#5000\|7#10000`

  Lv12: valueParam `1#5250\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): On-field skill\|hit 5 — On-field skill hit 5*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 30% of current ATK[0] of self |
  | 2 | none | 33% of current ATK[0] of self |
  | 3 | none | 36% of current ATK[0] of self |
  | 4 | none | 39% of current ATK[0] of self |
  | 5 | none | 42% of current ATK[0] of self |
  | 6 | none | 45% of current ATK[0] of self |
  | 7 | none | 48% of current ATK[0] of self |
  | 8 | none | 51% of current ATK[0] of self |
  | 9 | none | 54% of current ATK[0] of self |
  | 10 | none | 57% of current ATK[0] of self |
  | 11 | none | 60% of current ATK[0] of self |
  | 12 | none | 63% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101003074` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3000\|7#10000`

  Lv2: valueParam `1#3300\|7#10000`

  Lv3: valueParam `1#3600\|7#10000`

  Lv4: valueParam `1#3900\|7#10000`

  Lv5: valueParam `1#4200\|7#10000`

  Lv6: valueParam `1#4500\|7#10000`

  Lv7: valueParam `1#4800\|7#10000`

  Lv8: valueParam `1#5100\|7#10000`

  Lv9: valueParam `1#5400\|7#10000`

  Lv10: valueParam `1#5700\|7#10000`

  Lv11: valueParam `1#6000\|7#10000`

  Lv12: valueParam `1#6300\|7#10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Rope enemy grouping — On-field skill enemy grouping*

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

  element `101003133` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Attribute Resonance — Self*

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

  element `150` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Resonance ATK boost ATK boost — ATK boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 0.5% |
  | 2 | -1 (as stored) | 0.5% |
  | 3 | -1 (as stored) | 0.5% |
  | 4 | -1 (as stored) | 0.5% |
  | 5 | -1 (as stored) | 0.5% |
  | 6 | -1 (as stored) | 0.5% |
  | 7 | -1 (as stored) | 0.5% |
  | 8 | -1 (as stored) | 0.5% |
  | 9 | -1 (as stored) | 0.5% |
  | 10 | -1 (as stored) | 0.5% |
  | 11 | -1 (as stored) | 0.5% |
  | 12 | -1 (as stored) | 0.5% |

  <details><summary>raw data</summary>

  element `151` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

### Let's Play! — passive

<img src="../img/skill/tex_icon_skill_101003_05_1.png" width="48" alt="">

id `10100361` · JP 遊んじゃおうよ！

After detonating "Blaze", deals 10% more Fire DMG for 24s. The effect carries over when switching the active character.

*Ready for fireworks?*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_101003_06_1.png" width="48" alt="">

id `10100362` · JP パッシブスキル2

After detonating "Blaze", deals 10% more Fire DMG for 24s. The effect carries over when switching the active character.
