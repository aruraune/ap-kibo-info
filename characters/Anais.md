# Anais

<img src="../img/char/112002.png" width="256" alt="Anais">

JP アニス · id `112002` · element Light · rarity 3 · role Buff, Healer

> I'm Anais, a nurse dispatched from Carnon Sanatorium. Leave everyone's care to me. Oh, I don't need to introduce myself so formally? My, my, all right then.

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Kaea](../kibo/Kaea.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Loving Punishment — upgradable skill

<img src="../img/skill/tex_icon_skill_112002_00_8.png" width="48" alt="">

id `11200201` · JP 愛ある懲罰 · internal 艾妮丝_普通攻击

[Normal Attack] Performs up to 3 consecutive hits, dealing up to {0} of ATK as Light DMG. On the 3rd hit, heals the party for 0.3% of Anais's Max HP.  [Charged Attack] Deals {1} Light DMG to enemies. Keep holding the attack button after the 3rd Normal Attack hit to follow up with Charged Attack Form 2. When the combo hits, deals {2} of ATK as Light DMG and heals the party for 0.3% of Anais's Max HP.  [Dash Attack] Deals {3} of ATK as Light DMG.  [Jump Attack] Deals {4} of ATK as Light DMG.

*This is what naughty children get. Here you go.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Anise normal attack 1 hit1~2 — Final*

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

  element `112002000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (1)</summary>

`112002101` Fx

</details>

### No Interruptions! — upgradable skill

<img src="../img/skill/tex_icon_skill_112002_03_8.png" width="48" alt="">

id `11200212` · JP 邪魔しちゃメッ！ · internal 艾妮丝_Skill3 技能

[Star Echo Skill] Follows up with an attack, dealing {0} of ATK as Light DMG on hit. After using a Star Echo Skill, heals the party for 6% of Anais's Max HP and gains 1 Light Mark. Increases party ATK by 8% for 24s. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Light DMG.

*I wonder if this will make even the mischievous children behave?*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): (Tuning 0) Whole team gains 12% ATK*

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

  element `112002419` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Minor skill: ATK increase — 24s*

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

  element `112002123` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): (Tuning 1-6) Whole team gains 30% ATK*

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

  element `112002420` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 1 minor skill: ATK increase — Final*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 16% |
  | 2 | 24 s | 16% |
  | 3 | 24 s | 16% |
  | 4 | 24 s | 16% |
  | 5 | 24 s | 16% |
  | 6 | 24 s | 16% |
  | 7 | 24 s | 16% |
  | 8 | 24 s | 16% |
  | 9 | 24 s | 16% |
  | 10 | 24 s | 16% |
  | 11 | 24 s | 16% |
  | 12 | 24 s | 16% |

  <details><summary>raw data</summary>

  element `112002405` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Minor skill: whole team heal — Whole team recovery*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 6% of current Max HP[0] of self |
  | 2 | none | 6% of current Max HP[0] of self |
  | 3 | none | 6% of current Max HP[0] of self |
  | 4 | none | 6% of current Max HP[0] of self |
  | 5 | none | 6% of current Max HP[0] of self |
  | 6 | none | 6% of current Max HP[0] of self |
  | 7 | none | 6% of current Max HP[0] of self |
  | 8 | none | 6% of current Max HP[0] of self |
  | 9 | none | 6% of current Max HP[0] of self |
  | 10 | none | 6% of current Max HP[0] of self |
  | 11 | none | 6% of current Max HP[0] of self |
  | 12 | none | 6% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `112002099` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, snapshot True, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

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
  *Developer note (machine-translated): Anise minor skill hit1 — Final*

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

  element `112002103` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Anise minor skill hit2 — Final*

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

  element `112002075` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Anise minor skill hit3~5 — Final*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 27% of current ATK[0] of self |
  | 2 | none | 29.7% of current ATK[0] of self |
  | 3 | none | 32.4% of current ATK[0] of self |
  | 4 | none | 35.1% of current ATK[0] of self |
  | 5 | none | 37.8% of current ATK[0] of self |
  | 6 | none | 40.5% of current ATK[0] of self |
  | 7 | none | 43.2% of current ATK[0] of self |
  | 8 | none | 45.9% of current ATK[0] of self |
  | 9 | none | 48.6% of current ATK[0] of self |
  | 10 | none | 51.3% of current ATK[0] of self |
  | 11 | none | 54% of current ATK[0] of self |
  | 12 | none | 56.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `112002077` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2700\|7#10000`

  Lv2: valueParam `1#2970\|7#10000`

  Lv3: valueParam `1#3240\|7#10000`

  Lv4: valueParam `1#3510\|7#10000`

  Lv5: valueParam `1#3780\|7#10000`

  Lv6: valueParam `1#4050\|7#10000`

  Lv7: valueParam `1#4320\|7#10000`

  Lv8: valueParam `1#4590\|7#10000`

  Lv9: valueParam `1#4860\|7#10000`

  Lv10: valueParam `1#5130\|7#10000`

  Lv11: valueParam `1#5400\|7#10000`

  Lv12: valueParam `1#5670\|7#10000`

  </details>

<details><summary>visual-only effects (3)</summary>

`112002097` Fx, `112002098` FreezeFrame, `108002256` Fx

</details>

### Time for Treatment — upgradable skill

<img src="../img/skill/tex_icon_skill_112002_01_8.png" width="48" alt="">

id `11200213` · JP 治療の時間 · internal 艾妮丝_Skill1 必杀技

[Star Apex Ultimate] Deals {0} of ATK as Light DMG to enemies. Every 2s, restores HP to the party equal to 2% of Anais's Max HP for 20s. Each heal by Anais restores 1 Star Apex Charge to the party. Spending 1 Light Mark or Earth Mark increases party Charged Attack DMG by 15% for 24s.

*To get better, you have to treat the root of the illness.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger - energy recovery trigger — Triggers once every 2s*
  - then applies element `112002001`: **Sp** · re-apply: coexist (共存) — *Developer note (machine-translated): Anise ultimate energy recovery — sp+3*

  | Lv | duration |
  |---|---|
  | 1 | 18.1 s |
  | 2 | 18.1 s |
  | 3 | 18.1 s |
  | 4 | 18.1 s |
  | 5 | 18.1 s |
  | 6 | 18.1 s |
  | 7 | 18.1 s |
  | 8 | 18.1 s |
  | 9 | 18.1 s |
  | 10 | 18.1 s |
  | 11 | 18.1 s |
  | 12 | 18.1 s |

  <details><summary>raw data</summary>

  element `112002107` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): Anise ultimate energy recovery — sp+3*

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

  element `112002001` (ConfigTSpElementParams) · combineType Coexist, combineNumber -1, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger - heal trigger — Triggers once every 2s*
  - then applies element `112002126`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Anise minor skill heal — Heal*

  | Lv | duration |
  |---|---|
  | 1 | 18.1 s |
  | 2 | 18.1 s |
  | 3 | 18.1 s |
  | 4 | 18.1 s |
  | 5 | 18.1 s |
  | 6 | 18.1 s |
  | 7 | 18.1 s |
  | 8 | 18.1 s |
  | 9 | 18.1 s |
  | 10 | 18.1 s |
  | 11 | 18.1 s |
  | 12 | 18.1 s |

  <details><summary>raw data</summary>

  element `112002125` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Anise minor skill heal — Heal*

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

  element `112002126` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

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

  element `112002041` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Anise ultimate hit1~8 — Final*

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

  element `112002105` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Tuning 0-5: judgment tuning adds buff — Light element damage*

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

  element `112002120` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff ultimate: heavy strike damage amplification 15% — 24s*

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

  element `112002134` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate: heavy strike damage amplification 15% — Final*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1500 |
  | 2 | -1 (as stored) | 1500 |
  | 3 | -1 (as stored) | 1500 |
  | 4 | -1 (as stored) | 1500 |
  | 5 | -1 (as stored) | 1500 |
  | 6 | -1 (as stored) | 1500 |
  | 7 | -1 (as stored) | 1500 |
  | 8 | -1 (as stored) | 1500 |
  | 9 | -1 (as stored) | 1500 |
  | 10 | -1 (as stored) | 1500 |
  | 11 | -1 (as stored) | 1500 |
  | 12 | -1 (as stored) | 1500 |

  <details><summary>raw data</summary>

  element `112002418` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Tuning 6 - judgment tuning adds buff*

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

  element `112002407` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 6 - Buff ultimate: adds heavy strike damage*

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

  element `112002408` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Anise Tuning 6 - ultimate: adds heavy strike damage — Final*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 3000 |
  | 2 | -1 (as stored) | 3000 |
  | 3 | -1 (as stored) | 3000 |
  | 4 | -1 (as stored) | 3000 |
  | 5 | -1 (as stored) | 3000 |
  | 6 | -1 (as stored) | 3000 |
  | 7 | -1 (as stored) | 3000 |
  | 8 | -1 (as stored) | 3000 |
  | 9 | -1 (as stored) | 3000 |
  | 10 | -1 (as stored) | 3000 |
  | 11 | -1 (as stored) | 3000 |
  | 12 | -1 (as stored) | 3000 |

  <details><summary>raw data</summary>

  element `112002409` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 6 - Buff ultimate: adds 8 energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 800% |
  | 2 | none | 800% |
  | 3 | none | 800% |
  | 4 | none | 800% |
  | 5 | none | 800% |
  | 6 | none | 800% |
  | 7 | none | 800% |
  | 8 | none | 800% |
  | 9 | none | 800% |
  | 10 | none | 800% |
  | 11 | none | 800% |
  | 12 | none | 800% |

  <details><summary>raw data</summary>

  element `112002421` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Judgment tuning triggers overdrive — Final*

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

  element `112002121` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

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

<details><summary>visual-only effects (1)</summary>

`112002108` Fx

</details>

### Rear Support — upgradable skill

<img src="../img/skill/tex_icon_skill_112002_04_8.png" width="48" alt="">

id `11200222` · JP 後方支援 · internal 留场技

[Starflash Switch] Triggers when leaving the field. Increases the active character's ATK by 8% for 24s.  [Counter Attack] Deals {0} of ATK as Light DMG.  [Perfect Guard] Guard against an attack and counter, dealing {1} of ATK as Light DMG. Keep holding Attack to chain into Charged Attack Form 2.

*Until the treatment is over, I won't overlook a thing.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Field skill prevents self from gaining — Clear Buff*

  duration: 1

  <details><summary>raw data</summary>

  element `112002094` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff - on-field skill ATK +8%, 24s*

  duration: 1

  <details><summary>raw data</summary>

  element `112002091` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK +8%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `112002093` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

### Nothing to Fear — passive

<img src="../img/skill/tex_icon_skill_112002_05_8.png" width="48" alt="">

id `11200261` · JP 怖くな～い

Can receive healing when the party's HP is below 50%, with a 30% increase to Healing Bonus.

*If I can save someone... if I can still reach them...!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Anise passive mark — When an ally who received healing has HP below 30%, healing effect +100%*

  duration: 1

  <details><summary>raw data</summary>

  element `112002110` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Healing bonus trigger*
  - chance roll: formula 211 `IF(self.CURRENT_HEALTH/self.MAXHP[0]<Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]<5000/10000,1,0)`
  - then applies element `112002128`: **SUFFER_HEALUP set to** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): When all characters' HP is below 50%, healing effect +30%*

  duration: 1

  <details><summary>raw data</summary>

  element `112002129` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **SUFFER_HEALUP set to** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): When all characters' HP is below 50%, healing effect +30%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `112002128` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SUFFER_HEALUP, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Healing bonus removal*
  - chance roll: formula 222 `IF(self.CURRENT_HEALTH/self.MAXHP[0]>Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]>5000/10000,1,0)`
  - then applies element `112002131`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Remove healing bonus*

  duration: 1

  <details><summary>raw data</summary>

  element `112002130` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Remove healing bonus*

  duration: 1

  <details><summary>raw data</summary>

  element `112002131` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 13 `C` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Before Anise casts a skill, select a different track group based on Tuning level (trigger)*
  - condition 11 with param 3
  - then applies element `112002415`: **Buff** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Before Anise casts a skill or ultimate, select a different track group based on Tuning level (effect)*

  duration: 1

  <details><summary>raw data</summary>

  element `112002412` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Before Anise casts a skill or ultimate, select a different track group based on Tuning level (effect)*

  duration: 1

  <details><summary>raw data</summary>

  element `112002415` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_101003_00_8.png" width="48" alt="">

id `11200262` · JP パッシブスキル2
