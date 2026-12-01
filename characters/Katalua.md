# Katalua

<img src="../img/char/108005.png" width="256" alt="Katalua">

JP カタル · id `108005` · element Earth · rarity 3 · role Tank, Apply Mark

> O great spirits... if... if the Starborn were to choose me, I'd... Huh...? M-my wish... came true? I-I'm not dreaming? S-Starborn...! I-I'll... treasure how I feel right now... forever.

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Kikugi](../kibo/Kikugi.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Shield Barrage — upgradable skill

<img src="../img/skill/tex_icon_skill_108005_00_3.png" width="48" alt="">

id `10800501` · JP 堅盾乱打 · internal 卡塔露_普通攻击

[Normal Attack] Performs up to 3 consecutive hits, dealing up to {0} of ATK as Fire DMG and {1} of ATK as Earth DMG.  [Charged Attack] Hold the attack button to enter a defensive stance. In this stance, reduces DMG Taken by 95% and increases Stagger RES by 2 levels. After holding the attack button in the stance for more than 3s or taking 1 enemy hit, release it to counter, dealing {2} of ATK as Fire DMG. Also gains a shield equal to 200% of own DEF for 24s. The shield carries over when switching the active character. This shield has the same effect as Katalua's Perfect Guard shield, and each can refresh the other's duration. Invincible during the counter. Switching the active character does not interrupt it.  [Dash Attack] Deals {3} of ATK as Earth DMG.  [Jump Attack] Deals {4} of ATK as Fire DMG.

*Even if you stumble, keep moving forward and you'll reach the goal you've set your heart on.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): A1 hit 1 — Left hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 12% of current ATK[0] of self |
  | 2 | none | 13.2% of current ATK[0] of self |
  | 3 | none | 14.4% of current ATK[0] of self |
  | 4 | none | 15.6% of current ATK[0] of self |
  | 5 | none | 16.8% of current ATK[0] of self |
  | 6 | none | 18% of current ATK[0] of self |
  | 7 | none | 19.2% of current ATK[0] of self |
  | 8 | none | 20.4% of current ATK[0] of self |
  | 9 | none | 21.6% of current ATK[0] of self |
  | 10 | none | 22.8% of current ATK[0] of self |
  | 11 | none | 24% of current ATK[0] of self |
  | 12 | none | 25.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `108005000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1200\|7#10000`

  Lv2: valueParam `1#1320\|7#10000`

  Lv3: valueParam `1#1440\|7#10000`

  Lv4: valueParam `1#1560\|7#10000`

  Lv5: valueParam `1#1680\|7#10000`

  Lv6: valueParam `1#1800\|7#10000`

  Lv7: valueParam `1#1920\|7#10000`

  Lv8: valueParam `1#2040\|7#10000`

  Lv9: valueParam `1#2160\|7#10000`

  Lv10: valueParam `1#2280\|7#10000`

  Lv11: valueParam `1#2400\|7#10000`

  Lv12: valueParam `1#2520\|7#10000`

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

<details><summary>visual-only effects (2)</summary>

`108005001` FreezeFrame, `108005002` Fx

</details>

### Ambush — upgradable skill

<img src="../img/skill/tex_icon_skill_108005_03_3.png" width="48" alt="">

id `10800512` · JP 隠れ身の猛攻 · internal 卡塔露_炎舞

[Star Echo Skill] Deals {0} of DEF as Earth DMG to enemies. If a shield from a Charged Attack, Perfect Guard, or Star Apex Ultimate is active, the last hit consumes 1 Fire Mark or Earth Mark, deals EX DMG of that element 1 time, and increases enemy DMG Taken by 10% for 24s. After using a Star Echo Skill, gains 1 Earth Mark. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Earth DMG.

*The heart that once hid behind a shield now brims with courage.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S3 \| hit 1 — Left hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25% of current DEF[0] of self |
  | 2 | none | 27.5% of current DEF[0] of self |
  | 3 | none | 30% of current DEF[0] of self |
  | 4 | none | 32.5% of current DEF[0] of self |
  | 5 | none | 35% of current DEF[0] of self |
  | 6 | none | 37.5% of current DEF[0] of self |
  | 7 | none | 40% of current DEF[0] of self |
  | 8 | none | 42.5% of current DEF[0] of self |
  | 9 | none | 45% of current DEF[0] of self |
  | 10 | none | 47.5% of current DEF[0] of self |
  | 11 | none | 50% of current DEF[0] of self |
  | 12 | none | 52.5% of current DEF[0] of self |

  <details><summary>raw data</summary>

  element `108005065` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 23 `(self.DEF[0]*A)/10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): S3 \| hit 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25% of current DEF[0] of self |
  | 2 | none | 27.5% of current DEF[0] of self |
  | 3 | none | 30% of current DEF[0] of self |
  | 4 | none | 32.5% of current DEF[0] of self |
  | 5 | none | 35% of current DEF[0] of self |
  | 6 | none | 37.5% of current DEF[0] of self |
  | 7 | none | 40% of current DEF[0] of self |
  | 8 | none | 42.5% of current DEF[0] of self |
  | 9 | none | 45% of current DEF[0] of self |
  | 10 | none | 47.5% of current DEF[0] of self |
  | 11 | none | 50% of current DEF[0] of self |
  | 12 | none | 52.5% of current DEF[0] of self |

  <details><summary>raw data</summary>

  element `108005100` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 23 `(self.DEF[0]*A)/10000`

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

- **Consume Pack** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger 1 time Earth or Fire overdrive — Can only trigger with a shield*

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

  element `108005175` (ConfigTConsumePackElementParams) · combineType Cover, elementType ConsumePackElement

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
  *Developer note (machine-translated): S3 \| hit 3*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 25% of current DEF[0] of self |
  | 2 | none | 27.5% of current DEF[0] of self |
  | 3 | none | 30% of current DEF[0] of self |
  | 4 | none | 32.5% of current DEF[0] of self |
  | 5 | none | 35% of current DEF[0] of self |
  | 6 | none | 37.5% of current DEF[0] of self |
  | 7 | none | 40% of current DEF[0] of self |
  | 8 | none | 42.5% of current DEF[0] of self |
  | 9 | none | 45% of current DEF[0] of self |
  | 10 | none | 47.5% of current DEF[0] of self |
  | 11 | none | 50% of current DEF[0] of self |
  | 12 | none | 52.5% of current DEF[0] of self |

  <details><summary>raw data</summary>

  element `108005129` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 23 `(self.DEF[0]*A)/10000`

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

<details><summary>visual-only effects (3)</summary>

`108005066` Fx, `108005117` FreezeFrame, `108005115` FreezeFrame

</details>

### Will of the Curved Horn Clan — upgradable skill

<img src="../img/skill/tex_icon_skill_108005_01_3.png" width="48" alt="">

id `10800513` · JP 角曲がりの意志 · internal 卡塔露_天登

[Star Apex Ultimate] Deals {0} of DEF as Earth DMG to enemies, gains 1 Earth Mark, and gains a shield equal to 400% of own DEF for 24s. The shield carries over when switching the active character and can coexist with other shields.

*After countless cuts from the carving knife, the "log" will one day become a sturdy "shield".*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit1*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 150% of current DEF[0] of self |
  | 2 | none | 165% of current DEF[0] of self |
  | 3 | none | 180% of current DEF[0] of self |
  | 4 | none | 195% of current DEF[0] of self |
  | 5 | none | 210% of current DEF[0] of self |
  | 6 | none | 225% of current DEF[0] of self |
  | 7 | none | 240% of current DEF[0] of self |
  | 8 | none | 255% of current DEF[0] of self |
  | 9 | none | 270% of current DEF[0] of self |
  | 10 | none | 285% of current DEF[0] of self |
  | 11 | none | 300% of current DEF[0] of self |
  | 12 | none | 315% of current DEF[0] of self |

  <details><summary>raw data</summary>

  element `108005152` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 23 `(self.DEF[0]*A)/10000`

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
  *Developer note (machine-translated): Ultimate hit 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | current DEF[0] of self |
  | 2 | none | 110% of current DEF[0] of self |
  | 3 | none | 120% of current DEF[0] of self |
  | 4 | none | 130% of current DEF[0] of self |
  | 5 | none | 140% of current DEF[0] of self |
  | 6 | none | 150% of current DEF[0] of self |
  | 7 | none | 160% of current DEF[0] of self |
  | 8 | none | 170% of current DEF[0] of self |
  | 9 | none | 180% of current DEF[0] of self |
  | 10 | none | 190% of current DEF[0] of self |
  | 11 | none | 200% of current DEF[0] of self |
  | 12 | none | 210% of current DEF[0] of self |

  <details><summary>raw data</summary>

  element `108005154` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 23 `(self.DEF[0]*A)/10000`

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
  *Developer note (machine-translated): Ultimate hit 3*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 50% of current DEF[0] of self |
  | 2 | none | 55% of current DEF[0] of self |
  | 3 | none | 60% of current DEF[0] of self |
  | 4 | none | 65% of current DEF[0] of self |
  | 5 | none | 70% of current DEF[0] of self |
  | 6 | none | 75% of current DEF[0] of self |
  | 7 | none | 80% of current DEF[0] of self |
  | 8 | none | 85% of current DEF[0] of self |
  | 9 | none | 90% of current DEF[0] of self |
  | 10 | none | 95% of current DEF[0] of self |
  | 11 | none | current DEF[0] of self |
  | 12 | none | 105% of current DEF[0] of self |

  <details><summary>raw data</summary>

  element `108005158` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 23 `(self.DEF[0]*A)/10000`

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
  *Developer note (machine-translated): Shield added by Ultimate (different shields based on tuning level)*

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

  element `108005425` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Empty buff indicating shield gained*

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

  element `108005428` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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

<details><summary>visual-only effects (5)</summary>

`108005161` FreezeFrame, `108005155` Fx, `108005159` Fx, `108005153` FreezeFrame, `108005079` Fx

</details>

### Unyielding Conviction — upgradable skill

<img src="../img/skill/tex_icon_skill_108005_04_3.png" width="48" alt="">

id `10800522` · JP 不屈の信念 · internal 卡塔露_猛攻

[Starflash Switch] Triggers on leaving the field. Deals {0} of DEF as Earth DMG to enemies. If a shield from a Charged Attack, Perfect Guard, or Star Apex Ultimate is active, increases the active character's ATK by 20% of Katalua's DEF for 24s. The effect carries over when switching the active character.  [Counter Attack] Deals {1} of ATK as Fire DMG.  [Perfect Guard] Blocks the incoming enemy attack and counters for {2} of ATK as Fire DMG. Gains a shield equal to 200% of own base DEF for 24s. The shield carries over when switching the active character. This shield is the same type as Katalua's Charged Attack shield, and each can refresh the other.

*I won't back down!*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): On-field skill hit1*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 50% of current DEF[0] of self |
  | 2 | none | 55% of current DEF[0] of self |
  | 3 | none | 60% of current DEF[0] of self |
  | 4 | none | 65% of current DEF[0] of self |
  | 5 | none | 70% of current DEF[0] of self |
  | 6 | none | 75% of current DEF[0] of self |
  | 7 | none | 80% of current DEF[0] of self |
  | 8 | none | 85% of current DEF[0] of self |
  | 9 | none | 90% of current DEF[0] of self |
  | 10 | none | 95% of current DEF[0] of self |
  | 11 | none | current DEF[0] of self |
  | 12 | none | 105% of current DEF[0] of self |

  <details><summary>raw data</summary>

  element `108005086` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 23 `(self.DEF[0]*A)/10000`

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
  *Developer note (machine-translated): (Tuning 0-5 active) Add ATK based on DEF stat, inherited by main control*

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

  element `108005438` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **ATK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): (Tuning 0-5 active) Add ATK based on DEF stat*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20% of base DEF[4] of source |
  | 2 | -1 (as stored) | 20% of base DEF[4] of source |
  | 3 | -1 (as stored) | 20% of base DEF[4] of source |
  | 4 | -1 (as stored) | 20% of base DEF[4] of source |
  | 5 | -1 (as stored) | 20% of base DEF[4] of source |
  | 6 | -1 (as stored) | 20% of base DEF[4] of source |
  | 7 | -1 (as stored) | 20% of base DEF[4] of source |
  | 8 | -1 (as stored) | 20% of base DEF[4] of source |
  | 9 | -1 (as stored) | 20% of base DEF[4] of source |
  | 10 | -1 (as stored) | 20% of base DEF[4] of source |
  | 11 | -1 (as stored) | 20% of base DEF[4] of source |
  | 12 | -1 (as stored) | 20% of base DEF[4] of source |

  <details><summary>raw data</summary>

  element `108005150` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID ATK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2052 `(source.DEF[4]*A)/10000+H`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 6- Add ATK based on DEF stat (inherited by main control)*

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

  element `108005439` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **ATK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 6- Add ATK based on DEF stat*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 40% of base DEF[4] of source |
  | 2 | -1 (as stored) | 40% of base DEF[4] of source |
  | 3 | -1 (as stored) | 40% of base DEF[4] of source |
  | 4 | -1 (as stored) | 40% of base DEF[4] of source |
  | 5 | -1 (as stored) | 40% of base DEF[4] of source |
  | 6 | -1 (as stored) | 40% of base DEF[4] of source |
  | 7 | -1 (as stored) | 40% of base DEF[4] of source |
  | 8 | -1 (as stored) | 40% of base DEF[4] of source |
  | 9 | -1 (as stored) | 40% of base DEF[4] of source |
  | 10 | -1 (as stored) | 40% of base DEF[4] of source |
  | 11 | -1 (as stored) | 40% of base DEF[4] of source |
  | 12 | -1 (as stored) | 40% of base DEF[4] of source |

  <details><summary>raw data</summary>

  element `108005422` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID ATK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2052 `(source.DEF[4]*A)/10000+H`

  </details>

<details><summary>visual-only effects (1)</summary>

`108005133` Fx

</details>

### Vanguard's Oath — passive

<img src="../img/skill/tex_icon_skill_108005_05_3.png" width="48" alt="">

id `10800561` · JP 先陣の誓い · internal 星赐

When gaining a shield from own Charged Attack, Perfect Guard, or Star Apex Ultimate, reduces the party's Star Echo Skill Cooldowns by 1s (Cooldown: 10s).

*For your sake, I'll face whatever lies ahead.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive skill - When gaining a shield, reduce all-team skill CD by 1s*
  - condition 7 with param 108005428
  - then applies element `108005180`: **Sp** · re-apply: coexist (共存) — *Developer note (machine-translated): Reduce skill CD by 1s*

  duration: 1

  <details><summary>raw data</summary>

  element `108005179` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): Reduce skill CD by 1s*

  duration: 1 · cooldown change (SetCoolDown): none

  <details><summary>raw data</summary>

  element `108005180` (ConfigTSpElementParams) · combineType Coexist, combineNumber -1, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning trigger check 1 (for on-field skill)*
  - chance roll: formula 107215 `IF(source.HERO_GRADE<L,1,0)` → `IF(source.HERO_GRADE<6,1,0)`
  - condition 11 with param 8
  - chance roll: formula 107216 `IF(sourceplayer.ELEMENT_LAYERS[M]+sourceplayer.ELEMENT_LAYERS[N]+sourceplayer.ELEMENT_LAYERS[O]+sourceplayer.ELEMENT_LAYERS[P]>=1,1,0)` → `IF(sourceplayer.ELEMENT_LAYERS[108005151]+sourceplayer.ELEMENT_LAYERS[108005401]+sourceplayer.ELEMENT_LAYERS[108005160]+sourceplayer.ELEMENT_LAYERS[108005402]>=1,1,0)`
  - then applies element `108005440`: **Track Group Select** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Track group selection*

  duration: 1

  <details><summary>raw data</summary>

  element `108005441` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group selection*

  duration: 1

  <details><summary>raw data</summary>

  element `108005440` (ConfigTTrackGroupSelectElementParams) · combineType Cover, elementType TrackGroupSelectElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning trigger check 2 (for on-field skill)*
  - chance roll: formula 107214 `IF(source.HERO_GRADE>=L,1,0)` → `IF(source.HERO_GRADE>=6,1,0)`
  - condition 11 with param 8
  - chance roll: formula 107216 `IF(sourceplayer.ELEMENT_LAYERS[M]+sourceplayer.ELEMENT_LAYERS[N]+sourceplayer.ELEMENT_LAYERS[O]+sourceplayer.ELEMENT_LAYERS[P]>=1,1,0)` → `IF(sourceplayer.ELEMENT_LAYERS[108005151]+sourceplayer.ELEMENT_LAYERS[108005401]+sourceplayer.ELEMENT_LAYERS[108005160]+sourceplayer.ELEMENT_LAYERS[108005402]>=1,1,0)`
  - then applies element `108005442`: **Track Group Select** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Track group selection*

  duration: 1

  <details><summary>raw data</summary>

  element `108005443` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group selection*

  duration: 1

  <details><summary>raw data</summary>

  element `108005442` (ConfigTTrackGroupSelectElementParams) · combineType Cover, elementType TrackGroupSelectElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group selection (passive permanent)*

  duration: 1

  <details><summary>raw data</summary>

  element `108005444` (ConfigTTrackGroupSelectElementParams) · combineType Cover, elementType TrackGroupSelectElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_101003_00_3.png" width="48" alt="">

id `10800562` · JP パッシブスキル2 · internal 被动技能2

When gaining a shield from own Charged Attack, Perfect Guard, or Star Apex Ultimate, reduces the party's Star Echo Skill Cooldowns by 1s (Cooldown: 10s).
