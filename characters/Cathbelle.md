# Cathbelle

<img src="../img/char/112001.png" width="256" alt="Cathbelle">

JP キャスベル · id `112001` · element Lightning · rarity 4 · role Attacker, Break, Charged Attack

> To remove whatever stands in your way. That is my duty.

[← characters](README.md) · [index](../README.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Maid's Cleaning — upgradable skill

<img src="../img/skill/tex_icon_skill_112001_00_7.png" width="48" alt="">

id `11200101` · JP メイドの掃除 · internal 姬瑟贝露_普通攻击

[Normal Attack] Performs up to 5 consecutive hits, dealing up to {0} of ATK as Lightning DMG. Follow up from the 2nd or 3rd hit with Charged Attack Form 2, or from the 4th or 5th hit with Form 3.  [Charged Attack] When used on its own, cannot be charged and deals {1} of ATK as Lightning DMG to enemies. Using it during the 2nd through 5th hits of a Normal Attack triggers a Special Charged Attack. Form 2 follows the 2nd or 3rd hit. When charged and released, deals {2} of ATK as Lightning DMG. At full charge, can consume 1 Lightning Mark or 1 Dark Mark to deal EX DMG of that element 1 time. Also deals heavy damage to enemy Posture Gauge. For each 1 Mark consumed, applies 1 stack of "Press the Advantage". Each 1 stack increases non-EX DMG Taken by Broken targets by 10% (max 6 stacks). Lasts until the target recovers its Posture Gauge. Releasing early deals {3} of ATK as Lightning DMG. While charging, increases own Stagger RES by 1 level. On a fully charged hit, gains "Super Strength", increasing party Break Efficiency by 30% for 12s. Own Stagger RES also increases for 12s. Switching the active character does not interrupt this skill. Form 3 follows the 4th or 5th hit. When charged and released, deals {4} of ATK as Lightning DMG. Releasing early deals {5} of ATK as Lightning DMG. Can turn freely while charging and gains 1 level of Stagger RES. At full charge, can consume up to 2 Lightning Marks or up to 2 Dark Marks. Each 1 Mark deals EX DMG of that element 1 time and deals heavy damage to enemy Posture Gauge. For each 1 Mark consumed, applies 1 stack of "Press the Advantage". Each 1 stack increases non-EX DMG Taken by Broken targets by 10% (max 6 stacks). Lasts until the target recovers its Posture Gauge. On a fully charged hit, gains "Super Strength", increasing party Break Efficiency by 30% for 12s. Switching the active character does not interrupt this skill.  [Dash Attack] Deals {6} of ATK as Lightning DMG.  [Jump Attack] Deals {7} of ATK as Lightning DMG.

*A maid doesn't tolerate the sight of dirt...*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic ATK 1 \| 1st hit damage — Hit on left \| hit shake*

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

  element `112001000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (2)</summary>

`112001001` FreezeFrame, `112001002` Fx

</details>

### Maid's Greeting — upgradable skill

<img src="../img/skill/tex_icon_skill_112001_03_7.png" width="48" alt="">

id `11200112` · JP メイドの挨拶 · internal 姬瑟贝露_Skill3 技能

[Star Echo Skill] Charges forward, dealing {0} of ATK as Lightning DMG to enemies. On hit, gains 1 each of Lightning Mark and Dark Mark. Using a Charged Attack after a Star Echo Skill follows up with Charged Attack Form 2. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Lightning DMG to enemies.

*For rude guests, I reserve a special kind of courtesy.*

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill hit1~6 — Attack 1st hit*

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

  element `112001056` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Lightning element resonance — Self*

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

  element `250` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit DMG increase*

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

  element `253` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning element resonance Crit Rate increase*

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

  element `252` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dark attribute resonance — Self*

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

  element `450` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **None flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): All-attribute damage bonus*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 200 |
  | 2 | -1 (as stored) | 200 |
  | 3 | -1 (as stored) | 200 |
  | 4 | -1 (as stored) | 200 |
  | 5 | -1 (as stored) | 200 |
  | 6 | -1 (as stored) | 200 |
  | 7 | -1 (as stored) | 200 |
  | 8 | -1 (as stored) | 200 |
  | 9 | -1 (as stored) | 200 |
  | 10 | -1 (as stored) | 200 |
  | 11 | -1 (as stored) | 200 |
  | 12 | -1 (as stored) | 200 |

  <details><summary>raw data</summary>

  element `452` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill hit7 — Attack 1st hit*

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

  element `112001061` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill hit8~11 — Attack 1st hit*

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

  element `112001064` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (5)</summary>

`112001057` FreezeFrame, `112001058` Fx, `112001062` FreezeFrame, `112001063` Fx, `112001228` Fx

</details>

### Maid's Farewell — upgradable skill

<img src="../img/skill/tex_icon_skill_112001_01_7.png" width="48" alt="">

id `11200113` · JP メイドのお見送り · internal 姬瑟贝露_Skill1 必杀技

[Star Apex Ultimate] Deals {0} of ATK as Lightning DMG to enemies. Can consume up to 2 Lightning Marks or up to 2 Dark Marks. Each 1 Mark deals EX DMG of that element 1 time and heavy damage to enemy Posture Gauge. Each 1 Mark consumed applies 1 stack of "Press the Advantage". Each 1 stack increases non-EX DMG Taken by Broken targets by 10% (max 6 stacks). Lasts until the target recovers its Posture Gauge. Using a Charged Attack after the Star Apex Ultimate follows up with Charged Attack Form 3. If an enemy hit by the Star Apex Ultimate is Broken within 12s, increases party ATK by {1} for 15s.

*There is some risk, but I can promise swift and certain results.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic ATK 5 hit2/4 — Wind*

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

  element `112001241` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): When knocking an enemy into break state (trigger)*
  - then applies element `112001272`: **ATK +%** · re-apply: coexist (共存) — *Developer note (machine-translated): ATK boost*

  | Lv | duration |
  |---|---|
  | 1 | 12 s |
  | 2 | 12 s |
  | 3 | 12 s |
  | 4 | 12 s |
  | 5 | 12 s |
  | 6 | 12 s |
  | 7 | 12 s |
  | 8 | 12 s |
  | 9 | 12 s |
  | 10 | 12 s |
  | 11 | 12 s |
  | 12 | 12 s |

  <details><summary>raw data</summary>

  element `112001306` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): ATK boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 15% |
  | 2 | 15 s | 16.5% |
  | 3 | 15 s | 18% |
  | 4 | 15 s | 19.5% |
  | 5 | 15 s | 21% |
  | 6 | 15 s | 22.5% |
  | 7 | 15 s | 24% |
  | 8 | 15 s | 25.5% |
  | 9 | 15 s | 27% |
  | 10 | 15 s | 28.5% |
  | 11 | 15 s | 30% |
  | 12 | 15 s | 31.5% |

  <details><summary>raw data</summary>

  element `112001272` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Super armor BUFF — Super armor BUFF*

  | Lv | duration |
  |---|---|
  | 1 | 12 s |
  | 2 | 12 s |
  | 3 | 12 s |
  | 4 | 12 s |
  | 5 | 12 s |
  | 6 | 12 s |
  | 7 | 12 s |
  | 8 | 12 s |
  | 9 | 12 s |
  | 10 | 12 s |
  | 11 | 12 s |
  | 12 | 12 s |

  <details><summary>raw data</summary>

  element `112001255` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **InterruptionLevel flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Base stat change — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 99 |
  | 2 | -1 (as stored) | 99 |
  | 3 | -1 (as stored) | 99 |
  | 4 | -1 (as stored) | 99 |
  | 5 | -1 (as stored) | 99 |
  | 6 | -1 (as stored) | 99 |
  | 7 | -1 (as stored) | 99 |
  | 8 | -1 (as stored) | 99 |
  | 9 | -1 (as stored) | 99 |
  | 10 | -1 (as stored) | 99 |
  | 11 | -1 (as stored) | 99 |
  | 12 | -1 (as stored) | 99 |

  <details><summary>raw data</summary>

  element `112001257` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID InterruptionLevel, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Resonance Echo cost - Tuning 6 — Resonance Echo group consumption*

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

  element `112001284` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute change - Tuning 6 ultimate grants teamwide crit rate - crit rate — 8% for 24s*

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

  element `112001285` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attribute change - Tuning 6 ultimate grants teamwide crit - crit DMG — 16% for 24s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 1600 |
  | 2 | 24 s | 1600 |
  | 3 | 24 s | 1600 |
  | 4 | 24 s | 1600 |
  | 5 | 24 s | 1600 |
  | 6 | 24 s | 1600 |
  | 7 | 24 s | 1600 |
  | 8 | 24 s | 1600 |
  | 9 | 24 s | 1600 |
  | 10 | 24 s | 1600 |
  | 11 | 24 s | 1600 |
  | 12 | 24 s | 1600 |

  <details><summary>raw data</summary>

  element `112001286` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Resonance Echo consumption — Resonance Echo group consumption*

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

  element `112001260` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic ATK 5 \| hit6~10 — Lightning*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 245% of current ATK[0] of self |
  | 2 | none | 269.5% of current ATK[0] of self |
  | 3 | none | 294% of current ATK[0] of self |
  | 4 | none | 318.5% of current ATK[0] of self |
  | 5 | none | 343% of current ATK[0] of self |
  | 6 | none | 367.5% of current ATK[0] of self |
  | 7 | none | 392% of current ATK[0] of self |
  | 8 | none | 416.5% of current ATK[0] of self |
  | 9 | none | 441% of current ATK[0] of self |
  | 10 | none | 465.5% of current ATK[0] of self |
  | 11 | none | 490% of current ATK[0] of self |
  | 12 | none | 514.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `112001265` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#24500\|7#10000`

  Lv2: valueParam `1#26950\|7#10000`

  Lv3: valueParam `1#29400\|7#10000`

  Lv4: valueParam `1#31850\|7#10000`

  Lv5: valueParam `1#34300\|7#10000`

  Lv6: valueParam `1#36750\|7#10000`

  Lv7: valueParam `1#39200\|7#10000`

  Lv8: valueParam `1#41650\|7#10000`

  Lv9: valueParam `1#44100\|7#10000`

  Lv10: valueParam `1#46550\|7#10000`

  Lv11: valueParam `1#49000\|7#10000`

  Lv12: valueParam `1#51450\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic ATK 5 \| hit6~10 — Lightning*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 245% of current ATK[0] of self |
  | 2 | none | 269.5% of current ATK[0] of self |
  | 3 | none | 294% of current ATK[0] of self |
  | 4 | none | 318.5% of current ATK[0] of self |
  | 5 | none | 343% of current ATK[0] of self |
  | 6 | none | 367.5% of current ATK[0] of self |
  | 7 | none | 392% of current ATK[0] of self |
  | 8 | none | 416.5% of current ATK[0] of self |
  | 9 | none | 441% of current ATK[0] of self |
  | 10 | none | 465.5% of current ATK[0] of self |
  | 11 | none | 490% of current ATK[0] of self |
  | 12 | none | 514.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `112001261` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#24500\|7#10000`

  Lv2: valueParam `1#26950\|7#10000`

  Lv3: valueParam `1#29400\|7#10000`

  Lv4: valueParam `1#31850\|7#10000`

  Lv5: valueParam `1#34300\|7#10000`

  Lv6: valueParam `1#36750\|7#10000`

  Lv7: valueParam `1#39200\|7#10000`

  Lv8: valueParam `1#41650\|7#10000`

  Lv9: valueParam `1#44100\|7#10000`

  Lv10: valueParam `1#46550\|7#10000`

  Lv11: valueParam `1#49000\|7#10000`

  Lv12: valueParam `1#51450\|7#10000`

  </details>

- **WDM_PHYSICAL flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Attribute change - Tuning 4 target's break gauge absorption increased — Break gauge absorption +6%, stacks up to 3, lasts 24s*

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

  element `112001282` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID WDM_PHYSICAL, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic ATK 5 \| hit6~10 — Lightning*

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

  element `112001245` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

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

<details><summary>visual-only effects (4)</summary>

`112001242` Fx, `112001243` FreezeFrame, `112001244` Fx, `112001246` FreezeFrame

</details>

### Maid's Know-How — upgradable skill

<img src="../img/skill/tex_icon_skill_112001_04_7.png" width="48" alt="">

id `11200121` · JP メイドの心得 · internal 入场技

[Starflash Switch] Triggers on entering the field. Deals {0} of ATK as Lightning DMG to enemies. Hold the attack button to follow up with Charged Attack Form 2.  [Counter Attack] Deals {1} of ATK as Lightning DMG to enemies. Hold the attack button to follow up with Charged Attack Form 2, or press it within a short time to follow up with the 2nd Normal Attack hit.  [Perfect Parry] After a successful counter, deals {2} of ATK as Lightning DMG. Use a Charged Attack at this point to follow up with Form 3.

*A maid is always ready to answer when called.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Heavy attack hit2~4/6~8 — Unenhanced*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 22% of current ATK[0] of self |
  | 2 | none | 24.2% of current ATK[0] of self |
  | 3 | none | 26.4% of current ATK[0] of self |
  | 4 | none | 28.6% of current ATK[0] of self |
  | 5 | none | 30.8% of current ATK[0] of self |
  | 6 | none | 33% of current ATK[0] of self |
  | 7 | none | 35.2% of current ATK[0] of self |
  | 8 | none | 37.4% of current ATK[0] of self |
  | 9 | none | 39.6% of current ATK[0] of self |
  | 10 | none | 41.8% of current ATK[0] of self |
  | 11 | none | 44% of current ATK[0] of self |
  | 12 | none | 46.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `112001216` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2200\|7#10000`

  Lv2: valueParam `1#2420\|7#10000`

  Lv3: valueParam `1#2640\|7#10000`

  Lv4: valueParam `1#2860\|7#10000`

  Lv5: valueParam `1#3080\|7#10000`

  Lv6: valueParam `1#3300\|7#10000`

  Lv7: valueParam `1#3520\|7#10000`

  Lv8: valueParam `1#3740\|7#10000`

  Lv9: valueParam `1#3960\|7#10000`

  Lv10: valueParam `1#4180\|7#10000`

  Lv11: valueParam `1#4400\|7#10000`

  Lv12: valueParam `1#4620\|7#10000`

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
  *Developer note (machine-translated): Basic ATK 5 hit2/4 — Wind*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 22% of current ATK[0] of self |
  | 2 | none | 24.2% of current ATK[0] of self |
  | 3 | none | 26.4% of current ATK[0] of self |
  | 4 | none | 28.6% of current ATK[0] of self |
  | 5 | none | 30.8% of current ATK[0] of self |
  | 6 | none | 33% of current ATK[0] of self |
  | 7 | none | 35.2% of current ATK[0] of self |
  | 8 | none | 37.4% of current ATK[0] of self |
  | 9 | none | 39.6% of current ATK[0] of self |
  | 10 | none | 41.8% of current ATK[0] of self |
  | 11 | none | 44% of current ATK[0] of self |
  | 12 | none | 46.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `112001221` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2200\|7#10000`

  Lv2: valueParam `1#2420\|7#10000`

  Lv3: valueParam `1#2640\|7#10000`

  Lv4: valueParam `1#2860\|7#10000`

  Lv5: valueParam `1#3080\|7#10000`

  Lv6: valueParam `1#3300\|7#10000`

  Lv7: valueParam `1#3520\|7#10000`

  Lv8: valueParam `1#3740\|7#10000`

  Lv9: valueParam `1#3960\|7#10000`

  Lv10: valueParam `1#4180\|7#10000`

  Lv11: valueParam `1#4400\|7#10000`

  Lv12: valueParam `1#4620\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic ATK 5 \| hit6~10 — Lightning*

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

  element `112001266` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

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
  *Developer note (machine-translated): Basic ATK 5 \| hit6~10 — Lightning*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 22% of current ATK[0] of self |
  | 2 | none | 24.2% of current ATK[0] of self |
  | 3 | none | 26.4% of current ATK[0] of self |
  | 4 | none | 28.6% of current ATK[0] of self |
  | 5 | none | 30.8% of current ATK[0] of self |
  | 6 | none | 33% of current ATK[0] of self |
  | 7 | none | 35.2% of current ATK[0] of self |
  | 8 | none | 37.4% of current ATK[0] of self |
  | 9 | none | 39.6% of current ATK[0] of self |
  | 10 | none | 41.8% of current ATK[0] of self |
  | 11 | none | 44% of current ATK[0] of self |
  | 12 | none | 46.2% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `112001227` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2200\|7#10000`

  Lv2: valueParam `1#2420\|7#10000`

  Lv3: valueParam `1#2640\|7#10000`

  Lv4: valueParam `1#2860\|7#10000`

  Lv5: valueParam `1#3080\|7#10000`

  Lv6: valueParam `1#3300\|7#10000`

  Lv7: valueParam `1#3520\|7#10000`

  Lv8: valueParam `1#3740\|7#10000`

  Lv9: valueParam `1#3960\|7#10000`

  Lv10: valueParam `1#4180\|7#10000`

  Lv11: valueParam `1#4400\|7#10000`

  Lv12: valueParam `1#4620\|7#10000`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Attribute change - String 1 entry skill break efficiency — Break efficiency increased by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 2000 |
  | 2 | 15 s | 2000 |
  | 3 | 15 s | 2000 |
  | 4 | 15 s | 2000 |
  | 5 | 15 s | 2000 |
  | 6 | 15 s | 2000 |
  | 7 | 15 s | 2000 |
  | 8 | 15 s | 2000 |
  | 9 | 15 s | 2000 |
  | 10 | 15 s | 2000 |
  | 11 | 15 s | 2000 |
  | 12 | 15 s | 2000 |

  <details><summary>raw data</summary>

  element `112001279` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

<details><summary>visual-only effects (5)</summary>

`112001218` Fx, `112001222` Fx, `112001223` FreezeFrame, `112001225` Fx, `112001226` FreezeFrame

</details>

### Maid's Way — passive

<img src="../img/skill/tex_icon_skill_112001_05_7.png" width="48" alt="">

id `11200161` · JP メイドの流儀 · internal 星赐

When Charged Attack Form 2 or Form 3 hits an enemy, reduces Star Echo Skill cooldown by 3s.

*A maid must know exactly what you want and how to get straight to it...*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive 1 attack buff marker — Heavy attack final hit detection*

  duration: 1

  <details><summary>raw data</summary>

  element `112001132` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Orbit group selection - String 0 add element — Skill activation 10 orbit group*

  duration: 1

  <details><summary>raw data</summary>

  element `112001280` (ConfigTTrackGroupSelectElementParams) · combineType Cover, combineNumber 1, elementType TrackGroupSelectElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_101003_00_7.png" width="48" alt="">

id `11200162` · JP パッシブスキル2 · internal 星赐

When Charged Attack Form 2 or Form 3 hits an enemy, reduces Star Echo Skill cooldown by 3s.
