# Metsa

<img src="../img/char/107002.png" width="256" alt="Metsa">

JP メーツァ · id `107002` · element Wood Attribute · rarity 4 · role Debuff, Healer

> The veins of the leaves foretold that you and I would meet. I'm Metsa, guardian of a little patch of land. It'll be a long journey, but I hope we can walk together all the way to its end, where the flowers bloom in profusion.

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Reidos](../kibo/Reidos.md) · Bond Kibo: [Reidos](../kibo/Reidos.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Wind's Whisper — upgradable skill

<img src="../img/skill/tex_icon_skill_107002_00_4.png" width="48" alt="">

id `10700201` · JP 風の囁き · internal 米砂_普通攻击

[Normal Attack] Performs up to 4 consecutive hits, dealing up to {0} of ATK as Wood DMG to enemies. Floats after the 1st hit and can move while airborne. When the 3rd hit lands, creates a "Butterfly Seed" at the enemy's location. Up to 6 can exist at once. Picking one up heals the party for 3% of Metsa's Max HP (lasts 15s). The 4th hit inflicts "Thorns", reducing enemy DEF by {1} for 24s.  [Charged Attack] Deals {2} of ATK as Wood DMG. Pulls enemies and creations toward Metsa. Inflicts "Thorns" on enemies hit.  [Dash Attack] Deals {3} of ATK as Wood DMG to enemies.  [Jump Attack] Deals {4} of ATK as Wood DMG to enemies.

*Falling leaves fill the forest with quiet whispers.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic attack 1 — Bullet*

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

  element `107002137` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

### Darting Young Leaves — upgradable skill

<img src="../img/skill/tex_icon_skill_107002_03_4.png" width="48" alt="">

id `10700212` · JP 疾る若葉 · internal 米砂_花之刺

[Star Echo Skill] Floats in the air and can move while airborne. Deals {0} of ATK as Wood DMG to enemies and gains 1 Wind Mark. On hit, creates 4 "Spiritwood Seed" pickups at the enemy's location. Up to 6 can exist at once. Picking one up restores 1 Star Apex Charge to the party. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Wood DMG to enemies.

*The wind sings, and the earth turns green.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic attack 3 hit1~4*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 22% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 20% of current ATK[0] of self if True |
  | 2 | none | 24.2% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 22% of current ATK[0] of self if True |
  | 3 | none | 26.4% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 24% of current ATK[0] of self if True |
  | 4 | none | 28.6% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 26% of current ATK[0] of self if True |
  | 5 | none | 30.8% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 28% of current ATK[0] of self if True |
  | 6 | none | 33% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 30% of current ATK[0] of self if True |
  | 7 | none | 35.2% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 32% of current ATK[0] of self if True |
  | 8 | none | 37.4% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 34% of current ATK[0] of self if True |
  | 9 | none | 39.6% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 36% of current ATK[0] of self if True |
  | 10 | none | 41.8% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 38% of current ATK[0] of self if True |
  | 11 | none | 44% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 40% of current ATK[0] of self if True |
  | 12 | none | 46.2% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 42% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `107002253` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2000\|7#10000\|19#1000`

  Lv2: valueParam `1#2200\|7#10000\|19#1000`

  Lv3: valueParam `1#2400\|7#10000\|19#1000`

  Lv4: valueParam `1#2600\|7#10000\|19#1000`

  Lv5: valueParam `1#2800\|7#10000\|19#1000`

  Lv6: valueParam `1#3000\|7#10000\|19#1000`

  Lv7: valueParam `1#3200\|7#10000\|19#1000`

  Lv8: valueParam `1#3400\|7#10000\|19#1000`

  Lv9: valueParam `1#3600\|7#10000\|19#1000`

  Lv10: valueParam `1#3800\|7#10000\|19#1000`

  Lv11: valueParam `1#4000\|7#10000\|19#1000`

  Lv12: valueParam `1#4200\|7#10000\|19#1000`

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

- **Summon** · re-apply: coexist (共存)
  *Developer note (machine-translated): Summon — SP residue*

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

  element `107002214` (ConfigTSummonElementParams) · combineType Coexist, combineNumber -1, elementType SummonElement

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
  *Developer note (machine-translated): Basic attack 1 — Bullet*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 22% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 20% of current ATK[0] of self if True |
  | 2 | none | 24.2% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 22% of current ATK[0] of self if True |
  | 3 | none | 26.4% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 24% of current ATK[0] of self if True |
  | 4 | none | 28.6% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 26% of current ATK[0] of self if True |
  | 5 | none | 30.8% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 28% of current ATK[0] of self if True |
  | 6 | none | 33% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 30% of current ATK[0] of self if True |
  | 7 | none | 35.2% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 32% of current ATK[0] of self if True |
  | 8 | none | 37.4% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 34% of current ATK[0] of self if True |
  | 9 | none | 39.6% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 36% of current ATK[0] of self if True |
  | 10 | none | 41.8% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 38% of current ATK[0] of self if True |
  | 11 | none | 44% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 40% of current ATK[0] of self if True |
  | 12 | none | 46.2% of current ATK[0] of self if source__HERO_GRADE__x >= 4 / 42% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `107002252` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2000\|7#10000\|19#1000`

  Lv2: valueParam `1#2200\|7#10000\|19#1000`

  Lv3: valueParam `1#2400\|7#10000\|19#1000`

  Lv4: valueParam `1#2600\|7#10000\|19#1000`

  Lv5: valueParam `1#2800\|7#10000\|19#1000`

  Lv6: valueParam `1#3000\|7#10000\|19#1000`

  Lv7: valueParam `1#3200\|7#10000\|19#1000`

  Lv8: valueParam `1#3400\|7#10000\|19#1000`

  Lv9: valueParam `1#3600\|7#10000\|19#1000`

  Lv10: valueParam `1#3800\|7#10000\|19#1000`

  Lv11: valueParam `1#4000\|7#10000\|19#1000`

  Lv12: valueParam `1#4200\|7#10000\|19#1000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic attack 3 hit1~4*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | current ATK[0] of self |
  | 2 | none | current ATK[0] of self |
  | 3 | none | current ATK[0] of self |
  | 4 | none | current ATK[0] of self |
  | 5 | none | current ATK[0] of self |
  | 6 | none | current ATK[0] of self |
  | 7 | none | current ATK[0] of self |
  | 8 | none | current ATK[0] of self |
  | 9 | none | current ATK[0] of self |
  | 10 | none | current ATK[0] of self |
  | 11 | none | current ATK[0] of self |
  | 12 | none | current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107002082` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Basic attack 1 — Bullet*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | current ATK[0] of self |
  | 2 | none | current ATK[0] of self |
  | 3 | none | current ATK[0] of self |
  | 4 | none | current ATK[0] of self |
  | 5 | none | current ATK[0] of self |
  | 6 | none | current ATK[0] of self |
  | 7 | none | current ATK[0] of self |
  | 8 | none | current ATK[0] of self |
  | 9 | none | current ATK[0] of self |
  | 10 | none | current ATK[0] of self |
  | 11 | none | current ATK[0] of self |
  | 12 | none | current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107002137` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): Attack energy recovery — 0.6sp*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 60% |
  | 2 | none | 60% |
  | 3 | none | 60% |
  | 4 | none | 60% |
  | 5 | none | 60% |
  | 6 | none | 60% |
  | 7 | none | 60% |
  | 8 | none | 60% |
  | 9 | none | 60% |
  | 10 | none | 60% |
  | 11 | none | 60% |
  | 12 | none | 60% |

  <details><summary>raw data</summary>

  element `107002138` (ConfigTSpElementParams) · combineType Coexist, combineNumber -1, elementType SpElement

  cooldown change (SetCoolDown): formula 3 `A/10000`

  </details>

<details><summary>visual-only effects (3)</summary>

`107002080` Fx, `107002247` FreezeFrame, `107002243` Fx

</details>

### Verdant Prayer — upgradable skill

<img src="../img/skill/tex_icon_skill_107002_01_4.png" width="48" alt="">

id `10700213` · JP 翠緑の祈り · internal 米砂_绽放

[Star Apex Ultimate] Deals {0} of ATK as Wood DMG to enemies and heals the party up to 5 times, restoring {1} of Metsa's Max HP per 1 heal. After using a Star Apex Ultimate, creates 3 each of "Butterfly Seed" and "Spiritwood Seed" that do not count toward the limit on active seeds. Gains 1 each of Wood Mark and Wind Mark. Consumes 1 Wood Mark or Wind Mark to deal EX DMG of that element 1 time and increase party Wind and Wood DMG by 16%. Adds 1% to the bonus for every 1000 base Max HP Metsa has, up to 32%, for 24s.

*Every prayer carries the will of a guardian.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Physical standard 1 65% — 65% attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 140% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 125% of current ATK[0] of self if True |
  | 2 | none | 154% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 137.5% of current ATK[0] of self if True |
  | 3 | none | 168% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 150% of current ATK[0] of self if True |
  | 4 | none | 182% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 162.5% of current ATK[0] of self if True |
  | 5 | none | 196% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 175% of current ATK[0] of self if True |
  | 6 | none | 210% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 187.5% of current ATK[0] of self if True |
  | 7 | none | 224% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 200% of current ATK[0] of self if True |
  | 8 | none | 238% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 212.5% of current ATK[0] of self if True |
  | 9 | none | 252% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 225% of current ATK[0] of self if True |
  | 10 | none | 266% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 237.5% of current ATK[0] of self if True |
  | 11 | none | 280% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 250% of current ATK[0] of self if True |
  | 12 | none | 294% of current ATK[0] of self if source__HERO_GRADE__x >= 1 / 262.5% of current ATK[0] of self if True |

  <details><summary>raw data</summary>

  element `107002290` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12500\|7#10000\|17#1200`

  Lv2: valueParam `1#13750\|7#10000\|17#1200`

  Lv3: valueParam `1#15000\|7#10000\|17#1200`

  Lv4: valueParam `1#16250\|7#10000\|17#1200`

  Lv5: valueParam `1#17500\|7#10000\|17#1200`

  Lv6: valueParam `1#18750\|7#10000\|17#1200`

  Lv7: valueParam `1#20000\|7#10000\|17#1200`

  Lv8: valueParam `1#21250\|7#10000\|17#1200`

  Lv9: valueParam `1#22500\|7#10000\|17#1200`

  Lv10: valueParam `1#23750\|7#10000\|17#1200`

  Lv11: valueParam `1#25000\|7#10000\|17#1200`

  Lv12: valueParam `1#26250\|7#10000\|17#1200`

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

  element `107002272` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 4 Tuning effect bonus damage — Bonus damage*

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

  element `107002283` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **WOOD_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wood attribute damage — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 2 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 3 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 4 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 5 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 6 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 7 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 8 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 9 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 10 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 11 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 12 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |

  <details><summary>raw data</summary>

  element `107002284` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2063 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)`

  Lv1: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv2: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv3: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv4: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv5: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv6: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv7: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv8: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv9: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv10: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv11: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv12: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  </details>

- **WIND_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wind attribute damage — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 2 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 3 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 4 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 5 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 6 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 7 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 8 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 9 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 10 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 11 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |
  | 12 | -1 (as stored) | min(4800, 3200 + 10% of base Max HP[4] of source) |

  <details><summary>raw data</summary>

  element `107002285` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2063 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)`

  Lv1: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv2: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv3: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv4: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv5: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv6: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv7: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv8: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv9: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv10: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv11: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  Lv12: valueParam `1#1000\|2#4800\|7#10000\|8#3200`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 0 Tuning effect bonus damage — Bonus damage*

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

  element `107002265` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **WOOD_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wood attribute damage — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 2 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 3 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 4 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 5 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 6 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 7 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 8 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 9 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 10 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 11 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 12 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |

  <details><summary>raw data</summary>

  element `107002266` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2063 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)`

  Lv1: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv2: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv3: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv4: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv5: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv6: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv7: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv8: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv9: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv10: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv11: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv12: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  </details>

- **WIND_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wind attribute damage — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 2 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 3 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 4 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 5 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 6 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 7 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 8 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 9 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 10 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 11 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |
  | 12 | -1 (as stored) | min(3200, 1600 + 10% of base Max HP[4] of source) |

  <details><summary>raw data</summary>

  element `107002267` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2063 `F_MIN(B,(source.MAXHP[4]*A)/10000+H)`

  Lv1: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv2: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv3: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv4: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv5: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv6: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv7: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv8: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv9: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv10: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv11: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

  Lv12: valueParam `1#1000\|2#3200\|7#10000\|8#1600`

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

  element `107002264` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate: whole team heal — Whole team recovery*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 6% of current Max HP[0] of self |
  | 2 | none | 6.6% of current Max HP[0] of self |
  | 3 | none | 7.2% of current Max HP[0] of self |
  | 4 | none | 7.8% of current Max HP[0] of self |
  | 5 | none | 8.4% of current Max HP[0] of self |
  | 6 | none | 9% of current Max HP[0] of self |
  | 7 | none | 9.6% of current Max HP[0] of self |
  | 8 | none | 10.2% of current Max HP[0] of self |
  | 9 | none | 10.8% of current Max HP[0] of self |
  | 10 | none | 11.4% of current Max HP[0] of self |
  | 11 | none | 12% of current Max HP[0] of self |
  | 12 | none | 12.6% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `107002022` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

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

- **WOOD_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Tuning 6 whole team bonus wood damage — 4%, 6 stacks, 24s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 400 |
  | 2 | 24 s | 400 |
  | 3 | 24 s | 400 |
  | 4 | 24 s | 400 |
  | 5 | 24 s | 400 |
  | 6 | 24 s | 400 |
  | 7 | 24 s | 400 |
  | 8 | 24 s | 400 |
  | 9 | 24 s | 400 |
  | 10 | 24 s | 400 |
  | 11 | 24 s | 400 |
  | 12 | 24 s | 400 |

  <details><summary>raw data</summary>

  element `107002286` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 6, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **WIND_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Tuning 6 whole team bonus wind damage — 4%, 6 stacks, 24s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 400 |
  | 2 | 24 s | 400 |
  | 3 | 24 s | 400 |
  | 4 | 24 s | 400 |
  | 5 | 24 s | 400 |
  | 6 | 24 s | 400 |
  | 7 | 24 s | 400 |
  | 8 | 24 s | 400 |
  | 9 | 24 s | 400 |
  | 10 | 24 s | 400 |
  | 11 | 24 s | 400 |
  | 12 | 24 s | 400 |

  <details><summary>raw data</summary>

  element `107002292` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 6, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood-attribute resonance — Self*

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

  element `550` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **MASTERY_INC flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wood ball sustained overlimit crit increase*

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

  element `554` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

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

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Switch sub-skill*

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

  element `107002276` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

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

<details><summary>visual-only effects (1)</summary>

`107002289` Fx

</details>

### Forest Afterimage — upgradable skill

<img src="../img/skill/tex_icon_skill_107002_04_4.png" width="48" alt="">

id `10700222` · JP 森の残影 · internal 留场技

[Starflash Switch] Triggers on leaving the field. Heals the party 4 times, restoring {0} of Metsa's Max HP per 1 heal.  [Counter Attack] Deals {1} of ATK as Wood DMG to enemies.  [Perfect Guard] Can guard against this attack and counter, dealing {2} of ATK as Wood DMG.

*Sunlight dances through the leaves, and spring lingers forever.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate: whole team heal — Whole team recovery*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2% of current Max HP[0] of self |
  | 2 | none | 2.2% of current Max HP[0] of self |
  | 3 | none | 2.4% of current Max HP[0] of self |
  | 4 | none | 2.6% of current Max HP[0] of self |
  | 5 | none | 2.8% of current Max HP[0] of self |
  | 6 | none | 3% of current Max HP[0] of self |
  | 7 | none | 3.2% of current Max HP[0] of self |
  | 8 | none | 3.4% of current Max HP[0] of self |
  | 9 | none | 3.6% of current Max HP[0] of self |
  | 10 | none | 3.8% of current Max HP[0] of self |
  | 11 | none | 4% of current Max HP[0] of self |
  | 12 | none | 4.2% of current Max HP[0] of self |

  <details><summary>raw data</summary>

  element `107002240` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#200\|7#10000`

  Lv2: valueParam `1#220\|7#10000`

  Lv3: valueParam `1#240\|7#10000`

  Lv4: valueParam `1#260\|7#10000`

  Lv5: valueParam `1#280\|7#10000`

  Lv6: valueParam `1#300\|7#10000`

  Lv7: valueParam `1#320\|7#10000`

  Lv8: valueParam `1#340\|7#10000`

  Lv9: valueParam `1#360\|7#10000`

  Lv10: valueParam `1#380\|7#10000`

  Lv11: valueParam `1#400\|7#10000`

  Lv12: valueParam `1#420\|7#10000`

  </details>

- **WOOD_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Tuning 6 whole team bonus wood damage — 4%, 6 stacks, 24s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 400 |
  | 2 | 24 s | 400 |
  | 3 | 24 s | 400 |
  | 4 | 24 s | 400 |
  | 5 | 24 s | 400 |
  | 6 | 24 s | 400 |
  | 7 | 24 s | 400 |
  | 8 | 24 s | 400 |
  | 9 | 24 s | 400 |
  | 10 | 24 s | 400 |
  | 11 | 24 s | 400 |
  | 12 | 24 s | 400 |

  <details><summary>raw data</summary>

  element `107002286` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 6, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **WIND_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Tuning 6 whole team bonus wind damage — 4%, 6 stacks, 24s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 24 s | 400 |
  | 2 | 24 s | 400 |
  | 3 | 24 s | 400 |
  | 4 | 24 s | 400 |
  | 5 | 24 s | 400 |
  | 6 | 24 s | 400 |
  | 7 | 24 s | 400 |
  | 8 | 24 s | 400 |
  | 9 | 24 s | 400 |
  | 10 | 24 s | 400 |
  | 11 | 24 s | 400 |
  | 12 | 24 s | 400 |

  <details><summary>raw data</summary>

  element `107002292` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 6, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

### Garden Breeze — passive

<img src="../img/skill/tex_icon_skill_107002_05_4.png" width="48" alt="">

id `10700261` · JP ガーデンの風 · internal 星赐

Picking up a "Butterfly Seed" or "Spiritwood Seed" increases party Wood DMG and Wind DMG by 4%. Adds 1% to the bonus for every 4000 base Max HP Metsa has, up to 8%. Lasts 24s, max 4 stacks.

*Born from the wind, dancing wherever it blows.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Residue bonus attack — Residue bonus attack*

  duration: 1

  <details><summary>raw data</summary>

  element `107002271` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, frequency 1, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_107002_05_4.png" width="48" alt="">

id `10700262` · JP パッシブスキル2 · internal 被动技能2

Picking up a "Butterfly Seed" or "Spiritwood Seed" increases party Wood DMG and Wind DMG by 4%. Adds 1% to the bonus for every 4000 base Max HP Metsa has, up to 8%. Lasts 24s, max 4 stacks.
