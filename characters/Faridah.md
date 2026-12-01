# Faridah

<img src="../img/char/111001.png" width="256" alt="Faridah">

JP ファランタ · id `111001` · element Wind · rarity 4 · role Attacker, Break, Normal Attack

> It probably goes without saying... but if you need help, I'll be your wings.

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Pamora](../kibo/Pamora.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Gale Feather Spear — upgradable skill

<img src="../img/skill/tex_icon_skill_111001_00_2.png" width="48" alt="">

id `11100101` · JP 疾風の羽槍 · internal 法兰塔_普通攻击

[Normal Attack] Performs up to 4 consecutive hits, dealing up to {0} of ATK as Wind DMG. Press the attack button with the right timing after an attack to perform up to 3 follow-up hits in succession. The follow-up hits deal {1}/{2}/{3} of ATK as Wind DMG, respectively. When the 2nd or 3rd hit lands, can consume 1 Wind Mark or Lightning Mark to deal EX DMG of that element 1 time. Also deals heavy damage to enemy Posture Gauge. For each 1 Mark consumed, applies 1 stack of "Press the Advantage". Each 1 stack increases non-EX DMG Taken by Broken targets by 10% (max 6 stacks). Lasts until the target recovers its Posture Gauge. Increases own Stagger RES during the follow-up. Switching the active character does not interrupt the 3rd follow-up hit.  [Charged Attack] Hits 6 times for total {4} of ATK as Wind DMG.  [Dash Attack] Deals {5} of ATK as Wind DMG.  [Jump Attack] Deals {6} of ATK as Wind DMG.

*A fierce wind turns even the softest feather into a sharp javelin.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 1 hit1~2 — Left hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 24% of current ATK[0] of self |
  | 2 | none | 26.4% of current ATK[0] of self |
  | 3 | none | 28.8% of current ATK[0] of self |
  | 4 | none | 31.2% of current ATK[0] of self |
  | 5 | none | 33.6% of current ATK[0] of self |
  | 6 | none | 36% of current ATK[0] of self |
  | 7 | none | 38.4% of current ATK[0] of self |
  | 8 | none | 40.8% of current ATK[0] of self |
  | 9 | none | 43.2% of current ATK[0] of self |
  | 10 | none | 45.6% of current ATK[0] of self |
  | 11 | none | 48% of current ATK[0] of self |
  | 12 | none | 50.4% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `111001003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2400\|7#10000`

  Lv2: valueParam `1#2640\|7#10000`

  Lv3: valueParam `1#2880\|7#10000`

  Lv4: valueParam `1#3120\|7#10000`

  Lv5: valueParam `1#3360\|7#10000`

  Lv6: valueParam `1#3600\|7#10000`

  Lv7: valueParam `1#3840\|7#10000`

  Lv8: valueParam `1#4080\|7#10000`

  Lv9: valueParam `1#4320\|7#10000`

  Lv10: valueParam `1#4560\|7#10000`

  Lv11: valueParam `1#4800\|7#10000`

  Lv12: valueParam `1#5040\|7#10000`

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
  *Developer note (machine-translated): Follow-up attack hit1 — Right hit*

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

  element `111001221` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Falanta follow-up hit buff, check break detection*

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

  element `111001101` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Follow-up 2 hit4 — Right hit*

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

  element `111001202` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Follow-up 2 hit5~8 — Right hit*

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

  element `111001280` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Increase crit damage by 8%*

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

  element `111001054` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 6, elementType BuffElement

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Increase crit damage by 8%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 800 |
  | 2 | -1 (as stored) | 800 |
  | 3 | -1 (as stored) | 800 |
  | 4 | -1 (as stored) | 800 |
  | 5 | -1 (as stored) | 800 |
  | 6 | -1 (as stored) | 800 |
  | 7 | -1 (as stored) | 800 |
  | 8 | -1 (as stored) | 800 |
  | 9 | -1 (as stored) | 800 |
  | 10 | -1 (as stored) | 800 |
  | 11 | -1 (as stored) | 800 |
  | 12 | -1 (as stored) | 800 |

  <details><summary>raw data</summary>

  element `111001059` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 6, frequency -1, attributeID CRI_DMG, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 5 hit1 — Left hit*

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

  element `111001028` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 5 hit2~5 — Mid hit*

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

  element `111001025` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Normal attack 5 hit buff, trigger follow-up 1 — Normal attack 5 hit buff, trigger follow-up 1*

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

  element `111001277` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): (New break) Follow-up 2 hitting enemy triggers overdrive*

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

  element `111001501` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): (New break) Follow-up 2 hit4 1 stack — Damage element*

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

  element `111001502` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): (New break) Follow-up 2 hit4 detonate 1 stack — Damage element*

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

  element `111001503` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): (New break) Clear sub-track detection check element*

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

  element `111001507` (ConfigTImmuneElementParams) · combineType Cover, combineNumber 1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

<details><summary>visual-only effects (10)</summary>

`111001002` Fx, `111001118` FreezeFrame, `111001274` Fx, `111001007` FreezeFrame, `111001275` Fx, `111001018` FreezeFrame, `111001030` Fx, `111001133` FreezeFrame, `111001322` FreezeFrame, `111001321` FreezeFrame

</details>

### Sky-Splitting Blade — upgradable skill

<img src="../img/skill/tex_icon_skill_111001_03_2.png" width="48" alt="">

id `11100112` · JP 裂空の刃 · internal 法兰塔_星鸣技

[Star Echo Skill] Deals {0} of ATK as Wind DMG to enemies and gains 2 Wind Mark. Press Attack repeatedly within 2s of hitting to guarantee up to 3 consecutive follow-up attacks. On hit, inflicts "Mark" on the enemy. When that enemy's Posture breaks, it takes 15% more DMG for 15s. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Wind DMG.

*The spear flashes without hesitation, as though to cleave heaven and earth forever.*

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Stack control*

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

  element `111001550` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): String 1 - buff for number of follow-up attacks that can be triggered, max 6 stacks*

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

  element `111001553` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 6, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: stack (叠加)
  *Developer note (machine-translated): String 1 - Normal attack 1 replaced with follow-up 1*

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

  element `111001559` (ConfigTSwitchSkillIndexElementParams) · combineType Overlying, combineNumber 6, elementType SwitchSkillIndexElement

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
  *Developer note (machine-translated): Skill hit1~4 — Mid hit*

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

  element `111001061` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Skill attack enemy gathering — Falanta enemy gathering*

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

  element `111001040` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): (New break) Skill trigger attached to enemy*
  - condition 13 with param 40
  - then applies element `111001512`: **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): (New break) Skill - damage taken increased after enemy enters break state*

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

  element `111001510` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, exitBattleClear True, elementType TriggerElement

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): (New break) Skill - damage taken increased after enemy enters break state*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | -1500 |
  | 2 | 15 s | -1500 |
  | 3 | 15 s | -1500 |
  | 4 | 15 s | -1500 |
  | 5 | 15 s | -1500 |
  | 6 | 15 s | -1500 |
  | 7 | 15 s | -1500 |
  | 8 | 15 s | -1500 |
  | 9 | 15 s | -1500 |
  | 10 | 15 s | -1500 |
  | 11 | 15 s | -1500 |
  | 12 | 15 s | -1500 |

  <details><summary>raw data</summary>

  element `111001512` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): (New break) Skill hits enemy, replaces normal attack 1 — Normal attack 1 replaced with sub-skill 13*

  | Lv | duration |
  |---|---|
  | 1 | 2 s |
  | 2 | 2 s |
  | 3 | 2 s |
  | 4 | 2 s |
  | 5 | 2 s |
  | 6 | 2 s |
  | 7 | 2 s |
  | 8 | 2 s |
  | 9 | 2 s |
  | 10 | 2 s |
  | 11 | 2 s |
  | 12 | 2 s |

  <details><summary>raw data</summary>

  element `111001500` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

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
  *Developer note (machine-translated): Skill hit5 — Mid hit*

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

  element `111001278` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Skill hit6 — Mid hit*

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

  element `111001319` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): On hitting an enemy, replace Normal Attack 1 — Normal Attack 1 replaces Sub-skill 2*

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

  element `111001320` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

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

<details><summary>visual-only effects (5)</summary>

`111001120` Fx, `111001114` FreezeFrame, `111001132` Fx, `111001029` FreezeFrame, `111001272` Fx

</details>

### Returning Storm — upgradable skill

<img src="../img/skill/tex_icon_skill_111001_01_2.png" width="48" alt="">

id `11100113` · JP 再臨する嵐 · internal 法兰塔_星决技

[Star Apex Ultimate] Throws a long spear, dealing total {0} of ATK as Wind DMG to enemies. Can consume 2 Wind Marks or 2 Lightning Marks to deal EX DMG of that element 1 time. Also deals heavy damage to enemy Posture Gauge and increases own Break Efficiency by {1} for 15s. Each 1 Mark consumed applies 1 stack of "Press the Advantage". Each 1 stack increases non-EX DMG Taken by Broken targets by 10% (max 6 stacks). Lasts until the target recovers its Posture Gauge.

*Face the storm that has come again.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 4 - Damage taken by enemies increased by 15%, lasting 24s*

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

  element `111001567` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit1~2 — Mid hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 120% of current ATK[0] of self |
  | 2 | none | 132% of current ATK[0] of self |
  | 3 | none | 144% of current ATK[0] of self |
  | 4 | none | 156% of current ATK[0] of self |
  | 5 | none | 168% of current ATK[0] of self |
  | 6 | none | 180% of current ATK[0] of self |
  | 7 | none | 192% of current ATK[0] of self |
  | 8 | none | 204% of current ATK[0] of self |
  | 9 | none | 216% of current ATK[0] of self |
  | 10 | none | 228% of current ATK[0] of self |
  | 11 | none | 240% of current ATK[0] of self |
  | 12 | none | 252% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `111001251` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12000\|7#10000`

  Lv2: valueParam `1#13200\|7#10000`

  Lv3: valueParam `1#14400\|7#10000`

  Lv4: valueParam `1#15600\|7#10000`

  Lv5: valueParam `1#16800\|7#10000`

  Lv6: valueParam `1#18000\|7#10000`

  Lv7: valueParam `1#19200\|7#10000`

  Lv8: valueParam `1#20400\|7#10000`

  Lv9: valueParam `1#21600\|7#10000`

  Lv10: valueParam `1#22800\|7#10000`

  Lv11: valueParam `1#24000\|7#10000`

  Lv12: valueParam `1#25200\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit3~4 — Mid hit*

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

  element `111001252` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Falanta Ultimate - Break Efficiency increases based on the amount of Tuning consumed — Trigger*
  - condition 8 with param 43
  - then applies element `111001577`: **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Falanta Ultimate - Break Efficiency increased by 20% — Effect*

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

  element `111001517` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Falanta Ultimate - Break Efficiency increased by 20% — Effect*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 2000 |
  | 2 | 15 s | 2200 |
  | 3 | 15 s | 2400 |
  | 4 | 15 s | 2600 |
  | 5 | 15 s | 2800 |
  | 6 | 15 s | 3000 |
  | 7 | 15 s | 3200 |
  | 8 | 15 s | 3400 |
  | 9 | 15 s | 3600 |
  | 10 | 15 s | 3800 |
  | 11 | 15 s | 4000 |
  | 12 | 15 s | 4200 |

  <details><summary>raw data</summary>

  element `111001577` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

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

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit5 Resonance Echo consumption — Tuning consumption check*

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

  element `111001332` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit5 — Mid hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 240% of current ATK[0] of self |
  | 2 | none | 264% of current ATK[0] of self |
  | 3 | none | 288% of current ATK[0] of self |
  | 4 | none | 312% of current ATK[0] of self |
  | 5 | none | 336% of current ATK[0] of self |
  | 6 | none | 360% of current ATK[0] of self |
  | 7 | none | 384% of current ATK[0] of self |
  | 8 | none | 408% of current ATK[0] of self |
  | 9 | none | 432% of current ATK[0] of self |
  | 10 | none | 456% of current ATK[0] of self |
  | 11 | none | 480% of current ATK[0] of self |
  | 12 | none | 504% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `111001333` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#24000\|7#10000`

  Lv2: valueParam `1#26400\|7#10000`

  Lv3: valueParam `1#28800\|7#10000`

  Lv4: valueParam `1#31200\|7#10000`

  Lv5: valueParam `1#33600\|7#10000`

  Lv6: valueParam `1#36000\|7#10000`

  Lv7: valueParam `1#38400\|7#10000`

  Lv8: valueParam `1#40800\|7#10000`

  Lv9: valueParam `1#43200\|7#10000`

  Lv10: valueParam `1#45600\|7#10000`

  Lv11: valueParam `1#48000\|7#10000`

  Lv12: valueParam `1#50400\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate detonate hit5 — Detonate 1 stack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 240% of current ATK[0] of self |
  | 2 | none | 264% of current ATK[0] of self |
  | 3 | none | 288% of current ATK[0] of self |
  | 4 | none | 312% of current ATK[0] of self |
  | 5 | none | 336% of current ATK[0] of self |
  | 6 | none | 360% of current ATK[0] of self |
  | 7 | none | 384% of current ATK[0] of self |
  | 8 | none | 408% of current ATK[0] of self |
  | 9 | none | 432% of current ATK[0] of self |
  | 10 | none | 456% of current ATK[0] of self |
  | 11 | none | 480% of current ATK[0] of self |
  | 12 | none | 504% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `111001334` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#24000\|7#10000`

  Lv2: valueParam `1#26400\|7#10000`

  Lv3: valueParam `1#28800\|7#10000`

  Lv4: valueParam `1#31200\|7#10000`

  Lv5: valueParam `1#33600\|7#10000`

  Lv6: valueParam `1#36000\|7#10000`

  Lv7: valueParam `1#38400\|7#10000`

  Lv8: valueParam `1#40800\|7#10000`

  Lv9: valueParam `1#43200\|7#10000`

  Lv10: valueParam `1#45600\|7#10000`

  Lv11: valueParam `1#48000\|7#10000`

  Lv12: valueParam `1#50400\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit 6~8 — Mid hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 110% of current ATK[0] of self |
  | 2 | none | 121% of current ATK[0] of self |
  | 3 | none | 132% of current ATK[0] of self |
  | 4 | none | 143% of current ATK[0] of self |
  | 5 | none | 154% of current ATK[0] of self |
  | 6 | none | 165% of current ATK[0] of self |
  | 7 | none | 176% of current ATK[0] of self |
  | 8 | none | 187% of current ATK[0] of self |
  | 9 | none | 198% of current ATK[0] of self |
  | 10 | none | 209% of current ATK[0] of self |
  | 11 | none | 220% of current ATK[0] of self |
  | 12 | none | 231% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `111001312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#11000\|7#10000`

  Lv2: valueParam `1#12100\|7#10000`

  Lv3: valueParam `1#13200\|7#10000`

  Lv4: valueParam `1#14300\|7#10000`

  Lv5: valueParam `1#15400\|7#10000`

  Lv6: valueParam `1#16500\|7#10000`

  Lv7: valueParam `1#17600\|7#10000`

  Lv8: valueParam `1#18700\|7#10000`

  Lv9: valueParam `1#19800\|7#10000`

  Lv10: valueParam `1#20900\|7#10000`

  Lv11: valueParam `1#22000\|7#10000`

  Lv12: valueParam `1#23100\|7#10000`

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Stack control*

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

  element `111001550` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): String 1 - buff for number of follow-up attacks that can be triggered, max 6 stacks*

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

  element `111001553` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 6, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: stack (叠加)
  *Developer note (machine-translated): String 1 - Normal attack 1 replaced with follow-up 1*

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

  element `111001559` (ConfigTSwitchSkillIndexElementParams) · combineType Overlying, combineNumber 6, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Recover energy when the wind field hits an enemy — Item hits inject element into the character*
  - chance roll: formula 1010 `IF(self.CONFIG_ID=E,1,0)` → `IF(self.CONFIG_ID=480118,1,0)`
  - then applies element `108002023`: **Sp** · re-apply: coexist (共存) — *Developer note (machine-translated): Owl recovers 0.8 sp per hit — Recover 0.8*

  | Lv | duration |
  |---|---|
  | 1 | 114.514 s |
  | 2 | 114.514 s |
  | 3 | 114.514 s |
  | 4 | 114.514 s |
  | 5 | 114.514 s |
  | 6 | 114.514 s |
  | 7 | 114.514 s |
  | 8 | 114.514 s |
  | 9 | 114.514 s |
  | 10 | 114.514 s |
  | 11 | 114.514 s |
  | 12 | 114.514 s |

  <details><summary>raw data</summary>

  element `111001265` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): Owl recovers 0.8 sp per hit — Recover 0.8*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 80% |
  | 2 | none | 80% |
  | 3 | none | 80% |
  | 4 | none | 80% |
  | 5 | none | 80% |
  | 6 | none | 80% |
  | 7 | none | 80% |
  | 8 | none | 80% |
  | 9 | none | 80% |
  | 10 | none | 80% |
  | 11 | none | 80% |
  | 12 | none | 80% |

  <details><summary>raw data</summary>

  element `108002023` (ConfigTSpElementParams) · combineType Coexist, combineNumber -1, exitBattleClear True, elementType SpElement

  cooldown change (SetCoolDown): formula 3 `A/10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit1~2 Resonance Echo consumption — Tuning consumption check*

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

  element `111001255` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate detonate hit1~2 — Detonate 2 stacks*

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

  element `111001253` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit3~4 Resonance Echo consumption — Tuning consumption check*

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

  element `111001256` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate detonate hit3~4 — Detonate 2 stacks*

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

  element `111001254` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

<details><summary>visual-only effects (6)</summary>

`111001116` Fx, `111001303` Fx, `111001304` Fx, `111001317` FreezeFrame, `111001331` FreezeFrame, `111001318` FreezeFrame

</details>

### Wings of the Hunt — upgradable skill

<img src="../img/skill/tex_icon_skill_111001_07_2.png" width="48" alt="">

id `11100121` · JP 追猟の翼 · internal 法兰塔_入场技

[Starflash Switch] Triggers when entering the field. Follows up with an attack that deals {0} of ATK as Wind DMG to enemies. On hit, press Attack with the right timing to follow up, up to 3 times in a row.  [Counter Attack] Deals {1} of ATK as Wind DMG.  [Perfect Parry] When the counter hits, deals {2} of ATK as Wind DMG to that enemy. Press Attack with the right timing to follow up, up to 3 times in a row.

*The hunter's wings still cast a shadow over the prey. The hunt goes on.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heavy Attack follow-up trigger — After skill2 charged hit lands*
  - condition 10 with param 111001111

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

  element `111001125` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry skill hit2~3 — Right hit*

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

  element `111001327` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Entry skill hit4 — Right hit*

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

  element `111001328` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Falanta follow-up hit buff, check break detection*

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

  element `111001101` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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
  *Developer note (machine-translated): Entry skill hit5~7 — Right hit*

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

  element `111001329` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Faranta entry bullet hit1 — Right hit*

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

  element `111001041` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (5)</summary>

`111001064` Fx, `111001306` Fx, `111001080` FreezeFrame, `111001305` Fx, `111001113` FreezeFrame

</details>

### Take Flight — passive

<img src="../img/skill/tex_icon_skill_111001_05_2.png" width="48" alt="">

id `11100161` · JP 飛翔 · internal 星赐

When using a follow-up attack, increases the active character's CRIT DMG by 8% (max 6 stacks, lasts 24s).

*A good hunter never loses sight of her prey.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Faranta passive effect (trigger)*
  - condition 5 with param 11100105
  - then applies element `111001054`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Increase crit damage by 8%*

  duration: 1

  <details><summary>raw data</summary>

  element `111001589` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Increase crit damage by 8%*

  duration: 1

  <details><summary>raw data</summary>

  element `111001054` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 6, elementType BuffElement

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Increase crit damage by 8%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `111001059` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 6, frequency -1, attributeID CRI_DMG, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Activates a specific track group based on whether the pursuit buff is present (trigger)*
  - condition 5 with param 11100105
  - then applies element `111001554`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Tuning 1 - reduce pursuit count buff by 1 stack*
  - then applies element `111001557`: **Conditional Selection** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Activates a specific track group based on whether the pursuit buff is present (branch selection)*

  duration: 1

  <details><summary>raw data</summary>

  element `111001558` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 1 - reduce pursuit count buff by 1 stack*

  duration: 1

  <details><summary>raw data</summary>

  element `111001554` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): String 1 - buff for number of follow-up attacks that can be triggered, max 6 stacks*

  duration: 1

  <details><summary>raw data</summary>

  element `111001553` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 6, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: stack (叠加)
  *Developer note (machine-translated): String 1 - Normal attack 1 replaced with follow-up 1*

  duration: 1

  <details><summary>raw data</summary>

  element `111001559` (ConfigTSwitchSkillIndexElementParams) · combineType Overlying, combineNumber 6, elementType SwitchSkillIndexElement

  </details>

- **Conditional Selection** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Activates a specific track group based on whether the pursuit buff is present (branch selection)*

  duration: 1

  <details><summary>raw data</summary>

  element `111001557` (ConfigTConditionalSelectionElementParams) · combineType Cover, elementType ConditionalSelectionElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_111001_06_2.png" width="48" alt="">

id `11100162` · JP パッシブスキル2 · internal 被动技能2

When using a follow-up attack, increases the active character's CRIT DMG by 8% (max 6 stacks, lasts 24s).
