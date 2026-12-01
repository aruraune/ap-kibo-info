# Ruby

<img src="../img/char/103002.png" width="256" alt="Ruby">

JP ルビーナ · id `103002` · element Fire Attribute · rarity 4 · role Attacker, Mark EX, Normal Attack

> "O searing flame that burns away all sin! Let a crimson cry of victory bring this battle to an end. Cleave the darkness: Das Feuer des Ehrgeizes!" ...Well? What do you think? I came up with that line for when I draw my gun♪ Pretty cool, right?

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Starmy of the Perishing Light](../kibo/Starmy_of_the_Perishing_Light.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Inspiration — upgradable skill

<img src="../img/skill/tex_icon_skill_103002_00_1.png" width="48" alt="">

id `10300201` · JP インスピレーション · internal 红宝石（小红帽） - 普通攻击

[Normal Attack] Performs a combo of up to 3 hits, dealing up to {0} of ATK as Fire DMG to enemies. With ammo available, chains into an enhanced Normal Attack combo after the 3rd hit. Consumes 1 round per 1 attack, dealing {1} of ATK as Fire DMG across up to 12 hits. Gains 1 stack of "Red Hot" on activation. Keep holding Attack to perform enhanced Normal Attacks continuously.  [Charged Attack] Reloads 1 round and gains 1 stack of "Red Hot". Using a Normal Attack within 4s of the Charged Attack chains into an enhanced Normal Attack combo. Gains 1 Fire Mark after using a Charged Attack. Must wait 10s to gain another Fire Mark this way.  [Dash Attack] Deals {2} of ATK as Fire DMG. With ammo available during an enhanced Normal Attack combo, a Dash Attack within the allowed window does not break the combo.  [Jump Attack] Deals {3} of ATK as Fire DMG.

*Whenever and wherever, I can always count on ammo and a spark of inspiration.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ruby Normal attack 1 bullet hit 1 — Final damage*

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

  element `103002000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dodge before switching enhancement — Dodge before switching enhancement*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002243` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dodge after switching enhancement — Dodge after switching enhancement*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002270` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff Enhanced normal attack marker 4 s, checks for extreme counter*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002283` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Remove Red Spear buff 1 stack*

  | Lv | duration |
  |---|---|
  | 1 | 0.02 s |
  | 2 | 0.02 s |
  | 3 | 0.02 s |
  | 4 | 0.02 s |
  | 5 | 0.02 s |
  | 6 | 0.02 s |
  | 7 | 0.02 s |
  | 8 | 0.02 s |
  | 9 | 0.02 s |
  | 10 | 0.02 s |
  | 11 | 0.02 s |
  | 12 | 0.02 s |

  <details><summary>raw data</summary>

  element `103002049` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): buff resource Reload pre_peipei_skill2_buff_sle — 12 bullets*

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

  element `103002047` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 12, elementType BuffElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): buff display - enhanced normal attack arm — Right hand 12 stacks*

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

  element `103002087` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 12, elementType BuffElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): buff resource Reload pre_peipei_skill2_buff_sle — 18 shots*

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

  element `103002411` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 18, elementType BuffElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): buff display - enhanced normal attack arm — 18 shots*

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

  element `103002412` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 18, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 2 — 4s*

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

  element `103002208` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 2 — Dodge A switch enhanced normal attack 2*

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

  element `103002209` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Crit rate 4% — 6 stacks*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 22 s | 400 |
  | 2 | 22 s | 400 |
  | 3 | 22 s | 400 |
  | 4 | 22 s | 400 |
  | 5 | 22 s | 400 |
  | 6 | 22 s | 400 |
  | 7 | 22 s | 400 |
  | 8 | 22 s | 400 |
  | 9 | 22 s | 400 |
  | 10 | 22 s | 400 |
  | 11 | 22 s | 400 |
  | 12 | 22 s | 400 |

  <details><summary>raw data</summary>

  element `103002276` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 6, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Normal attack damage amplification 4%, stackable up to 6 stacks. — Lasts 22 s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 22 s | 400 |
  | 2 | 22 s | 400 |
  | 3 | 22 s | 400 |
  | 4 | 22 s | 400 |
  | 5 | 22 s | 400 |
  | 6 | 22 s | 400 |
  | 7 | 22 s | 400 |
  | 8 | 22 s | 400 |
  | 9 | 22 s | 400 |
  | 10 | 22 s | 400 |
  | 11 | 22 s | 400 |
  | 12 | 22 s | 400 |

  <details><summary>raw data</summary>

  element `103002292` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 6, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Crit rate 4% 9 stacks — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 22 s | 400 |
  | 2 | 22 s | 400 |
  | 3 | 22 s | 400 |
  | 4 | 22 s | 400 |
  | 5 | 22 s | 400 |
  | 6 | 22 s | 400 |
  | 7 | 22 s | 400 |
  | 8 | 22 s | 400 |
  | 9 | 22 s | 400 |
  | 10 | 22 s | 400 |
  | 11 | 22 s | 400 |
  | 12 | 22 s | 400 |

  <details><summary>raw data</summary>

  element `103002289` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 9, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Damage amplification 2% 9 stacks — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 22 s | 200 |
  | 2 | 22 s | 200 |
  | 3 | 22 s | 200 |
  | 4 | 22 s | 200 |
  | 5 | 22 s | 200 |
  | 6 | 22 s | 200 |
  | 7 | 22 s | 200 |
  | 8 | 22 s | 200 |
  | 9 | 22 s | 200 |
  | 10 | 22 s | 200 |
  | 11 | 22 s | 200 |
  | 12 | 22 s | 200 |

  <details><summary>raw data</summary>

  element `103002416` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 9, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Normal attack damage amplification 4%, stacks up to 9 stacks. — Lasts 22 s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 22 s | 400 |
  | 2 | 22 s | 400 |
  | 3 | 22 s | 400 |
  | 4 | 22 s | 400 |
  | 5 | 22 s | 400 |
  | 6 | 22 s | 400 |
  | 7 | 22 s | 400 |
  | 8 | 22 s | 400 |
  | 9 | 22 s | 400 |
  | 10 | 22 s | 400 |
  | 11 | 22 s | 400 |
  | 12 | 22 s | 400 |

  <details><summary>raw data</summary>

  element `103002434` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 9, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **PERPIERCING flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Tuning 6 DEF penetration 0.6% — 50 stacks*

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

  element `103002443` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 50, attributeID PERPIERCING, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ruby Burst normal attack hit 1~3 — Final damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 23% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 20% of current ATK[0] of self if True |
  | 2 | none | 25.3% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 22% of current ATK[0] of self if True |
  | 3 | none | 27.6% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 24% of current ATK[0] of self if True |
  | 4 | none | 29.9% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 26% of current ATK[0] of self if True |
  | 5 | none | 32.2% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 28% of current ATK[0] of self if True |
  | 6 | none | 34.5% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 30% of current ATK[0] of self if True |
  | 7 | none | 36.8% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 32% of current ATK[0] of self if True |
  | 8 | none | 39.1% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 34% of current ATK[0] of self if True |
  | 9 | none | 41.4% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 36% of current ATK[0] of self if True |
  | 10 | none | 43.7% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 38% of current ATK[0] of self if True |
  | 11 | none | 46% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 40% of current ATK[0] of self if True |
  | 12 | none | 48.3% of current ATK[0] of self if source__HERO_GRADE__x >= 6 / 42% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `103002139` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2000\|7#10000\|21#1500`

  Lv2: valueParam `1#2200\|7#10000\|21#1500`

  Lv3: valueParam `1#2400\|7#10000\|21#1500`

  Lv4: valueParam `1#2600\|7#10000\|21#1500`

  Lv5: valueParam `1#2800\|7#10000\|21#1500`

  Lv6: valueParam `1#3000\|7#10000\|21#1500`

  Lv7: valueParam `1#3200\|7#10000\|21#1500`

  Lv8: valueParam `1#3400\|7#10000\|21#1500`

  Lv9: valueParam `1#3600\|7#10000\|21#1500`

  Lv10: valueParam `1#3800\|7#10000\|21#1500`

  Lv11: valueParam `1#4000\|7#10000\|21#1500`

  Lv12: valueParam `1#4200\|7#10000\|21#1500`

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

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 3 — 4s*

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

  element `103002210` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 3 — Dodge A switches to Strong Attack 3*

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

  element `103002211` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 4 — 2s*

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

  element `103002212` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 4 — Dodge A switches to Strong Attack 4*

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

  element `103002213` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

<details><summary>visual-only effects (2)</summary>

`103002161` Fx, `103002164` FreezeFrame

</details>

### Artful Waltz — upgradable skill

<img src="../img/skill/tex_icon_skill_103002_03_1.png" width="48" alt="">

id `10300212` · JP 芸術の舞曲 · internal 红宝石（小红帽） - 技能

[Star Echo Skill] Deals {0} of ATK as Fire DMG to enemies. Can spend 1 Fire Mark to deal EX DMG 1 time. If ammo is available, using a Normal Attack chains into an enhanced Normal Attack combo. Keep holding Attack to perform enhanced Normal Attacks continuously. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Fire DMG.

*Let's dance through the crimson gunsmoke.*

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Remove all Strong Attack buffs*

  | Lv | duration |
  |---|---|
  | 1 | 0.03 s |
  | 2 | 0.03 s |
  | 3 | 0.03 s |
  | 4 | 0.03 s |
  | 5 | 0.03 s |
  | 6 | 0.03 s |
  | 7 | 0.03 s |
  | 8 | 0.03 s |
  | 9 | 0.03 s |
  | 10 | 0.03 s |
  | 11 | 0.03 s |
  | 12 | 0.03 s |

  <details><summary>raw data</summary>

  element `103002242` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 1 — Lasts 1s*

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

  element `103002181` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 1 — Lasts 1s*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002246` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 2 — 4s*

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

  element `103002208` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 2 — Dodge A switch enhanced normal attack 2*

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

  element `103002209` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 3 — 4s*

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

  element `103002210` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 3 — Dodge A switches to Strong Attack 3*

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

  element `103002211` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 4 — 2s*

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

  element `103002212` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 4 — Dodge A switches to Strong Attack 4*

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

  element `103002213` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 5 — 1.5s*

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

  element `103002214` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 5 — Dodge A switches to Strong Attack 5*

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

  element `103002215` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 6 — 2s*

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

  element `103002216` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 6 — Dodge A switches to Strong Attack 6*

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

  element `103002217` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 7 — 2s*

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

  element `103002218` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 7 — Dodge A switches to Strong Attack 7*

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

  element `103002219` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 8 — 2s*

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

  element `103002220` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 8 — Dodge A switches to Strong Attack 8*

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

  element `103002221` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 9 — 2s*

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

  element `103002222` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 9 — Dodge A switches to Strong Attack 9*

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

  element `103002223` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 10 — 2s*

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

  element `103002224` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 10 — Dodge A switches to Strong Attack 10*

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

  element `103002225` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 11 — 2s*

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

  element `103002226` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 11 — Dodge A switches to Strong Attack 11*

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

  element `103002227` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 12 — 2s*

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

  element `103002228` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 12 — Dodge A switches to Strong Attack 12*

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

  element `103002229` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dodge before switching enhancement — Dodge before switching enhancement*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002243` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dodge after switching enhancement — Dodge after switching enhancement*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002270` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff Enhanced normal attack marker 4 s, checks for extreme counter*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002283` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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
  *Developer note (machine-translated): Ruby small skill hit1 — Final damage*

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

  element `103002247` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Check Ruby tuning to add buff — Final*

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

  element `103002272` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Layer Control** · re-apply: coexist (共存)
  *Developer note (machine-translated): Inject multiple layers of elements at once, magazine — 12-layer magazine*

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

  element `103002048` (ConfigTLayerControlElementParams) · combineType Coexist, combineNumber -1, elementType LayerControlElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): buff resource Reload pre_peipei_skill2_buff_sle — 12 bullets*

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

  element `103002047` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 12, elementType BuffElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): buff display - enhanced normal attack arm — Right hand 12 stacks*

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

  element `103002087` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 12, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby skill gains ammo mark (for combat guidance)*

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

  element `103002449` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Check Ruby Strong Attack overdrive — Final*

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

  element `103002277` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ruby skill hit2~7 — Final damage*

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

  element `103002248` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (3)</summary>

`103002174` Fx, `103002098` FreezeFrame, `103002182` Fx

</details>

### Break the seal! — upgradable skill

<img src="../img/skill/tex_icon_skill_103002_01_1.png" width="48" alt="">

id `10300213` · JP 封印解除！ · internal 红宝石（小红帽） - 大招

[Star Apex Ultimate] Aim while firing at enemies, dealing {0} of ATK as Fire DMG. Can consume up to 1 each of Lightning Mark and Fire Mark. Each 1 Mark consumed deals EX DMG of its element 1 time. Using the Star Apex Ultimate grants 6 stacks of "Red Hot". Each 1 Mark consumed grants unlimited ammo for 5s, up to 10s. After using a Star Apex Ultimate, using a Normal Attack while ammo is available chains into an enhanced Normal Attack combo. Keep holding Attack to perform enhanced Normal Attacks continuously.

*Hidden power of the "Evil Eye", break your seal and show yourself!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Remove all Strong Attack buffs*

  | Lv | duration |
  |---|---|
  | 1 | 0.03 s |
  | 2 | 0.03 s |
  | 3 | 0.03 s |
  | 4 | 0.03 s |
  | 5 | 0.03 s |
  | 6 | 0.03 s |
  | 7 | 0.03 s |
  | 8 | 0.03 s |
  | 9 | 0.03 s |
  | 10 | 0.03 s |
  | 11 | 0.03 s |
  | 12 | 0.03 s |

  <details><summary>raw data</summary>

  element `103002242` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 1 — Lasts 1s*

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

  element `103002181` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 1 — Lasts 1s*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002246` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 2 — 4s*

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

  element `103002208` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 2 — Dodge A switch enhanced normal attack 2*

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

  element `103002209` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 3 — 4s*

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

  element `103002210` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 3 — Dodge A switches to Strong Attack 3*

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

  element `103002211` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 4 — 2s*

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

  element `103002212` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 4 — Dodge A switches to Strong Attack 4*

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

  element `103002213` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 5 — 1.5s*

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

  element `103002214` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 5 — Dodge A switches to Strong Attack 5*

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

  element `103002215` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 6 — 2s*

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

  element `103002216` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 6 — Dodge A switches to Strong Attack 6*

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

  element `103002217` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 7 — 2s*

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

  element `103002218` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 7 — Dodge A switches to Strong Attack 7*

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

  element `103002219` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 8 — 2s*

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

  element `103002220` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 8 — Dodge A switches to Strong Attack 8*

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

  element `103002221` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 9 — 2s*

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

  element `103002222` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 9 — Dodge A switches to Strong Attack 9*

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

  element `103002223` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 10 — 2s*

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

  element `103002224` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 10 — Dodge A switches to Strong Attack 10*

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

  element `103002225` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 11 — 2s*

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

  element `103002226` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 11 — Dodge A switches to Strong Attack 11*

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

  element `103002227` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 12 — 2s*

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

  element `103002228` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 12 — Dodge A switches to Strong Attack 12*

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

  element `103002229` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Layer Control** · re-apply: coexist (共存)
  *Developer note (machine-translated): Inject 6 stacks of elemental buff at once — Attack 5% buff*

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

  element `103002255` (ConfigTLayerControlElementParams) · combineType Coexist, combineNumber -1, elementType LayerControlElement

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Crit rate 4% — 6 stacks*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 22 s | 400 |
  | 2 | 22 s | 400 |
  | 3 | 22 s | 400 |
  | 4 | 22 s | 400 |
  | 5 | 22 s | 400 |
  | 6 | 22 s | 400 |
  | 7 | 22 s | 400 |
  | 8 | 22 s | 400 |
  | 9 | 22 s | 400 |
  | 10 | 22 s | 400 |
  | 11 | 22 s | 400 |
  | 12 | 22 s | 400 |

  <details><summary>raw data</summary>

  element `103002276` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 6, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Normal attack damage amplification 4%, stackable up to 6 stacks. — Lasts 22 s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 22 s | 400 |
  | 2 | 22 s | 400 |
  | 3 | 22 s | 400 |
  | 4 | 22 s | 400 |
  | 5 | 22 s | 400 |
  | 6 | 22 s | 400 |
  | 7 | 22 s | 400 |
  | 8 | 22 s | 400 |
  | 9 | 22 s | 400 |
  | 10 | 22 s | 400 |
  | 11 | 22 s | 400 |
  | 12 | 22 s | 400 |

  <details><summary>raw data</summary>

  element `103002292` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 6, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby ultimate infinite bullets, when 1 stack of buff is detected — 5s infinite*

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

  element `103002440` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby - ultimate bullets infinite 5s*
  - then applies element `103002048`: **Layer Control** · re-apply: coexist (共存) — *Developer note (machine-translated): Inject multiple layers of elements at once, magazine — 12-layer magazine*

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

  element `103002435` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Layer Control** · re-apply: coexist (共存)
  *Developer note (machine-translated): Inject multiple layers of elements at once, magazine — 12-layer magazine*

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

  element `103002048` (ConfigTLayerControlElementParams) · combineType Coexist, combineNumber -1, elementType LayerControlElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): buff resource Reload pre_peipei_skill2_buff_sle — 12 bullets*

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

  element `103002047` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 12, elementType BuffElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): buff display - enhanced normal attack arm — Right hand 12 stacks*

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

  element `103002087` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 12, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby ultimate infinite bullets, when 2 stacks of buff are detected — 10s infinite*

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

  element `103002441` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby - ultimate bullets infinite 10s*
  - then applies element `103002048`: **Layer Control** · re-apply: coexist (共存) — *Developer note (machine-translated): Inject multiple layers of elements at once, magazine — 12-layer magazine*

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

  element `103002436` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dodge before switching enhancement — Dodge before switching enhancement*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002243` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff Enhanced normal attack marker 4 s, checks for extreme counter*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002283` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 2 Ruby ultimate infinite bullets, when 1 stack of buff is detected — 7s infinite*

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

  element `103002444` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby - ultimate bullets infinite 7s*
  - then applies element `103002048`: **Layer Control** · re-apply: coexist (共存) — *Developer note (machine-translated): Inject multiple layers of elements at once, magazine — 12-layer magazine*

  | Lv | duration |
  |---|---|
  | 1 | 7 s |
  | 2 | 7 s |
  | 3 | 7 s |
  | 4 | 7 s |
  | 5 | 7 s |
  | 6 | 7 s |
  | 7 | 7 s |
  | 8 | 7 s |
  | 9 | 7 s |
  | 10 | 7 s |
  | 11 | 7 s |
  | 12 | 7 s |

  <details><summary>raw data</summary>

  element `103002446` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 2 Ruby ultimate infinite bullets, when 2 stacks of buff are detected — 14s infinite*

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

  element `103002445` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby - ultimate bullets infinite 14s*
  - then applies element `103002048`: **Layer Control** · re-apply: coexist (共存) — *Developer note (machine-translated): Inject multiple layers of elements at once, magazine — 12-layer magazine*

  | Lv | duration |
  |---|---|
  | 1 | 14 s |
  | 2 | 14 s |
  | 3 | 14 s |
  | 4 | 14 s |
  | 5 | 14 s |
  | 6 | 14 s |
  | 7 | 14 s |
  | 8 | 14 s |
  | 9 | 14 s |
  | 10 | 14 s |
  | 11 | 14 s |
  | 12 | 14 s |

  <details><summary>raw data</summary>

  element `103002447` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Layer Control** · re-apply: coexist (共存)
  *Developer note (machine-translated): Inject 9 stacks of elemental buff at once — Attack buff*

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

  element `103002286` (ConfigTLayerControlElementParams) · combineType Coexist, combineNumber -1, elementType LayerControlElement

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Crit rate 4% 9 stacks — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 22 s | 400 |
  | 2 | 22 s | 400 |
  | 3 | 22 s | 400 |
  | 4 | 22 s | 400 |
  | 5 | 22 s | 400 |
  | 6 | 22 s | 400 |
  | 7 | 22 s | 400 |
  | 8 | 22 s | 400 |
  | 9 | 22 s | 400 |
  | 10 | 22 s | 400 |
  | 11 | 22 s | 400 |
  | 12 | 22 s | 400 |

  <details><summary>raw data</summary>

  element `103002289` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 9, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Damage amplification 2% 9 stacks — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 22 s | 200 |
  | 2 | 22 s | 200 |
  | 3 | 22 s | 200 |
  | 4 | 22 s | 200 |
  | 5 | 22 s | 200 |
  | 6 | 22 s | 200 |
  | 7 | 22 s | 200 |
  | 8 | 22 s | 200 |
  | 9 | 22 s | 200 |
  | 10 | 22 s | 200 |
  | 11 | 22 s | 200 |
  | 12 | 22 s | 200 |

  <details><summary>raw data</summary>

  element `103002416` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 9, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Normal attack damage amplification 4%, stacks up to 9 stacks. — Lasts 22 s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 22 s | 400 |
  | 2 | 22 s | 400 |
  | 3 | 22 s | 400 |
  | 4 | 22 s | 400 |
  | 5 | 22 s | 400 |
  | 6 | 22 s | 400 |
  | 7 | 22 s | 400 |
  | 8 | 22 s | 400 |
  | 9 | 22 s | 400 |
  | 10 | 22 s | 400 |
  | 11 | 22 s | 400 |
  | 12 | 22 s | 400 |

  <details><summary>raw data</summary>

  element `103002434` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 9, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - rhythmic vibration - loop [must be paired with stop] — L3*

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

  element `510007` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ruby ultimate hit1~16 — Final damage*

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

  element `103002008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate laser enemy-gather displacement — Implements push, pull, and area push/pull centered on a target*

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

  element `103002258` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate laser enemy-gather displacement — Implements push, pull, and area push/pull centered on a target*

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

  element `103002206` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ruby ultimate: add buff when lightning mark is present — Final*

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

  element `103002437` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ruby ultimate overdrive mark, stackable up to 2 stacks*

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

  element `103002438` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 2, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby ultimate gains ammo mark (for battle guidance)*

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

  element `103002450` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Detect Ruby ultimate overdrive 1~2 — Final*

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

  element `103002273` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ruby ultimate hit17 deal damage — Final damage*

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

  element `103002267` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ruby ultimate hit18~20 — Final damage*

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

  element `103002266` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Ruby hit21 final explosion — Final damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 350% of current ATK[0] of self |
  | 2 | none | 385% of current ATK[0] of self |
  | 3 | none | 420% of current ATK[0] of self |
  | 4 | none | 455% of current ATK[0] of self |
  | 5 | none | 490% of current ATK[0] of self |
  | 6 | none | 525% of current ATK[0] of self |
  | 7 | none | 560% of current ATK[0] of self |
  | 8 | none | 595% of current ATK[0] of self |
  | 9 | none | 630% of current ATK[0] of self |
  | 10 | none | 665% of current ATK[0] of self |
  | 11 | none | 700% of current ATK[0] of self |
  | 12 | none | 735% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `103002184` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#35000\|7#10000`

  Lv2: valueParam `1#38500\|7#10000`

  Lv3: valueParam `1#42000\|7#10000`

  Lv4: valueParam `1#45500\|7#10000`

  Lv5: valueParam `1#49000\|7#10000`

  Lv6: valueParam `1#52500\|7#10000`

  Lv7: valueParam `1#56000\|7#10000`

  Lv8: valueParam `1#59500\|7#10000`

  Lv9: valueParam `1#63000\|7#10000`

  Lv10: valueParam `1#66500\|7#10000`

  Lv11: valueParam `1#70000\|7#10000`

  Lv12: valueParam `1#73500\|7#10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ruby ultimate: add buff when fire mark is present — Final*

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

  element `103002439` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Detect Ruby ultimate fire overdrive 3~4 — Final*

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

  element `103002274` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 2: own ATK increased by 10% — 30s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 30 s | 10% |
  | 2 | 30 s | 10% |
  | 3 | 30 s | 10% |
  | 4 | 30 s | 10% |
  | 5 | 30 s | 10% |
  | 6 | 30 s | 10% |
  | 7 | 30 s | 10% |
  | 8 | 30 s | 10% |
  | 9 | 30 s | 10% |
  | 10 | 30 s | 10% |
  | 11 | 30 s | 10% |
  | 12 | 30 s | 10% |

  <details><summary>raw data</summary>

  element `103002420` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ruby hit22~25 — Final damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 113% of current ATK[0] of self |
  | 2 | none | 124.3% of current ATK[0] of self |
  | 3 | none | 135.6% of current ATK[0] of self |
  | 4 | none | 146.9% of current ATK[0] of self |
  | 5 | none | 158.2% of current ATK[0] of self |
  | 6 | none | 169.5% of current ATK[0] of self |
  | 7 | none | 180.8% of current ATK[0] of self |
  | 8 | none | 192.1% of current ATK[0] of self |
  | 9 | none | 203.4% of current ATK[0] of self |
  | 10 | none | 214.7% of current ATK[0] of self |
  | 11 | none | 226% of current ATK[0] of self |
  | 12 | none | 237.3% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `103002185` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#11300\|7#10000`

  Lv2: valueParam `1#12430\|7#10000`

  Lv3: valueParam `1#13560\|7#10000`

  Lv4: valueParam `1#14690\|7#10000`

  Lv5: valueParam `1#15820\|7#10000`

  Lv6: valueParam `1#16950\|7#10000`

  Lv7: valueParam `1#18080\|7#10000`

  Lv8: valueParam `1#19210\|7#10000`

  Lv9: valueParam `1#20340\|7#10000`

  Lv10: valueParam `1#21470\|7#10000`

  Lv11: valueParam `1#22600\|7#10000`

  Lv12: valueParam `1#23730\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - stop vibration*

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

  element `510013` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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

`103002205` FreezeFrame, `103002207` Fx, `103002183` Fx, `103002186` Fx

</details>

### Flash of Searing Heat — upgradable skill

<img src="../img/skill/tex_icon_skill_103002_04_1.png" width="48" alt="">

id `10300221` · JP 刹那の灼熱 · internal 入场技能

[Starflash Switch] Triggers on entering the field. Deals {0} of ATK as Fire DMG to enemies. Can consume 1 Lightning Mark to deal EX DMG 1 time. After using a Starflash Switch, a Normal Attack with ammo available leads into an Enhanced Normal Attack combo. Keep holding the attack button to continue the combo.  [Counter Attack] Deals {1} of ATK as Fire DMG. Reloads 1 round on hit.  [Perfect Guard] Can guard against this attack and counter, dealing {2} of ATK as Fire DMG and reloading 1 round on hit.

*Now, say hello to her masterpiece.*

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Remove all Strong Attack buffs*

  | Lv | duration |
  |---|---|
  | 1 | 0.03 s |
  | 2 | 0.03 s |
  | 3 | 0.03 s |
  | 4 | 0.03 s |
  | 5 | 0.03 s |
  | 6 | 0.03 s |
  | 7 | 0.03 s |
  | 8 | 0.03 s |
  | 9 | 0.03 s |
  | 10 | 0.03 s |
  | 11 | 0.03 s |
  | 12 | 0.03 s |

  <details><summary>raw data</summary>

  element `103002242` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 1 — Lasts 1s*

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

  element `103002181` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 1 — Lasts 1s*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002246` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 2 — 4s*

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

  element `103002208` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 2 — Dodge A switch enhanced normal attack 2*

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

  element `103002209` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 3 — 4s*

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

  element `103002210` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 3 — Dodge A switches to Strong Attack 3*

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

  element `103002211` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 4 — 2s*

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

  element `103002212` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 4 — Dodge A switches to Strong Attack 4*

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

  element `103002213` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 5 — 1.5s*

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

  element `103002214` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 5 — Dodge A switches to Strong Attack 5*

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

  element `103002215` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 6 — 2s*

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

  element `103002216` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 6 — Dodge A switches to Strong Attack 6*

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

  element `103002217` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 7 — 2s*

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

  element `103002218` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 7 — Dodge A switches to Strong Attack 7*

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

  element `103002219` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 8 — 2s*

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

  element `103002220` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 8 — Dodge A switches to Strong Attack 8*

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

  element `103002221` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 9 — 2s*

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

  element `103002222` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 9 — Dodge A switches to Strong Attack 9*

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

  element `103002223` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 10 — 2s*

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

  element `103002224` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 10 — Dodge A switches to Strong Attack 10*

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

  element `103002225` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 11 — 2s*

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

  element `103002226` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 11 — Dodge A switches to Strong Attack 11*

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

  element `103002227` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 12 — 2s*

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

  element `103002228` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 12 — Dodge A switches to Strong Attack 12*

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

  element `103002229` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group select Tuning 0 — After casting skill, enhanced normal attack is enabled*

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

  element `103002281` (ConfigTTrackGroupSelectElementParams) · maxCount 1, combineType Cover, combineNumber 1, elementType TrackGroupSelectElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dodge before switching enhancement — Dodge before switching enhancement*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002243` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff Enhanced normal attack marker 4 s, checks for extreme counter*

  | Lv | duration |
  |---|---|
  | 1 | 4 s |
  | 2 | 4 s |
  | 3 | 4 s |
  | 4 | 4 s |
  | 5 | 4 s |
  | 6 | 4 s |
  | 7 | 4 s |
  | 8 | 4 s |
  | 9 | 4 s |
  | 10 | 4 s |
  | 11 | 4 s |
  | 12 | 4 s |

  <details><summary>raw data</summary>

  element `103002283` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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
  *Developer note (machine-translated): Ruby entry skill hit1 — Final damage*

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

  element `103002170` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Check Ruby tuning to add buff — Final*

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

  element `103002293` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Layer Control** · re-apply: coexist (共存)
  *Developer note (machine-translated): Inject multiple layers of elements at once, magazine — 12-layer magazine*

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

  element `103002048` (ConfigTLayerControlElementParams) · combineType Coexist, combineNumber -1, elementType LayerControlElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): buff resource Reload pre_peipei_skill2_buff_sle — 12 bullets*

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

  element `103002047` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 12, elementType BuffElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): buff display - enhanced normal attack arm — Right hand 12 stacks*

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

  element `103002087` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 12, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby skill gains ammo mark (for combat guidance)*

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

  element `103002449` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Detect Ruby ultimate overdrive 1~2 — Final*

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

  element `103002273` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ruby entry skill hit2~5 — Final damage*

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

  element `103002172` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (4)</summary>

`103002144` FreezeFrame, `103002145` FreezeFrame, `103002152` Fx, `103002169` FreezeFrame

</details>

### Blazing Heart — passive

<img src="../img/skill/tex_icon_skill_103002_05_1.png" width="48" alt="">

id `10300261` · JP 燃えあがる心 · internal 星赐

Each enhanced Normal Attack grants 1 stack of "Red Hot" and increases own CRIT Rate by 4% and Normal Attack DMG by 4% for 22s. Max 6 stacks. Each time it consumes a Mark, reloads 12 rounds.

*Rising heat pushes art past its limits.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby - Fire Tuning 10s*
  - condition 11 with param 2
  - then applies element `150`: **Stack** · re-apply: stack (叠加) — *Developer note (machine-translated): Fire Attribute Resonance — Self*

  duration: 1

  <details><summary>raw data</summary>

  element `103002284` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Attribute Resonance — Self*

  duration: 1

  <details><summary>raw data</summary>

  element `150` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Resonance ATK boost ATK boost — ATK boost*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `151` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group select Tuning 0 — After casting skill, enhanced normal attack is enabled*

  duration: 1

  <details><summary>raw data</summary>

  element `103002281` (ConfigTTrackGroupSelectElementParams) · maxCount 1, combineType Cover, combineNumber 1, elementType TrackGroupSelectElement

  </details>

- **Accumulated Consume** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 0: consume Tuning; for a short time, enhanced normal attack combo starts from 1*

  duration: 1

  <details><summary>raw data</summary>

  element `103002451` (ConfigTAccumulatedConsumeElementParams) · combineType Cover, elementType AccumulatedConsume

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby enhanced normal attack buff: remove trigger after losing element*
  - chance roll: formula 1008 `IF(self.ELEMENT_LAYERS[L]<M,G,0)` → `IF(self.ELEMENT_LAYERS[103002047]<1,10000,0)`
  - condition 13 with param 103002047
  - then applies element `103002242`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Remove all Strong Attack buffs*

  duration: 1

  <details><summary>raw data</summary>

  element `103002458` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Remove all Strong Attack buffs*

  duration: 1

  <details><summary>raw data</summary>

  element `103002242` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 1 — Lasts 1s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002181` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 1 — Lasts 1s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002246` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 2 — 4s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002208` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 2 — Dodge A switch enhanced normal attack 2*

  duration: 1

  <details><summary>raw data</summary>

  element `103002209` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 3 — 4s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002210` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch enhanced normal attack 3 — Dodge A switches to Strong Attack 3*

  duration: 1

  <details><summary>raw data</summary>

  element `103002211` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 4 — 2s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002212` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 4 — Dodge A switches to Strong Attack 4*

  duration: 1

  <details><summary>raw data</summary>

  element `103002213` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 5 — 1.5s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002214` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 5 — Dodge A switches to Strong Attack 5*

  duration: 1

  <details><summary>raw data</summary>

  element `103002215` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 6 — 2s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002216` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 6 — Dodge A switches to Strong Attack 6*

  duration: 1

  <details><summary>raw data</summary>

  element `103002217` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 7 — 2s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002218` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 7 — Dodge A switches to Strong Attack 7*

  duration: 1

  <details><summary>raw data</summary>

  element `103002219` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 8 — 2s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002220` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 8 — Dodge A switches to Strong Attack 8*

  duration: 1

  <details><summary>raw data</summary>

  element `103002221` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 9 — 2s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002222` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 9 — Dodge A switches to Strong Attack 9*

  duration: 1

  <details><summary>raw data</summary>

  element `103002223` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 10 — 2s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002224` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 10 — Dodge A switches to Strong Attack 10*

  duration: 1

  <details><summary>raw data</summary>

  element `103002225` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 11 — 2s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002226` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 11 — Dodge A switches to Strong Attack 11*

  duration: 1

  <details><summary>raw data</summary>

  element `103002227` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 12 — 2s*

  duration: 1

  <details><summary>raw data</summary>

  element `103002228` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch to Strong Attack 12 — Dodge A switches to Strong Attack 12*

  duration: 1

  <details><summary>raw data</summary>

  element `103002229` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ruby enhanced normal attack buff: remove trigger*
  - condition 13 with param 103002283
  - then applies element `103002242`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Remove all Strong Attack buffs*

  duration: 1

  <details><summary>raw data</summary>

  element `103002454` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_101003_00_1.png" width="48" alt="">

id `10300262` · JP パッシブスキル2 · internal 被动技能2

Each enhanced Normal Attack grants 1 stack of "Red Hot" and increases own CRIT Rate by 4% and Normal Attack DMG by 4% for 22s. Max 6 stacks. Each time it consumes a Mark, reloads 12 rounds.
