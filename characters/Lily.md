# Lily

<img src="../img/char/102001.png" width="256" alt="Lily">

JP リリィ · id `102001` · element Wind · rarity 3 · role Tank, Apply Mark

> I'm Lily, an apprentice knight! I've still got a lot to learn, but would you mind if I came along?

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Heidi](../kibo/Heidi.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Royal Spear Arts — upgradable skill

<img src="../img/skill/tex_icon_skill_102001_00_2.png" width="48" alt="">

id `10200101` · JP 皇家の槍術 · internal 莉莉 - 普通攻击

[Normal Attack] Performs a combo of up to 5 hits, dealing up to {0} of ATK as Wind DMG to enemies.  [Charged Attack] Deals {1} of ATK as Wind DMG.  [Dash Attack] Deals {2} of ATK as Wind DMG.  [Jump Attack] Deals {3} of ATK as Wind DMG.

*Spear and shield work in harmony. A true knight masters both.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 1\|none\|left — Hit on left \| hit shake*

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

  element `102001149` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 1\|none\|left — Hit on left \| hit shake*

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

  element `102001002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (2)</summary>

`102001003` Fx, `102001095` FreezeFrame

</details>

### Indomitable Heart — upgradable skill

<img src="../img/skill/tex_icon_skill_102001_03_2.png" width="48" alt="">

id `10200112` · JP 不屈の心 · internal 莉莉 - 技能

[Star Echo Skill] Deals {0} of ATK as Wind DMG to enemies and gains 1 Wind Mark. After using a Star Echo Skill, gains "Willpower" for 24s. "Willpower" carries over when switching the active character. When the Star Echo Skill hits an enemy, increases party Wind DMG by 20% for 24s. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Wind DMG.

*Courage means charging the enemy and getting back up every time you're knocked down.*

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): GPbuff (adds different buffs based on different Tunings)*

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

  element `102001422` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Heavy attack - 2nd hit effect — 2nd hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 30% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 25% of current ATK[0] of self if True |
  | 2 | none | 38.5% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 33% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 27.5% of current ATK[0] of self if True |
  | 3 | none | 42% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 36% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 30% of current ATK[0] of self if True |
  | 4 | none | 45.5% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 39% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 32.5% of current ATK[0] of self if True |
  | 5 | none | 49% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 42% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 35% of current ATK[0] of self if True |
  | 6 | none | 52.5% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 45% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 37.5% of current ATK[0] of self if True |
  | 7 | none | 56% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 48% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 40% of current ATK[0] of self if True |
  | 8 | none | 59.5% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 51% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 42.5% of current ATK[0] of self if True |
  | 9 | none | 63% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 54% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 45% of current ATK[0] of self if True |
  | 10 | none | 66.5% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 57% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 47.5% of current ATK[0] of self if True |
  | 11 | none | 70% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 60% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 50% of current ATK[0] of self if True |
  | 12 | none | 73.5% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 63% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 52.5% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `102001043` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2500\|7#10000\|19#2000\|21#2000`

  Lv2: valueParam `1#2750\|7#10000\|19#2000\|21#2000`

  Lv3: valueParam `1#3000\|7#10000\|19#2000\|21#2000`

  Lv4: valueParam `1#3250\|7#10000\|19#2000\|21#2000`

  Lv5: valueParam `1#3500\|7#10000\|19#2000\|21#2000`

  Lv6: valueParam `1#3750\|7#10000\|19#2000\|21#2000`

  Lv7: valueParam `1#4000\|7#10000\|19#2000\|21#2000`

  Lv8: valueParam `1#4250\|7#10000\|19#2000\|21#2000`

  Lv9: valueParam `1#4500\|7#10000\|19#2000\|21#2000`

  Lv10: valueParam `1#4750\|7#10000\|19#2000\|21#2000`

  Lv11: valueParam `1#5000\|7#10000\|19#2000\|21#2000`

  Lv12: valueParam `1#5250\|7#10000\|19#2000\|21#2000`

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

- **WIND_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lili skill — whole team wind attribute damage increased*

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

  element `102001429` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Heavy attack - 2nd hit effect — 2nd hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 140% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 120% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / current ATK[0] of self if True |
  | 2 | none | 154% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 132% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 110% of current ATK[0] of self if True |
  | 3 | none | 168% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 144% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 120% of current ATK[0] of self if True |
  | 4 | none | 182% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 156% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 130% of current ATK[0] of self if True |
  | 5 | none | 196% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 168% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 140% of current ATK[0] of self if True |
  | 6 | none | 210% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 180% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 150% of current ATK[0] of self if True |
  | 7 | none | 224% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 192% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 160% of current ATK[0] of self if True |
  | 8 | none | 238% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 204% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 170% of current ATK[0] of self if True |
  | 9 | none | 252% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 216% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 180% of current ATK[0] of self if True |
  | 10 | none | 266% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 228% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 190% of current ATK[0] of self if True |
  | 11 | none | 280% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 240% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 200% of current ATK[0] of self if True |
  | 12 | none | 294% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) & (source__HERO_GRADE__x >= 6) / 252% of current ATK[0] of self if (source__HERO_GRADE__x >= 4) \| (source__HERO_GRADE__x >= 6) / 210% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `102001115` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#10000\|7#10000\|19#2000\|21#2000`

  Lv2: valueParam `1#11000\|7#10000\|19#2000\|21#2000`

  Lv3: valueParam `1#12000\|7#10000\|19#2000\|21#2000`

  Lv4: valueParam `1#13000\|7#10000\|19#2000\|21#2000`

  Lv5: valueParam `1#14000\|7#10000\|19#2000\|21#2000`

  Lv6: valueParam `1#15000\|7#10000\|19#2000\|21#2000`

  Lv7: valueParam `1#16000\|7#10000\|19#2000\|21#2000`

  Lv8: valueParam `1#17000\|7#10000\|19#2000\|21#2000`

  Lv9: valueParam `1#18000\|7#10000\|19#2000\|21#2000`

  Lv10: valueParam `1#19000\|7#10000\|19#2000\|21#2000`

  Lv11: valueParam `1#20000\|7#10000\|19#2000\|21#2000`

  Lv12: valueParam `1#21000\|7#10000\|19#2000\|21#2000`

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): Base trigger — 10% chance to trigger after a normal attack hits*
  - then applies element `102001089`: **InterruptionLevel flat +** · re-apply: coexist (共存) — *Developer note (machine-translated): Base stat change — Attribute change base*
  - then applies element `199001234`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Immune to damage*
  - then applies element `199001259`: **Immune** · re-apply: coexist (共存) — *Developer note (machine-translated): Immune to monster freeze frames*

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

  element `102001083` (ConfigTTriggerElementParams) · combineType Coexist, combineNumber -1, elementType TriggerElement

  </details>

- **InterruptionLevel flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Base stat change — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 0.5 s | 50 |
  | 2 | 0.5 s | 50 |
  | 3 | 0.5 s | 50 |
  | 4 | 0.5 s | 50 |
  | 5 | 0.5 s | 50 |
  | 6 | 0.5 s | 50 |
  | 7 | 0.5 s | 50 |
  | 8 | 0.5 s | 50 |
  | 9 | 0.5 s | 50 |
  | 10 | 0.5 s | 50 |
  | 11 | 0.5 s | 50 |
  | 12 | 0.5 s | 50 |

  <details><summary>raw data</summary>

  element `102001089` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID InterruptionLevel, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Immune to damage*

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

  element `199001234` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Immune to monster freeze frames*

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

  element `199001259` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

<details><summary>visual-only effects (2)</summary>

`102001045` Fx, `102001044` FreezeFrame

</details>

### Last Stand Rampart — upgradable skill

<img src="../img/skill/tex_icon_skill_102001_01_2.png" width="48" alt="">

id `10200113` · JP 絶境の高壁 · internal 莉莉 - 大招

[Star Apex Ultimate] Hits enemies repeatedly, dealing {0} of ATK as Wind DMG. On hit, gains up to 3 Wind Marks. After using a Star Apex Ultimate, gains "Willpower" for 24s. "Willpower" carries over when switching the active character.

*When pressed to the brink, a knight becomes a towering wall.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate - Combo — Damage base*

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

  element `102001126` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Ultimate - Combo — Damage base*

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

  element `102001123` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate - Combo — Damage base*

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

  element `102001059` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Layer Control** · re-apply: coexist (共存)
  *Developer note (machine-translated): Inject multiple layers of elements at once — Inject multiple layers of elements at once*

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

  element `102001134` (ConfigTLayerControlElementParams) · combineType Coexist, combineNumber -1, elementType LayerControlElement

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): GPbuff (adds different buffs based on different Tunings)*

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

  element `102001422` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

<details><summary>visual-only effects (5)</summary>

`102001060` Fx, `102001061` FreezeFrame, `102001125` FreezeFrame, `102001139` Fx, `102001064` FreezeFrame

</details>

### Knight's Blessing — upgradable skill

<img src="../img/skill/tex_icon_skill_102001_04_2.png" width="48" alt="">

id `10200122` · JP 騎士の加護 · internal 追加

[Starflash Switch] Triggers on leaving the field. Grants "Guard" to the party for 6s, reducing the next DMG taken by {0}.  [Counter Attack] Deals {1} of ATK as Wind DMG.  [Perfect Guard] Can guard against this attack and counter, dealing {2} of ATK as Wind DMG on hit.

*Anyone who stands beside a knight will always have someone at their back.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 2 - Increase all-team Wind damage by 15%*

  duration: 1

  <details><summary>raw data</summary>

  element `102001405` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **WIND_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning 2 - Increase all-team Wind damage by 15% (effect)*

  duration: 1 · amount: 15 s

  <details><summary>raw data</summary>

  element `102001404` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

### Precision Hit — passive

<img src="../img/skill/tex_icon_skill_102001_05_2.png" width="48" alt="">

id `10200161` · JP 精密命中 · internal 星赐

While "Willpower" is active, automatically triggers a Perfect Guard or Perfect Parry when hit by an enemy attack. Gains 2 Wind Marks and increases the active character's Stagger RES for 7s. Then removes "Willpower".

*Behold a knight's unyielding resolve!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive buff marker 1 — Passive buff marker 1*

  duration: 1

  <details><summary>raw data</summary>

  element `102001141` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_102001_06_2.png" width="48" alt="">

id `10200162` · JP パッシブスキル2 · internal 被动技能2

While "Willpower" is active, automatically triggers a Perfect Guard or Perfect Parry when hit by an enemy attack. Gains 2 Wind Marks and increases the active character's Stagger RES for 7s. Then removes "Willpower".
