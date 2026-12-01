# Terara

<img src="../img/char/108001.png" width="256" alt="Terara">

JP テララ · id `108001` · element Fire Attribute · rarity 3 · role Attacker, Mark EX, Charged Attack

> Hey there! Terara here! I hear you're in trouble, huh? Heh heh, relax. I'm here now, so everything's gonna be fine!

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Ur](../kibo/Ur.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Flamewolf Sprint — upgradable skill

<img src="../img/skill/tex_icon_skill_108001_00_1.png" width="48" alt="">

id `10800101` · JP 火狼の疾駆 · internal 忒拉拉_普通攻击

[Normal Attack] Performs up to 5 consecutive hits, dealing up to {0} of ATK as Fire DMG. When the 5th hit lands, can consume 1 Fire Mark to deal EX DMG 1 time. Also gains "Burn" for 15s. While it lasts, hold the attack button to use a Follow-up Charged Attack 1 time and remove "Burn".  [Charged Attack] Deals {1} of ATK as Fire DMG. While "Burn" is active, hold the attack button to use a Follow-up Charged Attack 1 time and remove "Burn". Keep holding the attack button during a Follow-up Charged Attack to extend its duration and add hits. Per 1 hit, restores own HP equal to 2% of ATK and deals {2} of ATK as Fire DMG to enemies. Can consume 1 Fire Mark to deal EX DMG 1 time. Increases own Stagger RES by 1 level during the Follow-up Charged Attack.  [Dash Attack] Deals {3} of ATK as Fire DMG.  [Jump Attack] Deals {4} of ATK as Fire DMG.

*Take that from Charlulu Village's best hunter!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

  element `108001097` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

`108001002` FreezeFrame, `108001003` Fx

</details>

### Flashing Spear — upgradable skill

<img src="../img/skill/tex_icon_skill_108001_03_1.png" width="48" alt="">

id `10800112` · JP 奔る槍閃 · internal 忒拉拉_炎舞

[Star Echo Skill] On hit, gains 1 Fire Mark and deals multiple hits of {0} of ATK as Fire DMG to enemies. After using a Star Echo Skill, gains "Burn". Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Fire DMG.

*Forget technique, form, and distance. A hunter's instinct will guide the strongest strike.*

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S3 \| hit 1 \| Left — Left hit*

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

  element `108001062` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wind attribute resonance — Self*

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

  element `750` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **SPGETUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wind attribute resonance — Energy recovery amplification*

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

  element `751` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S3 \| hit 3 \| Right — Left hit*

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

  element `108001026` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Skill \| multi-hit 4~7 after heavy attack — Mid hit*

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

  element `108001178` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): buff marker \| derived heavy attack jumps to sub-skill — For jumping to sub-skill*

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

  element `108001191` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute change - Tuning 2 attack increase — 8%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 8% |
  | 2 | 15 s | 8% |
  | 3 | 15 s | 8% |
  | 4 | 15 s | 8% |
  | 5 | 15 s | 8% |
  | 6 | 15 s | 8% |
  | 7 | 15 s | 8% |
  | 8 | 15 s | 8% |
  | 9 | 15 s | 8% |
  | 10 | 15 s | 8% |
  | 11 | 15 s | 8% |
  | 12 | 15 s | 8% |

  <details><summary>raw data</summary>

  element `108001280` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 1, frequency -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill consume Resonance hit5 — Mid hit*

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

  element `108001258` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill consume Resonance hit6 — Mid hit*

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

  element `108001265` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (4)</summary>

`108001003` Fx, `1000` Fx, `108001219` FreezeFrame, `108001155` Fx

</details>

### Dance of Searing Flames — upgradable skill

<img src="../img/skill/tex_icon_skill_108001_01_1.png" width="48" alt="">

id `10800113` · JP 灼熱の炎舞 · internal 忒拉拉_天登

[Star Apex Ultimate] Deals {0} of ATK as Fire DMG and {1} of ATK as Wind DMG to enemies. Can consume up to 2 Fire Mark and up to 2 Wind Mark. Consumes all Marks of 1 element per 1 activation and deals EX DMG of that element. Can trigger up to 2 times. After using a Star Apex Ultimate, increases own EX Power by 20% and gains "Burn" for 15s.

*Fervent wishes become a flame that consumes everything.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): buff marker \| derived heavy attack jumps to sub-skill — For jumping to sub-skill*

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

  element `108001191` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute change - Tuning 2 attack increase — 8%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 8% |
  | 2 | 15 s | 8% |
  | 3 | 15 s | 8% |
  | 4 | 15 s | 8% |
  | 5 | 15 s | 8% |
  | 6 | 15 s | 8% |
  | 7 | 15 s | 8% |
  | 8 | 15 s | 8% |
  | 9 | 15 s | 8% |
  | 10 | 15 s | 8% |
  | 11 | 15 s | 8% |
  | 12 | 15 s | 8% |

  <details><summary>raw data</summary>

  element `108001280` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 1, frequency -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate Tuning Intensity increase — 15s*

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

  element `108001269` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate attribute Tuning Intensity increase — 20% for 15s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 20% |
  | 2 | 15 s | 20% |
  | 3 | 15 s | 20% |
  | 4 | 15 s | 20% |
  | 5 | 15 s | 20% |
  | 6 | 15 s | 20% |
  | 7 | 15 s | 20% |
  | 8 | 15 s | 20% |
  | 9 | 15 s | 20% |
  | 10 | 15 s | 20% |
  | 11 | 15 s | 20% |
  | 12 | 15 s | 20% |

  <details><summary>raw data</summary>

  element `108001270` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate Resonance consumption — Resonance Echo group consumption*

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

  element `108001267` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S1 \| hit 1  — Knock up*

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

  element `108001029` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate Resonance consumption — Resonance Echo group consumption*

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

  element `108001262` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate wind damage hit — Knock up*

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

  element `108001246` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S1 consume Echo, hit 1 — Knock up*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 334.5% of current ATK[0] of self |
  | 2 | none | 367.95% of current ATK[0] of self |
  | 3 | none | 401.4% of current ATK[0] of self |
  | 4 | none | 434.85% of current ATK[0] of self |
  | 5 | none | 468.3% of current ATK[0] of self |
  | 6 | none | 501.75% of current ATK[0] of self |
  | 7 | none | 535.2% of current ATK[0] of self |
  | 8 | none | 568.65% of current ATK[0] of self |
  | 9 | none | 602.1% of current ATK[0] of self |
  | 10 | none | 635.55% of current ATK[0] of self |
  | 11 | none | 669% of current ATK[0] of self |
  | 12 | none | 702.45% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `108001263` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#33450\|7#10000`

  Lv2: valueParam `1#36795\|7#10000`

  Lv3: valueParam `1#40140\|7#10000`

  Lv4: valueParam `1#43485\|7#10000`

  Lv5: valueParam `1#46830\|7#10000`

  Lv6: valueParam `1#50175\|7#10000`

  Lv7: valueParam `1#53520\|7#10000`

  Lv8: valueParam `1#56865\|7#10000`

  Lv9: valueParam `1#60210\|7#10000`

  Lv10: valueParam `1#63555\|7#10000`

  Lv11: valueParam `1#66900\|7#10000`

  Lv12: valueParam `1#70245\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume Tuning ultimate wind damage hit — Knock up*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 109.5% of current ATK[0] of self |
  | 2 | none | 120.45% of current ATK[0] of self |
  | 3 | none | 131.4% of current ATK[0] of self |
  | 4 | none | 142.35% of current ATK[0] of self |
  | 5 | none | 153.3% of current ATK[0] of self |
  | 6 | none | 164.25% of current ATK[0] of self |
  | 7 | none | 175.2% of current ATK[0] of self |
  | 8 | none | 186.15% of current ATK[0] of self |
  | 9 | none | 197.1% of current ATK[0] of self |
  | 10 | none | 208.05% of current ATK[0] of self |
  | 11 | none | 219% of current ATK[0] of self |
  | 12 | none | 229.95% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `108001266` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#10950\|7#10000`

  Lv2: valueParam `1#12045\|7#10000`

  Lv3: valueParam `1#13140\|7#10000`

  Lv4: valueParam `1#14235\|7#10000`

  Lv5: valueParam `1#15330\|7#10000`

  Lv6: valueParam `1#16425\|7#10000`

  Lv7: valueParam `1#17520\|7#10000`

  Lv8: valueParam `1#18615\|7#10000`

  Lv9: valueParam `1#19710\|7#10000`

  Lv10: valueParam `1#20805\|7#10000`

  Lv11: valueParam `1#21900\|7#10000`

  Lv12: valueParam `1#22995\|7#10000`

  </details>

<details><summary>visual-only effects (2)</summary>

`108001147` Fx, `108001002` FreezeFrame

</details>

### Wolf of the Wilds — upgradable skill

<img src="../img/skill/tex_icon_skill_108001_04_1.png" width="48" alt="">

id `10800121` · JP 荒野の狼 · internal 入场技能

[Starflash Switch] Triggers when entering the field. Deals {0} of ATK as Fire DMG to enemies over multiple hits and gains "Burn". Gains 1 Fire Mark.  [Counter Attack] Deals {1} of ATK as Fire DMG.  [Perfect Guard] Guard against an attack and counter, dealing {2} of ATK as Fire DMG and gaining "Burn".

*My resolve will burn through every obstacle!*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry skill spin hit — Left hit*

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

  element `108001252` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry skill ground slam hit — Left hit*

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

  element `108001254` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Entry skill \| final multi-hit — Mid hit*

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

  element `108001255` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): buff marker \| derived heavy attack jumps to sub-skill — For jumping to sub-skill*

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

  element `108001191` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute change - Tuning 2 attack increase — 8%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 8% |
  | 2 | 15 s | 8% |
  | 3 | 15 s | 8% |
  | 4 | 15 s | 8% |
  | 5 | 15 s | 8% |
  | 6 | 15 s | 8% |
  | 7 | 15 s | 8% |
  | 8 | 15 s | 8% |
  | 9 | 15 s | 8% |
  | 10 | 15 s | 8% |
  | 11 | 15 s | 8% |
  | 12 | 15 s | 8% |

  <details><summary>raw data</summary>

  element `108001280` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 1, frequency -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry skill consume Echo ground slam hit — Left hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 155% of current ATK[0] of self |
  | 2 | none | 170.5% of current ATK[0] of self |
  | 3 | none | 186% of current ATK[0] of self |
  | 4 | none | 201.5% of current ATK[0] of self |
  | 5 | none | 217% of current ATK[0] of self |
  | 6 | none | 232.5% of current ATK[0] of self |
  | 7 | none | 248% of current ATK[0] of self |
  | 8 | none | 263.5% of current ATK[0] of self |
  | 9 | none | 279% of current ATK[0] of self |
  | 10 | none | 294.5% of current ATK[0] of self |
  | 11 | none | 310% of current ATK[0] of self |
  | 12 | none | 325.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `108001261` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#15500\|7#10000`

  Lv2: valueParam `1#17050\|7#10000`

  Lv3: valueParam `1#18600\|7#10000`

  Lv4: valueParam `1#20150\|7#10000`

  Lv5: valueParam `1#21700\|7#10000`

  Lv6: valueParam `1#23250\|7#10000`

  Lv7: valueParam `1#24800\|7#10000`

  Lv8: valueParam `1#26350\|7#10000`

  Lv9: valueParam `1#27900\|7#10000`

  Lv10: valueParam `1#29450\|7#10000`

  Lv11: valueParam `1#31000\|7#10000`

  Lv12: valueParam `1#32550\|7#10000`

  </details>

<details><summary>visual-only effects (3)</summary>

`108001003` Fx, `108001253` FreezeFrame, `108001155` Fx

</details>

### The Strongest Hunter — passive

<img src="../img/skill/tex_icon_skill_108001_05_1.png" width="48" alt="">

id `10800161` · JP 最強のハンター · internal 星赐

When gaining "Burn", restores 3 own Star Apex Charge and gains "The Strongest Hunter", increasing DEF by 30% for 15s.

*Charlulu Village's best hunter is here!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger - Passive - on gaining Blaze buff — Restore 3 SP + increase DEF*
  - condition 13 with param 108001191
  - then applies element `108001216`: **Sp** · re-apply: coexist (共存) — *Developer note (machine-translated): Passive 1 SP recovery — On gaining heavy attack derivative buff*
  - then applies element `108001212`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Passive 1 DEF increase — Passive skill 1*

  duration: 1

  <details><summary>raw data</summary>

  element `108001295` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): Passive 1 SP recovery — On gaining heavy attack derivative buff*

  duration: 1 · cooldown change (SetCoolDown): none

  <details><summary>raw data</summary>

  element `108001216` (ConfigTSpElementParams) · combineType Coexist, combineNumber -1, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive 1 DEF increase — Passive skill 1*

  duration: 1

  <details><summary>raw data</summary>

  element `108001212` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive 1 physical DEF increase — Attribute change base*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `108001213` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger - Passive - normal attack 5 hit — Gain Blaze buff*
  - condition 5 with param 10800105
  - condition 5 with param 10800105
  - then applies element `108001191`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): buff marker \| derived heavy attack jumps to sub-skill — For jumping to sub-skill*

  duration: 1

  <details><summary>raw data</summary>

  element `108001296` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): buff marker \| derived heavy attack jumps to sub-skill — For jumping to sub-skill*

  duration: 1

  <details><summary>raw data</summary>

  element `108001191` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute change - Tuning 2 attack increase — 8%*

  duration: 1 · amount: 15 s

  <details><summary>raw data</summary>

  element `108001280` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 1, frequency -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group selection - Tuning 0 mark*

  duration: 1

  <details><summary>raw data</summary>

  element `108001278` (ConfigTTrackGroupSelectElementParams) · combineType Cover, combineNumber 1, elementType TrackGroupSelectElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_108001_06_1.png" width="48" alt="">

id `10800162` · JP パッシブスキル2 · internal 被动技能2

When gaining "Burn", restores 3 own Star Apex Charge and gains "The Strongest Hunter", increasing DEF by 30% for 15s.
