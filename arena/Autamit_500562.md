# Autamit — Kibo Arena

JP オータミット · id `500562` · element Earth · tier 0 · race Fantasy, Automaton · role Attack

[← Autamit](../kibo/Autamit_500562.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Rock Spike — Skill

id `5060011` · JP 岩錐 · internal 岩锥 · element Earth

Fires 3 stone spikes in succession, dealing Earth DMG to enemies.

> Fires 3 stone spikes forward in succession, dealing Earth DMG equal to 20% of ATK per 1 spike to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rock Spike - Damage — 20% - Earth Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |
  | 2 | none | 20% of current ATK of self |
  | 3 | none | 20% of current ATK of self |
  | 4 | none | 20% of current ATK of self |
  | 5 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `506001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv2: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv3: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv4: valueParam `1#2000\|2#0\|3#0\|7#10000`

  Lv5: valueParam `1#2000\|2#0\|3#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Fireball - damage — 35% - fire attribute - magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |
  | 2 | none | 35% of current ATK of self |
  | 3 | none | 35% of current ATK of self |
  | 4 | none | 35% of current ATK of self |
  | 5 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `50101904` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rock Throw - Damage — 160%-Earth attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `50600312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Scythe Storm — Arena Special Skill

id `50047001` · JP サイスストーム · internal 镰舞风暴 · element Earth

Deals Earth DMG to nearby enemies and increases the Earth DMG they take.

> Spins into enemies, dealing up to {0} of ATK as Earth DMG. Then leaps into the air and brings down the scythe, dealing up to {1} of ATK as Earth DMG. Inflicts "Earth DMG Taken Up (S)" on enemies hit, increasing the Earth DMG they take by {2} for 16s.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 977.4% | 814.5% | 4.5% |
| 2 | 1173% | 977.4% | 4.5% |
| 3 | 1465.8% | 1221.5% | 4.5% |
| 4 | 1759.2% | 1466% | 4.5% |
| 5 | 1954.8% | 1628.9% | 4.5% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 6 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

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

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Controller Vibration - Pet - Ultimate Cast - Light — L1, 0.15s*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |
  | 2 | 1 s |
  | 3 | 1 s |
  | 4 | 1 s |
  | 5 | 1 s |

  <details><summary>raw data</summary>

  element `512004` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Slash damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 162.9% of current ATK of self |
  | 2 | none | 195.5% of current ATK of self |
  | 3 | none | 244.3% of current ATK of self |
  | 4 | none | 293.2% of current ATK of self |
  | 5 | none | 325.8% of current ATK of self |

  <details><summary>raw data</summary>

  element `500470005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16290\|2#0\|7#10000`

  Lv2: valueParam `1#19550\|2#0\|7#10000`

  Lv3: valueParam `1#24430\|2#0\|7#10000`

  Lv4: valueParam `1#29320\|2#0\|7#10000`

  Lv5: valueParam `1#32580\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **EARTH_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Earth element resistance -1 — Earth element resistance reduced by [4.5%], lasting 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -450 |
  | 2 | 16 s | -450 |
  | 3 | 16 s | -450 |
  | 4 | 16 s | -450 |
  | 5 | 16 s | -450 |

  <details><summary>raw data</summary>

  element `540060` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID EARTH_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Slash damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 162.9% of current ATK of self |
  | 2 | none | 195.5% of current ATK of self |
  | 3 | none | 244.3% of current ATK of self |
  | 4 | none | 293.2% of current ATK of self |
  | 5 | none | 325.8% of current ATK of self |

  <details><summary>raw data</summary>

  element `500470006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16290\|2#0\|7#10000`

  Lv2: valueParam `1#19550\|2#0\|7#10000`

  Lv3: valueParam `1#24430\|2#0\|7#10000`

  Lv4: valueParam `1#29320\|2#0\|7#10000`

  Lv5: valueParam `1#32580\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (short)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600024` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Slash damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 325.8% of current ATK of self |
  | 2 | none | 390.9% of current ATK of self |
  | 3 | none | 488.6% of current ATK of self |
  | 4 | none | 586.4% of current ATK of self |
  | 5 | none | 651.5% of current ATK of self |

  <details><summary>raw data</summary>

  element `500470035` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#32580\|2#0\|7#10000`

  Lv2: valueParam `1#39090\|2#0\|7#10000`

  Lv3: valueParam `1#48860\|2#0\|7#10000`

  Lv4: valueParam `1#58640\|2#0\|7#10000`

  Lv5: valueParam `1#65150\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (medium)*

  | Lv | duration |
  |---|---|
  | 1 | none |
  | 2 | none |
  | 3 | none |
  | 4 | none |
  | 5 | none |

  <details><summary>raw data</summary>

  element `600025` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Slash damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 162.9% of current ATK of self |
  | 2 | none | 195.5% of current ATK of self |
  | 3 | none | 244.3% of current ATK of self |
  | 4 | none | 293.2% of current ATK of self |
  | 5 | none | 325.8% of current ATK of self |

  <details><summary>raw data</summary>

  element `500470028` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#16290\|2#0\|7#10000`

  Lv2: valueParam `1#19550\|2#0\|7#10000`

  Lv3: valueParam `1#24430\|2#0\|7#10000`

  Lv4: valueParam `1#29320\|2#0\|7#10000`

  Lv5: valueParam `1#32580\|2#0\|7#10000`

  </details>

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

- **EARTH_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Earth resistance -10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 6 s | 16290 |
  | 2 | 6 s | 19550 |
  | 3 | 6 s | 24430 |
  | 4 | 6 s | 29320 |
  | 5 | 6 s | 32580 |

  <details><summary>raw data</summary>

  element `500470041` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID EARTH_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#16290\|2#0\|7#10000`

  Lv2: valueParam `1#19550\|2#0\|7#10000`

  Lv3: valueParam `1#24430\|2#0\|7#10000`

  Lv4: valueParam `1#29320\|2#0\|7#10000`

  Lv5: valueParam `1#32580\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020470` · JP 特性 · internal 锋利镰刀

Reduces this Kibo's Max HP and increases this Kibo's ATK and CRIT Rate.

> Reduces own Max HP by 10% and increases own ATK by 10% and CRIT Rate by 10%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Autumn Watcher - HP reduction %*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -10% |

  <details><summary>raw data</summary>

  element `510204701` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

- **ATK +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Autumn Watcher - Attack increase %*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 10% |

  <details><summary>raw data</summary>

  element `510204702` (ConfigTChangePropertyElementParams) · combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **CRI flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): Autumn Watcher - Crit rate increase %*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1000 |

  <details><summary>raw data</summary>

  element `510204703` (ConfigTChangePropertyElementParams) · combineType Block, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>
