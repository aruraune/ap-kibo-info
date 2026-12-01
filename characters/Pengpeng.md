# Pengpeng

<img src="../img/char/101007.png" width="256" alt="Pengpeng">

JP ポンポン · id `101007` · element Fire Attribute · rarity 3 · role Attacker, Normal Attack

> Hmm? You're new to kung fu, aren't you?! Hmm, hmm... You've got potential. Train with Pengpeng and you'll get even stronger!

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Tangtang](../kibo/Tangtang.md) · Bond Kibo: [Tangtang](../kibo/Tangtang.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Pengpeng's Intercepting Fist — upgradable skill

<img src="../img/skill/tex_icon_skill_101007_00_1.png" width="48" alt="">

id `10100701` · JP ポン流截拳 · internal 芃芃_普通攻击

[Normal Attack] Performs a combo of up to 4 hits, dealing up to {0} of ATK as Fire DMG to enemies. If the 1st hit lands, automatically follows up with the 2nd hit. During the 4th hit, press Attack repeatedly to chain attacks and increase Normal Attack DMG based on the number of attacks. Hold Attack during the 4th hit to perform a Follow-up Charged Attack.  [Charged Attack] Deals {1} of ATK as Fire DMG to enemies. When chained from the 4th Normal Attack hit, increases Stagger RES by 1 level and deals {2} of ATK as Fire DMG. Also enhances the next Star Echo Skill and restores 2 Star Apex Charge to the party. On hit, reduces the Star Echo Skill cooldown by 1s.  [Dash Attack] Deals {3} of ATK as Fire DMG.  [Jump Attack] Deals {4} of ATK as Fire DMG.

*"A rookie's flurry can beat a master". That's the secret of Pengpeng's martial arts.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heavy Attack follow-up trigger — After skill2 charged hit lands*

  | Lv | duration |
  |---|---|
  | 1 | 0.4 s |
  | 2 | 0.4 s |
  | 3 | 0.4 s |
  | 4 | 0.4 s |
  | 5 | 0.4 s |
  | 6 | 0.4 s |
  | 7 | 0.4 s |
  | 8 | 0.4 s |
  | 9 | 0.4 s |
  | 10 | 0.4 s |
  | 11 | 0.4 s |
  | 12 | 0.4 s |

  <details><summary>raw data</summary>

  element `101007167` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 16% of current ATK[0] of self |
  | 2 | none | 17.6% of current ATK[0] of self |
  | 3 | none | 19.2% of current ATK[0] of self |
  | 4 | none | 20.8% of current ATK[0] of self |
  | 5 | none | 22.4% of current ATK[0] of self |
  | 6 | none | 24% of current ATK[0] of self |
  | 7 | none | 25.6% of current ATK[0] of self |
  | 8 | none | 27.2% of current ATK[0] of self |
  | 9 | none | 28.8% of current ATK[0] of self |
  | 10 | none | 30.4% of current ATK[0] of self |
  | 11 | none | 32% of current ATK[0] of self |
  | 12 | none | 33.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101007088` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1600\|7#10000`

  Lv2: valueParam `1#1760\|7#10000`

  Lv3: valueParam `1#1920\|7#10000`

  Lv4: valueParam `1#2080\|7#10000`

  Lv5: valueParam `1#2240\|7#10000`

  Lv6: valueParam `1#2400\|7#10000`

  Lv7: valueParam `1#2560\|7#10000`

  Lv8: valueParam `1#2720\|7#10000`

  Lv9: valueParam `1#2880\|7#10000`

  Lv10: valueParam `1#3040\|7#10000`

  Lv11: valueParam `1#3200\|7#10000`

  Lv12: valueParam `1#3360\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff element template — All elements under a buff element are removed when the buff element is removed.*

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |
  | 2 | 0.3 s |
  | 3 | 0.3 s |
  | 4 | 0.3 s |
  | 5 | 0.3 s |
  | 6 | 0.3 s |
  | 7 | 0.3 s |
  | 8 | 0.3 s |
  | 9 | 0.3 s |
  | 10 | 0.3 s |
  | 11 | 0.3 s |
  | 12 | 0.3 s |

  <details><summary>raw data</summary>

  element `101007169` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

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

  element `101007012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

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

  element `101007007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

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

  element `101007100` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

<details><summary>visual-only effects (5)</summary>

`101007014` Fx, `101007090` FreezeFrame, `101007089` FreezeFrame, `101007008` Fx, `101007099` FreezeFrame

</details>

### Dragon Plays with Pearl — upgradable skill

<img src="../img/skill/tex_icon_skill_101007_03_1.png" width="48" alt="">

id `10100712` · JP 蛟龍戯珠 · internal 芃芃_炎舞

[Star Echo Skill] Deals {0} of ATK as Fire DMG to enemies and gains 1 Earth Mark. After a Follow-up Charged Attack, can use an enhanced Star Echo Skill. The enhanced skill grants 2 Earth Marks and increases party Fire and Earth DMG by 10% for 24s. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Fire DMG.

*You call it "Dragon Plays with Pearl", but it doesn't work without both the dragon and the "pearl", does it?*

**Cooldown in battle:** 20 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 80% — 80% ATK*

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

  element `101007087` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Earth Attribute Resonance - Main Body*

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

  element `650` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Earth break efficiency increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 60 |
  | 2 | -1 (as stored) | 60 |
  | 3 | -1 (as stored) | 60 |
  | 4 | -1 (as stored) | 60 |
  | 5 | -1 (as stored) | 60 |
  | 6 | -1 (as stored) | 60 |
  | 7 | -1 (as stored) | 60 |
  | 8 | -1 (as stored) | 60 |
  | 9 | -1 (as stored) | 60 |
  | 10 | -1 (as stored) | 60 |
  | 11 | -1 (as stored) | 60 |
  | 12 | -1 (as stored) | 60 |

  <details><summary>raw data</summary>

  element `654` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 80% — 80% ATK*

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

  element `101007122` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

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

  element `101007086` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 80% — 80% ATK*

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

  element `101007220` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **FIRE_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Enhanced skill effect - Fire damage increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 1000 |
  | 2 | 24 s | 1000 |
  | 3 | 24 s | 1000 |
  | 4 | 24 s | 1000 |
  | 5 | 24 s | 1000 |
  | 6 | 24 s | 1000 |
  | 7 | 24 s | 1000 |
  | 8 | 24 s | 1000 |
  | 9 | 24 s | 1000 |
  | 10 | 24 s | 1000 |
  | 11 | 24 s | 1000 |
  | 12 | 24 s | 1000 |

  <details><summary>raw data</summary>

  element `101007424` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **EARTH_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Enhanced skill effect - Earth damage increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 1000 |
  | 2 | 24 s | 1000 |
  | 3 | 24 s | 1000 |
  | 4 | 24 s | 1000 |
  | 5 | 24 s | 1000 |
  | 6 | 24 s | 1000 |
  | 7 | 24 s | 1000 |
  | 8 | 24 s | 1000 |
  | 9 | 24 s | 1000 |
  | 10 | 24 s | 1000 |
  | 11 | 24 s | 1000 |
  | 12 | 24 s | 1000 |

  <details><summary>raw data</summary>

  element `101007425` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID EARTH_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 80% — 80% ATK*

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

  element `101007141` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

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

  element `101007144` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Base immunity — Base immunity damage - Physical*

  | Lv | duration |
  |---|---|
  | 1 | 0.06 s |
  | 2 | 0.06 s |
  | 3 | 0.06 s |
  | 4 | 0.06 s |
  | 5 | 0.06 s |
  | 6 | 0.06 s |
  | 7 | 0.06 s |
  | 8 | 0.06 s |
  | 9 | 0.06 s |
  | 10 | 0.06 s |
  | 11 | 0.06 s |
  | 12 | 0.06 s |

  <details><summary>raw data</summary>

  element `101007131` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sub-skill element — Modify sub-skill index*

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

  element `101007198` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Tuning 2: Enhanced skill increases whole team's Fire damage*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 800 |
  | 2 | 24 s | 800 |
  | 3 | 24 s | 800 |
  | 4 | 24 s | 800 |
  | 5 | 24 s | 800 |
  | 6 | 24 s | 800 |
  | 7 | 24 s | 800 |
  | 8 | 24 s | 800 |
  | 9 | 24 s | 800 |
  | 10 | 24 s | 800 |
  | 11 | 24 s | 800 |
  | 12 | 24 s | 800 |

  <details><summary>raw data</summary>

  element `101007405` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, frequency 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **EARTH_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Tuning 2 Enhanced skill increases the whole team's Earth attribute damage*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 800 |
  | 2 | 24 s | 800 |
  | 3 | 24 s | 800 |
  | 4 | 24 s | 800 |
  | 5 | 24 s | 800 |
  | 6 | 24 s | 800 |
  | 7 | 24 s | 800 |
  | 8 | 24 s | 800 |
  | 9 | 24 s | 800 |
  | 10 | 24 s | 800 |
  | 11 | 24 s | 800 |
  | 12 | 24 s | 800 |

  <details><summary>raw data</summary>

  element `101007406` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, frequency 1, attributeID EARTH_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 80% — 80% ATK*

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

  element `101007139` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (3)</summary>

`101007103` Fx, `101007050` Fx, `101007049` FreezeFrame

</details>

### Pouncing Tiger — upgradable skill

<img src="../img/skill/tex_icon_skill_101007_01_1.png" width="48" alt="">

id `10100713` · JP 猛虎撲食 · internal 芃芃_天登

[Star Apex Ultimate] Deals {0} of ATK as Fire DMG to enemies. On hit, gains 3 Earth Marks, and increases party Fire DMG and Earth DMG by 20% each for 24s.

*Every meal is a chance to train. There's a secret to master in every recipe and every kung fu stance.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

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

  element `101007121` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Earth Attribute Resonance - Main Body*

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

  element `650` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Earth break efficiency increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 60 |
  | 2 | -1 (as stored) | 60 |
  | 3 | -1 (as stored) | 60 |
  | 4 | -1 (as stored) | 60 |
  | 5 | -1 (as stored) | 60 |
  | 6 | -1 (as stored) | 60 |
  | 7 | -1 (as stored) | 60 |
  | 8 | -1 (as stored) | 60 |
  | 9 | -1 (as stored) | 60 |
  | 10 | -1 (as stored) | 60 |
  | 11 | -1 (as stored) | 60 |
  | 12 | -1 (as stored) | 60 |

  <details><summary>raw data</summary>

  element `654` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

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

  element `101007127` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 270% of current ATK[0] of self |
  | 2 | none | 297% of current ATK[0] of self |
  | 3 | none | 324% of current ATK[0] of self |
  | 4 | none | 351% of current ATK[0] of self |
  | 5 | none | 378% of current ATK[0] of self |
  | 6 | none | 405% of current ATK[0] of self |
  | 7 | none | 432% of current ATK[0] of self |
  | 8 | none | 459% of current ATK[0] of self |
  | 9 | none | 486% of current ATK[0] of self |
  | 10 | none | 513% of current ATK[0] of self |
  | 11 | none | 540% of current ATK[0] of self |
  | 12 | none | 567% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101007120` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#27000\|7#10000`

  Lv2: valueParam `1#29700\|7#10000`

  Lv3: valueParam `1#32400\|7#10000`

  Lv4: valueParam `1#35100\|7#10000`

  Lv5: valueParam `1#37800\|7#10000`

  Lv6: valueParam `1#40500\|7#10000`

  Lv7: valueParam `1#43200\|7#10000`

  Lv8: valueParam `1#45900\|7#10000`

  Lv9: valueParam `1#48600\|7#10000`

  Lv10: valueParam `1#51300\|7#10000`

  Lv11: valueParam `1#54000\|7#10000`

  Lv12: valueParam `1#56700\|7#10000`

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fire attribute damage — Fire attribute damage*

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

  element `101007411` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **EARTH_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Earth attribute damage — Earth attribute damage*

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

  element `101007228` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, frequency 1, attributeID EARTH_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Tuning 6 Ultimate's last hit increases own ATK by X% for Y s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 15% |
  | 2 | 24 s | 15% |
  | 3 | 24 s | 15% |
  | 4 | 24 s | 15% |
  | 5 | 24 s | 15% |
  | 6 | 24 s | 15% |
  | 7 | 24 s | 15% |
  | 8 | 24 s | 15% |
  | 9 | 24 s | 15% |
  | 10 | 24 s | 15% |
  | 11 | 24 s | 15% |
  | 12 | 24 s | 15% |

  <details><summary>raw data</summary>

  element `101007410` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 1, frequency 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 6 - Ultimate's last hit adds 1 Earth mark*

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

  element `101007409` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 270% of current ATK[0] of self |
  | 2 | none | 297% of current ATK[0] of self |
  | 3 | none | 324% of current ATK[0] of self |
  | 4 | none | 351% of current ATK[0] of self |
  | 5 | none | 378% of current ATK[0] of self |
  | 6 | none | 405% of current ATK[0] of self |
  | 7 | none | 432% of current ATK[0] of self |
  | 8 | none | 459% of current ATK[0] of self |
  | 9 | none | 486% of current ATK[0] of self |
  | 10 | none | 513% of current ATK[0] of self |
  | 11 | none | 540% of current ATK[0] of self |
  | 12 | none | 567% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101007150` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#27000\|7#10000`

  Lv2: valueParam `1#29700\|7#10000`

  Lv3: valueParam `1#32400\|7#10000`

  Lv4: valueParam `1#35100\|7#10000`

  Lv5: valueParam `1#37800\|7#10000`

  Lv6: valueParam `1#40500\|7#10000`

  Lv7: valueParam `1#43200\|7#10000`

  Lv8: valueParam `1#45900\|7#10000`

  Lv9: valueParam `1#48600\|7#10000`

  Lv10: valueParam `1#51300\|7#10000`

  Lv11: valueParam `1#54000\|7#10000`

  Lv12: valueParam `1#56700\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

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

  element `101007222` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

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

  element `101007224` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (3)</summary>

`101007059` Fx, `101007058` FreezeFrame, `101007124` Fx

</details>

### Come at me! — upgradable skill

<img src="../img/skill/tex_icon_skill_101007_04_1.png" width="48" alt="">

id `10100722` · JP かかってこい！ · internal 芃芃_猛攻

[Starflash Switch] Triggers on leaving the field. Deals {0} of ATK as Fire DMG to enemies and gains 1 Earth Mark.  [Counter Attack] Deals {1} of ATK as Fire DMG.  [Perfect Guard] Can guard against this attack and counter, dealing {2} of ATK as Fire DMG. A Normal Attack performed at this point starts from the 3rd hit.

*"You have a problem with this master?! Then come at me!"*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Heavy attack - attack hit count 1 — Damage base*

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

  element `101007101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Earth Attribute Resonance - Main Body*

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

  element `650` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Earth break efficiency increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 60 |
  | 2 | -1 (as stored) | 60 |
  | 3 | -1 (as stored) | 60 |
  | 4 | -1 (as stored) | 60 |
  | 5 | -1 (as stored) | 60 |
  | 6 | -1 (as stored) | 60 |
  | 7 | -1 (as stored) | 60 |
  | 8 | -1 (as stored) | 60 |
  | 9 | -1 (as stored) | 60 |
  | 10 | -1 (as stored) | 60 |
  | 11 | -1 (as stored) | 60 |
  | 12 | -1 (as stored) | 60 |

  <details><summary>raw data</summary>

  element `654` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate: whole team heal — Whole team recovery*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2% of current Max HP[0] of self |
  | 2 | none | 2% of current Max HP[0] of self |
  | 3 | none | 2% of current Max HP[0] of self |
  | 4 | none | 2% of current Max HP[0] of self |
  | 5 | none | 2% of current Max HP[0] of self |
  | 6 | none | 2% of current Max HP[0] of self |
  | 7 | none | 2% of current Max HP[0] of self |
  | 8 | none | 2% of current Max HP[0] of self |
  | 9 | none | 2% of current Max HP[0] of self |
  | 10 | none | 2% of current Max HP[0] of self |
  | 11 | none | 2% of current Max HP[0] of self |
  | 12 | none | 2% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `107002240` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  </details>

### Flurry of Fists! — passive

<img src="../img/skill/tex_icon_skill_101007_05_1.png" width="48" alt="">

id `10100761` · JP 連珠拳！ · internal 星赐

When the 4th Normal Attack hit lands, increases the party's Charged Attack DMG by 6% (max 3 stacks, lasts 24s).

*Watch a master at work!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive effect marker*

  duration: 1

  <details><summary>raw data</summary>

  element `101007156` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, frequency 1, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_101007_06_1.png" width="48" alt="">

id `10100762` · JP パッシブスキル2 · internal 被动技能2

When the 4th Normal Attack hit lands, increases the party's Charged Attack DMG by 6% (max 3 stacks, lasts 24s).

*Watch a master at work!*
