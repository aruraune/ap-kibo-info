# Peipei

<img src="../img/char/101008.png" width="256" alt="Peipei">

JP ペイペイ · id `101008` · element Earth · rarity 4 · role Attacker, Consume Mark

> Peipei's here to help!

[← characters](README.md) · [index](../README.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Peipei's Fist and Palm — upgradable skill

<img src="../img/skill/tex_icon_skill_101008_00_3.png" width="48" alt="">

id `10100801` · JP ペイ式拳掌 · internal 佩佩_普通攻击

[Normal Attack] Performs a combo of up to 4 hits, dealing up to {0} of ATK as Earth DMG to enemies.  [Charged Attack] Deals {1} of ATK as Earth DMG to enemies. With "Yin-Yang Unity", hold Attack and release after the flash to perform an enhanced Charged Attack of up to 4 hits. Deals {2} of ATK as Earth DMG and {3} of ATK as Light DMG. Increases own Stagger RES by 1 level during the attack. With at least 2 Earth Mark or 2 Light Mark, increases Earth DMG dealt by {4}. The enhanced Charged Attack preserves the combo count. Switching the active character does not interrupt this skill.  [Dash Attack] Deals {5} of ATK as Earth DMG.  [Jump Attack] Deals {6} of ATK as Earth DMG.

*Each fist strikes with the force of a breaking tide. Each palm moves with the grace of plucking a flower.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal Attack 1 damage — 1Hit*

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

  element `101008000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (2)</summary>

`101008001` FreezeFrame, `101008002` Fx

</details>

### Yin-Yang Flow — upgradable skill

<img src="../img/skill/tex_icon_skill_101008_03_3.png" width="48" alt="">

id `10100812` · JP 陰陽巡気 · internal 佩佩_炎舞

[Star Echo Skill] Draws enemies in, dealing {0} of ATK as Earth DMG over multiple hits and {1} of ATK as Light DMG. Gains 1 Earth Mark. After using a Star Echo Skill, gains "Yin-Yang Unity" for 15s. Charged Attacks become enhanced Charged Attacks. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {2} of ATK as Earth DMG.

*Join yin and yang to bring forth all creation, part light from dark, and vanquish all evil!*

**Cooldown in battle:** 12 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill displacement element — Implements push, pull, and area push/pull centered on a target*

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

  element `101008042` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill displacement element — Implements push, pull, and area push/pull centered on a target*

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

  element `101008215` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill displacement element — Implements push, pull, and area push/pull centered on a target*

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

  element `101008216` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill displacement element — Implements push, pull, and area push/pull centered on a target*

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

  element `101008217` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill Buff: Yin-Yang Qi Gathering — State*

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

  element `101008038` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute Change: Tuning 4, Defense increased by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 30% |
  | 2 | -1 (as stored) | 30% |
  | 3 | -1 (as stored) | 30% |
  | 4 | -1 (as stored) | 30% |
  | 5 | -1 (as stored) | 30% |
  | 6 | -1 (as stored) | 30% |
  | 7 | -1 (as stored) | 30% |
  | 8 | -1 (as stored) | 30% |
  | 9 | -1 (as stored) | 30% |
  | 10 | -1 (as stored) | 30% |
  | 11 | -1 (as stored) | 30% |
  | 12 | -1 (as stored) | 30% |

  <details><summary>raw data</summary>

  element `101008210` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute Change: Tuning 4, Crit DMG increased by 50%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 5000 |
  | 2 | -1 (as stored) | 5000 |
  | 3 | -1 (as stored) | 5000 |
  | 4 | -1 (as stored) | 5000 |
  | 5 | -1 (as stored) | 5000 |
  | 6 | -1 (as stored) | 5000 |
  | 7 | -1 (as stored) | 5000 |
  | 8 | -1 (as stored) | 5000 |
  | 9 | -1 (as stored) | 5000 |
  | 10 | -1 (as stored) | 5000 |
  | 11 | -1 (as stored) | 5000 |
  | 12 | -1 (as stored) | 5000 |

  <details><summary>raw data</summary>

  element `101008220` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Skill Switch Buff — Burst State*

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

  element `101008191` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch Heavy Attack*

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

  element `101008040` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch Normal Attack*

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

  element `101008039` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill Buff trigger action removed — Action*
  - condition 7 with param 101008038
  - then applies element `101008193`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Clear Skill Switch Buff*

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

  element `101008192` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Clear Skill Switch Buff*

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

  element `101008193` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill Buff trigger state removed — Time*
  - condition 13 with param 101008038
  - condition 18 with param 0
  - then applies element `101008193`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Clear Skill Switch Buff*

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

  element `101008194` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): E Skill Damage 1 Ground — 4Hit*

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

  element `101008027` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): E skill damage 2 Light — 3Hit*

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

  element `101008041` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): E skill damage 3 Earth — 1Hit*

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

  element `101008033` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): E skill damage 4 Light — 3Hit*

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

  element `101008034` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (3)</summary>

`101008029` Fx, `101008035` FreezeFrame, `101008036` Fx

</details>

### Peipei's Great Air Shot — upgradable skill

<img src="../img/skill/tex_icon_skill_101008_01_3.png" width="48" alt="">

id `10100813` · JP ペイペイ大気弾 · internal 佩佩_天登

[Star Apex Ultimate] Deals {0} of ATK as Earth DMG and {1} of ATK as Light DMG to enemies. Gains 1 Earth Mark. While holding at least 2 Earth Marks or at least 2 Light Marks, increases Earth DMG dealt by {2}. After using a Star Apex Ultimate, gains "Yin-Yang Unity" for 15s. Charged Attacks become Enhanced Charged Attacks.

*Gather yin and yang! One shot to shatter every technique!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill Buff: Yin-Yang Qi Gathering — State*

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

  element `101008038` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute Change: Tuning 4, Defense increased by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 30% |
  | 2 | -1 (as stored) | 30% |
  | 3 | -1 (as stored) | 30% |
  | 4 | -1 (as stored) | 30% |
  | 5 | -1 (as stored) | 30% |
  | 6 | -1 (as stored) | 30% |
  | 7 | -1 (as stored) | 30% |
  | 8 | -1 (as stored) | 30% |
  | 9 | -1 (as stored) | 30% |
  | 10 | -1 (as stored) | 30% |
  | 11 | -1 (as stored) | 30% |
  | 12 | -1 (as stored) | 30% |

  <details><summary>raw data</summary>

  element `101008210` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute Change: Tuning 4, Crit DMG increased by 50%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 5000 |
  | 2 | -1 (as stored) | 5000 |
  | 3 | -1 (as stored) | 5000 |
  | 4 | -1 (as stored) | 5000 |
  | 5 | -1 (as stored) | 5000 |
  | 6 | -1 (as stored) | 5000 |
  | 7 | -1 (as stored) | 5000 |
  | 8 | -1 (as stored) | 5000 |
  | 9 | -1 (as stored) | 5000 |
  | 10 | -1 (as stored) | 5000 |
  | 11 | -1 (as stored) | 5000 |
  | 12 | -1 (as stored) | 5000 |

  <details><summary>raw data</summary>

  element `101008220` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Skill Switch Buff — Burst State*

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

  element `101008191` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch Heavy Attack*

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

  element `101008040` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch Normal Attack*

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

  element `101008039` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill Buff trigger action removed — Action*
  - condition 7 with param 101008038
  - then applies element `101008193`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Clear Skill Switch Buff*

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

  element `101008192` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Clear Skill Switch Buff*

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

  element `101008193` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill Buff trigger state removed — Time*
  - condition 13 with param 101008038
  - condition 18 with param 0
  - then applies element `101008193`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Clear Skill Switch Buff*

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

  element `101008194` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate damage 2 Light — 1Hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 250% of current ATK[0] of self |
  | 2 | none | 275% of current ATK[0] of self |
  | 3 | none | 300% of current ATK[0] of self |
  | 4 | none | 325% of current ATK[0] of self |
  | 5 | none | 350% of current ATK[0] of self |
  | 6 | none | 375% of current ATK[0] of self |
  | 7 | none | 400% of current ATK[0] of self |
  | 8 | none | 425% of current ATK[0] of self |
  | 9 | none | 450% of current ATK[0] of self |
  | 10 | none | 475% of current ATK[0] of self |
  | 11 | none | 500% of current ATK[0] of self |
  | 12 | none | 525% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101008081` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25000\|7#10000`

  Lv2: valueParam `1#27500\|7#10000`

  Lv3: valueParam `1#30000\|7#10000`

  Lv4: valueParam `1#32500\|7#10000`

  Lv5: valueParam `1#35000\|7#10000`

  Lv6: valueParam `1#37500\|7#10000`

  Lv7: valueParam `1#40000\|7#10000`

  Lv8: valueParam `1#42500\|7#10000`

  Lv9: valueParam `1#45000\|7#10000`

  Lv10: valueParam `1#47500\|7#10000`

  Lv11: valueParam `1#50000\|7#10000`

  Lv12: valueParam `1#52500\|7#10000`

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

- **Consume Pack** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate tuning check — 2 Earth/2 Light*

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

  element `101008189` (ConfigTConsumePackElementParams) · combineType Cover, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate damage 3 Earth — 1Hit*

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

  element `101008084` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate detonation damage 3 Earth — 1Hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 585% of current ATK[0] of self |
  | 2 | none | 643.5% of current ATK[0] of self |
  | 3 | none | 702% of current ATK[0] of self |
  | 4 | none | 760.5% of current ATK[0] of self |
  | 5 | none | 819% of current ATK[0] of self |
  | 6 | none | 877.5% of current ATK[0] of self |
  | 7 | none | 936% of current ATK[0] of self |
  | 8 | none | 994.5% of current ATK[0] of self |
  | 9 | none | 1053% of current ATK[0] of self |
  | 10 | none | 1111.5% of current ATK[0] of self |
  | 11 | none | 1170% of current ATK[0] of self |
  | 12 | none | 1228.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101008190` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#58500\|7#10000`

  Lv2: valueParam `1#64350\|7#10000`

  Lv3: valueParam `1#70200\|7#10000`

  Lv4: valueParam `1#76050\|7#10000`

  Lv5: valueParam `1#81900\|7#10000`

  Lv6: valueParam `1#87750\|7#10000`

  Lv7: valueParam `1#93600\|7#10000`

  Lv8: valueParam `1#99450\|7#10000`

  Lv9: valueParam `1#105300\|7#10000`

  Lv10: valueParam `1#111150\|7#10000`

  Lv11: valueParam `1#117000\|7#10000`

  Lv12: valueParam `1#122850\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate damage 4 Light — 1Hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 125% of current ATK[0] of self |
  | 2 | none | 137.5% of current ATK[0] of self |
  | 3 | none | 150% of current ATK[0] of self |
  | 4 | none | 162.5% of current ATK[0] of self |
  | 5 | none | 175% of current ATK[0] of self |
  | 6 | none | 187.5% of current ATK[0] of self |
  | 7 | none | 200% of current ATK[0] of self |
  | 8 | none | 212.5% of current ATK[0] of self |
  | 9 | none | 225% of current ATK[0] of self |
  | 10 | none | 237.5% of current ATK[0] of self |
  | 11 | none | 250% of current ATK[0] of self |
  | 12 | none | 262.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101008087` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12500\|7#10000`

  Lv2: valueParam `1#13750\|7#10000`

  Lv3: valueParam `1#15000\|7#10000`

  Lv4: valueParam `1#16250\|7#10000`

  Lv5: valueParam `1#17500\|7#10000`

  Lv6: valueParam `1#18750\|7#10000`

  Lv7: valueParam `1#20000\|7#10000`

  Lv8: valueParam `1#21250\|7#10000`

  Lv9: valueParam `1#22500\|7#10000`

  Lv10: valueParam `1#23750\|7#10000`

  Lv11: valueParam `1#25000\|7#10000`

  Lv12: valueParam `1#26250\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate damage 5 Earth — 1Hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 125% of current ATK[0] of self |
  | 2 | none | 137.5% of current ATK[0] of self |
  | 3 | none | 150% of current ATK[0] of self |
  | 4 | none | 162.5% of current ATK[0] of self |
  | 5 | none | 175% of current ATK[0] of self |
  | 6 | none | 187.5% of current ATK[0] of self |
  | 7 | none | 200% of current ATK[0] of self |
  | 8 | none | 212.5% of current ATK[0] of self |
  | 9 | none | 225% of current ATK[0] of self |
  | 10 | none | 237.5% of current ATK[0] of self |
  | 11 | none | 250% of current ATK[0] of self |
  | 12 | none | 262.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101008088` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12500\|7#10000`

  Lv2: valueParam `1#13750\|7#10000`

  Lv3: valueParam `1#15000\|7#10000`

  Lv4: valueParam `1#16250\|7#10000`

  Lv5: valueParam `1#17500\|7#10000`

  Lv6: valueParam `1#18750\|7#10000`

  Lv7: valueParam `1#20000\|7#10000`

  Lv8: valueParam `1#21250\|7#10000`

  Lv9: valueParam `1#22500\|7#10000`

  Lv10: valueParam `1#23750\|7#10000`

  Lv11: valueParam `1#25000\|7#10000`

  Lv12: valueParam `1#26250\|7#10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate damage 1 — Earth*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 75% of current ATK[0] of self |
  | 2 | none | 82.5% of current ATK[0] of self |
  | 3 | none | 90% of current ATK[0] of self |
  | 4 | none | 97.5% of current ATK[0] of self |
  | 5 | none | 105% of current ATK[0] of self |
  | 6 | none | 112.5% of current ATK[0] of self |
  | 7 | none | 120% of current ATK[0] of self |
  | 8 | none | 127.5% of current ATK[0] of self |
  | 9 | none | 135% of current ATK[0] of self |
  | 10 | none | 142.5% of current ATK[0] of self |
  | 11 | none | 150% of current ATK[0] of self |
  | 12 | none | 157.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101008080` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7500\|7#10000`

  Lv2: valueParam `1#8250\|7#10000`

  Lv3: valueParam `1#9000\|7#10000`

  Lv4: valueParam `1#9750\|7#10000`

  Lv5: valueParam `1#10500\|7#10000`

  Lv6: valueParam `1#11250\|7#10000`

  Lv7: valueParam `1#12000\|7#10000`

  Lv8: valueParam `1#12750\|7#10000`

  Lv9: valueParam `1#13500\|7#10000`

  Lv10: valueParam `1#14250\|7#10000`

  Lv11: valueParam `1#15000\|7#10000`

  Lv12: valueParam `1#15750\|7#10000`

  </details>

<details><summary>visual-only effects (4)</summary>

`101008083` FreezeFrame, `101008082` Fx, `101008085` Fx, `101008086` FreezeFrame

</details>

### Peipei's Heroic Palm — upgradable skill

<img src="../img/skill/tex_icon_skill_101008_04_3.png" width="48" alt="">

id `10100821` · JP 侠佩掌 · internal 佩佩_猛攻

[Starflash Switch] Triggers on entering the field. Deals {0} of ATK as Earth DMG to enemies and gains 1 Earth Mark.  [Counter Attack] Deals {1} of ATK as Earth DMG.  [Perfect Guard] Can guard against this attack and counter, dealing {2} of ATK as Earth DMG.

*Focus your qi and hold justice in your heart! Whatever's in our way, Peipei will clear a path!*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry skill damage 1 — 1Hit*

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

  element `101008060` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Entry skill damage 2 — 1Hit*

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

  element `101008061` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Battle gamepad vibration - reload — L2, approx. 0.5s*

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

  element `510012` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff Tuning 2: Entry skill grants Yin-Yang Qi Gathering buff, crit rate increased — 10%, lasts 10s*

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

  element `101008208` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute change Tuning 2: crit rate increased — 10%, lasts 10s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 2000 |
  | 2 | 10 s | 2000 |
  | 3 | 10 s | 2000 |
  | 4 | 10 s | 2000 |
  | 5 | 10 s | 2000 |
  | 6 | 10 s | 2000 |
  | 7 | 10 s | 2000 |
  | 8 | 10 s | 2000 |
  | 9 | 10 s | 2000 |
  | 10 | 10 s | 2000 |
  | 11 | 10 s | 2000 |
  | 12 | 10 s | 2000 |

  <details><summary>raw data</summary>

  element `101008209` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill Buff: Yin-Yang Qi Gathering — State*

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

  element `101008038` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute Change: Tuning 4, Defense increased by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 30% |
  | 2 | -1 (as stored) | 30% |
  | 3 | -1 (as stored) | 30% |
  | 4 | -1 (as stored) | 30% |
  | 5 | -1 (as stored) | 30% |
  | 6 | -1 (as stored) | 30% |
  | 7 | -1 (as stored) | 30% |
  | 8 | -1 (as stored) | 30% |
  | 9 | -1 (as stored) | 30% |
  | 10 | -1 (as stored) | 30% |
  | 11 | -1 (as stored) | 30% |
  | 12 | -1 (as stored) | 30% |

  <details><summary>raw data</summary>

  element `101008210` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute Change: Tuning 4, Crit DMG increased by 50%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 5000 |
  | 2 | -1 (as stored) | 5000 |
  | 3 | -1 (as stored) | 5000 |
  | 4 | -1 (as stored) | 5000 |
  | 5 | -1 (as stored) | 5000 |
  | 6 | -1 (as stored) | 5000 |
  | 7 | -1 (as stored) | 5000 |
  | 8 | -1 (as stored) | 5000 |
  | 9 | -1 (as stored) | 5000 |
  | 10 | -1 (as stored) | 5000 |
  | 11 | -1 (as stored) | 5000 |
  | 12 | -1 (as stored) | 5000 |

  <details><summary>raw data</summary>

  element `101008220` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Skill Switch Buff — Burst State*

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

  element `101008191` (ConfigTBuffElementParams) · combineType Cover, combineNumber 1, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch Heavy Attack*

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

  element `101008040` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch Normal Attack*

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

  element `101008039` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill Buff trigger action removed — Action*
  - condition 7 with param 101008038
  - then applies element `101008193`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Clear Skill Switch Buff*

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

  element `101008192` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Clear Skill Switch Buff*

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

  element `101008193` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E Skill Buff trigger state removed — Time*
  - condition 13 with param 101008038
  - condition 18 with param 0
  - then applies element `101008193`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Clear Skill Switch Buff*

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

  element `101008194` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

<details><summary>visual-only effects (2)</summary>

`101008063` FreezeFrame, `101008062` Fx

</details>

### Chivalrous Spirit — passive

<img src="../img/skill/tex_icon_skill_101008_05_3.png" width="48" alt="">

id `10100861` · JP 侠気充溢 · internal 星赐

When an Enhanced Charged Attack hits, increases own DEF Penetration by 8% (max 3 stacks, lasts 15s).

*Peipei's heroic spirit reaches the heavens! Her enemies tremble at her slightest move!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive skill 1 mark*

  duration: 1

  <details><summary>raw data</summary>

  element `101008155` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_101008_05_3.png" width="48" alt="">

id `10100862` · JP パッシブスキル2 · internal 被动技能2
