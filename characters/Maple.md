# Maple

<img src="../img/char/199008.png" width="256" alt="Maple">

JP メイプル · id `199008` · element Light · rarity 3 · role Buff, Normal Attack

> Hi, I'm Maple!

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Velvet](../kibo/Velvet.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Kirami's Step — upgradable skill

<img src="../img/skill/tex_icon_skill_199008_00_8.png" width="48" alt="">

id `19900801` · JP キラミィのステップ · internal 枫糖_普通攻击

[Normal Attack] Performs a combo of up to 4 hits, dealing up to {0} of ATK as Light DMG to enemies.  [Charged Attack] Deals up to {1} of ATK as Light DMG to enemies. Using a Charged Attack grants "Meow Rush" for 10s. While active, each hit on an enemy deals 1 additional instance of Fixed DMG equal to 2% of ATK.  [Dash Attack] Deals {2} of ATK as Light DMG.  [Jump Attack] Deals {3} of ATK as Light DMG.

*The cute steps Kirami taught us! It's the special skill every Kibo Duel guide knows, meow!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Maple Sugar normal attack 1 hit1-2 — Final damage*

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

  element `199008000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Maple Sugar normal attack 1 hit3-4 — Final damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 6% of current ATK[0] of self |
  | 2 | none | 6.6% of current ATK[0] of self |
  | 3 | none | 7.2% of current ATK[0] of self |
  | 4 | none | 7.8% of current ATK[0] of self |
  | 5 | none | 8.4% of current ATK[0] of self |
  | 6 | none | 9% of current ATK[0] of self |
  | 7 | none | 9.6% of current ATK[0] of self |
  | 8 | none | 10.2% of current ATK[0] of self |
  | 9 | none | 10.8% of current ATK[0] of self |
  | 10 | none | 11.4% of current ATK[0] of self |
  | 11 | none | 12% of current ATK[0] of self |
  | 12 | none | 12.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `199008001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#600\|7#10000`

  Lv2: valueParam `1#660\|7#10000`

  Lv3: valueParam `1#720\|7#10000`

  Lv4: valueParam `1#780\|7#10000`

  Lv5: valueParam `1#840\|7#10000`

  Lv6: valueParam `1#900\|7#10000`

  Lv7: valueParam `1#960\|7#10000`

  Lv8: valueParam `1#1020\|7#10000`

  Lv9: valueParam `1#1080\|7#10000`

  Lv10: valueParam `1#1140\|7#10000`

  Lv11: valueParam `1#1200\|7#10000`

  Lv12: valueParam `1#1260\|7#10000`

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

`199008102` Fx

</details>

### Glittering Whirlwind — upgradable skill

<img src="../img/skill/tex_icon_skill_199008_03_8.png" width="48" alt="">

id `19900812` · JP キラキラ旋風 · internal 枫糖_小技能

[Star Echo Skill] Increases party ATK by 5% for 24s. Gains 1 Light Mark. Switching the active character does not interrupt this skill. Using a Star Echo Skill while "Meow Rush" is active enables a 2nd attack within 10s. Deals {0} of ATK as Light DMG to enemies in the area over multiple hits and increases party DMG dealt by 5% for 24s. Also gains 1 Light Mark. Switching the active character does not interrupt the 2nd Star Echo Skill attack.  [Star Link Attack] Deals {1} of ATK as Light DMG.

*Put your heart into it and leave a trail of sparkles across the battlefield, meow!*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maple Sugar: when holding exclusive buff, skill adds 1 extra hit*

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

  element `199008303` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maple Sugar skill skill hit 1 — Modify sub-skill index*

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

  element `199008023` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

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

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maple Sugar skill 1 hit buff effect — All-team ATK increased by 5%, lasting 24s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 5% |
  | 2 | 24 s | 5% |
  | 3 | 24 s | 5% |
  | 4 | 24 s | 5% |
  | 5 | 24 s | 5% |
  | 6 | 24 s | 5% |
  | 7 | 24 s | 5% |
  | 8 | 24 s | 5% |
  | 9 | 24 s | 5% |
  | 10 | 24 s | 5% |
  | 11 | 24 s | 5% |
  | 12 | 24 s | 5% |

  <details><summary>raw data</summary>

  element `199008026` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 999, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Tuning 6 - all-team Tuning Intensity increased, stacks up to 2 layers*

  | Lv | duration |
  |---|---|
  | 1 | 20 s |
  | 2 | 20 s |
  | 3 | 20 s |
  | 4 | 20 s |
  | 5 | 20 s |
  | 6 | 20 s |
  | 7 | 20 s |
  | 8 | 20 s |
  | 9 | 20 s |
  | 10 | 20 s |
  | 11 | 20 s |
  | 12 | 20 s |

  <details><summary>raw data</summary>

  element `199008409` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 2, elementType BuffElement

  </details>

- **MASTERY +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Tuning 6 - Tuning Intensity increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 6% |
  | 2 | -1 (as stored) | 6% |
  | 3 | -1 (as stored) | 6% |
  | 4 | -1 (as stored) | 6% |
  | 5 | -1 (as stored) | 6% |
  | 6 | -1 (as stored) | 6% |
  | 7 | -1 (as stored) | 6% |
  | 8 | -1 (as stored) | 6% |
  | 9 | -1 (as stored) | 6% |
  | 10 | -1 (as stored) | 6% |
  | 11 | -1 (as stored) | 6% |
  | 12 | -1 (as stored) | 6% |

  <details><summary>raw data</summary>

  element `199008410` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 2, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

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

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maple Sugar skill skill 2 hit — Revert to sub-skill index*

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

  element `199008024` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maple Sugar skill 2nd hit pull*

  | Lv | duration |
  |---|---|
  | 1 | 0.5 s |
  | 2 | 0.5 s |
  | 3 | 0.5 s |
  | 4 | 0.5 s |
  | 5 | 0.5 s |
  | 6 | 0.5 s |
  | 7 | 0.5 s |
  | 8 | 0.5 s |
  | 9 | 0.5 s |
  | 10 | 0.5 s |
  | 11 | 0.5 s |
  | 12 | 0.5 s |

  <details><summary>raw data</summary>

  element `199008142` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Maple Sugar skill 2 hit [Final] damage*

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

  element `199008030` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maple Sugar skill 2 hit buff effect — All-team Damage Amplification increased by 5%, lasting 24s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 500 |
  | 2 | 24 s | 500 |
  | 3 | 24 s | 500 |
  | 4 | 24 s | 500 |
  | 5 | 24 s | 500 |
  | 6 | 24 s | 500 |
  | 7 | 24 s | 500 |
  | 8 | 24 s | 500 |
  | 9 | 24 s | 500 |
  | 10 | 24 s | 500 |
  | 11 | 24 s | 500 |
  | 12 | 24 s | 500 |

  <details><summary>raw data</summary>

  element `199008028` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

<details><summary>visual-only effects (2)</summary>

`199008032` Fx, `199008031` FreezeFrame

</details>

### Paw Impact — upgradable skill

<img src="../img/skill/tex_icon_skill_199008_01_8.png" width="48" alt="">

id `19900813` · JP 肉球インパクト · internal 枫糖_必杀技

[Star Apex Ultimate] Deals {0} of ATK as Light DMG to enemies and gains 2 Light Marks and 1 Wood Mark. After using a Star Apex Ultimate, creates a magic circle for 10s. Deals {1} of ATK as Light DMG to enemies inside 1 time every 1s. Also gains "Meow Rush" for 10s. The active character gains 6% EX Power inside the circle. The effect lasts 10s after leaving it.

*All my energy and all my strength, in one hit!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Maple Sugar ultimate damage — Final damage*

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

  element `199008039` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Maple Sugar ultimate explosion damage — Final damage*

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

  element `199008040` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood-attribute resonance — Self*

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

  element `550` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **MASTERY_INC flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood ball sustained overlimit crit increase*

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

  element `554` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maple Sugar exclusive Buff marker — Lasts 10s, re-obtaining refreshes duration*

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

  element `199008300` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maple Sugar exclusive buff effect — For each hit of own damage, additionally deal 1 instance of True Damage*
  - then applies element `199008302`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): Maple Sugar exclusive buff effect True Damage effect*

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

  element `199008301` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Maple Sugar exclusive buff effect True Damage effect*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2% of current ATK[0] of self |
  | 2 | none | 2% of current ATK[0] of self |
  | 3 | none | 2% of current ATK[0] of self |
  | 4 | none | 2% of current ATK[0] of self |
  | 5 | none | 2% of current ATK[0] of self |
  | 6 | none | 2% of current ATK[0] of self |
  | 7 | none | 2% of current ATK[0] of self |
  | 8 | none | 2% of current ATK[0] of self |
  | 9 | none | 2% of current ATK[0] of self |
  | 10 | none | 2% of current ATK[0] of self |
  | 11 | none | 2% of current ATK[0] of self |
  | 12 | none | 2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `199008302` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 1 - exclusive Buff — Duration extended, main control can inherit*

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

  element `199008401` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 2 - exclusive buff trigger*
  - chance roll: formula 102200 `IF(self.ELEMENT_LAYERS[M]<I,T,F)` → `IF(self.ELEMENT_LAYERS[199008414]<1,1,0)`
  - then applies element `199008414`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Tuning 2 - exclusive buff trigger CD*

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

  element `199008413` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 2 - exclusive buff trigger CD*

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

  element `199008414` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Passive - Light element Damage Amplification*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 600 |
  | 2 | 24 s | 600 |
  | 3 | 24 s | 600 |
  | 4 | 24 s | 600 |
  | 5 | 24 s | 600 |
  | 6 | 24 s | 600 |
  | 7 | 24 s | 600 |
  | 8 | 24 s | 600 |
  | 9 | 24 s | 600 |
  | 10 | 24 s | 600 |
  | 11 | 24 s | 600 |
  | 12 | 24 s | 600 |

  <details><summary>raw data</summary>

  element `199008314` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **WOOD_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Passive - Wood element Damage Amplification*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 600 |
  | 2 | 24 s | 600 |
  | 3 | 24 s | 600 |
  | 4 | 24 s | 600 |
  | 5 | 24 s | 600 |
  | 6 | 24 s | 600 |
  | 7 | 24 s | 600 |
  | 8 | 24 s | 600 |
  | 9 | 24 s | 600 |
  | 10 | 24 s | 600 |
  | 11 | 24 s | 600 |
  | 12 | 24 s | 600 |

  <details><summary>raw data</summary>

  element `199008315` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Maple Sugar ultimate magic circle damage — Final damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK[0] of self |
  | 2 | none | 20% of current ATK[0] of self |
  | 3 | none | 20% of current ATK[0] of self |
  | 4 | none | 20% of current ATK[0] of self |
  | 5 | none | 20% of current ATK[0] of self |
  | 6 | none | 20% of current ATK[0] of self |
  | 7 | none | 20% of current ATK[0] of self |
  | 8 | none | 20% of current ATK[0] of self |
  | 9 | none | 20% of current ATK[0] of self |
  | 10 | none | 20% of current ATK[0] of self |
  | 11 | none | 20% of current ATK[0] of self |
  | 12 | none | 20% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `199008038` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Area detection element - characters within ultimate area gain Tuning Intensity*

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

  element `199008312` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

<details><summary>visual-only effects (4)</summary>

`199008128` FreezeFrame, `199008127` Fx, `199008130` FreezeFrame, `199008129` Fx

</details>

### Rallying Spirit — upgradable skill

<img src="../img/skill/tex_icon_skill_199008_04_8.png" width="48" alt="">

id `19900822` · JP 元気鼓舞 · internal 枫糖_留场技

[Starflash Switch] Triggers when leaving the field. Deals {0} of ATK as Light DMG to enemies and gains 1 Light Mark.  [Counter Attack] Deals {1} of ATK as Light DMG and gains "Meow Rush" for 10s.  [Perfect Parry] Guard against an attack and counter, dealing {2} of ATK as Light DMG and gaining "Meow Rush" for 10s.

*Even off-field, you'll still hear me cheering for you!*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **LIGHT_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 4 - enemies take 8% increased damage, lasting 24s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | -800 |
  | 2 | 24 s | -800 |
  | 3 | 24 s | -800 |
  | 4 | 24 s | -800 |
  | 5 | 24 s | -800 |
  | 6 | 24 s | -800 |
  | 7 | 24 s | -800 |
  | 8 | 24 s | -800 |
  | 9 | 24 s | -800 |
  | 10 | 24 s | -800 |
  | 11 | 24 s | -800 |
  | 12 | 24 s | -800 |

  <details><summary>raw data</summary>

  element `199008407` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Maple Sugar on-field skill damage — Final damage*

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

  element `199008029` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Maple Sugar heavy attack knockback damage — Final damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 15% of current ATK[0] of self |
  | 2 | none | 15% of current ATK[0] of self |
  | 3 | none | 15% of current ATK[0] of self |
  | 4 | none | 15% of current ATK[0] of self |
  | 5 | none | 15% of current ATK[0] of self |
  | 6 | none | 15% of current ATK[0] of self |
  | 7 | none | 15% of current ATK[0] of self |
  | 8 | none | 15% of current ATK[0] of self |
  | 9 | none | 15% of current ATK[0] of self |
  | 10 | none | 15% of current ATK[0] of self |
  | 11 | none | 15% of current ATK[0] of self |
  | 12 | none | 15% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `199008007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maple Sugar heavy attack cat head displacement pull — Move following the cat paw*

  | Lv | duration |
  |---|---|
  | 1 | 0.05 s |
  | 2 | 0.05 s |
  | 3 | 0.05 s |
  | 4 | 0.05 s |
  | 5 | 0.05 s |
  | 6 | 0.05 s |
  | 7 | 0.05 s |
  | 8 | 0.05 s |
  | 9 | 0.05 s |
  | 10 | 0.05 s |
  | 11 | 0.05 s |
  | 12 | 0.05 s |

  <details><summary>raw data</summary>

  element `199008122` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

<details><summary>visual-only effects (2)</summary>

`199008120` Fx, `199008121` FreezeFrame

</details>

### Feline Fighting Spirit — passive

<img src="../img/skill/tex_icon_skill_199008_05_8.png" width="48" alt="">

id `19900861` · JP ニャオの闘志 · internal 星赐

When using a Star Echo Skill or Star Apex Ultimate while "Meow Rush" is active, increases the party's Light DMG and Wood DMG by 6% (max 3 stacks, lasts 24s).

*Every whirlwind attack stirs its fighting spirit. Twice as cute, and at full power!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maple Syrup passive skill buff*

  duration: 1

  <details><summary>raw data</summary>

  element `199008304` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Maple Syrup passive skill trigger*
  - condition 5 with param 19900812
  - then applies element `199008314`: **LIGHT_SHOOTDMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Passive - Light element Damage Amplification*
  - then applies element `199008315`: **WOOD_SHOOTDMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Passive - Wood element Damage Amplification*

  duration: 1

  <details><summary>raw data</summary>

  element `199008305` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Passive - Light element Damage Amplification*

  duration: 1 · amount: 24 s

  <details><summary>raw data</summary>

  element `199008314` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **WOOD_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Passive - Wood element Damage Amplification*

  duration: 1 · amount: 24 s

  <details><summary>raw data</summary>

  element `199008315` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_199008_05_8.png" width="48" alt="">

id `19900862` · JP パッシブスキル2 · internal 被动技能2

When using a Star Echo Skill or Star Apex Ultimate while "Meow Rush" is active, increases the party's Light DMG and Wood DMG by 6% (max 3 stacks, lasts 24s).
