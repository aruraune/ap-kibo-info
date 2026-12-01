# Lan Xiangzi

<img src="../img/char/101014.png" width="256" alt="Lan Xiangzi">

JP 蘭香子 · id `101014` · element Ice · rarity 4 · role Assassin, Consume Mark, Charged Attack

> I-I-I'm Lan Xiangzi. I know a little about using talismans... Enough to give someone a fright, at least...!  Um, I-I... I'll m-make myself useful to you. I promise! So please, please, whatever you do... don't forget me! I'm begging you...

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Big Chalky & Inky](../kibo/Big_Chalky__Inky.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Soul Annihilation — upgradable skill

<img src="../img/skill/tex_icon_skill_101014_00_5.png" width="48" alt="">

id `10101401` · JP 湮魂 · internal 兰香子_普通攻击

[Normal Attack] Performs a combo of up to 4 hits, dealing up to {0} of ATK as Ice DMG to enemies.  [Charged Attack] Summons shadows of the spirit and soul to attack enemies, dealing {1} Ice DMG.  [Dash Attack] Deals {2} of ATK as Ice DMG.  [Jump Attack] Deals {3} of ATK as Ice DMG.

*She'll make the most of this second chance.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Lanxiangzi normal attack 1 hit1 [Final] — Final*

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

  element `101014000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (1)</summary>

`101014001` Fx

</details>

### Spectral Frost Coffin — upgradable skill

<img src="../img/skill/tex_icon_skill_101014_03_5.png" width="48" alt="">

id `10101412` · JP 幽寒柩 · internal 兰香子_Skill3技能

[Star Echo Skill] Summons a Wooden Coffin in Base Form, dealing {0} of ATK as Ice DMG to enemies. Gains 1 Ice Mark on activation. The coffin lasts 18s and attacks nearby enemies every 3s. Using the 4th Normal Attack hit, a Starflash Switch, or a Star Echo Skill upgrades the coffin by 1 stage. Using a Star Apex Ultimate upgrades it by 2 stages. Wooden Coffin: Base Form. Every 3s, summons 3 shadows of the soul and deals {1} of ATK as Dark DMG to nearby enemies. Wooden Coffin: Form 2. Every 3s, summons 6 shadows of the soul and deals {2} of ATK as Dark DMG to nearby enemies. Wooden Coffin: Form 3. Every 3s, summons 3 shadows of the spirit and deals {3} of ATK as Dark DMG. Also releases a shockwave that deals {4} of ATK as Ice DMG to enemies, gaining 1 Ice Mark after every 2 shockwaves. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {5} of ATK as Ice DMG.

*You call it "Dragon Plays with Pearl", but it doesn't work without both the dragon and the "pearl", does it?*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate coffin buff removal*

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

  element `101014088` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Coffin ultimate summon marker*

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

  element `101014087` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ice attribute resonance — Self*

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

  element `350` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **PERPIERCING flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ice attribute resonance physical defense percentage penetration*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 30 |
  | 2 | -1 (as stored) | 30 |
  | 3 | -1 (as stored) | 30 |
  | 4 | -1 (as stored) | 30 |
  | 5 | -1 (as stored) | 30 |
  | 6 | -1 (as stored) | 30 |
  | 7 | -1 (as stored) | 30 |
  | 8 | -1 (as stored) | 30 |
  | 9 | -1 (as stored) | 30 |
  | 10 | -1 (as stored) | 30 |
  | 11 | -1 (as stored) | 30 |
  | 12 | -1 (as stored) | 30 |

  <details><summary>raw data</summary>

  element `352` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lanxiangzi coffin: whole team overlimit crit rate 15%*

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

  element `101014139` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 2: whole team overlimit crit rate 15% 24s*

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

  element `101014140` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lanxiangzi Lv3: 2 rounds of attacks, add 1 ice mark*
  - condition 13 with param 480141032
  - then applies element `350`: **Stack** · re-apply: stack (叠加) — *Developer note (machine-translated): Ice attribute resonance — Self*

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

  element `480141033` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **None flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Upgrade coffin Tuning 0: whole team all attributes increased by x%, 3 stacks*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 2 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 3 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 4 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 5 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 6 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 7 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 8 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 9 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 10 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 11 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 12 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |

  <details><summary>raw data</summary>

  element `101014153` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv2: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv3: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv4: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv5: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv6: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv7: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv8: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv9: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv10: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv11: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv12: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  </details>

- **None flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Upgrade coffin Tuning 6: whole team all attributes xx% 3 stacks*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 2 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 3 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 4 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 5 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 6 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 7 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 8 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 9 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 10 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 11 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 12 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |

  <details><summary>raw data</summary>

  element `101014154` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv2: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv3: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv4: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv5: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv6: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv7: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv8: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv9: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv10: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv11: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv12: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  </details>

### Deep Cavern Orchid — upgradable skill

<img src="../img/skill/tex_icon_skill_101014_01_5.png" width="48" alt="">

id `10101413` · JP 深窟の幽蘭 · internal 兰香子_Skill1 必杀技

[Star Apex Ultimate] Deals {0} of ATK as Dark DMG to enemies. After using a Star Apex Ultimate, upgrades the Wooden Coffin by 2 stages and deals {1} of ATK as Ice DMG. If a Wooden Coffin already exists, upgrades it by 2 stages. After using a Star Apex Ultimate, gains 2 Dark Marks and increases party DMG Dealt by {2} for 24s.

*Every meal is a chance to train. There's a secret to master in every recipe and every kung fu stance.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff - Ultimate: whole team damage increased 15%, lasts 24s — Lanxiangzi ultimate*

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

  element `101014123` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Whole team damage increased 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1500 |
  | 2 | -1 (as stored) | 1650 |
  | 3 | -1 (as stored) | 1800 |
  | 4 | -1 (as stored) | 1950 |
  | 5 | -1 (as stored) | 2100 |
  | 6 | -1 (as stored) | 2250 |
  | 7 | -1 (as stored) | 2400 |
  | 8 | -1 (as stored) | 2550 |
  | 9 | -1 (as stored) | 2700 |
  | 10 | -1 (as stored) | 2850 |
  | 11 | -1 (as stored) | 3000 |
  | 12 | -1 (as stored) | 3150 |

  <details><summary>raw data</summary>

  element `101014142` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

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
  *Developer note (machine-translated): Coffin ultimate summon marker*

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

  element `101014087` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Lanxiangzi ultimate hit1~9 [Final] — Mid hit*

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

  element `101014037` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Lanxiangzi ultimate hit10 [Final] — Mid hit*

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

  element `101014039` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Lanxiangzi ultimate hit11~13 [Final] — Mid hit*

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

  element `101014042` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lanxiangzi coffin: whole team overlimit crit rate 15%*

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

  element `101014139` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 2: whole team overlimit crit rate 15% 24s*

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

  element `101014140` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lanxiangzi Lv3: 2 rounds of attacks, add 1 ice mark*
  - condition 13 with param 480141032
  - then applies element `350`: **Stack** · re-apply: stack (叠加) — *Developer note (machine-translated): Ice attribute resonance — Self*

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

  element `480141033` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ice attribute resonance — Self*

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

  element `350` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **PERPIERCING flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ice attribute resonance physical defense percentage penetration*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 30 |
  | 2 | -1 (as stored) | 30 |
  | 3 | -1 (as stored) | 30 |
  | 4 | -1 (as stored) | 30 |
  | 5 | -1 (as stored) | 30 |
  | 6 | -1 (as stored) | 30 |
  | 7 | -1 (as stored) | 30 |
  | 8 | -1 (as stored) | 30 |
  | 9 | -1 (as stored) | 30 |
  | 10 | -1 (as stored) | 30 |
  | 11 | -1 (as stored) | 30 |
  | 12 | -1 (as stored) | 30 |

  <details><summary>raw data</summary>

  element `352` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **None flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Upgrade coffin Tuning 0: whole team all attributes increased by x%, 3 stacks*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 2 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 3 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 4 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 5 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 6 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 7 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 8 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 9 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 10 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 11 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |
  | 12 | 24 s | min(1000, 500 + 41.67% of base MASTERY[4] of source) |

  <details><summary>raw data</summary>

  element `101014153` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv2: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv3: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv4: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv5: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv6: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv7: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv8: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv9: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv10: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv11: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  Lv12: valueParam `1#4167\|2#1000\|7#10000\|8#500`

  </details>

- **None flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Upgrade coffin Tuning 6: whole team all attributes xx% 3 stacks*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 2 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 3 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 4 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 5 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 6 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 7 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 8 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 9 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 10 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 11 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |
  | 12 | 24 s | min(2000, 1500 + 41.67% of base MASTERY[4] of source) |

  <details><summary>raw data</summary>

  element `101014154` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv2: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv3: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv4: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv5: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv6: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv7: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv8: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv9: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv10: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv11: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  Lv12: valueParam `1#4167\|2#2000\|7#10000\|8#1500`

  </details>

<details><summary>visual-only effects (2)</summary>

`101014109` Fx, `101014034` Fx

</details>

### Shadow Ward Charm — upgradable skill

<img src="../img/skill/tex_icon_skill_101014_04_5.png" width="48" alt="">

id `10101422` · JP 護影の札 · internal 兰香子_Skill4留场

[Starflash Switch] Triggers when leaving the field. Summons a spirit shadow that deals {0} of ATK as Ice DMG to enemies and inflicts "Freeze" for 1s, preventing them from acting. Gains 1 Ice Mark.  [Counter Attack] Deals {1} of ATK as Ice DMG.  [Perfect Guard] Blocks the incoming attack and counters, dealing {2} of ATK as Ice DMG.

*"You have a problem with this master?! Then come at me!"*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Coffin enhancement buff 1 stack*

  | Lv | duration |
  |---|---|
  | 1 | 21 s |
  | 2 | 21 s |
  | 3 | 21 s |
  | 4 | 21 s |
  | 5 | 21 s |
  | 6 | 21 s |
  | 7 | 21 s |
  | 8 | 21 s |
  | 9 | 21 s |
  | 10 | 21 s |
  | 11 | 21 s |
  | 12 | 21 s |

  <details><summary>raw data</summary>

  element `101014086` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 3, frequency 9999, elementType BuffElement

  </details>

- **Damage** · re-apply: block (阻挡)
  *Developer note (machine-translated): Lanxiangzi on-field hit1 [Final] — Piercing bullet takes effect on multiple targets*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 81% of current ATK[0] of self |
  | 2 | none | 89.1% of current ATK[0] of self |
  | 3 | none | 97.2% of current ATK[0] of self |
  | 4 | none | 105.3% of current ATK[0] of self |
  | 5 | none | 113.4% of current ATK[0] of self |
  | 6 | none | 121.5% of current ATK[0] of self |
  | 7 | none | 129.6% of current ATK[0] of self |
  | 8 | none | 137.7% of current ATK[0] of self |
  | 9 | none | 145.8% of current ATK[0] of self |
  | 10 | none | 153.9% of current ATK[0] of self |
  | 11 | none | 162% of current ATK[0] of self |
  | 12 | none | 170.1% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101014097` (ConfigTDamageElementParams) · maxCount -1, combineType Block, combineNumber 1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8100\|7#10000`

  Lv2: valueParam `1#8910\|7#10000`

  Lv3: valueParam `1#9720\|7#10000`

  Lv4: valueParam `1#10530\|7#10000`

  Lv5: valueParam `1#11340\|7#10000`

  Lv6: valueParam `1#12150\|7#10000`

  Lv7: valueParam `1#12960\|7#10000`

  Lv8: valueParam `1#13770\|7#10000`

  Lv9: valueParam `1#14580\|7#10000`

  Lv10: valueParam `1#15390\|7#10000`

  Lv11: valueParam `1#16200\|7#10000`

  Lv12: valueParam `1#17010\|7#10000`

  </details>

- **Control** · re-apply: block (阻挡)
  *Developer note (machine-translated): On-field skill freeze control*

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

  element `101014095` (ConfigTControlElementParams) · maxCount -1, combineType Block, combineNumber 1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ice attribute resonance — Self*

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

  element `350` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **PERPIERCING flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ice attribute resonance physical defense percentage penetration*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 30 |
  | 2 | -1 (as stored) | 30 |
  | 3 | -1 (as stored) | 30 |
  | 4 | -1 (as stored) | 30 |
  | 5 | -1 (as stored) | 30 |
  | 6 | -1 (as stored) | 30 |
  | 7 | -1 (as stored) | 30 |
  | 8 | -1 (as stored) | 30 |
  | 9 | -1 (as stored) | 30 |
  | 10 | -1 (as stored) | 30 |
  | 11 | -1 (as stored) | 30 |
  | 12 | -1 (as stored) | 30 |

  <details><summary>raw data</summary>

  element `352` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 6: big ghost defense break trigger heavy attack*
  - condition 13 with param 101014084
  - condition 13 with param 101014097
  - then applies element `480141022`: **DEF +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Physical defense reduced 4% — Lasts 24s*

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

  element `480141021` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **DEF +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Physical defense reduced 4% — Lasts 24s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | -4% |
  | 2 | 24 s | -4% |
  | 3 | 24 s | -4% |
  | 4 | 24 s | -4% |
  | 5 | 24 s | -4% |
  | 6 | 24 s | -4% |
  | 7 | 24 s | -4% |
  | 8 | 24 s | -4% |
  | 9 | 24 s | -4% |
  | 10 | 24 s | -4% |
  | 11 | 24 s | -4% |
  | 12 | 24 s | -4% |

  <details><summary>raw data</summary>

  element `480141022` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`101004024` Fx

</details>

### Take Heart — passive

<img src="../img/skill/tex_icon_skill_101014_05_5.png" width="48" alt="">

id `10101461` · JP 勇気を出す · internal 星赐

Each time the Wooden Coffin is summoned or upgraded, increases the party's All Elemental DMG by 5%. The increase rises by 1% per 240 of Lan Xiangzi's base EX Power, up to 10% (max 3 stacks, lasts 24s).

*I-I'll protect you all, too!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 6: big ghost defense break trigger heavy attack*
  - condition 13 with param 101014084
  - condition 13 with param 101014097
  - then applies element `480141022`: **DEF +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Physical defense reduced 4% — Lasts 24s*

  duration: 1

  <details><summary>raw data</summary>

  element `480141021` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **DEF +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Physical defense reduced 4% — Lasts 24s*

  duration: 1 · amount: 24 s

  <details><summary>raw data</summary>

  element `480141022` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 3, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lanxiangzi: orbit group selects Tuning 0 — After casting skill, enhanced normal attack is enabled*

  duration: 1

  <details><summary>raw data</summary>

  element `101014135` (ConfigTTrackGroupSelectElementParams) · maxCount 1, combineType Cover, combineNumber 1, elementType TrackGroupSelectElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 6: big ghost defense break trigger*
  - condition 13 with param 480141015
  - then applies element `480141022`: **DEF +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Physical defense reduced 4% — Lasts 24s*

  duration: 1

  <details><summary>raw data</summary>

  element `480141030` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lanxiangzi Lv3: 2 rounds of attacks, add 1 ice mark*
  - condition 13 with param 480141032
  - then applies element `350`: **Stack** · re-apply: stack (叠加) — *Developer note (machine-translated): Ice attribute resonance — Self*

  duration: 1

  <details><summary>raw data</summary>

  element `480141033` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ice attribute resonance — Self*

  duration: 1

  <details><summary>raw data</summary>

  element `350` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **PERPIERCING flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ice attribute resonance physical defense percentage penetration*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `352` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_101003_00_5.png" width="48" alt="">

id `10101462` · JP パッシブスキル2 · internal 被动技能2

Each time the Wooden Coffin is summoned or upgraded, increases the party's All Elemental DMG by 5%. The increase rises by 1% per 240 of Lan Xiangzi's base EX Power, up to 10% (max 3 stacks, lasts 24s).

*Even a coffin can keep people safe!*
