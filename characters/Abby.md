# Abby

<img src="../img/char/107003.png" width="256" alt="Abby">

JP アビィ · id `107003` · element Water Attribute · rarity 4 · role Assassin, Break, Charged Attack

> Abby's hungry. Something smells good over here...

[← characters](README.md) · [index](../README.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Abby Rush — upgradable skill

<img src="../img/skill/tex_icon_skill_107003_00_6.png" width="48" alt="">

id `10700301` · JP アビィラッシュ · internal 阿比_普通攻击

[Normal Attack] Performs up to 4 consecutive hits, dealing up to {0} of ATK as Water DMG. Hold the attack button after the 2nd hit to follow up with Charged Attack Form 2. Hold it after the 3rd or 4th hit to follow up with Charged Attack Form 3.  [Charged Attack] Deals {1} of ATK as Water DMG to enemies. Hold the attack button after the 2nd, 3rd, or 4th Normal Attack hit to use a Follow-up Charged Attack. Form 2 follows the 2nd Normal Attack hit. Pulls enemies in, deals {2} of ATK as Water DMG, and restores 3 Star Apex Charge. Form 3 follows the 3rd or 4th Normal Attack hit. Increases Stagger RES by 1 level while charging. Attacks enemies in 3 hits for {3}/{4}/{5} of ATK as Water DMG, respectively. The final hit can consume 2 Water Marks or 2 Wood Marks to deal EX DMG of that element 1 time. Also deals heavy damage to enemy Posture Gauge. Each 1 Mark consumed applies 1 stack of "Press the Advantage" to the enemy. Each 1 stack increases non-EX DMG Taken by Broken targets by 10% (max 6 stacks). Lasts until the target recovers its Posture Gauge. Switching the active character does not interrupt the skill.  [Dash Attack] Deals {6} of ATK as Water DMG.  [Jump Attack] Deals {7} of ATK as Water DMG.

*Faster, faster. Abby's tummy's gonna start rumbling!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): A1 \| hit 1 \| Left — Left hit*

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

  element `107003003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): A1 \| hit 1 \| Left — Left hit*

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

  element `107003122` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (5)</summary>

`107003118` Fx, `107003155` FreezeFrame, `107003139` Fx, `107003117` FreezeFrame, `107003140` Fx

</details>

### Avi Dash — upgradable skill

<img src="../img/skill/tex_icon_skill_107003_03_6.png" width="48" alt="">

id `10700312` · JP アビィダッシュ · internal 阿比_疾风术

[Star Echo Skill] Deals {0} of ATK as Water DMG to enemies and gains 2 Water Mark. If every hit lands, restores 5 Star Apex Charge. Using a Charged Attack shortly after a Star Echo Skill triggers Charged Attack Form 2. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Water DMG.

*Abby is always serious about getting rid of every last "bad kid".*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S3 \| hit 1~5 — Mid hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK[0] of self |
  | 2 | none | 22% of current ATK[0] of self |
  | 3 | none | 24% of current ATK[0] of self |
  | 4 | none | 26% of current ATK[0] of self |
  | 5 | none | 28% of current ATK[0] of self |
  | 6 | none | 30% of current ATK[0] of self |
  | 7 | none | 32% of current ATK[0] of self |
  | 8 | none | 34% of current ATK[0] of self |
  | 9 | none | 36% of current ATK[0] of self |
  | 10 | none | 38% of current ATK[0] of self |
  | 11 | none | 40% of current ATK[0] of self |
  | 12 | none | 42% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107003063` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2000\|7#10000`

  Lv2: valueParam `1#2200\|7#10000`

  Lv3: valueParam `1#2400\|7#10000`

  Lv4: valueParam `1#2600\|7#10000`

  Lv5: valueParam `1#2800\|7#10000`

  Lv6: valueParam `1#3000\|7#10000`

  Lv7: valueParam `1#3200\|7#10000`

  Lv8: valueParam `1#3400\|7#10000`

  Lv9: valueParam `1#3600\|7#10000`

  Lv10: valueParam `1#3800\|7#10000`

  Lv11: valueParam `1#4000\|7#10000`

  Lv12: valueParam `1#4200\|7#10000`

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): Per hit \| Sp + 0.7 — Charge SP + 0.7*

  duration: none · cooldown change (SetCoolDown): 50% (all levels)

  <details><summary>raw data</summary>

  element `107003163` (ConfigTSpElementParams) · combineType Coexist, combineNumber -1, elementType SpElement

  cooldown change (SetCoolDown): formula 3 `A/10000`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water attribute resonance — Self*

  duration: -0.001 s (all levels)

  <details><summary>raw data</summary>

  element `850` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water Ball damage amplification increase*

  duration: -1 (as stored) · amount: 40 (all levels)

  <details><summary>raw data</summary>

  element `854` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 5, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - light hit — L2, about 0.1s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510008` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S3 \| hit 1~5 — Mid hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK[0] of self |
  | 2 | none | 22% of current ATK[0] of self |
  | 3 | none | 24% of current ATK[0] of self |
  | 4 | none | 26% of current ATK[0] of self |
  | 5 | none | 28% of current ATK[0] of self |
  | 6 | none | 30% of current ATK[0] of self |
  | 7 | none | 32% of current ATK[0] of self |
  | 8 | none | 34% of current ATK[0] of self |
  | 9 | none | 36% of current ATK[0] of self |
  | 10 | none | 38% of current ATK[0] of self |
  | 11 | none | 40% of current ATK[0] of self |
  | 12 | none | 42% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107003113` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2000\|7#10000`

  Lv2: valueParam `1#2200\|7#10000`

  Lv3: valueParam `1#2400\|7#10000`

  Lv4: valueParam `1#2600\|7#10000`

  Lv5: valueParam `1#2800\|7#10000`

  Lv6: valueParam `1#3000\|7#10000`

  Lv7: valueParam `1#3200\|7#10000`

  Lv8: valueParam `1#3400\|7#10000`

  Lv9: valueParam `1#3600\|7#10000`

  Lv10: valueParam `1#3800\|7#10000`

  Lv11: valueParam `1#4000\|7#10000`

  Lv12: valueParam `1#4200\|7#10000`

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): Per hit \| Sp + 0.7 — Charge SP + 0.7*

  duration: none · cooldown change (SetCoolDown): 100% (all levels)

  <details><summary>raw data</summary>

  element `107003164` (ConfigTSpElementParams) · combineType Coexist, combineNumber -1, elementType SpElement

  cooldown change (SetCoolDown): formula 3 `A/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - medium hit — L3, 0.5s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510009` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S3 \| hit 1~5 — Mid hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK[0] of self |
  | 2 | none | 22% of current ATK[0] of self |
  | 3 | none | 24% of current ATK[0] of self |
  | 4 | none | 26% of current ATK[0] of self |
  | 5 | none | 28% of current ATK[0] of self |
  | 6 | none | 30% of current ATK[0] of self |
  | 7 | none | 32% of current ATK[0] of self |
  | 8 | none | 34% of current ATK[0] of self |
  | 9 | none | 36% of current ATK[0] of self |
  | 10 | none | 38% of current ATK[0] of self |
  | 11 | none | 40% of current ATK[0] of self |
  | 12 | none | 42% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107003153` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2000\|7#10000`

  Lv2: valueParam `1#2200\|7#10000`

  Lv3: valueParam `1#2400\|7#10000`

  Lv4: valueParam `1#2600\|7#10000`

  Lv5: valueParam `1#2800\|7#10000`

  Lv6: valueParam `1#3000\|7#10000`

  Lv7: valueParam `1#3200\|7#10000`

  Lv8: valueParam `1#3400\|7#10000`

  Lv9: valueParam `1#3600\|7#10000`

  Lv10: valueParam `1#3800\|7#10000`

  Lv11: valueParam `1#4000\|7#10000`

  Lv12: valueParam `1#4200\|7#10000`

  </details>

<details><summary>visual-only effects (4)</summary>

`107003029` FreezeFrame, `107003005` Fx, `107003207` FreezeFrame, `107003115` Fx

</details>

### Ravenous Dragon's Breath — upgradable skill

<img src="../img/skill/tex_icon_skill_107003_01_6.png" width="48" alt="">

id `10700313` · JP 餓竜のブレス · internal 阿比_庇护箭矢

[Star Apex Ultimate] Deals {0} of ATK as Water DMG to enemies. Can consume up to 2 Water Marks or up to 2 Wood Marks. Consumes all Marks of the 1 selected element and deals EX DMG of that element 1 time. Also deals heavy damage to enemy Posture Gauge. On hit, increases enemy DMG Taken by {1} for 20s. For each 1 Mark consumed, applies 1 stack of "Press the Advantage". Each 1 stack increases non-EX DMG Taken by Broken targets by 10% (max 6 stacks). Lasts until the target recovers its Posture Gauge. Can move a short distance while using the Star Apex Ultimate.

*The wicked dragon ate its fill and sighed in contentment. Its foes fell one by one.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S1 \| hit 6~9 — Mid hit*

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

  element `107003084` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate Resonance Echo consumption — Resonance Echo group consumption*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `107003167` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S1 \| hit 6~9 — Mid hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 400% of current ATK[0] of self |
  | 2 | none | 440% of current ATK[0] of self |
  | 3 | none | 480% of current ATK[0] of self |
  | 4 | none | 520% of current ATK[0] of self |
  | 5 | none | 560% of current ATK[0] of self |
  | 6 | none | 600% of current ATK[0] of self |
  | 7 | none | 640% of current ATK[0] of self |
  | 8 | none | 680% of current ATK[0] of self |
  | 9 | none | 720% of current ATK[0] of self |
  | 10 | none | 760% of current ATK[0] of self |
  | 11 | none | 800% of current ATK[0] of self |
  | 12 | none | 840% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107003150` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#40000\|7#10000`

  Lv2: valueParam `1#44000\|7#10000`

  Lv3: valueParam `1#48000\|7#10000`

  Lv4: valueParam `1#52000\|7#10000`

  Lv5: valueParam `1#56000\|7#10000`

  Lv6: valueParam `1#60000\|7#10000`

  Lv7: valueParam `1#64000\|7#10000`

  Lv8: valueParam `1#68000\|7#10000`

  Lv9: valueParam `1#72000\|7#10000`

  Lv10: valueParam `1#76000\|7#10000`

  Lv11: valueParam `1#80000\|7#10000`

  Lv12: valueParam `1#84000\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate Debuff*

  duration: 20 s (all levels)

  <details><summary>raw data</summary>

  element `107003262` (ConfigTBuffElementParams) · time 20000, combineType Cover, elementType BuffElement

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Abby ultimate debuff - increased damage taken*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -1500 |
  | 2 | -1 (as stored) | -1650 |
  | 3 | -1 (as stored) | -1800 |
  | 4 | -1 (as stored) | -1950 |
  | 5 | -1 (as stored) | -2100 |
  | 6 | -1 (as stored) | -2250 |
  | 7 | -1 (as stored) | -2400 |
  | 8 | -1 (as stored) | -2550 |
  | 9 | -1 (as stored) | -2700 |
  | 10 | -1 (as stored) | -2850 |
  | 11 | -1 (as stored) | -3000 |
  | 12 | -1 (as stored) | -3150 |

  <details><summary>raw data</summary>

  element `107003263` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1500\|7#10000`

  Lv2: valueParam `1#-1650\|7#10000`

  Lv3: valueParam `1#-1800\|7#10000`

  Lv4: valueParam `1#-1950\|7#10000`

  Lv5: valueParam `1#-2100\|7#10000`

  Lv6: valueParam `1#-2250\|7#10000`

  Lv7: valueParam `1#-2400\|7#10000`

  Lv8: valueParam `1#-2550\|7#10000`

  Lv9: valueParam `1#-2700\|7#10000`

  Lv10: valueParam `1#-2850\|7#10000`

  Lv11: valueParam `1#-3000\|7#10000`

  Lv12: valueParam `1#-3150\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S1 \| hit 6~9 overlimit damage — Mid hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 400% of current ATK[0] of self |
  | 2 | none | 440% of current ATK[0] of self |
  | 3 | none | 480% of current ATK[0] of self |
  | 4 | none | 520% of current ATK[0] of self |
  | 5 | none | 560% of current ATK[0] of self |
  | 6 | none | 600% of current ATK[0] of self |
  | 7 | none | 640% of current ATK[0] of self |
  | 8 | none | 680% of current ATK[0] of self |
  | 9 | none | 720% of current ATK[0] of self |
  | 10 | none | 760% of current ATK[0] of self |
  | 11 | none | 800% of current ATK[0] of self |
  | 12 | none | 840% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107003424` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#40000\|7#10000`

  Lv2: valueParam `1#44000\|7#10000`

  Lv3: valueParam `1#48000\|7#10000`

  Lv4: valueParam `1#52000\|7#10000`

  Lv5: valueParam `1#56000\|7#10000`

  Lv6: valueParam `1#60000\|7#10000`

  Lv7: valueParam `1#64000\|7#10000`

  Lv8: valueParam `1#68000\|7#10000`

  Lv9: valueParam `1#72000\|7#10000`

  Lv10: valueParam `1#76000\|7#10000`

  Lv11: valueParam `1#80000\|7#10000`

  Lv12: valueParam `1#84000\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - fire shot — L2, about 0.2s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510003` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - light hit — L2, about 0.1s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510008` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - heavy hit — L5, 0.5s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510010` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 6 - attribute change - whole team heavy attack damage increased, lasts 24s*

  duration: 24 s · amount: 1800 (all levels)

  <details><summary>raw data</summary>

  element `107003412` (ConfigTChangePropertyElementParams) · time 24000, combineType Cover, combineNumber 1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

<details><summary>visual-only effects (3)</summary>

`107003136` Fx, `107003152` FreezeFrame, `107003151` Fx

</details>

### Abby's Roar — upgradable skill

<img src="../img/skill/tex_icon_skill_107003_07_6.png" width="48" alt="">

id `10700321` · JP アビィの咆哮 · internal 阿比_快速射击

[Starflash Switch] Triggers when entering the field. Deals {0} of ATK as Water DMG to enemies. Hold Attack at this point to chain into Special Charged Attack Form 3.  [Counter Attack] Deals {1} of ATK as Water DMG.  [Perfect Parry] Guard against an attack and counter, dealing {2} of ATK as Water DMG to enemies and restoring 3 Star Apex Charge. Hold Attack at this point to chain into Special Charged Attack Form 3.

*Who could blame you for losing your nerve in the face of the mighty "Dragon's Roar"?*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S2 \| hit 2~3 \| Right — Right hit*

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

  element `107003239` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): S2 \| hit 2~3 \| Right — Right hit*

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

  element `107003244` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - fire shot — L2, about 0.2s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510003` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Displacement element — Implements push, pull, and area push/pull centered on a target*

  duration: 0.2 s (all levels)

  <details><summary>raw data</summary>

  element `107003246` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **InterruptionLevel flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 1 - attribute change - stagger resistance increased*

  duration: 8 s · amount: 10 (all levels)

  <details><summary>raw data</summary>

  element `107003401` (ConfigTChangePropertyElementParams) · time 8000, combineType Cover, attributeID InterruptionLevel, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 1 - attribute change - damage reduction*

  duration: 8 s · amount: 8000 (all levels)

  <details><summary>raw data</summary>

  element `107003402` (ConfigTChangePropertyElementParams) · time 8000, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): A4 \| hit 3 \| Right — Right hit*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `107003135` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Abby defense down — Abby defense down*

  duration: 5 s (all levels)

  <details><summary>raw data</summary>

  element `107003185` (ConfigTBuffElementParams) · time 5000, combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Base stat change — Attribute change base*

  duration: -1 (as stored) · amount: -5% (all levels)

  <details><summary>raw data</summary>

  element `107003186` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **MDEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Base stat change — Attribute change base*

  duration: -1 (as stored) · amount: -5% (all levels)

  <details><summary>raw data</summary>

  element `107003187` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, combineNumber -1, attributeID MDEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`107003240` Fx, `107003241` FreezeFrame

</details>

### Spirit Dragon's Breath — passive

<img src="../img/skill/tex_icon_skill_107003_05_6.png" width="48" alt="">

id `10700361` · JP 霊竜の息吹 · internal 星赐

When a Charged Attack hits, increases enemy Break Efficiency Taken by 30% for 24s.

*Let's take down the "bad kid"!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive mark 1 — Passive mark 1*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `107003193` (ConfigTBuffElementParams) · time -1, combineType Cover, combineNumber -1, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_107003_06_6.png" width="48" alt="">

id `10700362` · JP パッシブスキル2 · internal 被动技能2

When a Charged Attack hits, increases enemy Break Efficiency Taken by 30% for 24s.
