# Minamoto Chiyo

<img src="../img/char/104001.png" width="256" alt="Minamoto Chiyo">

JP 源千代 · id `104001` · element Dark · rarity 4 · role Attacker, Consume Mark

> This meeting was never part of my plan, yet it feels destined. As long as we share a purpose, both I and my sword are yours to count on.

[← characters](README.md) · [index](../README.md)

Exclusive Kibo: [Goldleaf Oni](../kibo/Goldleaf_Oni.md)

## Skills

*In the order of the character's skill list (`hero.skillSystem`); the game treats the first four as the upgradable skills.*

### Wild Blade: Realm Sever — upgradable skill

<img src="../img/skill/tex_icon_skill_104001_00_9.png" width="48" alt="">

id `10400101` · JP 乱刀・断界 · internal 源千代_普通攻击

[Normal Attack] Performs a combo of up to 5 hits, dealing up to {0} of ATK as Dark DMG to enemies. On the 3rd hit, press Attack up to 4 times to consume up to 4 stacks of "Hellfire" and trigger linked attacks from "Demon Hand". On the 4th hit, can consume 1 stack of "Hellfire" to trigger a linked attack from "Demon Hand". On the 5th hit, can also consume 1 stack of "Hellfire" to trigger a linked attack from "Demon Hand". Linked attacks from "Demon Hand" deal {1} of ATK as Dark DMG. After the 5th hit, the next Charged Attack charges faster. Switching the active character does not interrupt the 5th hit.  [Charged Attack] Charges in place and attacks. Can charge up to 2 stages. Stage 1: Deals up to {2} of ATK as Dark DMG. Stage 2: Deals up to {3} of ATK as Dark DMG. On hit, gains 3 stacks of "Hellfire", up to 6. Charges faster after performing the 5th Normal Attack hit or landing a Star Echo Skill or Star Apex Ultimate. Increases Stagger RES and reduces DMG taken by 80% while charging with this reduction in effect. Switching the active character does not interrupt this skill.  [Dash Attack] Deals {4} of ATK as Dark DMG.  [Jump Attack] Deals {5} of ATK as Dark DMG. Chiyo is Invincible during a Jump Attack chained from a counter. Can consume 1 stack of "Hellfire" to trigger a linked attack from "Demon Hand", dealing {6} of ATK as Dark DMG.

*Strike down evil and cut through wickedness in a flurry of blades.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 1 - no attribute — Damage base*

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

  element `104001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510008` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger normal attack 3 — Trigger normal attack 3*
  - condition 13 with param 104001491

  duration: 2 s (all levels)

  <details><summary>raw data</summary>

  element `104001502` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Resonance Echo consumption — Resonance Echo group consumption*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001240` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 3 - no attribute — Damage base*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `104001108` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 3 - no attribute — Damage base*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `104001241` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Resonance Echo group consumption — Resonance Echo group consumption*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001242` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 3 - no attribute — Damage base*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `104001106` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 3 - no attribute — Damage base*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `104001243` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Resonance Echo group consumption — Resonance Echo group consumption*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001244` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 3 - no attribute — Damage base*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `104001097` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 3 - no attribute — Damage base*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `104001245` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Resonance Echo group consumption — Resonance Echo group consumption*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001332` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 3 - no attribute — Damage base*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `104001333` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 3 - no attribute — Damage base*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `104001334` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Consume Pack** · re-apply: coexist (共存)
  *Developer note (machine-translated): Resonance Echo group consumption — Resonance Echo group consumption*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001335` (ConfigTConsumePackElementParams) · combineType Coexist, combineNumber -1, elementType ConsumePackElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 3 - no attribute — Damage base*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `104001336` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Normal attack 3 - no attribute — Damage base*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `104001337` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

<details><summary>visual-only effects (4)</summary>

`104001021` Fx, `104001012` FreezeFrame, `104001020` Fx, `104001096` FreezeFrame

</details>

### Instant Hundred Slashes — upgradable skill

<img src="../img/skill/tex_icon_skill_104001_03_9.png" width="48" alt="">

id `10400112` · JP 刹那百連斬 · internal 源千代_暗影剑气

[Star Echo Skill] Deals {0} of ATK as Dark DMG to enemies. When this skill hits an enemy, gains 3 stacks of "Hellfire" (max 6 stacks) and 1 Dark Mark. Hitting an enemy shortens the time needed to charge the next Charged Attack. Switching the active character does not interrupt this skill.  [Star Link Attack] Deals {1} of ATK as Dark DMG.

*Countless hours of practice, all for the winning blow.*

**Cooldown in battle:** 10 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill damage 1 — Damage base*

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

  element `104001168` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - heavy hit — L5, 0.5s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510010` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sub-skill element — Modify sub-skill index*

  duration: -1 (as stored) (all levels)

  <details><summary>raw data</summary>

  element `104001340` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Add ghost fire*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001582` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ghost fire 1 — Ghost fire 1*

  duration: -1 (as stored) (all levels)

  <details><summary>raw data</summary>

  element `104001132` (ConfigTBuffElementParams) · time -1, combineType Overlying, combineNumber 6, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group selection*

  duration: -1 (as stored) (all levels)

  <details><summary>raw data</summary>

  element `104001568` (ConfigTTrackGroupSelectElementParams) · time -1, combineType Cover, elementType TrackGroupSelectElement

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fixed String 1 crit rate — Fixed String 1 crit rate*

  duration: 15 s · amount: 500 (all levels)

  <details><summary>raw data</summary>

  element `104001605` (ConfigTChangePropertyElementParams) · time 15000, combineType Overlying, combineNumber 6, frequency 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dark attribute resonance — Self*

  duration: -0.001 s (all levels)

  <details><summary>raw data</summary>

  element `450` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **None flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): All-attribute damage bonus*

  duration: -1 (as stored) · amount: 200 (all levels)

  <details><summary>raw data</summary>

  element `452` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 5, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fixed String 1 normal attack speed up — Fixed String 1 normal attack speed up*

  duration: 5 s (all levels)

  <details><summary>raw data</summary>

  element `104001630` (ConfigTBuffElementParams) · time 5000, combineType Cover, combineNumber -1, frequency 1, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Skill damage 1 — Damage base*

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

  element `104001117` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Battle gamepad vibration - fire shot — L2, about 0.2s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510003` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fixed String 1 ghost fire*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001594` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fixed String 2 normal attack speed up — Fixed String 2 normal attack speed up*

  duration: 5 s (all levels)

  <details><summary>raw data</summary>

  element `104001140` (ConfigTBuffElementParams) · time 5000, combineType Cover, combineNumber -1, frequency 1, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Weapon light effect — Weapon light effect*

  duration: 15 s (all levels)

  <details><summary>raw data</summary>

  element `104001175` (ConfigTBuffElementParams) · time 15000, combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Add ghost fire*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001580` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

<details><summary>visual-only effects (7)</summary>

`104001338` FreezeFrame, `104001118` Fx, `104001178` Fx, `104001016` FreezeFrame, `104001158` Fx, `104001015` Fx, `104001114` FreezeFrame

</details>

### Hazy Shadow Draw — upgradable skill

<img src="../img/skill/tex_icon_skill_104001_01_9.png" width="48" alt="">

id `10400113` · JP 朧影抜刀 · internal 源千代_暗影居合

[Star Apex Ultimate] Deals {0} of ATK as Dark DMG to enemies. On hit, gains 4 stacks of "Hellfire" (max 6 stacks) and 2 Dark Marks. When the Star Apex Ultimate hits an enemy, shortens the time needed to charge the next Charged Attack.

*Cut through doubt and unleash every technique.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate attack 1 — Slash phase*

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

  element `104001095` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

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
  *Developer note (machine-translated): Battle gamepad vibration - fire shot — L2, about 0.2s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510003` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Weapon light effect — Weapon light effect*

  duration: 15 s (all levels)

  <details><summary>raw data</summary>

  element `104001175` (ConfigTBuffElementParams) · time 15000, combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sub-skill element — Modify sub-skill index*

  duration: -1 (as stored) (all levels)

  <details><summary>raw data</summary>

  element `104001340` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, combineNumber -1, elementType SwitchSkillIndexElement

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Add ghost fire*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001583` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ghost fire 1 — Ghost fire 1*

  duration: -1 (as stored) (all levels)

  <details><summary>raw data</summary>

  element `104001132` (ConfigTBuffElementParams) · time -1, combineType Overlying, combineNumber 6, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group selection*

  duration: -1 (as stored) (all levels)

  <details><summary>raw data</summary>

  element `104001568` (ConfigTTrackGroupSelectElementParams) · time -1, combineType Cover, elementType TrackGroupSelectElement

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fixed String 1 crit rate — Fixed String 1 crit rate*

  duration: 15 s · amount: 500 (all levels)

  <details><summary>raw data</summary>

  element `104001605` (ConfigTChangePropertyElementParams) · time 15000, combineType Overlying, combineNumber 6, frequency 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dark attribute resonance — Self*

  duration: -0.001 s (all levels)

  <details><summary>raw data</summary>

  element `450` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **None flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): All-attribute damage bonus*

  duration: -1 (as stored) · amount: 200 (all levels)

  <details><summary>raw data</summary>

  element `452` (ConfigTChangePropertyElementParams) · time -1, combineType Overlying, combineNumber 5, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate burst 1 — Sheathe phase*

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

  element `104001014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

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

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate attack 1 — Slash phase*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 200% of current ATK[0] of self |
  | 2 | none | 220% of current ATK[0] of self |
  | 3 | none | 240% of current ATK[0] of self |
  | 4 | none | 260% of current ATK[0] of self |
  | 5 | none | 280% of current ATK[0] of self |
  | 6 | none | 300% of current ATK[0] of self |
  | 7 | none | 320% of current ATK[0] of self |
  | 8 | none | 340% of current ATK[0] of self |
  | 9 | none | 360% of current ATK[0] of self |
  | 10 | none | 380% of current ATK[0] of self |
  | 11 | none | 400% of current ATK[0] of self |
  | 12 | none | 420% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `104001572` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#20000\|7#10000`

  Lv2: valueParam `1#22000\|7#10000`

  Lv3: valueParam `1#24000\|7#10000`

  Lv4: valueParam `1#26000\|7#10000`

  Lv5: valueParam `1#28000\|7#10000`

  Lv6: valueParam `1#30000\|7#10000`

  Lv7: valueParam `1#32000\|7#10000`

  Lv8: valueParam `1#34000\|7#10000`

  Lv9: valueParam `1#36000\|7#10000`

  Lv10: valueParam `1#38000\|7#10000`

  Lv11: valueParam `1#40000\|7#10000`

  Lv12: valueParam `1#42000\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - heavy hit — L5, 0.5s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510010` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate attack 1 — Slash phase*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 500% of current ATK[0] of self |
  | 2 | none | 550% of current ATK[0] of self |
  | 3 | none | 600% of current ATK[0] of self |
  | 4 | none | 650% of current ATK[0] of self |
  | 5 | none | 700% of current ATK[0] of self |
  | 6 | none | 750% of current ATK[0] of self |
  | 7 | none | 800% of current ATK[0] of self |
  | 8 | none | 850% of current ATK[0] of self |
  | 9 | none | 900% of current ATK[0] of self |
  | 10 | none | 950% of current ATK[0] of self |
  | 11 | none | 1000% of current ATK[0] of self |
  | 12 | none | 1050% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `104001011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#50000\|7#10000`

  Lv2: valueParam `1#55000\|7#10000`

  Lv3: valueParam `1#60000\|7#10000`

  Lv4: valueParam `1#65000\|7#10000`

  Lv5: valueParam `1#70000\|7#10000`

  Lv6: valueParam `1#75000\|7#10000`

  Lv7: valueParam `1#80000\|7#10000`

  Lv8: valueParam `1#85000\|7#10000`

  Lv9: valueParam `1#90000\|7#10000`

  Lv10: valueParam `1#95000\|7#10000`

  Lv11: valueParam `1#100000\|7#10000`

  Lv12: valueParam `1#105000\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fixed String 6 normal attack speed up — Fixed String 6 normal attack speed up*

  duration: 5 s (all levels)

  <details><summary>raw data</summary>

  element `104001607` (ConfigTBuffElementParams) · time 5000, combineType Cover, combineNumber -1, frequency 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fixed String 6 trigger — Fixed String 6 trigger*
  - condition 13 with param 104001132
  - then applies element `104001602`: **Layer Control** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Fixed String 6 ghost fire*
  - then applies element `104001603`: **Immune** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Fixed String 6 effect removed*

  duration: -1 (as stored) (all levels)

  <details><summary>raw data</summary>

  element `104001601` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fixed String 6 ghost fire*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001602` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fixed String 6 effect removed*

  duration: 0.05 s (all levels)

  <details><summary>raw data</summary>

  element `104001603` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Ultimate attack 1 — Slash phase*

  duration: none · damage: 10% of current ATK[0] of self (all levels)

  <details><summary>raw data</summary>

  element `104001368` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fixed String 2 normal attack speed up — Fixed String 2 normal attack speed up*

  duration: 5 s (all levels)

  <details><summary>raw data</summary>

  element `104001140` (ConfigTBuffElementParams) · time 5000, combineType Cover, combineNumber -1, frequency 1, elementType BuffElement

  </details>

<details><summary>visual-only effects (4)</summary>

`104001573` Fx, `104001338` FreezeFrame, `104001574` FreezeFrame, `104001579` Fx

</details>

### Flowing Blade: Shadow Form — upgradable skill

<img src="../img/skill/tex_icon_skill_104001_07_9.png" width="48" alt="">

id `10400121` · JP 流刀・化影 · internal 入场技能

[Starflash Switch] Triggers when entering the field. Deals {0} of ATK as Dark DMG to enemies and gains 2 stacks of "Hellfire" on hit.  [Counter Attack] Deals {1} of ATK as Dark DMG. Press Attack while leaping to perform a Follow-up Jump Attack. Grants Invincible during the Follow-up Jump Attack.  [Perfect Parry] Guard against an attack and counter, dealing {2} of ATK as Dark DMG. On hit, gains 2 stacks of "Hellfire", up to 6. A Normal Attack used at this point starts from the 3rd hit.

*Even a blade drawn later can strike first.*

**Cooldown in battle:** 24 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Heavy attack - attack hit count 1 — Damage base*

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

  element `104001446` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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
  *Developer note (machine-translated): Battle gamepad vibration - heavy hit — L5, 0.5s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510010` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Add ghost fire*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001593` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Ghost fire 1 — Ghost fire 1*

  duration: -1 (as stored) (all levels)

  <details><summary>raw data</summary>

  element `104001132` (ConfigTBuffElementParams) · time -1, combineType Overlying, combineNumber 6, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group selection*

  duration: -1 (as stored) (all levels)

  <details><summary>raw data</summary>

  element `104001568` (ConfigTTrackGroupSelectElementParams) · time -1, combineType Cover, elementType TrackGroupSelectElement

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fixed String 1 crit rate — Fixed String 1 crit rate*

  duration: 15 s · amount: 500 (all levels)

  <details><summary>raw data</summary>

  element `104001605` (ConfigTChangePropertyElementParams) · time 15000, combineType Overlying, combineNumber 6, frequency 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Layer Control** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fixed String 1 add ghost fire — Fixed String 1 add ghost fire*

  duration: none (all levels)

  <details><summary>raw data</summary>

  element `104001599` (ConfigTLayerControlElementParams) · combineType Cover, elementType LayerControlElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Heavy attack - attack hit count 1 — Damage base*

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

  element `104001452` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration - fire shot — L2, about 0.2s*

  duration: 1 s (all levels)

  <details><summary>raw data</summary>

  element `510003` (ConfigTBuffElementParams) · time 1000, combineType Cover, elementType BuffElement

  </details>

<details><summary>visual-only effects (3)</summary>

`104001447` Fx, `104001448` FreezeFrame, `104001453` Fx

</details>

### Bladeheart: Clarity — passive

<img src="../img/skill/tex_icon_skill_104001_05_9.png" width="48" alt="">

id `10400161` · JP 刃心・澄明 · internal 星赐

While holding at least 2 Dark Marks, increases "Demon Hand" DMG by 50%.

*When the mind is as clear as a mirror and as still as water, the blade shines of its own accord.*

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attack increased — Attack increased*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `104001298` (ConfigTBuffElementParams) · time -1, combineType Cover, combineNumber -1, frequency 1, elementType BuffElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Buff*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `104001569` (ConfigTBuffElementParams) · time -1, combineType Cover, elementType BuffElement

  </details>

- **Track Group Select** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Track group selection*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `104001570` (ConfigTTrackGroupSelectElementParams) · time -1, combineType Cover, elementType TrackGroupSelectElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Story trigger — Story trigger*
  - condition 13 with param 400093999

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `104001620` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Sustained Block] hit-targeting Buff marker*

  duration: 0.1 s

  <details><summary>raw data</summary>

  element `65` (ConfigTBuffElementParams) · time 100, combineType Cover, elementType BuffElement

  </details>

### Bladeheart: Clarity — passive

<img src="../img/skill/tex_icon_skill_104001_06_9.png" width="48" alt="">

id `10400162` · JP 刃心・澄明 · internal 被动技能2

While holding at least 2 Dark Marks, increases "Demon Hand" DMG by 50%.

*When the mind is as clear as a mirror and as still as water, the blade shines of its own accord.*
