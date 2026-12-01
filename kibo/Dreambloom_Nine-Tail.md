# Dreambloom Nine-Tail

<img src="../img/kibo/500611.png" width="256" alt="Dreambloom Nine-Tail">

JP 夢華の九尾 · id `500611` · element Fire Attribute, Wind · tier 6 · race Unique, Beast · role Support

> Very few Silkbloom Spiritfox evolve into Dreambloom Nine-Tail. It takes years of training, but it also takes a mysterious "Bond." Every tie, feeling, and event in the world is a Chance Encounter that can further the Nine-Tail clan's training. Even after becoming a Dreambloom Nine-Tail and mastering transformation, it never stops forging bonds as part of that training.

[← index](../README.md) · [Kibo Arena version](../arena/Dreambloom_Nine-Tail.md)

## Evolution

| <img src="../img/kibo/500609.png" width="96" alt=""><br>[Jadefox](../kibo/Jadefox.md) | → Lv40 | <img src="../img/kibo/500610.png" width="96" alt=""><br>[Silkbloom Spiritfox](../kibo/Silkbloom_Spiritfox.md) | → Lv60 | <img src="../img/kibo/500611.png" width="96" alt=""><br>**Dreambloom Nine-Tail** |
|---|---|---|---|---|

## Farm jobs

[all farm jobs](../farm/README.md) · [home talents](../home-talents/README.md) · [ranch materials](../materials/README.md)

*Starting job score range; each Kibo rolls a score in it, which then grows with job experience up to a per-Kibo limit set by the server (not in the game files).*

| job | starting score |
|---|---|
| [Kindling](../farm/README.md#kindling) | 10–70 |

Home talents: [Innate Refiner](../home-talents/Innate_Refiner.md) I–III, [Reliable Light Eater](../home-talents/Reliable_Light_Eater_300303.md) I–III, [Refining Pioneer](../home-talents/Refining_Pioneer.md) I–III

### Ranch materials

[all ranch materials](../materials/README.md)

*From `pet_home_talent.farmProducts` → `home_drop` (`dropTime` in seconds; per hour = amount × 3600 / dropTime, as the game computes it).*

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | material | per drop | every | per hour |
|---|---|---|---|---|
| <img src="../img/material/302019.png" width="48" alt=""> | [Beast Spirit Horn](../materials/Beast_Spirit_Horn.md) | 1 | 12 min | 5 |
| <img src="../img/material/302012.png" width="48" alt=""> | [Soft Down](../materials/Soft_Down.md) | 1 | 12 min | 5 |

## Special Skill

### Crimson Duskfire — Special Skill

<img src="../img/skill/tex_icon_petskill_500611_01_1.png" width="48" alt="">

id `50061101` · JP 緋霞熾炎 · internal 绯霞炽炎 · element Fire Attribute

Gathers flames and attacks enemies for Fire DMG. Grants all allies "Bond" and 1 Fire Mark. "Bond": Increases Fire DMG dealt. "Interwoven Bonds": Gained when "Bond" reaches 9 stacks. Further increases Fire DMG dealt.

> Gathers 9 flames to attack enemies, dealing {0} of ATK as Fire DMG per 1 flame that hits. Grants all allies 1 Fire Mark and 3 stacks of "Bond". If "Interwoven Bonds" is already active, fires 3 additional enhanced spirit fox flames, dealing {1} of ATK as Fire DMG per 1 flame to enemies in the area. "Bond": Increases Fire DMG dealt by {2} per 1 stack, plus {3} for every 100 base EX Power of the inflicting Kibo, up to {4}, for 16s. "Interwoven Bonds": Gained at 9 stacks of "Bond". Increases Fire DMG dealt by an additional {5}.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} |
|---|---|---|---|---|---|---|
| 1 | 180.9% | 251.3% | 0.3% | 0.2% | 3% | 5% |
| 2 | 217.1% | 301.5% | 0.3% | 0.2% | 3% | 5% |
| 3 | 271.4% | 376.9% | 0.3% | 0.2% | 3% | 5% |
| 4 | 325.7% | 452.3% | 0.3% | 0.2% | 3% | 5% |
| 5 | 361.8% | 502.6% | 0.3% | 0.2% | 3% | 5% |

**Cooldown in battle:** 18 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invincible during pet ultimate*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `600041` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to damage*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `600042` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to control and knock-up*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Battle gamepad vibration-Pet-Ultimate-Medium — L3, 0.3s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512001` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174004` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 9, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] Effect - Fire Attribute Damage Increase — 0.3% + (0.18% per 100 own Tuning Strength), up to 3%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | min(300, 30 + 18% of base MASTERY[4] of source) |
  | 2 | -1 (as stored) | min(300, 30 + 18% of base MASTERY[4] of source) |
  | 3 | -1 (as stored) | min(300, 30 + 18% of base MASTERY[4] of source) |
  | 4 | -1 (as stored) | min(300, 30 + 18% of base MASTERY[4] of source) |
  | 5 | -1 (as stored) | min(300, 30 + 18% of base MASTERY[4] of source) |

  <details><summary>raw data</summary>

  element `520174002` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 9, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>0,10000,0)`
  - then applies element `520174009`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (1-3 stacks)*
  - then applies element `520174006`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 3 stacks*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |
  | 2 | -1 (as stored) |
  | 3 | -1 (as stored) |
  | 4 | -1 (as stored) |
  | 5 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520174005` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (1-3 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174009` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 3 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>3,10000,0)`
  - then applies element `520174010`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (4-6 stacks)*
  - then applies element `520174007`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 6 stacks*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174006` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (4-6 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174010` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (1-3 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `520174015` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 6 stacks*
  - condition 13 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>6,10000,0)`
  - then applies element `520174011`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (7-9 stacks)*
  - then applies element `520174008`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - 9 stacks*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174007` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (7-9 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174011` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (4-6 stacks)*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `520174016` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - 9 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>8,10000,0)`
  - then applies element `520174012`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond Formed] buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174008` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed] buff*

  | Lv | duration |
  |---|---|
  | 1 | 16 s |
  | 2 | 16 s |
  | 3 | 16 s |
  | 4 | 16 s |
  | 5 | 16 s |

  <details><summary>raw data</summary>

  element `520174012` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed!] Effect - Fire Attribute Damage Increase — 5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |
  | 2 | -1 (as stored) | 500 |
  | 3 | -1 (as stored) | 500 |
  | 4 | -1 (as stored) | 500 |
  | 5 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `520174003` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Stack** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Attribute Resonance — Self*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |
  | 2 | -0.001 s |
  | 3 | -0.001 s |
  | 4 | -0.001 s |
  | 5 | -0.001 s |

  <details><summary>raw data</summary>

  element `150` (ConfigTStackElementParams) · combineType Overlying, combineNumber 5, elementType StackElement, stackTextCount 10

  duration: formula 5 `A` (ms)

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire Resonance ATK boost ATK boost — ATK boost*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 0.5% |
  | 2 | -1 (as stored) | 0.5% |
  | 3 | -1 (as stored) | 0.5% |
  | 4 | -1 (as stored) | 0.5% |
  | 5 | -1 (as stored) | 0.5% |

  <details><summary>raw data</summary>

  element `151` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dreambloom Nine-Tail - Crimson Blaze Fireball - Damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 180.9% of current ATK[0] of self |
  | 2 | none | 217.1% of current ATK[0] of self |
  | 3 | none | 271.4% of current ATK[0] of self |
  | 4 | none | 325.7% of current ATK[0] of self |
  | 5 | none | 361.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500611000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#18090\|2#0\|7#10000`

  Lv2: valueParam `1#21710\|2#0\|7#10000`

  Lv3: valueParam `1#27140\|2#0\|7#10000`

  Lv4: valueParam `1#32570\|2#0\|7#10000`

  Lv5: valueParam `1#36180\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Crimson Spirit Flame - Enhanced Bullet Explosion Damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.3% of current ATK[0] of self |
  | 2 | none | 301.5% of current ATK[0] of self |
  | 3 | none | 376.9% of current ATK[0] of self |
  | 4 | none | 452.3% of current ATK[0] of self |
  | 5 | none | 502.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500611002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#25130\|2#0\|7#10000`

  Lv2: valueParam `1#30150\|2#0\|7#10000`

  Lv3: valueParam `1#37690\|2#0\|7#10000`

  Lv4: valueParam `1#45230\|2#0\|7#10000`

  Lv5: valueParam `1#50260\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

## Skills

### Homing Fireball — Skill

<img src="../img/skill/tex_icon_petskill_501001_1.png" width="48" alt="">

id `501004` · JP 追尾する火球 · internal 追踪火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing up to {0} of ATK as Fire DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.1% | 0% | 0% |
| 3 | 32.7% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.8% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Small Fireball Triple - damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 7.3% of current ATK[0] of self |
  | 2 | none | 8.7% of current ATK[0] of self |
  | 3 | none | 10.9% of current ATK[0] of self |
  | 4 | none | 13.1% of current ATK[0] of self |
  | 5 | none | 14.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50100403` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#730\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#870\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#1090\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#1310\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#1460\|2#0\|3#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Scatter - damage — 17%-Fire attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 19.4% of current ATK[0] of self |
  | 2 | none | 23.3% of current ATK[0] of self |
  | 3 | none | 29.1% of current ATK[0] of self |
  | 4 | none | 35% of current ATK[0] of self |
  | 5 | none | 38.8% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50701315` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1940\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2330\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2910\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3500\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#3880\|2#0\|3#0\|7#10000`

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn buff*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

  <details><summary>raw data</summary>

  element `51000117` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 3, elementType BuffElement

  </details>

- **Trigger** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn - Damage Trigger — Triggers every 0.5s*
  - then applies element `51000108`: **Damage** · re-apply: coexist (共存) — *Developer note (machine-translated): [Final] Flame Scatter - Burn Damage — 10% - Fire element*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |
  | 2 | 6 s |
  | 3 | 6 s |
  | 4 | 6 s |
  | 5 | 6 s |

  <details><summary>raw data</summary>

  element `51000109` (ConfigTTriggerElementParams) · combineType Overlying, combineNumber 3, exitBattleClear True, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Flame Scatter - Burn Damage — 10% - Fire element*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK[0] of self |
  | 2 | none | 10% of current ATK[0] of self |
  | 3 | none | 10% of current ATK[0] of self |
  | 4 | none | 10% of current ATK[0] of self |
  | 5 | none | 10% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `51000108` (ConfigTDamageElementParams) · combineType Coexist, combineNumber 1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600017` Fx

</details>

### Charged Blast — Skill

<img src="../img/skill/tex_icon_PetSkillPool_504083_2.png" width="48" alt="">

id `504083` · JP チャージ噴出 · internal 蓄能喷涌 · element Wind

Fires 1 beam, dealing Wind DMG to each enemy in its path.

> Fires 1 beam forward, dealing up to {0} of ATK as Wind DMG per 1 hit to each enemy in its path.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.3% | 0% | 0% |
| 2 | 25.6% | 0% | 0% |
| 3 | 32% | 0% | 0% |
| 4 | 38.3% | 0% | 0% |
| 5 | 42.6% | 0% | 0% |

**Cooldown in battle:** 17 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Wind Laser - Base Damage — 35% - Wind Attribute - Physical*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 21.3% of current ATK[0] of self |
  | 2 | none | 25.6% of current ATK[0] of self |
  | 3 | none | 32% of current ATK[0] of self |
  | 4 | none | 38.3% of current ATK[0] of self |
  | 5 | none | 42.6% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `50408301` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2130\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2560\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#3200\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#3830\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#4260\|2#0\|3#0\|7#10000`

  </details>

## Co-op Attack

### Dreambloom Nine-Tail's Strike — Co-op Attack

<img src="../img/skill/tex_icon_skill_petbreakatk_1.png" width="48" alt="">

id `50061104` · JP 夢華の九尾の打撃 · internal 九尾击打 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Dreambloom Nine-Tail Combined Attack Skill (Break) Damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 251.1% of current ATK[0] of self |
  | 2 | none | 351.6% of current ATK[0] of self |
  | 3 | none | 452% of current ATK[0] of self |
  | 4 | none | 552.5% of current ATK[0] of self |
  | 5 | none | 652.9% of current ATK[0] of self |

  <details><summary>raw data</summary>

  element `500611003` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#25110\|2#0\|7#10000`

  Lv2: valueParam `1#35160\|2#0\|7#10000`

  Lv3: valueParam `1#45200\|2#0\|7#10000`

  Lv4: valueParam `1#55250\|2#0\|7#10000`

  Lv5: valueParam `1#65290\|2#0\|7#10000`

  </details>

<details><summary>visual-only effects (1)</summary>

`600015` Fx

</details>

## World / fixed-slot skills

### 火-解密技能 — world skill: Attack

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Fire attribute puzzle — 35%*

  duration: 1 · damage: none

  <details><summary>raw data</summary>

  element `500045004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-火 — world skill: Mining

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700101`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-火 — world skill: Swift Step

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700201`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-火 — slot 506

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700301`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 风-解密技能 — slot 507

id `504101` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡-沟通-风 — slot 508

<img src="../img/skill/tex_icon_petskill_501007_0.png" width="48" alt="">

id `700103`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50061103`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Interwoven Bonds — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `520174` · JP 繋がる縁 · internal 结缘

Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

> Each skill use grants all allies "Bond", increasing Fire DMG dealt by 0.3% per 1 stack, plus 0.2% for every 100 base EX Power the inflicter has. The bonus per 1 stack is capped at 3% and lasts 16s. At 9 stacks, grants "Interwoven Bonds", increasing Fire DMG dealt by an additional 5%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - Trigger — After casting ultimate or normal skill, stack 1 layer of [Bond]*
  - condition 11 with param 13
  - condition 11 with param 15
  - then applies element `520174004`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff*
  - then applies element `520174004`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff*
  - then applies element `520174005`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*
  - then applies element `520174005`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*

  duration: 1

  <details><summary>raw data</summary>

  element `520174001` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff*

  duration: 1

  <details><summary>raw data</summary>

  element `520174004` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 9, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] Effect - Fire Attribute Damage Increase — 0.3% + (0.18% per 100 own Tuning Strength), up to 3%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `520174002` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 9, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 2061 `F_MIN(B,(source.MASTERY[4]*A)/10000+H)`

  Lv1: valueParam `1#1800\|2#300\|7#10000\|8#30`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 0 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>0,10000,0)`
  - then applies element `520174009`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (1-3 stacks)*
  - then applies element `520174006`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 3 stacks*

  duration: 1

  <details><summary>raw data</summary>

  element `520174005` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (1-3 stacks)*

  duration: 1

  <details><summary>raw data</summary>

  element `520174009` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 3 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>3,10000,0)`
  - then applies element `520174010`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (4-6 stacks)*
  - then applies element `520174007`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - greater than 6 stacks*

  duration: 1

  <details><summary>raw data</summary>

  element `520174006` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (4-6 stacks)*

  duration: 1

  <details><summary>raw data</summary>

  element `520174010` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (1-3 stacks)*

  duration: 1

  <details><summary>raw data</summary>

  element `520174015` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - greater than 6 stacks*
  - condition 13 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>6,10000,0)`
  - then applies element `520174011`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond] buff display (7-9 stacks)*
  - then applies element `520174008`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - detect stack count trigger - 9 stacks*

  duration: 1

  <details><summary>raw data</summary>

  element `520174007` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond] buff display (7-9 stacks)*

  duration: 1

  <details><summary>raw data</summary>

  element `520174011` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - remove buff display (4-6 stacks)*

  duration: 1

  <details><summary>raw data</summary>

  element `520174016` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - detect stack count trigger - 9 stacks*
  - condition 7 with param 520174004
  - chance roll: formula 1007 `IF(self.ELEMENT_LAYERS[J]>K,G,0)` → `IF(self.ELEMENT_LAYERS[520174004]>8,10000,0)`
  - then applies element `520174012`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond Formed] buff*

  duration: 1

  <details><summary>raw data</summary>

  element `520174008` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed] buff*

  duration: 1

  <details><summary>raw data</summary>

  element `520174012` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **FIRE_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed!] Effect - Fire Attribute Damage Increase — 5%*

  duration: 1 · amount: -1 (as stored)

  <details><summary>raw data</summary>

  element `520174003` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 1, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0\|7#10000\|8#500`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - Bond Formed Tail Visual Trigger - Menghua Nine-Tailed Fox*
  - condition 7 with param 520174012
  - then applies element `520174021`: **Buff** · re-apply: stack (叠加) — *Developer note (machine-translated): Bond - [Bond Formed] Tail Visual - Menghua Nine-Tailed Fox*
  - then applies element `520174025`: **Switch Skill Index** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Bond - Bond Formed Switch Ultimate Sub-skill - Menghua Nine-Tailed Fox — Switch to enhanced form*

  duration: 1

  <details><summary>raw data</summary>

  element `520174018` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, exitBattleClear True, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): Bond - [Bond Formed] Tail Visual - Menghua Nine-Tailed Fox*

  duration: 1

  <details><summary>raw data</summary>

  element `520174021` (ConfigTBuffElementParams) · maxCount -1, combineType Overlying, combineNumber 1, elementType BuffElement

  </details>

- **Switch Skill Index** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bond - Bond Formed Switch Ultimate Sub-skill - Menghua Nine-Tailed Fox — Switch to enhanced form*

  duration: 1

  <details><summary>raw data</summary>

  element `520174025` (ConfigTSwitchSkillIndexElementParams) · combineType Cover, elementType SwitchSkillIndexElement

  </details>

[other Kibo with this trait](../traits/Interwoven_Bonds.md)

### Flammable Body — Trait

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101226` · JP 引火体質 · internal 引火体质

Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

> Dealing DMG has a 10% chance to also inflict "Burn" on enemies. Deals Fire DMG equal to 4% of ATK every 1s for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ignite — Special skill damage has a 30% chance to apply Burn.*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>9000,1,0)` = **9.99%** chance
  - then applies element `14002`: **Dot Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Dot damage generic burn*

  duration: 1

  <details><summary>raw data</summary>

  element `510122601` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  Lv1: valueParam `1#0\|2#0`

  </details>

- **Dot Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dot damage generic burn*

  duration: 1 · damage: 16 s

  <details><summary>raw data</summary>

  element `14002` (ConfigTDotDamageElementParams) · maxCount -1, combineType Cover, combineNumber 1, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

[other Kibo with this trait](../traits/Flammable_Body.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Blazing Sun](../factors/Blazing_Sun.md) (`536020`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Single-Minded I](../factors/Single-Minded_I.md) (`533067`)
- Recommended: [Single-Minded II](../factors/Single-Minded_II.md) (`533068`)
- Recommended: [Single-Minded III](../factors/Single-Minded_III.md) (`533069`)
- Recommended: [Insightful I](../factors/Insightful_I.md) (`533097`)
- Recommended: [Insightful II](../factors/Insightful_II.md) (`533098`)
- Recommended: [Insightful III](../factors/Insightful_III.md) (`533099`)
- Recommended: [Competitive I](../factors/Competitive_I.md) (`533010`)
- Recommended: [Competitive II](../factors/Competitive_II.md) (`533011`)
- Recommended: [Competitive III](../factors/Competitive_III.md) (`533012`)
- Recommended: [Formidable I](../factors/Formidable_I.md) (`533034`)
- Recommended: [Formidable II](../factors/Formidable_II.md) (`533035`)
- Recommended: [Formidable III](../factors/Formidable_III.md) (`533036`)
- Recommended: [Gentle I](../factors/Gentle_I_533082.md) (`533082`)
- Recommended: [Gentle II](../factors/Gentle_II_533083.md) (`533083`)
- Recommended: [Gentle III](../factors/Gentle_III_533084.md) (`533084`)
- Recommended: [Vigorous I](../factors/Vigorous_I.md) (`533085`)
- Recommended: [Vigorous II](../factors/Vigorous_II.md) (`533086`)
- Recommended: [Vigorous III](../factors/Vigorous_III.md) (`533087`)
