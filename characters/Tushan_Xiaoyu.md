# Tushan Xiaoyu

<img src="../img/char/101010.png" width="256" alt="Tushan Xiaoyu">

JP 塗山小玉 · id `101010` · element Wind · rarity 4 · role Assassin, Mark EX, Charged Attack

> Bonds aren't something you can reason your way through. Sometimes you have to grab hold with everything you've got. Other times, if you hold on too tight, they slip away! So what should you do? Hmm...? For you, Wanderer, just making the most of the moment is plenty!

[← characters](README.md) · [index](../README.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Springcaller Fan — upgradable skill

<img src="../img/skill/tex_icon_skill_101010_00_2.png" width="48" alt="">

id `10101001` · JP 春呼ぶ宝扇 · internal 涂山小玉_普通攻击

[Normal Attack] Performs a combo of up to 5 hits, dealing {0} of ATK as Wind DMG to enemies. If the 5th hit lands, gains 1 Wind Mark. While "Fate Binding" is active, performs a 3-hit combo instead, dealing {1} of ATK as Wind DMG to enemies. Increases own Stagger RES by 1 level during the attack.  [Charged Attack] Deals {2} of ATK as Wind DMG to enemies. Gains 5 "Fate Binding Points" per 1 hit. At 100 "Fate Binding Points", gains "Fate Binding" for 10s. While active, Charged Attacks become enhanced Charged Attacks and stop granting "Fate Binding Points". Gains 2 Wind Mark. An enhanced Charged Attack deals {3} of ATK as Wind DMG to enemies. Keep holding Attack to repeat it. Hold Attack after the last Normal Attack hit, a Star Echo Skill, or a Star Apex Ultimate to perform a Special Charged Attack. Deals {4} of ATK as Wind DMG to enemies and can spend 1 Wind Mark to deal EX DMG 1 time. On hit, gains up to 40 "Fate Binding Points" and can chain into the 3rd hit of a Normal Attack. Switching the active character does not interrupt this skill. While "Fate Binding" is active, press or hold Attack after the last Normal Attack hit, a Star Echo Skill, or a Star Apex Ultimate to perform an enhanced Special Charged Attack. Deals {5} of ATK as Wind DMG to enemies and can spend 1 Wind Mark to deal EX DMG 1 time. Increases own Stagger RES by 1 level during the attack. Switching the active character does not interrupt this skill. Keep holding Attack to automatically chain from the Normal Attack combo into the enhanced Special Charged Attack.  [Dash Attack] Deals {6} of ATK as Wind DMG.  [Jump Attack] Deals {7} of ATK as Wind DMG.

*Peach blossoms bloom across the fan, and jade branches call spring forth.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): A1 \| hit 1 \| Left — Left hit*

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

  element `101010000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): A7 hit1 — Left hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK[0] of self |
  | 2 | none | 11% of current ATK[0] of self |
  | 3 | none | 12% of current ATK[0] of self |
  | 4 | none | 13% of current ATK[0] of self |
  | 5 | none | 14% of current ATK[0] of self |
  | 6 | none | 15% of current ATK[0] of self |
  | 7 | none | 16% of current ATK[0] of self |
  | 8 | none | 17% of current ATK[0] of self |
  | 9 | none | 18% of current ATK[0] of self |
  | 10 | none | 19% of current ATK[0] of self |
  | 11 | none | 20% of current ATK[0] of self |
  | 12 | none | 21% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101010124` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1000\|7#10000`

  Lv2: valueParam `1#1100\|7#10000`

  Lv3: valueParam `1#1200\|7#10000`

  Lv4: valueParam `1#1300\|7#10000`

  Lv5: valueParam `1#1400\|7#10000`

  Lv6: valueParam `1#1500\|7#10000`

  Lv7: valueParam `1#1600\|7#10000`

  Lv8: valueParam `1#1700\|7#10000`

  Lv9: valueParam `1#1800\|7#10000`

  Lv10: valueParam `1#1900\|7#10000`

  Lv11: valueParam `1#2000\|7#10000`

  Lv12: valueParam `1#2100\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): A7 hit2 — Hit taken*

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

  element `101010134` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): A8 pull-in — Implements push, pull, and area push/pull centered on a target*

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

  element `101010149` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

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
  *Developer note (machine-translated): A6 hit1 — Left hit*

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

  element `101010119` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): A7 wind Echo stacks sufficient hit1*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7% of current ATK[0] of self |
  | 2 | none | 7.7% of current ATK[0] of self |
  | 3 | none | 8.4% of current ATK[0] of self |
  | 4 | none | 9.1% of current ATK[0] of self |
  | 5 | none | 9.8% of current ATK[0] of self |
  | 6 | none | 10.5% of current ATK[0] of self |
  | 7 | none | 11.2% of current ATK[0] of self |
  | 8 | none | 11.9% of current ATK[0] of self |
  | 9 | none | 12.6% of current ATK[0] of self |
  | 10 | none | 13.3% of current ATK[0] of self |
  | 11 | none | 14% of current ATK[0] of self |
  | 12 | none | 14.7% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101010184` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#700\|7#10000`

  Lv2: valueParam `1#770\|7#10000`

  Lv3: valueParam `1#840\|7#10000`

  Lv4: valueParam `1#910\|7#10000`

  Lv5: valueParam `1#980\|7#10000`

  Lv6: valueParam `1#1050\|7#10000`

  Lv7: valueParam `1#1120\|7#10000`

  Lv8: valueParam `1#1190\|7#10000`

  Lv9: valueParam `1#1260\|7#10000`

  Lv10: valueParam `1#1330\|7#10000`

  Lv11: valueParam `1#1400\|7#10000`

  Lv12: valueParam `1#1470\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): A7 wind Echo stacks sufficient hit2 — Hit taken*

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

  element `101010186` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

<details><summary>visual-only effects (4)</summary>

`101010001` FreezeFrame, `101010002` Fx, `101010169` Fx, `101010170` Fx

</details>

### Thousandfold Flower Shadows — upgradable skill

<img src="../img/skill/tex_icon_skill_101010_03_2.png" width="48" alt="">

id `10101012` · JP 千重の花影 · internal 涂山小玉_Skill3技能

[Star Echo Skill] Deals {0} of ATK as Wind DMG to enemies. Can spend 1 Light Mark to deal EX DMG 1 time. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Wind DMG.

*Crimson rain swirls. Let the blossoms scatter in veils upon veils.*

**Cooldown in battle:** 16 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill \| post-heavy-attack multi-hit 1~3 — Mid hit*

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

  element `101010026` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill \| p2 — Mid hit*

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

  element `101010147` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume 1 stack of Light Tuning — 1*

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

  element `101010209` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light attribute overdrive*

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

  element `999` (ConfigTBuffElementParams) · combineType Coexist, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light resonance overdrive trigger damage — 1hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 6 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 7 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 8 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 9 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 10 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 11 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 12 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |

  <details><summary>raw data</summary>

  element `997` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light resonance overdrive trigger damage — True damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 6 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 7 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 8 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 9 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 10 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 11 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 12 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |

  <details><summary>raw data</summary>

  element `996` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Skill pull-in — Implements push, pull, and area push/pull centered on a target*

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

  element `101010148` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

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

<details><summary>visual-only effects (2)</summary>

`101010151` FreezeFrame, `101010152` FreezeFrame

</details>

### Worldly Bonds — upgradable skill

<img src="../img/skill/tex_icon_skill_101010_01_2.png" width="48" alt="">

id `10101013` · JP 俗世の縁 · internal 涂山小玉_Skill1 必杀技

[Star Apex Ultimate] Deals {0} of ATK as Wind DMG to enemies. Can consume up to 3 Wind Mark and up to 3 Light Mark. For each 1 Mark consumed, deals EX DMG of that element 1 time. After using a Star Apex Ultimate, immediately gains "Fate Binding". If "Fate Binding" is already active, refreshes its duration.

*Countless mortal ties meet here. Where will their entwined fates lead?*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit1*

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

  element `101010162` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 80% of current ATK[0] of self |
  | 2 | none | 88% of current ATK[0] of self |
  | 3 | none | 96% of current ATK[0] of self |
  | 4 | none | 104% of current ATK[0] of self |
  | 5 | none | 112% of current ATK[0] of self |
  | 6 | none | 120% of current ATK[0] of self |
  | 7 | none | 128% of current ATK[0] of self |
  | 8 | none | 136% of current ATK[0] of self |
  | 9 | none | 144% of current ATK[0] of self |
  | 10 | none | 152% of current ATK[0] of self |
  | 11 | none | 160% of current ATK[0] of self |
  | 12 | none | 168% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101010165` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8000\|7#10000`

  Lv2: valueParam `1#8800\|7#10000`

  Lv3: valueParam `1#9600\|7#10000`

  Lv4: valueParam `1#10400\|7#10000`

  Lv5: valueParam `1#11200\|7#10000`

  Lv6: valueParam `1#12000\|7#10000`

  Lv7: valueParam `1#12800\|7#10000`

  Lv8: valueParam `1#13600\|7#10000`

  Lv9: valueParam `1#14400\|7#10000`

  Lv10: valueParam `1#15200\|7#10000`

  Lv11: valueParam `1#16000\|7#10000`

  Lv12: valueParam `1#16800\|7#10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume 1 stack of wind Tuning — 1*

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

  element `101010210` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate hit3*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 80% of current ATK[0] of self |
  | 2 | none | 88% of current ATK[0] of self |
  | 3 | none | 96% of current ATK[0] of self |
  | 4 | none | 104% of current ATK[0] of self |
  | 5 | none | 112% of current ATK[0] of self |
  | 6 | none | 120% of current ATK[0] of self |
  | 7 | none | 128% of current ATK[0] of self |
  | 8 | none | 136% of current ATK[0] of self |
  | 9 | none | 144% of current ATK[0] of self |
  | 10 | none | 152% of current ATK[0] of self |
  | 11 | none | 160% of current ATK[0] of self |
  | 12 | none | 168% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101010166` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8000\|7#10000`

  Lv2: valueParam `1#8800\|7#10000`

  Lv3: valueParam `1#9600\|7#10000`

  Lv4: valueParam `1#10400\|7#10000`

  Lv5: valueParam `1#11200\|7#10000`

  Lv6: valueParam `1#12000\|7#10000`

  Lv7: valueParam `1#12800\|7#10000`

  Lv8: valueParam `1#13600\|7#10000`

  Lv9: valueParam `1#14400\|7#10000`

  Lv10: valueParam `1#15200\|7#10000`

  Lv11: valueParam `1#16000\|7#10000`

  Lv12: valueParam `1#16800\|7#10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Consume 1 stack of Light Tuning — 1*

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

  element `101010209` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

  </details>

- **Buff** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light attribute overdrive*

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

  element `999` (ConfigTBuffElementParams) · combineType Coexist, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light resonance overdrive trigger damage — 1hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 6 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 7 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 8 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 9 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 10 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 11 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |
  | 12 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*4000/10000` |

  <details><summary>raw data</summary>

  element `997` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Light resonance overdrive trigger damage — True damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 2 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 3 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 4 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 5 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 6 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 7 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 8 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 9 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 10 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 11 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |
  | 12 | none | `source.CONSUME_PACK_ELEMENT_COUNT [950]*source.ATK[0]*3000/10000` |

  <details><summary>raw data</summary>

  element `996` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 107205 `source.CONSUME_PACK_ELEMENT_COUNT [M]*source.ATK[0]*A/10000`

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ultimate pulls enemies — Implements push, pull, and area push/pull centered on a target*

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

  element `101010187` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate removes heavy attack burst*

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

  element `101010182` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Burst state stacking — Enters burst state after max stacks*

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

  element `101010115` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 100, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heavy attack overridden to right swipe — Switch sub-skill*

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

  element `101010113` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Buff** · re-apply: block (阻挡)
  *Developer note (machine-translated): Burst state buff*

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

  element `101010129` (ConfigTBuffElementParams) · combineType Block, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Burst heavy attack — Switch sub-skill*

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

  element `101010116` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Burst state switches to normal attack — Switch sub-skill*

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

  element `101010140` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Burst state immune to stacking — 1*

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

  element `101010208` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Burst state switches to derived heavy attack — Switch sub-skill*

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

  element `101010154` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Burst state overlimit intensity — new*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 25% |
  | 2 | -1 (as stored) | 25% |
  | 3 | -1 (as stored) | 25% |
  | 4 | -1 (as stored) | 25% |
  | 5 | -1 (as stored) | 25% |
  | 6 | -1 (as stored) | 25% |
  | 7 | -1 (as stored) | 25% |
  | 8 | -1 (as stored) | 25% |
  | 9 | -1 (as stored) | 25% |
  | 10 | -1 (as stored) | 25% |
  | 11 | -1 (as stored) | 25% |
  | 12 | -1 (as stored) | 25% |

  <details><summary>raw data</summary>

  element `101010225` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 1st string: burst state damage increased — new*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 2000 |
  | 2 | -1 (as stored) | 2000 |
  | 3 | -1 (as stored) | 2000 |
  | 4 | -1 (as stored) | 2000 |
  | 5 | -1 (as stored) | 2000 |
  | 6 | -1 (as stored) | 2000 |
  | 7 | -1 (as stored) | 2000 |
  | 8 | -1 (as stored) | 2000 |
  | 9 | -1 (as stored) | 2000 |
  | 10 | -1 (as stored) | 2000 |
  | 11 | -1 (as stored) | 2000 |
  | 12 | -1 (as stored) | 2000 |

  <details><summary>raw data</summary>

  element `101010213` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 4th string: per-second trigger — new*
  - then applies element `101010217`: **Sp** · re-apply: coexist (共存) — *Developer note (machine-translated): 4th string: trigger restores energy — new*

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

  element `101010216` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Sp** · re-apply: coexist (共存)
  *Developer note (machine-translated): 4th string: trigger restores energy — new*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 300% |
  | 2 | none | 300% |
  | 3 | none | 300% |
  | 4 | none | 300% |
  | 5 | none | 300% |
  | 6 | none | 300% |
  | 7 | none | 300% |
  | 8 | none | 300% |
  | 9 | none | 300% |
  | 10 | none | 300% |
  | 11 | none | 300% |
  | 12 | none | 300% |

  <details><summary>raw data</summary>

  element `101010217` (ConfigTSpElementParams) · combineType Coexist, combineNumber -1, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 6th string: burst state overlimit damage increased — new*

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

  element `101010224` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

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

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Passive 1 — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 2 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 3 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 4 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 5 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 6 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 7 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 8 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 9 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 10 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 11 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 12 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |

  <details><summary>raw data</summary>

  element `101010207` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 4, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 120005 `(IF(self.HERO_GRADE>L,T,F))/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 4th string: casting ultimate returns light mark*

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

  element `101010221` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Wind resonance sufficient: ultimate hit 1*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 46% of current ATK[0] of self |
  | 2 | none | 50.6% of current ATK[0] of self |
  | 3 | none | 55.2% of current ATK[0] of self |
  | 4 | none | 59.8% of current ATK[0] of self |
  | 5 | none | 64.4% of current ATK[0] of self |
  | 6 | none | 69% of current ATK[0] of self |
  | 7 | none | 73.6% of current ATK[0] of self |
  | 8 | none | 78.2% of current ATK[0] of self |
  | 9 | none | 82.8% of current ATK[0] of self |
  | 10 | none | 87.4% of current ATK[0] of self |
  | 11 | none | 92% of current ATK[0] of self |
  | 12 | none | 96.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101010200` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4600\|7#10000`

  Lv2: valueParam `1#5060\|7#10000`

  Lv3: valueParam `1#5520\|7#10000`

  Lv4: valueParam `1#5980\|7#10000`

  Lv5: valueParam `1#6440\|7#10000`

  Lv6: valueParam `1#6900\|7#10000`

  Lv7: valueParam `1#7360\|7#10000`

  Lv8: valueParam `1#7820\|7#10000`

  Lv9: valueParam `1#8280\|7#10000`

  Lv10: valueParam `1#8740\|7#10000`

  Lv11: valueParam `1#9200\|7#10000`

  Lv12: valueParam `1#9660\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Wind resonance sufficient: ultimate hit 2*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 70% of current ATK[0] of self |
  | 2 | none | 77% of current ATK[0] of self |
  | 3 | none | 84% of current ATK[0] of self |
  | 4 | none | 91% of current ATK[0] of self |
  | 5 | none | 98% of current ATK[0] of self |
  | 6 | none | 105% of current ATK[0] of self |
  | 7 | none | 112% of current ATK[0] of self |
  | 8 | none | 119% of current ATK[0] of self |
  | 9 | none | 126% of current ATK[0] of self |
  | 10 | none | 133% of current ATK[0] of self |
  | 11 | none | 140% of current ATK[0] of self |
  | 12 | none | 147% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101010202` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7000\|7#10000`

  Lv2: valueParam `1#7700\|7#10000`

  Lv3: valueParam `1#8400\|7#10000`

  Lv4: valueParam `1#9100\|7#10000`

  Lv5: valueParam `1#9800\|7#10000`

  Lv6: valueParam `1#10500\|7#10000`

  Lv7: valueParam `1#11200\|7#10000`

  Lv8: valueParam `1#11900\|7#10000`

  Lv9: valueParam `1#12600\|7#10000`

  Lv10: valueParam `1#13300\|7#10000`

  Lv11: valueParam `1#14000\|7#10000`

  Lv12: valueParam `1#14700\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Stacks sufficient: ultimate hit 3*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 70% of current ATK[0] of self |
  | 2 | none | 77% of current ATK[0] of self |
  | 3 | none | 84% of current ATK[0] of self |
  | 4 | none | 91% of current ATK[0] of self |
  | 5 | none | 98% of current ATK[0] of self |
  | 6 | none | 105% of current ATK[0] of self |
  | 7 | none | 112% of current ATK[0] of self |
  | 8 | none | 119% of current ATK[0] of self |
  | 9 | none | 126% of current ATK[0] of self |
  | 10 | none | 133% of current ATK[0] of self |
  | 11 | none | 140% of current ATK[0] of self |
  | 12 | none | 147% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `101010204` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7000\|7#10000`

  Lv2: valueParam `1#7700\|7#10000`

  Lv3: valueParam `1#8400\|7#10000`

  Lv4: valueParam `1#9100\|7#10000`

  Lv5: valueParam `1#9800\|7#10000`

  Lv6: valueParam `1#10500\|7#10000`

  Lv7: valueParam `1#11200\|7#10000`

  Lv8: valueParam `1#11900\|7#10000`

  Lv9: valueParam `1#12600\|7#10000`

  Lv10: valueParam `1#13300\|7#10000`

  Lv11: valueParam `1#14000\|7#10000`

  Lv12: valueParam `1#14700\|7#10000`

  </details>

<details><summary>visual-only effects (5)</summary>

`101010163` Fx, `101010164` FreezeFrame, `101010188` Fx, `101010180` FreezeFrame, `101010181` Fx

</details>

### Ride the Mystic Wind — upgradable skill

<img src="../img/skill/tex_icon_skill_101010_04_2.png" width="48" alt="">

id `10101021` · JP 仙風御さん · internal 入场

[Starflash Switch] Triggers when entering the field. Deals {0} of ATK as Wind DMG to enemies. On hit, can spend 1 Wind Mark to deal EX DMG 1 time.  [Counter Attack] Deals {1} of ATK as Wind DMG. Gains 4 "Fate Binding Points" for every 1 hit.  [Perfect Parry] Guard against an attack and counter, dealing {2} of ATK as Wind DMG. On hit, gains up to 40 "Fate Binding Points" and can chain into the 3rd hit of a Normal Attack.

*The one who leaves stirs no dust, and who will return when the peach blossoms fall?*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Passive 1 — Attribute change base*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 2 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 3 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 4 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 5 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 6 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 7 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 8 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 9 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 10 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 11 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |
  | 12 | 8 s | 100 × 0.12 if self__HERO_GRADE__x > 1 / 0.04 if True% |

  <details><summary>raw data</summary>

  element `101010207` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 4, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 120005 `(IF(self.HERO_GRADE>L,T,F))/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 2nd string: entry skill buff package — new*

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

  element `101010215` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 2nd string: entry skill adds 4 stacks — Original 206*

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

  element `101010214` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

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
  *Developer note (machine-translated): Entry skill bullet hit*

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

  element `101010178` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Heavy attack derived weak: pull enemies — Displacement element*

  | Lv | duration |
  |---|---|
  | 1 | 0.15 s |
  | 2 | 0.15 s |
  | 3 | 0.15 s |
  | 4 | 0.15 s |
  | 5 | 0.15 s |
  | 6 | 0.15 s |
  | 7 | 0.15 s |
  | 8 | 0.15 s |
  | 9 | 0.15 s |
  | 10 | 0.15 s |
  | 11 | 0.15 s |
  | 12 | 0.15 s |

  <details><summary>raw data</summary>

  element `101010133` (ConfigTDisplacementElementParams) · combineType Cover, combineNumber -1, elementType DisplacementElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Entry skill bullet final hit*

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

  element `101010177` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Consume 1 stack of wind Tuning — 1*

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

  element `101010210` (ConfigTConsumePackElementParams) · combineType Coexist, elementType ConsumePackElement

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

### Everlasting Jade Light — passive

<img src="../img/skill/tex_icon_skill_101010_05_2.png" width="48" alt="">

id `10101061` · JP 玉光尽きず · internal 星赐

Using a Charged Attack, enhanced Charged Attack, Special Charged Attack, enhanced Special Charged Attack, Perfect Parry, Starflash Switch, or Star Apex Ultimate increases own ATK by 4% for 8s. Max 4 stacks. While "Fate Binding" is active, increases own EX Power by 25%.

*Where she has walked, a hundred flowers burst into bloom when spring comes.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Passive 1 mark*

  duration: 1

  <details><summary>raw data</summary>

  element `101010205` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

### Passive Skill 2 — passive

<img src="../img/skill/tex_icon_skill_101003_00_2.png" width="48" alt="">

id `10101062` · JP パッシブスキル2 · internal 被动技能2
