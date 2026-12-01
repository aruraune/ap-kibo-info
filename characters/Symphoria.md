# Symphoria

<img src="../img/char/107001.png" width="256" alt="Symphoria">

JP シンフォーリア · id `107001` · element Wind · rarity 3 · role Attacker, Normal Attack

> I'm Symphoria. Oh, and this is my companion. As for the details... we can talk about them on the way.

[← characters](README.md) · [index](../README.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Gale Arrow — upgradable skill

<img src="../img/skill/tex_icon_skill_107001_00_2.png" width="48" alt="">

id `10700101` · JP 疾風の矢 · internal 西芙莉雅_普通攻击

[Normal Attack] Performs up to 3 consecutive hits, dealing up to {0} of ATK as Wind DMG. Each hit grants 1 stack of "Wind Words". During a Normal Attack, press the attack and movement buttons together to follow up with a moving attack 1 time, dealing {1} of ATK as Wind DMG. Lumi automatically attacks Symphoria's target, dealing total {2} of Symphoria's ATK as Wind DMG per 1 attack.  [Charged Attack] Deals {3} of ATK as Wind DMG. While "Breath of Wind" is active, gains 1 stack of "Bloom" per hit. Once "Bloom" reaches 4 stacks, the next hit deals additional {4} of ATK as Wood DMG to enemies in range 1 time and removes "Bloom". Can consume 1 Wind Mark or Wood Mark to deal EX DMG of that element 1 time. Lumi uses a special attack alongside the Charged Attack, dealing total {5} of ATK as Wind DMG.  [Dash Attack] Deals {6} of ATK as Wind DMG and grants 1 stack of "Wind Words" per hit.  [Jump Attack] Deals {7} of ATK as Wind DMG.

*Wind and arrow become one, racing onward with the twang of the bowstring.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): Normal attack 1 hit1 — Normal Attack 1 - Bullet 1*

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

  element `107001001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wind Whisper stacking*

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

  element `107001006` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 10, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wind Breath - full Wind Whisper buff*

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

  element `107001133` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Clear and immune to stacking buff — Check if stacks are full - clear and immune for the same duration as the little sprite*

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

  element `107001132` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wind Breath increases overlimit damage — 1*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1800 |
  | 2 | -1 (as stored) | 1800 |
  | 3 | -1 (as stored) | 1800 |
  | 4 | -1 (as stored) | 1800 |
  | 5 | -1 (as stored) | 1800 |
  | 6 | -1 (as stored) | 1800 |
  | 7 | -1 (as stored) | 1800 |
  | 8 | -1 (as stored) | 1800 |
  | 9 | -1 (as stored) | 1800 |
  | 10 | -1 (as stored) | 1800 |
  | 11 | -1 (as stored) | 1800 |
  | 12 | -1 (as stored) | 1800 |

  <details><summary>raw data</summary>

  element `107001262` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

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

<details><summary>visual-only effects (1)</summary>

`107001207` Fx

</details>

### Torrent-Piercing Dance — upgradable skill

<img src="../img/skill/tex_icon_skill_107001_03_2.png" width="48" alt="">

id `10700112` · JP 穿流の舞 · internal 西芙莉雅_疾风术

[Star Echo Skill] Press a direction button during the skill to move a short distance. If there is a valid target ahead, performs an additional attack, dealing {0} of ATK as Wood DMG and {1} of ATK as Wind DMG to enemies. The additional attack extends this skill's cooldown to 18s. If the first hit lands, can consume 1 Wood Mark to deal EX DMG 1 time. Lumi also performs a Special Attack in response to the Star Echo Skill, dealing {2} of ATK as Wind DMG. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {3} of ATK as Wind DMG.

*Arrows fill the battlefield like a forest. Each step in battle is as light as a dance through the trees.*

**Cooldown in battle:** 3 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): E slide tackle hitting an enemy triggers the skill*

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

  element `107001266` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill hit1 — Segment 1 hit*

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

  element `107001170` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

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
  *Developer note (machine-translated): E skill hit2 — Segment 2 hit*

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

  element `107001078` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill hit3 — Segment 2 hit*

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

  element `107001182` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill hit4 — Segment 2 hit*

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

  element `107001179` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill bullet hit — Bullet*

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

  element `107001188` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill hit1 based on Echo stacks*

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

  element `107001218` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill 60 stacks hit1 — Segment 1 hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 32.5% of current ATK[0] of self |
  | 2 | none | 35.75% of current ATK[0] of self |
  | 3 | none | 39% of current ATK[0] of self |
  | 4 | none | 42.25% of current ATK[0] of self |
  | 5 | none | 45.5% of current ATK[0] of self |
  | 6 | none | 48.75% of current ATK[0] of self |
  | 7 | none | 52% of current ATK[0] of self |
  | 8 | none | 55.25% of current ATK[0] of self |
  | 9 | none | 58.5% of current ATK[0] of self |
  | 10 | none | 61.75% of current ATK[0] of self |
  | 11 | none | 65% of current ATK[0] of self |
  | 12 | none | 68.25% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107001219` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3250\|7#10000`

  Lv2: valueParam `1#3575\|7#10000`

  Lv3: valueParam `1#3900\|7#10000`

  Lv4: valueParam `1#4225\|7#10000`

  Lv5: valueParam `1#4550\|7#10000`

  Lv6: valueParam `1#4875\|7#10000`

  Lv7: valueParam `1#5200\|7#10000`

  Lv8: valueParam `1#5525\|7#10000`

  Lv9: valueParam `1#5850\|7#10000`

  Lv10: valueParam `1#6175\|7#10000`

  Lv11: valueParam `1#6500\|7#10000`

  Lv12: valueParam `1#6825\|7#10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill hit2 based on Echo stacks*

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

  element `107001220` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill 60 stacks hit2 — Segment 2 hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 32.5% of current ATK[0] of self |
  | 2 | none | 35.75% of current ATK[0] of self |
  | 3 | none | 39% of current ATK[0] of self |
  | 4 | none | 42.25% of current ATK[0] of self |
  | 5 | none | 45.5% of current ATK[0] of self |
  | 6 | none | 48.75% of current ATK[0] of self |
  | 7 | none | 52% of current ATK[0] of self |
  | 8 | none | 55.25% of current ATK[0] of self |
  | 9 | none | 58.5% of current ATK[0] of self |
  | 10 | none | 61.75% of current ATK[0] of self |
  | 11 | none | 65% of current ATK[0] of self |
  | 12 | none | 68.25% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107001221` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3250\|7#10000`

  Lv2: valueParam `1#3575\|7#10000`

  Lv3: valueParam `1#3900\|7#10000`

  Lv4: valueParam `1#4225\|7#10000`

  Lv5: valueParam `1#4550\|7#10000`

  Lv6: valueParam `1#4875\|7#10000`

  Lv7: valueParam `1#5200\|7#10000`

  Lv8: valueParam `1#5525\|7#10000`

  Lv9: valueParam `1#5850\|7#10000`

  Lv10: valueParam `1#6175\|7#10000`

  Lv11: valueParam `1#6500\|7#10000`

  Lv12: valueParam `1#6825\|7#10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill hit3 based on Echo stacks*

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

  element `107001222` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill 60 stacks hit3 — Segment 2 hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 32.5% of current ATK[0] of self |
  | 2 | none | 35.75% of current ATK[0] of self |
  | 3 | none | 39% of current ATK[0] of self |
  | 4 | none | 42.25% of current ATK[0] of self |
  | 5 | none | 45.5% of current ATK[0] of self |
  | 6 | none | 48.75% of current ATK[0] of self |
  | 7 | none | 52% of current ATK[0] of self |
  | 8 | none | 55.25% of current ATK[0] of self |
  | 9 | none | 58.5% of current ATK[0] of self |
  | 10 | none | 61.75% of current ATK[0] of self |
  | 11 | none | 65% of current ATK[0] of self |
  | 12 | none | 68.25% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107001223` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3250\|7#10000`

  Lv2: valueParam `1#3575\|7#10000`

  Lv3: valueParam `1#3900\|7#10000`

  Lv4: valueParam `1#4225\|7#10000`

  Lv5: valueParam `1#4550\|7#10000`

  Lv6: valueParam `1#4875\|7#10000`

  Lv7: valueParam `1#5200\|7#10000`

  Lv8: valueParam `1#5525\|7#10000`

  Lv9: valueParam `1#5850\|7#10000`

  Lv10: valueParam `1#6175\|7#10000`

  Lv11: valueParam `1#6500\|7#10000`

  Lv12: valueParam `1#6825\|7#10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill hit4 based on Echo stacks*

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

  element `107001224` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill 60 stacks hit4 — Segment 2 hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 32.5% of current ATK[0] of self |
  | 2 | none | 35.75% of current ATK[0] of self |
  | 3 | none | 39% of current ATK[0] of self |
  | 4 | none | 42.25% of current ATK[0] of self |
  | 5 | none | 45.5% of current ATK[0] of self |
  | 6 | none | 48.75% of current ATK[0] of self |
  | 7 | none | 52% of current ATK[0] of self |
  | 8 | none | 55.25% of current ATK[0] of self |
  | 9 | none | 58.5% of current ATK[0] of self |
  | 10 | none | 61.75% of current ATK[0] of self |
  | 11 | none | 65% of current ATK[0] of self |
  | 12 | none | 68.25% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107001225` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3250\|7#10000`

  Lv2: valueParam `1#3575\|7#10000`

  Lv3: valueParam `1#3900\|7#10000`

  Lv4: valueParam `1#4225\|7#10000`

  Lv5: valueParam `1#4550\|7#10000`

  Lv6: valueParam `1#4875\|7#10000`

  Lv7: valueParam `1#5200\|7#10000`

  Lv8: valueParam `1#5525\|7#10000`

  Lv9: valueParam `1#5850\|7#10000`

  Lv10: valueParam `1#6175\|7#10000`

  Lv11: valueParam `1#6500\|7#10000`

  Lv12: valueParam `1#6825\|7#10000`

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): Increase E skill CD — Increase E skill CD*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 1500% |
  | 2 | none | 1500% |
  | 3 | none | 1500% |
  | 4 | none | 1500% |
  | 5 | none | 1500% |
  | 6 | none | 1500% |
  | 7 | none | 1500% |
  | 8 | none | 1500% |
  | 9 | none | 1500% |
  | 10 | none | 1500% |
  | 11 | none | 1500% |
  | 12 | none | 1500% |

  <details><summary>raw data</summary>

  element `107001267` (ConfigTSpElementParams) · combineType Coexist, combineNumber -1, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): E skill 60 stacks bullet hit — Bullet*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 19.5% of current ATK[0] of self |
  | 2 | none | 21.45% of current ATK[0] of self |
  | 3 | none | 23.4% of current ATK[0] of self |
  | 4 | none | 25.35% of current ATK[0] of self |
  | 5 | none | 27.3% of current ATK[0] of self |
  | 6 | none | 29.25% of current ATK[0] of self |
  | 7 | none | 31.2% of current ATK[0] of self |
  | 8 | none | 33.15% of current ATK[0] of self |
  | 9 | none | 35.1% of current ATK[0] of self |
  | 10 | none | 37.05% of current ATK[0] of self |
  | 11 | none | 39% of current ATK[0] of self |
  | 12 | none | 40.95% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107001227` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1950\|7#10000`

  Lv2: valueParam `1#2145\|7#10000`

  Lv3: valueParam `1#2340\|7#10000`

  Lv4: valueParam `1#2535\|7#10000`

  Lv5: valueParam `1#2730\|7#10000`

  Lv6: valueParam `1#2925\|7#10000`

  Lv7: valueParam `1#3120\|7#10000`

  Lv8: valueParam `1#3315\|7#10000`

  Lv9: valueParam `1#3510\|7#10000`

  Lv10: valueParam `1#3705\|7#10000`

  Lv11: valueParam `1#3900\|7#10000`

  Lv12: valueParam `1#4095\|7#10000`

  </details>

<details><summary>visual-only effects (10)</summary>

`107001180` Fx, `107001183` FreezeFrame, `107001181` Fx, `107001184` FreezeFrame, `107001053` Fx, `107001185` FreezeFrame, `107001173` Fx, `107001135` FreezeFrame, `107001208` FreezeFrame, `107001191` Fx

</details>

### Gale Rondo — upgradable skill

<img src="../img/skill/tex_icon_skill_107001_01_2.png" width="48" alt="">

id `10700113` · JP 烈風のロンド · internal 西芙莉雅_庇护箭矢

[Star Apex Ultimate] Deals {0} of ATK as Wind DMG to enemies. On hit, can consume up to 2 Wind Marks and up to 2 Wood Marks. Each 1 trigger consumes all Marks of 1 of those elements to deal that element's EX DMG (max 2 triggers).

*All things return to stillness and find peace once the gale has swept every trace of corruption away.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Siflia - [Ultimate] hit1 — Ultimate damage*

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

  element `107001023` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume 1~2 stacks of Wind*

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

  element `107001277` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): 4th string - consume 1~2 stacks of Wind, restore 1 Wood mark*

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

  element `107001287` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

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

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): 4th string - consume 1~2 stacks of Wind to bloom*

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

  element `107001283` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Siflia - [Ultimate] hit2~5 — Ultimate damage*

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

  element `107001205` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit 6 — Small tornado continuous multi-hit*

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

  element `107001024` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume 1~2 stacks of Wood*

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

  element `107001278` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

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

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Novice guide removed*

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

  element `107001230` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Novice guide ultimate sub-skill switch — Switch sub-skill*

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

  element `107001228` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, exitBattleClear True, elementType SwitchSkillIndexElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Siflia - [Ultimate] hit1 — Ultimate damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2000% of current ATK[0] of self |
  | 2 | none | 2200% of current ATK[0] of self |
  | 3 | none | 2400% of current ATK[0] of self |
  | 4 | none | 2600% of current ATK[0] of self |
  | 5 | none | 2800% of current ATK[0] of self |
  | 6 | none | 3000% of current ATK[0] of self |
  | 7 | none | 3200% of current ATK[0] of self |
  | 8 | none | 3400% of current ATK[0] of self |
  | 9 | none | 3600% of current ATK[0] of self |
  | 10 | none | 3800% of current ATK[0] of self |
  | 11 | none | 4000% of current ATK[0] of self |
  | 12 | none | 4200% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107001233` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#200000\|7#10000`

  Lv2: valueParam `1#220000\|7#10000`

  Lv3: valueParam `1#240000\|7#10000`

  Lv4: valueParam `1#260000\|7#10000`

  Lv5: valueParam `1#280000\|7#10000`

  Lv6: valueParam `1#300000\|7#10000`

  Lv7: valueParam `1#320000\|7#10000`

  Lv8: valueParam `1#340000\|7#10000`

  Lv9: valueParam `1#360000\|7#10000`

  Lv10: valueParam `1#380000\|7#10000`

  Lv11: valueParam `1#400000\|7#10000`

  Lv12: valueParam `1#420000\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Siflia - [Ultimate] hit2~5 — Ultimate damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 800% of current ATK[0] of self |
  | 2 | none | 880% of current ATK[0] of self |
  | 3 | none | 960% of current ATK[0] of self |
  | 4 | none | 1040% of current ATK[0] of self |
  | 5 | none | 1120% of current ATK[0] of self |
  | 6 | none | 1200% of current ATK[0] of self |
  | 7 | none | 1280% of current ATK[0] of self |
  | 8 | none | 1360% of current ATK[0] of self |
  | 9 | none | 1440% of current ATK[0] of self |
  | 10 | none | 1520% of current ATK[0] of self |
  | 11 | none | 1600% of current ATK[0] of self |
  | 12 | none | 1680% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107001237` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#80000\|7#10000`

  Lv2: valueParam `1#88000\|7#10000`

  Lv3: valueParam `1#96000\|7#10000`

  Lv4: valueParam `1#104000\|7#10000`

  Lv5: valueParam `1#112000\|7#10000`

  Lv6: valueParam `1#120000\|7#10000`

  Lv7: valueParam `1#128000\|7#10000`

  Lv8: valueParam `1#136000\|7#10000`

  Lv9: valueParam `1#144000\|7#10000`

  Lv10: valueParam `1#152000\|7#10000`

  Lv11: valueParam `1#160000\|7#10000`

  Lv12: valueParam `1#168000\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit 6 — Small tornado continuous multi-hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 800% of current ATK[0] of self |
  | 2 | none | 880% of current ATK[0] of self |
  | 3 | none | 960% of current ATK[0] of self |
  | 4 | none | 1040% of current ATK[0] of self |
  | 5 | none | 1120% of current ATK[0] of self |
  | 6 | none | 1200% of current ATK[0] of self |
  | 7 | none | 1280% of current ATK[0] of self |
  | 8 | none | 1360% of current ATK[0] of self |
  | 9 | none | 1440% of current ATK[0] of self |
  | 10 | none | 1520% of current ATK[0] of self |
  | 11 | none | 1600% of current ATK[0] of self |
  | 12 | none | 1680% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107001241` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#80000\|7#10000`

  Lv2: valueParam `1#88000\|7#10000`

  Lv3: valueParam `1#96000\|7#10000`

  Lv4: valueParam `1#104000\|7#10000`

  Lv5: valueParam `1#112000\|7#10000`

  Lv6: valueParam `1#120000\|7#10000`

  Lv7: valueParam `1#128000\|7#10000`

  Lv8: valueParam `1#136000\|7#10000`

  Lv9: valueParam `1#144000\|7#10000`

  Lv10: valueParam `1#152000\|7#10000`

  Lv11: valueParam `1#160000\|7#10000`

  Lv12: valueParam `1#168000\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): 66 stacks or more [Ultimate] hit1 — Ultimate damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 162.5% of current ATK[0] of self |
  | 2 | none | 178.75% of current ATK[0] of self |
  | 3 | none | 195% of current ATK[0] of self |
  | 4 | none | 211.25% of current ATK[0] of self |
  | 5 | none | 227.5% of current ATK[0] of self |
  | 6 | none | 243.75% of current ATK[0] of self |
  | 7 | none | 260% of current ATK[0] of self |
  | 8 | none | 276.25% of current ATK[0] of self |
  | 9 | none | 292.5% of current ATK[0] of self |
  | 10 | none | 308.75% of current ATK[0] of self |
  | 11 | none | 325% of current ATK[0] of self |
  | 12 | none | 341.25% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107001150` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#16250\|7#10000`

  Lv2: valueParam `1#17875\|7#10000`

  Lv3: valueParam `1#19500\|7#10000`

  Lv4: valueParam `1#21125\|7#10000`

  Lv5: valueParam `1#22750\|7#10000`

  Lv6: valueParam `1#24375\|7#10000`

  Lv7: valueParam `1#26000\|7#10000`

  Lv8: valueParam `1#27625\|7#10000`

  Lv9: valueParam `1#29250\|7#10000`

  Lv10: valueParam `1#30875\|7#10000`

  Lv11: valueParam `1#32500\|7#10000`

  Lv12: valueParam `1#34125\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Wind Resonance greater than 40 [Ultimate] hit6 — Ultimate damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 65% of current ATK[0] of self |
  | 2 | none | 71.5% of current ATK[0] of self |
  | 3 | none | 78% of current ATK[0] of self |
  | 4 | none | 84.5% of current ATK[0] of self |
  | 5 | none | 91% of current ATK[0] of self |
  | 6 | none | 97.5% of current ATK[0] of self |
  | 7 | none | 104% of current ATK[0] of self |
  | 8 | none | 110.5% of current ATK[0] of self |
  | 9 | none | 117% of current ATK[0] of self |
  | 10 | none | 123.5% of current ATK[0] of self |
  | 11 | none | 130% of current ATK[0] of self |
  | 12 | none | 136.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107001151` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6500\|7#10000`

  Lv2: valueParam `1#7150\|7#10000`

  Lv3: valueParam `1#7800\|7#10000`

  Lv4: valueParam `1#8450\|7#10000`

  Lv5: valueParam `1#9100\|7#10000`

  Lv6: valueParam `1#9750\|7#10000`

  Lv7: valueParam `1#10400\|7#10000`

  Lv8: valueParam `1#11050\|7#10000`

  Lv9: valueParam `1#11700\|7#10000`

  Lv10: valueParam `1#12350\|7#10000`

  Lv11: valueParam `1#13000\|7#10000`

  Lv12: valueParam `1#13650\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Wind Resonance greater than 40 [Ultimate] hit2~5 — Ultimate damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 65% of current ATK[0] of self |
  | 2 | none | 71.5% of current ATK[0] of self |
  | 3 | none | 78% of current ATK[0] of self |
  | 4 | none | 84.5% of current ATK[0] of self |
  | 5 | none | 91% of current ATK[0] of self |
  | 6 | none | 97.5% of current ATK[0] of self |
  | 7 | none | 104% of current ATK[0] of self |
  | 8 | none | 110.5% of current ATK[0] of self |
  | 9 | none | 117% of current ATK[0] of self |
  | 10 | none | 123.5% of current ATK[0] of self |
  | 11 | none | 130% of current ATK[0] of self |
  | 12 | none | 136.5% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `107001206` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6500\|7#10000`

  Lv2: valueParam `1#7150\|7#10000`

  Lv3: valueParam `1#7800\|7#10000`

  Lv4: valueParam `1#8450\|7#10000`

  Lv5: valueParam `1#9100\|7#10000`

  Lv6: valueParam `1#9750\|7#10000`

  Lv7: valueParam `1#10400\|7#10000`

  Lv8: valueParam `1#11050\|7#10000`

  Lv9: valueParam `1#11700\|7#10000`

  Lv10: valueParam `1#12350\|7#10000`

  Lv11: valueParam `1#13000\|7#10000`

  Lv12: valueParam `1#13650\|7#10000`

  </details>

<details><summary>visual-only effects (5)</summary>

`107001025` Fx, `107001087` FreezeFrame, `107001089` Fx, `107001235` FreezeFrame, `107001239` Fx

</details>

### Lingering Echo — upgradable skill

<img src="../img/skill/tex_icon_skill_107001_07_2.png" width="48" alt="">

id `10700121` · JP 消えない余韻 · internal 西芙莉雅_快速射击

[Starflash Switch] Triggers when entering the field. When an arrow hits an enemy, deals {0} of ATK as Wind DMG. When an arrow hits the ground, deals {1} of ATK as Wind DMG. After using a Starflash Switch, gains 1 Wood Mark.  [Counter Attack] Deals {2} of ATK as Wood DMG. Also fires an arrow that deals {3} of ATK as Wind DMG and grants 1 stack of "Wind Words" on hit.  [Perfect Guard] Guard against an attack and counter, dealing {4} of ATK as Wind DMG. While "Breath of Wind" is active, gains 1 stack of "Bloom" per hit.

*Though the one who spoke is gone, the wind still carries the echo of their farewell.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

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
  *Developer note (machine-translated): Entry skill bullet hit — Bullet*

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

  element `107001209` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Entry skill bullet ground hit — Bullet*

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

  element `107001210` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (1)</summary>

`107001211` Fx

</details>

### Leave it to Lumi! — passive

<img src="../img/skill/tex_icon_skill_107001_05_2.png" width="48" alt="">

id `10700161` · JP ルミィにお任せ · internal 星赐

"Lumi" follows Symphoria and responds differently to different actions. When an arrow from a Normal Attack, Dash Attack, or Counter hits an enemy, gains 1 stack of "Wind Words". At 10 stacks, gains "Breath of Wind", increases EX DMG by 18% for 15s, and gains 1 Wind Mark. Cannot stack "Wind Words" while "Breath of Wind" is active.

*Relax! Lumi-sama's got your back!*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Summon** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Summon sprite*

  duration: 1

  <details><summary>raw data</summary>

  element `107001247` (ConfigTSummonElementParams) · combineType Cover, combineNumber 1, elementType SummonElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive skill 1 buff marker — Passive skill 1 buff marker*

  duration: 1

  <details><summary>raw data</summary>

  element `107001142` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Load immunity sprite stacking buff*

  duration: 1

  <details><summary>raw data</summary>

  element `107001248` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Clear and immune to stacking buff — Check if stacks are full - clear and immune for the same duration as the little sprite*

  duration: 1

  <details><summary>raw data</summary>

  element `107001132` (ConfigTImmuneElementParams) · combineType Cover, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wind Whisper stacking*

  duration: 1

  <details><summary>raw data</summary>

  element `107001006` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 10, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive 1 attack buff package while sprite exists — All elements under a buff element are removed when the buff element is removed.*

  duration: 1

  <details><summary>raw data</summary>

  element `107001163` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive 1 attack increase while sprite exists Physical — Physical*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `107001161` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_107001_06_2.png" width="48" alt="">

id `10700162` · JP パッシブスキル2 · internal 被动技能2

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): 4th string Bloom consumes 1 stack of Wood*

  duration: 1

  <details><summary>raw data</summary>

  element `107001288` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

  </details>
